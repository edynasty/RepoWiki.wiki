# Atomic I/O and File Locking

> Provides crash-safe temporary-file replacement (`internal/atomicfs`) and kernel-released exclusive inter-process locks (`internal/flock`), including `*os.Root`-confined variants and Unix/Windows backends. Read it before changing atomic writes, directory syncing, Windows rename contention retries, symlink checks, or lock acquisition and probing.

## Responsibility and Boundary

This entry covers the two low-level filesystem safety primitives beneath `storage-and-policy`:

- `internal/atomicfs` writes complete data to a sibling `.tmp-*` file, syncs and closes it, applies permissions, atomically replaces the target leaf, and flushes the parent directory where supported ([`internal/atomicfs/atomicfs.go:17-145`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L17-L145)).
- `internal/flock` provides exclusive inter-process locks backed by OS primitives (`syscall.Flock` on Unix, `windows.LockFileEx` on Windows) so the kernel automatically releases locks on process exit or crash without stale-lock files ([`internal/flock/flock.go:1-40`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L1-L40)).

Both packages expose path-based helpers (`WriteFile`, `SyncDir`, `TryLock`, `Acquire`) and `*os.Root`-confined helpers (`WriteFileInRoot`, `SyncRoot`, `TryLockInRoot`, `HeldInRoot`, `AcquireInRoot`) that accept only a single leaf filename and refuse symlinks or non-regular targets.

```mermaid
flowchart TD
    CALL["Callers (storage-and-policy)"]
    AF["atomicfs: WriteFile / WriteFileInRoot / SyncDir / SyncRoot"]
    AFU["atomicfs_unix.go: os.Rename / root.Rename / os.Open + Sync"]
    AFW["atomicfs_windows.go: replaceLeafInRoot / classifyContention / probeDeleteAccess"]
    FL["flock: TryLock / Acquire / TryLockInRoot / HeldInRoot / AcquireInRoot"]
    FLU["flock_unix.go: O_NONBLOCK + syscall.Flock LOCK_EX / LOCK_SH"]
    FLW["flock_windows.go: LockFileEx / UnlockFileEx on byte 0x7FFFFFFF"]

    CALL --> AF
    CALL --> FL
    AF -->|unix| AFU
    AF -->|windows| AFW
    FL -->|unix| FLU
    FL -->|windows| FLW
```

## Atomic File Replacement (`internal/atomicfs`)

### Shared APIs and Staging Sequence

