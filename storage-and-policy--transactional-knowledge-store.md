# Transactional Knowledge Store

> Owns .rwiki/knowledge and .rwiki/.txn, executing crash-recoverable multi-file publications, optimistic conflict checks, backup retention, and symlink-safe reads strictly through pinned *os.Root handles. Read it before modifying how knowledge entries are listed, read, published, recovered, or backed up.

## Responsibility and Configuration

Package `store` persists one Markdown file per entry under `.rwiki/knowledge` and coordinates multi-file writes through `.rwiki/.txn` ([`internal/store/store.go:1-20`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1-L20)). This entry extends `storage-and-policy` with the full `Store` contract; atomic leaf replacement and OS lock mechanics live in `storage-and-policy/atomic-io-and-file-locking`, `fsx` confinement rules in `storage-and-policy/ignore-policy-and-secrets`, and entry ID/parsing rules in `knowledge-engine/knowledge-entry-contract`.

`Store` holds `Dir` (`.rwiki/knowledge`), `TxnDir` (`.rwiki/.txn`), optional `BackupDir`, `KeepBackups` (default `20` when `<= 0`), and `LockTimeout` (default `10s` when `<= 0`). `New(projectDir, backupDir)` derives `Dir` and `TxnDir` under `projectDir` ([`internal/store/store.go:45-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L45-L93)).

| Symbol | Role / Value | Location |
|---|---|---|
| `ErrNotFound` | Missing or invalid entry ID | [`internal/store/store.go:45-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L45-L93) |
| `ErrBusy` | Lock timed out (`flock.ErrTimeout`) | [`internal/store/store.go:1128-1177`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1128-L1177) |
| `ErrUnsafe` | Symlink, irregular entry, non-dir layout, or parent/child collision | [`internal/store/store.go:45-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L45-L93) |
| `ErrConflict` | Optimistic `Change.Check` mismatch under lock | [`internal/store/store.go:525-583`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L525-L583) |
| `MaxEntryBytes` | `4 << 20` (4 MiB) limit on one entry on disk | [`internal/store/store.go:45-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L45-L93) |
| `maxManifestBytes` | `4 << 20` (4 MiB) limit on `manifest.json` | [`internal/store/store.go:45-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L45-L93) |
| `entryFileMode` | `0o644` for staged entry files | [`internal/store/store.go:45-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L45-L93) |

`wrapUnsafe` normalizes `fsx.ErrUnsafePath` into `ErrUnsafe` ([`internal/store/store.go:95-173`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L95-L173)). Individual renames are atomic, but concurrent readers do not observe a multi-file snapshot ([`internal/store/store.go:1-20`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1-L20)).

## Pinned `*os.Root` Confinement

Every store operation pins handles to verified real directories rather than joining caller paths ([`internal/store/store.go:95-173`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L95-L173)):

- `openProjectRoot(create)` rejects empty `Dir` or `TxnDir`, requires both to share the same parent (`.rwiki`), opens it via `fsx.OpenRealDir` (creating missing parent and `.rwiki` directories only when `create` is `true`), and immediately `Lstat`s `relKnow` and `relTxn` to reject symlinks, irregular entries, or non-directories with `ErrUnsafe` ([`internal/store/store.go:95-173`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L95-L173)).
- `openRealSubdir(parent, name)` rejects empty, `.`, `..`, or separator-bearing names, refuses symlinks/irregular/non-directories, opens via `parent.OpenRoot`, and verifies `sub.Stat(".")` matches `os.SameFile` ([`internal/store/store.go:175-234`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L175-L234)).
- `checkDirChainInRoot(root, relDir)` validates every existing `/`-separated segment with `Lstat`, returning `nil` at the first missing segment ([`internal/store/store.go:175-234`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L175-L234)).
- `openDirChainInRoot` and `ensureDirChainInRoot` descend segment by segment, closing intermediates and returning a boolean indicating whether the caller must close the returned `*os.Root` (`false` when returning `root` itself for `""` or `"."`) ([`internal/store/store.go:236-280`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L236-L280)).

## Read and Inspection APIs

- `Files() ([]File, []string, error)` walks `.rwiki/knowledge` via `walkKnowledge` using `fsx.OpenRootDirReadOnly` without parsing contents or following symlinks. It skips dot-prefixed files and subdirectories, collects `File{ID, Path, Size, ModTime}` sorted by `ID`, and records invalid IDs, non-regular `.md` files, and symlink/irregular non-dot `.md` entries in sorted `invalid` ([`internal/store/store.go:285-362`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L285-L362)).
- `TxnStatus() (corrupt, pending []string, err error)` inspects `.rwiki/.txn` without creating it, returning sorted `*.corrupt` names and sorted pending real (non-symlink, non-irregular) subdirectories ([`internal/store/store.go:364-400`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L364-L400)).
- `Path(id)` returns the joined path under `Dir`. `Read(id)` (via `readState` and `readEntryStateInRoot`) validates `knowledge.ValidID(id)` (returning `ErrNotFound` if invalid) and reads through `fsx.ReadRegularStateInRoot` bounded by `MaxEntryBytes` ([`internal/store/store.go:402-452`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L402-L452)).
- `EntryState` pairs SHA-256 `Raw` bytes with `Mode`. `PublishedEntryState` sets mode `0o644` (`0o666` on `windows` for DOS writable semantics). `CurrentEntryState` returns the zero `EntryState{}` when missing ([`internal/store/store.go:454-523`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L454-L523)).
- `Load(id)` calls `Read(id)` and parses via `knowledge.Parse`, prefixing parse errors with `"<id>: "`. `Exists(id)` validates ID and parent chain then calls `knowRoot.Lstat`; it returns `true` for a symlink named like the entry, which `Read` then rejects as `ErrUnsafe` ([`internal/store/store.go:454-523`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L454-L523)).
- `Revision(data)` returns `""` for `nil` or `fsx.HashBytes(data)`. `CurrentRevision(id)` and `currentRevisionInRoot` return `""` when absent and `"unreadable"` on any non-`ErrNotFound` error so a change expecting absence fails closed ([`internal/store/store.go:525-583`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L525-L583)).

## Publication and Recovery Protocol

```mermaid
flowchart TD
    PUB["Publish(changes)"] --> VAL["Validate batch + openProjectRoot(true)"]
    VAL --> LOCK["lockInRoot (.txn/lock, 10s default)"]
    LOCK --> PRE["recoverInRoot (pre-flight)"]
    PRE --> CHK["Change.Check vs currentRevisionInRoot"]
    CHK --> STAGE["Stage .txn/<id>/new/<n> + checkManifestInRoot"]
    STAGE --> BKP["prepareBackups"]
    BKP -->|error| DISCARD["discardPreparedBackups + RemoveAll(<id>)"]
    BKP -->|ok| COMMIT["atomicfs.WriteFileInRoot(manifest.json)"]
    COMMIT -->|error| DISCARD
    COMMIT -->|ok| APPLY["applyInRoot (rename, delete, prune, close, RemoveAll)"]
    APPLY --> PRUNE["pruneBackups (default KeepBackups=20)"]

    REC["Recover()"] --> RLOCK["lockInRoot"] --> PRE
    PRE -->|no manifest.json| DROP["Close handle + RemoveAll(<id>)"]
    PRE -->|invalid or ErrTooLarge backup| QUAR["Rename <id> to <id>.corrupt"]
    PRE -->|valid manifest.json| LEGACY["prepareBackups (legacy)"] --> APPLY
```

`Publish(changes)` returns `("", nil)` immediately on an empty slice ([`internal/store/store.go:585-655`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L585-L655)). Otherwise it executes:

1. **Batch validation:** checks `knowledge.ValidID`, rejects duplicate IDs, enforces `MaxEntryBytes`, and rejects entries whose `.md`-suffixed ancestor directory matches another ID in the same batch (`ErrUnsafe`) ([`internal/store/store.go:585-655`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L585-L655)).
2. **Lock and pre-flight recovery:** calls `openProjectRoot(true)`, ensures `.txn`, acquires `.txn/lock` via `lockInRoot` (`flock.AcquireInRoot`, translating `flock.ErrTimeout` to `ErrBusy`), and runs `recoverInRoot` ([`internal/store/store.go:585-655`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L585-L655), [`internal/store/store.go:1128-1177`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1128-L1177)).
3. **Optimistic conflict check and manifest encoding:** verifies every non-nil `Change.Check` against `currentRevisionInRoot` (`ErrConflict` on mismatch). Builds `manifest{Created, Puts, Deletes}` (`Puts` encoded as `"<i> <id>"`; `Data == nil` goes to `Deletes`), marshals JSON, and enforces `maxManifestBytes` ([`internal/store/store.go:525-583`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L525-L583), [`internal/store/store.go:585-655`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L585-L655)).
4. **Staging and pre-commit backups:** generates `newTxnID()` (UTC nanosecond timestamp plus 4 random hex bytes), creates `.txn/<id>/new`, writes each put via `atomicfs.WriteFileInRoot` with `entryFileMode`, validates with `checkManifestInRoot`, and runs `prepareBackups`. Any failure here calls `discardPreparedBackups(id)` (after `prepareBackups`) and removes `.txn/<id>` ([`internal/store/store.go:656-704`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L656-L704), [`internal/store/store.go:1128-1177`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1128-L1177)).
5. **Commit point:** writes `manifest.json` (`0o644`) atomically via `atomicfs.WriteFileInRoot`. Failure discards prepared backups and removes `.txn/<id>`. Once committed, an `applyInRoot` error returns `"publication <id> interrupted (pending recovery): ..."` and leaves `.txn/<id>` and backups intact ([`internal/store/store.go:656-704`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L656-L704)).
6. **Idempotent apply (`applyInRoot`):** skips if `.txn/<id>` is already gone. For each put whose `new/<n>` still exists, verifies it is a regular file, creates the target parent via `ensureDirChainInRoot`, re-verifies via `checkDirChainInRoot`, replaces the target via confined `projectRoot.Rename` (replacing a leaf link itself rather than following it), and calls `atomicfs.SyncRoot(parentRoot)` ([`internal/store/store.go:934-1010`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L934-L1010)). For each delete, opens the parent chain, removes the file (ignoring `fs.ErrNotExist`), syncs, and calls `pruneEmptyDirsInRoot`. Finally, `closeTxnHandles()` closes `newRoot` and `itemRoot` before `txnRoot.RemoveAll(id)` (required on Windows), syncs `txnRoot`, and runs `pruneBackups()` ([`internal/store/store.go:1011-1054`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1011-L1054)).

`Recover()` opens existing `.rwiki` and `.txn` roots without creating them, locks `.txn/lock`, and invokes `recoverInRoot` ([`internal/store/store.go:706-725`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L706-L725)). For each subdirectory of `.txn` other than `lock` and `*.corrupt`:

- Missing `manifest.json` means never committed: closes `itemRoot` and calls `txnRoot.RemoveAll(name)`.
- Present `manifest.json` is read bounded by `maxManifestBytes`, JSON-decoded, and validated by `checkManifestInRoot` (canonical non-negative decimal indices, valid unique IDs, readable regular `new/<n>` if present, and `checkPublishTarget` allowing missing, regular, or leaf-symlink targets) ([`internal/store/store.go:727-802`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L727-L802), [`internal/store/store.go:804-873`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L804-L873), [`internal/store/store.go:875-933`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L875-L933)).
- Valid manifests run `prepareBackups` to protect legacy committed transactions; `fsx.ErrTooLarge` marks the manifest corrupt for inspection, while other backup I/O errors return immediately without discarding pending work.
- Invalid or unbackable manifests are renamed to `<name>.corrupt` and synced; valid ones replay through `applyInRoot` ([`internal/store/store.go:727-802`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L727-L802)).

## Backups and Pitfalls

`prepareBackups` skips puts whose `new/<n>` was already renamed ([`internal/store/store.go:875-933`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L875-L933)). `backupRegularInRoot` reads the existing target via `fsx.ReadRegularInRoot`, silently returns `nil` on `fs.ErrNotExist` or `fsx.ErrUnsafePath`, keeps the first valid backup per publication ID on replay, and writes via `atomicfs.WriteFileInRoot` ([`internal/store/store.go:1056-1126`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1056-L1126)). `discardPreparedBackups` is only called on pre-commit failure in `Publish`—never during `Recover`, preventing repository-supplied `.txn` names from deleting backups ([`internal/store/store.go:875-933`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L875-L933)). `pruneBackups` sorts all directory entries ascending by timestamp-prefixed ID and removes the oldest beyond `KeepBackups` (default `20`), whereas `Backups()` filters `IsDir()` and returns newest first ([`internal/store/store.go:1056-1126`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1056-L1126), [`internal/store/store.go:1128-1177`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1128-L1177)).

Pitfalls:
- On Windows, every open `*os.Root` handle inside `.txn/<id>` must be closed before `txnRoot.RemoveAll(id)` ([`internal/store/store.go:727-802`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L727-L802), [`internal/store/store.go:1011-1054`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1011-L1054)).
- `pruneBackups` counts all entries from `ReadDir(-1)` rather than filtering `IsDir()`, so stray non-directory files in `BackupDir` affect retention counts ([`internal/store/store.go:1056-1126`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1056-L1126)).
- `Exists(id)` reports `true` for a leaf symlink, while `Read(id)` returns `ErrUnsafe` ([`internal/store/store.go:402-452`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L402-L452), [`internal/store/store.go:454-523`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L454-L523)).
- `Store` provides single-file atomic replacement and crash recovery, not multi-file snapshot isolation for concurrent readers ([`internal/store/store.go:1-20`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1-L20)).

## Related Pages

- [Storage, Security, and Ignore Policy](storage-and-policy)
- [Atomic I/O and File Locking](storage-and-policy--atomic-io-and-file-locking)
- [Ignore Policy, Globbing, and Secrets](storage-and-policy--ignore-policy-and-secrets)
- [Knowledge Entry Contract and Validation](knowledge-engine--knowledge-entry-contract)
