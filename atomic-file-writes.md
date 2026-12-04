# Crash-Safe Atomic Writes

> internal/atomicfs writes files as write-temp-then-rename so a crash leaves either the old or the new content, never a partial file. Read it before adding a new write site, before touching Windows rename-retry behavior, or when a reader can observe torn files.

**Kind:** `module` · **Entry ID:** `storage-and-safety/atomic-file-writes` · **Tags:** `atomicfs` `atomic-write` `rename` `fsync` `crash-safety` `windows` `os.root`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

`internal/atomicfs` provides two entry points, `WriteFile` (`internal/atomicfs/atomicfs.go:17-53`) and `WriteFileInRoot` (`internal/atomicfs/atomicfs.go:80-145`), both of which guarantee that any reader sees either the complete old content or the complete new content of the target path. No API in this package writes in place.

## Write strategy: temp file, sync, rename

`WriteFile` performs the sequence in `internal/atomicfs/atomicfs.go:19-53`:

1. `os.MkdirAll` the parent directory (`:21`).
2. `os.CreateTemp` in the **target's own directory** with the pattern `.tmp-<base>-*` (`:24`). Keeping the temp file in the same directory is what makes the final rename atomic — cross-device renames fail or copy, which would break the crash-safety guarantee.
3. Write the payload, then `f.Sync()` before `f.Close()` (`:36-44`). This is the file-data fsync; it is the step that makes the new content durable before the name change becomes visible.
4. `os.Chmod` the temp file to the requested permission after close (`:45`; `CreateTemp` creates files at `0o600`, so the perm must be applied explicitly).
5. `replaceFile(tmp, path)` — the rename, done last (`:48`).
6. `SyncDir(dir)` after the rename to flush the directory entry (`:52`, `:59-61`).

A `defer` (`:30-35`) closes and removes the temp file on any failure before `ok = true`, so error paths never leave a stray temp. A hard crash or kill does no cleanup: orphaned `.tmp-<base>-*` files may remain in the directory; nothing in this package sweeps them.

`WriteFileInRoot` is the `*os.Root` variant (`:80-145`) for a pinned directory handle. It validates that `base` is a single leaf name and refuses symlink/irregular/non-regular existing targets (`:81-90`), allocates a collision-resistant temp name with 8 random hex bytes and `O_EXCL`, up to 10 attempts (`:91-111`), repeats the write/sync/close/chmod steps, re-checks the target is still a regular file before renaming (`:131-138`), renames, and finishes with `SyncRoot(root)`, which is best-effort and a no-op on Windows (`:63-75`, `:142-144`).

## Platform split

The platform-specific files supply `replaceFile`, `replaceFileInRoot`, and `syncDir`:

- **Unix** (`internal/atomicfs/atomicfs_unix.go:7-23`): `replaceFile` is a plain `os.Rename` and `replaceFileInRoot` is `root.Rename`; both are atomic kernel renames. `syncDir` opens the directory and calls `d.Sync()`, deliberately ignoring the error because some filesystems reject directory fsync (`:15-23`).
- **Windows** (`internal/atomicfs/atomicfs_windows.go`): there is no POSIX-style rename of a file over an open or reparse-backed file. `replaceFile` pins the parent with `os.OpenRoot` (which preserves extended-length DOS/UNC path handling) and delegates to `root.Rename` — Go's `NtSetInformationFile` `FileRenameInformationEx` with `FILE_RENAME_REPLACE_IF_EXISTS | FILE_RENAME_POSIX_SEMANTICS` and an automatic fallback to `FileRenameInformation`, as documented at `:61-83`. The POSIX-semantics flag matters: without it, Windows rename can take directory-rename semantics when the destination is a directory, and reparse points (junctions) need `FILE_FLAG_OPEN_REPARSE_POINT` handling to probe or replace safely. The same file provides `replaceFileInRoot` (`:85-91`) so `WriteFileInRoot` uses the identical retry machinery.
- Windows `syncDir` cannot flush a directory; it only validates that the path is a directory and the comment at `:44-59` states callers must not rely on `SyncDir` for directory-entry durability on Windows. `SyncRoot` is likewise a documented no-op there (`internal/atomicfs/atomicfs.go:63-75`).

## Windows contention handling

