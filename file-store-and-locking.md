# File-Backed Store and Multi-Process Locking

> On-disk layout and serialization of .rwiki knowledge entries, the atomic publication transaction (.txn + manifest.json + rename-in), crash recovery, and the kernel-backed multi-process lock (flock(2)/LockFileEx) that serializes concurrent publishers. Read before changing entry read/write paths, transaction recovery, or lock acquisition.

**Kind:** `module` · **Entry ID:** `storage-and-safety/file-store-and-locking` · **Tags:** `storage` `store` `flock` `transaction` `recovery` `locking` `windows` `atomicfs`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

`internal/store` owns the knowledge directory (`.rwiki/knowledge`) and the
in-flight publication directory (`.rwiki/.txn`); `internal/flock` supplies
the exclusive inter-process lock on `.txn/lock`. `Store` (`internal/store/store.go:62-76`)
exposes three directories: `Dir`, `TxnDir`, and optional `BackupDir` with
`KeepBackups` (default 20), plus `LockTimeout` (zero means 10 s). `New` wires
the paths (`internal/store/store.go:79-85`). Entry files are `.md` files with
a YAML front matter parsed by `modules/knowledge`; per-entry size limit is
`MaxEntryBytes = 4 << 20` and manifest limit `maxManifestBytes = 4 << 20`
(`internal/store/store.go:54-60`).

## On-disk layout and serialization

- `knowledge/<path>.md` — one file per entry id, mode `0o644`
  (`internal/store/store.go:57`). On disk an entry is raw bytes (front matter
  included); `PublishedEntryState` computes the expected post-put state,
  substituting mode `0o666` on Windows because the DOS attribute reports the
  writable bit (`internal/store/store.go:465-471`).
- `.txn/<id>/` — one staging directory per publication; `new/<i>` holds the
  encoded puts, and `manifest.json` commits the transaction. `id` is
  UTC-timestamp + 4 random hex bytes (`newTxnID`, `internal/store/store.go:1173-1177`).
- `manifest.json` is JSON: `Created` plus `Puts` (strings `"<index> <id>"`)
  and `Deletes` (`internal/store/store.go:639-654`). A transaction is only
  visible to recovery once the manifest is installed; before that, recovery
  discards the staging directory (`internal/store/store.go:667`).
- Quarantined transactions are renamed to `*.corrupt` and reported by
  `TxnStatus` alongside pending dirs (`internal/store/store.go:364-400`).

## Read paths

All reads run through pinned `*os.Root` handles via `modules/fsx` —
`openProjectRoot` resolves the shared parent of `Dir` and `TxnDir` (`.rwiki`),
refusing symlinked or non-directory layouts (`internal/store/store.go:110-172`).
`Files` walks `knowledge/` depth-first, rejecting symlinks and non-regular
files and reporting them in `invalid` (`internal/store/store.go:285-362`).
`Load` reads the bytes and parses the entry (`internal/store/store.go:486-496`);
`Exists` Lstat-checks the id path with a directory-chain safety check
(`internal/store/store.go:500-523`). `Revision` is a content hash
(`fsx.HashBytes`); `CurrentRevision` returns `""` when absent and the literal
`"unreadable"` for unparseable content so absence-conditional writes fail
closed (`internal/store/store.go:539-559`).

## Publication and recovery (`Publish`)

`Publish` (`internal/store/store.go:588-704`) performs, in order:

1. Validate ids, reject duplicates and parent/child `.md` name conflicts
   within one publication; enforce `MaxEntryBytes` (lines 592-611).
2. Open pinned roots, ensure `.txn`, acquire the publication lock
   (`lockInRoot`, `internal/store/store.go:1157-1171`) which maps
   `flock.ErrTimeout` to `ErrBusy`.
3. Run `recoverInRoot` under the lock to finish or discard any interrupted
   transaction from a crashed publisher.
4. Evaluate conditional `Change.Check` revisions under the lock; mismatch
   fails the whole publication with `ErrConflict`
   (`internal/store/store.go:626-637`; `Change` struct `internal/store/store.go:525-534`).
5. Stage puts via `modules/atomicfs` `WriteFileInRoot` into `.txn/<id>/new/`,
   prepare the full backup set before any knowledge mutation, then write
   `manifest.json` to arm the transaction (`internal/store/store.go:668-698`).
6. `applyInRoot` renames staged files into `knowledge/` (idempotent: a
   missing source means it was already renamed), deletes entries, prunes
   empty dirs, closes handles before `RemoveAll` on the txn dir (required on
   Windows), syncs the parent dirs (`internal/store/store.go:936-1040`).
   A failed apply returns `"publication <id> interrupted (pending recovery)"`
   so a later `Recover` finishes it (`internal/store/store.go:700-704`;
   `Recover` itself is lines 706-725).

`Backups` lists publication-id subdirectories of `BackupDir` newest first;
`applyInRoot` prunes down to `KeepBackups` (`internal/store/store.go:1129-1155`).

## Multi-process lock layer

`flock` is kernel-backed, so the lock is released automatically when the
holder exits or crashes: no stale-lock detection is needed and there is no
window where two processes both believe they hold it (package doc,
`internal/flock/flock.go:1-13`).