- `WriteFile(path, data, perm)` ([`internal/atomicfs/atomicfs.go:17-53`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L17-L53)) creates parent directories via `os.MkdirAll(dir, 0o755)`, allocates a sibling temp file with `os.CreateTemp(dir, ".tmp-"+filepath.Base(path)+"-*")`, writes `data`, runs `f.Sync()`, `f.Close()`, and `os.Chmod(tmp, perm)`, calls `replaceFile(tmp, path)`, marks `ok = true`, and returns `SyncDir(dir)`. On any failure before `replaceFile` succeeds, a deferred cleanup closes and removes `tmp`.
- `SyncDir(dir)` ([`internal/atomicfs/atomicfs.go:55-61`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L55-L61)) delegates to platform `syncDir(dir)`.
- `SyncRoot(root)` ([`internal/atomicfs/atomicfs.go:63-75`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L63-L75)) returns immediately when `runtime.GOOS == "windows"` or `root == nil`; otherwise it opens `"."` on `root`, defers close, and calls `d.Sync()` ignoring errors (best-effort, no return value).
- `WriteFileInRoot(root, base, data, perm)` ([`internal/atomicfs/atomicfs.go:77-145`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L77-L145)) rejects empty names, `"."`, `".."`, and any `/` or `\`, then executes:
  1. Pre-staging `root.Lstat(base)`: refuses existing entries with `fs.ModeSymlink`, `fs.ModeIrregular`, or `!old.Mode().IsRegular()`; propagates errors other than `fs.ErrNotExist`.
  2. Temporary file allocation: up to 10 attempts read 8 random bytes via `crypto/rand.Read`, build `".tmp-" + base + "-" + hex.EncodeToString(buf[:])`, and open with `root.OpenFile(cand, os.O_WRONLY|os.O_CREATE|os.O_EXCL, perm)`. Collisions (`fs.ErrExist`) retry; exhausting all 10 attempts fails with `"cannot allocate temporary file for %q"`.
  3. Durability and mode ordering: writes `data`, calls `f.Sync()`, calls `f.Close()`, then calls `root.Chmod(tmp, perm)` so the requested mode is set on the closed temp file before replacement. Any earlier error closes and removes `tmp` via `root.Remove(tmp)`.
  4. Pre-replace `root.Lstat(base)`: re-verifies that `base` has not changed to a symlink, irregular entry, or non-regular file during writing (`"%s: target changed to a non-regular file during write"`).
  5. Calls `replaceFileInRoot(root, tmp, base)`, sets `ok = true`, calls `SyncRoot(root)`, and returns `nil`.

### Unix vs. Windows Implementations

| Operation | Unix (`atomicfs_unix.go`) | Windows (`atomicfs_windows.go`) |
|---|---|---|
| `replaceFile` | `os.Rename(tmp, path)` | Opens parent with `os.OpenRoot(dir)` and calls `replaceLeafInRoot(..., false)` |
| `replaceFileInRoot` | `root.Rename(tmp, base)` | Calls `replaceLeafInRoot(root, root.Name(), tmp, base, true)` |
| `syncDir` | `os.Open(dir)`, best-effort `d.Sync()` (error ignored), returns `nil` | Validates `dir != ""` (`fs.ErrInvalid`) and `os.Stat(dir).IsDir()`; **no POSIX directory fsync durability** |

On Unix ([`internal/atomicfs/atomicfs_unix.go:1-23`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_unix.go#L1-L23)), `syncDir` ignores `d.Sync()` errors because some filesystems reject fsync on directories, while `os.Open` errors are returned.

On Windows ([`internal/atomicfs/atomicfs_windows.go:17-60`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L17-L60)), `syncDir` explicitly cautions callers not to rely on `SyncDir` for crash-proof directory-entry durability. Replacement ([`internal/atomicfs/atomicfs_windows.go:62-92`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L62-L92)) never unlinks the target first or overwrites in place; it delegates to `root.Rename` (Go's `NtSetInformationFile` `FileRenameInformationEx` with `FILE_RENAME_REPLACE_IF_EXISTS | FILE_RENAME_POSIX_SEMANTICS`, falling back to `FileRenameInformation`). Concurrent readers holding `FILE_SHARE_DELETE` (including `os.OpenRoot` / `root.ReadFile`) observe zero sharing errors.

When transient contention hits (e.g. an antivirus scanner or raw `os.ReadFile` lacking `FILE_SHARE_DELETE`), `replaceLeafInRoot` ([`internal/atomicfs/atomicfs_windows.go:94-131`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L94-L131)) runs up to `windowsReplaceMaxAttempts = 12` attempts:

- Before each retry (`attempt > 0 && enforceRegularLeaf`), it re-runs `root.Lstat(base)` and aborts if the leaf became a symlink, irregular entry, or non-regular file.
- `classifyContention` ([`internal/atomicfs/atomicfs_windows.go:133-171`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L133-L171)) maps `windows.ERROR_SHARING_VIOLATION` and `windows.ERROR_LOCK_VIOLATION` to `contentionConfirmed` if `targetAllowsRetry` passes, and maps any error other than `windows.ERROR_ACCESS_DENIED` to `contentionNone`.
- Because `NtSetInformationFile` also returns `ERROR_ACCESS_DENIED` for transient non-`FILE_SHARE_DELETE` readers, `classifyContention` checks `targetAllowsRetry` first and then probes both source (`tmp`) and destination (`base`) with `probeDeleteAccess`: either `probeDenied` stops immediately (`contentionNone`), either `probeContended` returns `contentionConfirmed`, and two `probeCleared` results return `contentionProbeCleared`.
- `contentionConfirmed` sleeps with exponential backoff from `1ms` doubling up to `25ms`; `contentionProbeCleared` performs zero-sleep immediate re-checks capped at `windowsClearedRecheckMax = 2` so unconfirmed denials never enter backoff.

`targetAllowsRetry` ([`internal/atomicfs/atomicfs_windows.go:173-192`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L173-L192)) rejects `Lstat` errors, directories, `ModeSymlink|ModeIrregular` (plus `!IsRegular()` when `enforceRegularLeaf` is true), and read-only targets (`info.Mode().Perm()&0o200 == 0`). `probeDeleteAccess` ([`internal/atomicfs/atomicfs_windows.go:194-238`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L194-L238)) resolves `filepath.Abs`, converts paths of length >= 248 (not already prefixed with `\\?\` or `\\.\`) via `windowsExtendedPath` (`\\?\UNC\` for UNC paths, `\\?\` for DOS paths) to stay past `MAX_PATH` (260 chars), and opens the entry with `windows.CreateFile` requesting `windows.DELETE`, full sharing (`FILE_SHARE_READ|FILE_SHARE_WRITE|FILE_SHARE_DELETE`), `OPEN_EXISTING`, and `FILE_FLAG_OPEN_REPARSE_POINT`, mapping sharing/lock errors to `probeContended`, success to `probeCleared`, and all other errors to `probeDenied`.

## Inter-Process Locking (`internal/flock`)

### Shared APIs, Retry Backoff, and Inode Verification

`flock` exposes `ErrTimeout` (`"lock is held by another process"`) and `Lock` ([`internal/flock/flock.go:1-40`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L1-L40)):

- `TryLock(path)` ([`internal/flock/flock.go:1-40`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L1-L40)) creates parent directories (`0o755`), opens `path` with `os.O_RDWR|os.O_CREATE` (`0o644`), invokes `tryLock(f)`, and closes `f` if not acquired or on error.
- `Acquire(path, timeout)` ([`internal/flock/flock.go:42-60`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L42-L60)) retries `TryLock` from a `5ms` wait doubling up to `100ms`, returning `ErrTimeout` once `time.Now().After(deadline)`.
- `TryLockInRoot(root, name)` ([`internal/flock/flock.go:62-111`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L62-L111)) validates `root != nil` and single-leaf `name` (rejecting `""`, `"."`, `".."`, `/`, `\`), checks `root.Lstat(name)` to refuse symlinks, irregular entries, and non-regular files, and opens via `openLockInRoot` in an 8-attempt loop with `1ms` sleep on `fs.ErrNotExist` (handling macOS transient `ENOENT` during concurrent `openat(..., O_NOFOLLOW|O_CREAT)` creation of a brand-new lock file). It verifies `f.Stat()` is regular and matches `os.SameFile(info, opened)` when `name` existed beforehand, acquires `tryLock(f)`, then re-runs `root.Lstat(name)` to confirm `IsRegular()` and `os.SameFile(current, opened)` — unlocking and closing on mismatch (`"%s: lock path changed during acquisition"`).
- `HeldInRoot(root, name)` ([`internal/flock/flock.go:113-136`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L113-L136)) probes whether a regular lock file is held without creating it or taking a writer lock: it runs `root.Lstat(name)`, requires `IsRegular()`, opens read-only via `openProbeInRoot`, verifies `os.SameFile(info, opened)`, and delegates to `probeHeld(f)`.
- `AcquireInRoot(root, name, timeout)` ([`internal/flock/flock.go:138-171`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L138-L171)) mirrors `Acquire`'s `5ms`-to-`100ms` exponential backoff and `ErrTimeout` handling over `TryLockInRoot`.
- `(*Lock).File()` exposes the locked `*os.File` for writing holder metadata; `(*Lock).Unlock()` ([`internal/flock/flock.go:138-171`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L138-L171)) is nil-safe, calls `unlock(l.f)` then `l.f.Close()` (returning the first non-nil error), clears `l.f`, and **leaves the lock file in place**. Deleting it on unlock would allow a waiter to hold an unlinked inode while a newcomer locks a newly created file at the same path.

### Unix vs. Windows Implementations

| Aspect | Unix (`flock_unix.go`) | Windows (`flock_windows.go`) |
|---|---|---|
| `openLockInRoot` | `os.O_RDWR\|os.O_CREATE\|syscall.O_NONBLOCK` (`0o644`) | `os.O_RDWR\|os.O_CREATE` (`0o644`) |
| `tryLock` | `syscall.Flock` with `LOCK_EX\|LOCK_NB`; retries `EINTR`; `EWOULDBLOCK` -> `(false, nil)` | `windows.LockFileEx` with `LOCKFILE_EXCLUSIVE_LOCK\|LOCKFILE_FAIL_IMMEDIATELY`; `ERROR_LOCK_VIOLATION` or `ERROR_IO_PENDING` -> `(false, nil)` |
| `unlock` | `syscall.Flock(fd, LOCK_UN)` | `windows.UnlockFileEx` on the same sentinel byte |
| `openProbeInRoot` | `os.O_RDONLY\|syscall.O_NONBLOCK` | `root.Open(name)` |
| `probeHeld` | `syscall.Flock` with `LOCK_SH\|LOCK_NB`; retries `EINTR`; `EWOULDBLOCK` -> `(true, nil)`; unlocks immediately on success | `windows.LockFileEx` with `LOCKFILE_FAIL_IMMEDIATELY` (shared); `ERROR_LOCK_VIOLATION` -> `(true, nil)`; unlocks immediately on success |

On Unix ([`internal/flock/flock_unix.go:1-49`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock_unix.go#L1-L49)), `syscall.O_NONBLOCK` keeps opens from blocking on special files, and both `tryLock` and `probeHeld` loop across `syscall.EINTR`.

On Windows ([`internal/flock/flock_windows.go:12-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock_windows.go#L12-L35)), `LockFileEx` enforces mandatory byte-range locks: locking byte 0 would block read-only observers from reading lock-holder metadata written at the start of the file (such as `"pid ... run ... started ...\n"`). Instead, `lockOverlapped()` locks a 1-byte sentinel at `windowsLockOffsetLow = 0x7FFFFFFF` (`OffsetHigh = 0`, `windowsLockLenLow = 1`, `windowsLockLenHigh = 0`). Locking beyond EOF does not extend the file, and the kernel still releases the range on exit or crash. All v0.1.0+ binaries agree on this offset (builds locking different offsets would not mutually exclude each other). `tryLock`, `unlock`, `openProbeInRoot`, and `probeHeld` share `lockOverlapped()` ([`internal/flock/flock_windows.go:37-89`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock_windows.go#L37-L89)).