Because Windows readers may hold the target open without `FILE_SHARE_DELETE` (antivirus scanners, raw `os.ReadFile`), `root.Rename` can fail transiently. `replaceLeafInRoot` (`internal/atomicfs/atomicfs_windows.go:93-130`) retries up to `windowsReplaceMaxAttempts = 12` (`:17-26`), re-validating the leaf target as a regular file before every attempt when `enforceRegularLeaf` is set (`:98-107`). The retry decision comes from `classifyContention` (`:135-171`):

- `ERROR_SHARING_VIOLATION` / `ERROR_LOCK_VIOLATION` → `contentionConfirmed`: bounded exponential backoff, 1 ms doubling to a 25 ms cap (`:116-119`).
- `ERROR_ACCESS_DENIED` is ambiguous on Windows — the kernel returns it for both permanent ACL/read-only denials and for a reader that lacks `FILE_SHARE_DELETE`. So it probes DELETE access on **both** the source temp and the destination via `probeDeleteAccess` (`:194-223`), which opens each with `DELETE` + all three share bits and `FILE_FLAG_OPEN_REPARSE_POINT` (junction-safe). Any probe denial → no retries; a sharing/lock violation probe → `contentionConfirmed`; both cleared → `contentionProbeCleared`, allowing at most `windowsClearedRecheckMax = 2` zero-sleep immediate rechecks for a reader that closed between the rename and the probe (`:20-25`, `:117-124`).
- `targetAllowsRetry` (`:173-192`) hard-denies retry for directories, symlinks/irregular entries, and read-only files (cleared owner-write bit, `:187-190`), so permanent failures surface immediately.

`probeDeleteAccess` converts paths to Win32 extended-length form (`\\?\`, `\\?\UNC\`) beyond `MAX_PATH` via `windowsExtendedPath` (`:225-238`).

```mermaid
flowchart LR
  W[WriteFile / WriteFileInRoot] --> T[CreateTemp .tmp-base-* in same dir]
  T --> P[write payload]
  P --> S[f.Sync + Close + Chmod]
  S --> R{replaceFile}
  R -->|unix| RO[os.Rename / root.Rename atomic]
  R -->|windows| RW[root.Rename POSIX_SEMANTICS\nretry on proven contention]
  RW -->|sharing conflict| C[classifyContention + probeDeleteAccess]
  C -->|confirmed| RW
  RO --> D[SyncDir / SyncRoot]
  RW --> D
  D --> O[target now old-or-new, never partial]
```

## Invariants to preserve when adding write sites

- Temp file must live in the **target's directory** (same filesystem); any new API that writes the temp elsewhere breaks rename atomicity.
- Order is load-bearing: data fsync before close, chmod after close, rename last, directory sync after rename. Moving the fsync after the rename lets a crash publish the name without the data.
- Never delete the target before renaming over it: concurrent readers (including `os.OpenRoot`/`root.ReadFile` users with `FILE_SHARE_DELETE`, per `internal/atomicfs/atomicfs_windows.go:61-74`) may hold handles to it. On Windows, transient reader contention is expected and handled by the retry loop; a new write site that bypasses `replaceFile`/`replaceFileInRoot` loses that handling.
- On Windows, keep the regular-file re-validation of the target before each rename (`:98-107`, `:131-138`); it prevents replacing a target that turned into a symlink or directory (junction) mid-write.
- Failure paths must clean up the temp via the `ok` flag defer (`:30-35`, `:112-118`); a new step added after `ok = true` is outside cleanup, so anything that can still fail there must tolerate the temp already having been renamed.
- Locking: this package claims no lock on the target directory. Callers that write under a directory lock (see `modules/flock`) must acquire the lock before `WriteFile`/`WriteFileInRoot`; the rename here is safe only against torn reads, not against competing writers.

<details>
<summary>Cited Source Files (9)</summary>

- [`internal/atomicfs/atomicfs.go:17-53`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L17-L53)
- [`internal/atomicfs/atomicfs.go:80-145`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L80-L145)
- [`internal/atomicfs/atomicfs_unix.go:7-23`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_unix.go#L7-L23)
- [`internal/atomicfs/atomicfs_windows.go:61-130`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L61-L130)
- [`internal/atomicfs/atomicfs_windows.go:135-238`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L135-L238)
- [`internal/atomicfs/atomicfs.go:19-53`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L19-L53)
- [`internal/atomicfs/atomicfs.go:63-75`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L63-L75)
- [`internal/atomicfs/atomicfs_windows.go:93-130`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L93-L130)
- [`internal/atomicfs/atomicfs_windows.go:61-74`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L61-L74)

</details>