- `TryLock`/`Acquire` (`internal/flock/flock.go:25-59`): non-blocking probe
  plus a wait loop with exponential backoff starting at 5 ms capped at 100 ms;
  `AcquireInRoot` (`internal/flock/flock.go:137-154`) is the same loop
  confined to a single regular file name inside a pinned `*os.Root`.
- `TryLockInRoot` refuses symlinks and irregular targets, retries transient
  `ENOENT` on a brand-new `O_CREATE` (macos openat race, up to 8 attempts,
  `internal/flock/flock.go:76-96`), and re-checks `os.SameFile` before and
  after acquisition so the lock target cannot be swapped mid-acquire
  (`internal/flock/flock.go:89-108`).
- `HeldInRoot` probes with a non-blocking shared lock without creating the
  file (`internal/flock/flock.go:111-134`).
- `Unlock` releases but deliberately keeps the lock file: removing it would
  let a waiter lock an unlinked inode while a newcomer locks a fresh one
  (`internal/flock/flock.go:156-171`).

Platform split:

- Unix (`internal/flock/flock_unix.go:15-31`): `flock(2)` with
  `LOCK_EX|LOCK_NB`, retrying `EINTR`; probe is `LOCK_SH|LOCK_NB`
  (`internal/flock/flock_unix.go:37-49`).
- Windows (`internal/flock/flock_windows.go:41-67`): mandatory byte-range
  `LockFileEx` on a sentinel byte at offset `0x7FFFFFFF` (length 1, beyond
  EOF, kernel-released on process death). The comment at
  `internal/flock/flock_windows.go:12-28` explains why: locking byte 0 would
  block read-only observers reading holder metadata written at the start of
  the lock file, and all v0.1.0+ binaries agree on this range — a pre-v0.1.0
  binary locking offset 0 will not mutually exclude a modern one.

## Failure modes to keep in mind

- **Crashed publisher**: staging dirs left in `.txn/` are completed or
  discarded by the next `Publish`/`Recover` under the lock; the kernel lock
  release means no process can hold `.txn/lock` after death. The lock file
  itself always remains on disk — its presence is not a signal of trouble.
- **Interrupted apply**: `applyInRoot` failures are idempotent and resumable;
  the transaction id is returned to the caller so it can be recovered
  (`internal/store/store.go:1011-1040`).
- **Unsafe layouts**: any symlinked or irregular `knowledge/`/`.txn/`
  subtree yields `ErrUnsafe`; `ErrBusy` means another publisher is inside
  the lock and the caller should retry.

## Data flow

```mermaid
flowchart LR
    P[Publish changes] --> V[validate ids / sizes / conflicts]
    V --> L[flock AcquireInRoot .txn/lock]
    L --> R[recoverInRoot: complete or discard old txns]
    R --> C{Change.Check under lock}
    C -->|mismatch| E[ErrConflict]
    C -->|ok| S[stage .txn/id/new + manifest.json]
    S --> A[applyInRoot: rename into knowledge/, delete, RemoveAll txn]
    A --> B[BackupDir + prune KeepBackups]
```

<details>
<summary>Cited Source Files (34)</summary>

- [`internal/store/store.go:62-76`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L62-L76)
- [`internal/store/store.go:79-85`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L79-L85)
- [`internal/store/store.go:54-60`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L54-L60)
- [`internal/store/store.go:57`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L57)
- [`internal/store/store.go:465-471`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L465-L471)
- [`internal/store/store.go:1173-1177`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1173-L1177)
- [`internal/store/store.go:639-654`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L639-L654)
- [`internal/store/store.go:667`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L667)
- [`internal/store/store.go:364-400`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L364-L400)
- [`internal/store/store.go:110-172`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L110-L172)
- [`internal/store/store.go:285-362`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L285-L362)
- [`internal/store/store.go:486-496`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L486-L496)
- [`internal/store/store.go:500-523`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L500-L523)
- [`internal/store/store.go:539-559`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L539-L559)
- [`internal/store/store.go:588-704`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L588-L704)
- [`internal/store/store.go:1157-1171`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1157-L1171)
- [`internal/store/store.go:626-637`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L626-L637)
- [`internal/store/store.go:525-534`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L525-L534)
- [`internal/store/store.go:668-698`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L668-L698)
- [`internal/store/store.go:936-1040`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L936-L1040)
- [`internal/store/store.go:700-704`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L700-L704)
- [`internal/store/store.go:1129-1155`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1129-L1155)
- [`internal/flock/flock.go:1-13`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L1-L13)
- [`internal/flock/flock.go:25-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L25-L59)
- [`internal/flock/flock.go:137-154`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L137-L154)
- [`internal/flock/flock.go:76-96`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L76-L96)
- [`internal/flock/flock.go:89-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L89-L108)
- [`internal/flock/flock.go:111-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L111-L134)
- [`internal/flock/flock.go:156-171`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L156-L171)
- [`internal/flock/flock_unix.go:15-31`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock_unix.go#L15-L31)
- [`internal/flock/flock_unix.go:37-49`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock_unix.go#L37-L49)
- [`internal/flock/flock_windows.go:41-67`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock_windows.go#L41-L67)
- [`internal/flock/flock_windows.go:12-28`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock_windows.go#L12-L28)
- [`internal/store/store.go:1011-1040`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1011-L1040)

</details>