## Pitfalls

- **Non-root helpers skip symlink rejection:** `WriteFile` ([`internal/atomicfs/atomicfs.go:17-53`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L17-L53)) and `TryLock` ([`internal/flock/flock.go:1-40`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L1-L40)) do not confine access with `*os.Root` or check `Lstat` for symlinks; prefer `WriteFileInRoot` and `TryLockInRoot`/`AcquireInRoot` for repository or `.rwiki/` paths.
- **Nil `*os.Root` guards differ:** `SyncRoot` ([`internal/atomicfs/atomicfs.go:63-75`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L63-L75)) and `TryLockInRoot` ([`internal/flock/flock.go:62-111`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L62-L111)) guard against `root == nil`, while `WriteFileInRoot` ([`internal/atomicfs/atomicfs.go:77-145`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L77-L145)) and `HeldInRoot` ([`internal/flock/flock.go:113-136`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L113-L136)) dereference `root` directly.
- **Windows `SyncDir`/`SyncRoot` are not POSIX fsync:** `SyncRoot` is a no-op and `SyncDir` only verifies directory existence ([`internal/atomicfs/atomicfs.go:63-75`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L63-L75), [`internal/atomicfs/atomicfs_windows.go:17-60`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L17-L60)).
- **Windows `probeHeld` vs `tryLock`:** `tryLock` treats both `ERROR_LOCK_VIOLATION` and `ERROR_IO_PENDING` as contended, whereas `probeHeld` checks only `ERROR_LOCK_VIOLATION` ([`internal/flock/flock_windows.go:37-89`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock_windows.go#L37-L89)).
- **Never unlink lock files on release:** Removing the file breaks exclusion between queued waiters and newcomers ([`internal/flock/flock.go:138-171`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L138-L171)).
- **Backoff overshoot:** `Acquire` and `AcquireInRoot` check `time.Now().After(deadline)` after each failed attempt, so one attempt always executes and sleeping can overshoot `timeout` by up to `100ms` ([`internal/flock/flock.go:42-60`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L42-L60), [`internal/flock/flock.go:138-171`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L138-L171)).

## Related Pages

- [Storage, Security, and Ignore Policy](storage-and-policy)
- [Transactional Knowledge Store](storage-and-policy--transactional-knowledge-store)
- [Project Discovery and Configuration](storage-and-policy--project-discovery-and-config)
