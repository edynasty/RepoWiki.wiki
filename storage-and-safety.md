# File Storage, Ignore Policies & Filesystem Safety

> The persistence and safety substrate: a crash-safe, multi-process-locked knowledge store (.rwiki/knowledge + .rwiki/.txn), the layered universal ignore-policy engine with non-overridable security hard limits, symlink-confined *os.Root access, git plumbing for excludes and file lists, atomic file writes with platform variants, and secret redaction. Read before touching publication, ignore behavior, or any code that opens repo paths.

**Kind:** `module` · **Entry ID:** `storage-and-safety` · **Tags:** `storage` `publish` `ignore-policy` `atomicfs` `flock` `symlink` `secrets` `export`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

This layer makes knowledge entries durable and safe on a shared disk. `internal/store` publishes entries into `.rwiki/knowledge` through staged, lock-protected transactions in `.rwiki/.txn`, with backups of replaced entries. `internal/fsx` confines all repository reads to a pinned `*os.Root`, enforces the layered ignore policy, and refuses symlink traversal. `internal/flock` gives crash-proof inter-process locking; `internal/atomicfs` makes single-file replacements visible atomically; `internal/gitx` supplies git plumbing (excludes, tracked-file lists, hooks dir); `internal/secrets` and `internal/export` keep credentials out of entries and out of export output.

## Store: transactions and recovery

A `Store` is bound to a project directory: `Dir = .rwiki/knowledge`, `TxnDir = .rwiki/.txn`, optional `BackupDir`, `KeepBackups` (default 20), and `LockTimeout` (default 10s) (`internal/store/store.go:63-85`). `Change` items carry one revision check each: `Check` non-nil means the entry must currently have that revision (`""` = must not exist), evaluated under the publication lock, or the whole publication fails with `ErrConflict` (`internal/store/store.go:526-537`). `CurrentRevision` returns `""` for missing entries and the string `"unreadable"` when the file cannot be read, so a conditional delete of a missing entry still succeeds (`internal/store/store.go:550-559`).

`Publish` validates every id, enforces `MaxEntryBytes` per entry, and rejects a change whose parent directory would be named like another entry's file (`X.md` conflicts with `X/Y`) as `ErrUnsafe` (`internal/store/store.go:588-611`). It then pins the `.rwiki` root, acquires the lock inside the pinned `.txn` root via `flock.AcquireInRoot` (`ErrBusy` on timeout; `internal/store/store.go:1157-1171`), runs `recoverInRoot` to finish or discard in-flight publications, checks all revision conditions, encodes a JSON manifest (bounded by `maxManifestBytes`), stages new files into `.txn/<id>/new/` with `atomicfs.WriteFileInRoot`, prepares the complete backup set **before** touching any knowledge file, installs `manifest.json` last, and applies (`internal/store/store.go:639-704`). A failure mid-`applyInRoot` is not fatal: it returns the txn id marked "pending recovery" (`internal/store/store.go:700-703`).

`Recover` takes the same lock and completes or discards pending txns (`internal/store/store.go:706-725`). `TxnStatus` classifies `.txn` children: `*.corrupt` names are quarantined, remaining real subdirectories are pending (`internal/store/store.go:366-400`). `Files` walks the knowledge tree through pinned roots and returns files plus invalid names, both sorted (`internal/store/store.go:285-302`). `Exists` uses `Lstat`, so a symbolic link named like an entry exists but is reported unsafe on read (`internal/store/store.go:498-523`). `Backups` lists publication backup directories, newest first (`internal/store/store.go:1129-1155`).

## Multi-process locking

`internal/flock` wraps kernel locks: `flock` on Unix, `LockFileEx` on Windows, so the kernel releases a lock when its holder crashes — there is no stale-lock detection and no window where two processes both believe they hold it (`internal/flock/flock.go:1-5`). `Acquire` polls `TryLock` with exponential backoff capped at 100ms until the deadline (`internal/flock/flock.go:41-59`). The root-scoped variant `TryLockInRoot` locks only a single regular filename inside an already-pinned `*os.Root`, refuses symlinks and irregular targets, retries a macOS `ENOENT` race on concurrent creation 8 times, and re-validates the target with `os.SameFile` before granting the lock (`internal/flock/flock.go:61-96`).

## Ignore policy: tiers and hard limits

`Policy` decides which repository paths may be read; enforcement is in code on every read, listing, and citation, not by prompts (`internal/fsx/policy.go:53-70`). `Policy.Excluded` returns one of the reason codes `secret`, `internal`, `generated`, `ignored`, `configured`, `symlink` (`internal/fsx/policy.go:8-17`). Two built-in pattern lists gate it: `DefaultSecretPatterns` (credentials, keys, cloud provider config) which projects may only **add** to, never remove, and matches case-insensitively so `.ENV` cannot open `.env`; `secretAllow` re-admits templates like `.env.example` (`internal/fsx/policy.go:19-40`). `DefaultGeneratedDirs` covers dependency/build/cache directories (`internal/fsx/policy.go:42-51`). `LoadIgnore` compiles the engine into a clone, so callers can share base configs safely, and exposes `ActiveIgnoreSources` / `RefusedIgnoreSources` for diagnostics (`internal/fsx/policy.go:72-105`).

`buildIgnoreEngine` layers ten tiers from lowest to highest precedence (`internal/fsx/ignore.go:18-61`): generated dirs, git global excludes (`core.excludesFile`), git local `.git/info/exclude`, `.gitignore` (parent repo + project + nested), project-configured `ignore_files` (opt-in, e.g. `.cursorignore`), `.ignore`, `.rgignore`, `.repowikiignore`, `.rwikiignore`, and `.rwiki/config.yaml` exclude/include. Tracked files are precomputed into maps so Git-only tiers apply only to untracked files while RepoWiki tiers apply even to tracked ones (`internal/fsx/ignore.go:189-206, 63-68`). Git global/local files are trusted as user configuration but their resolved targets are classified; refusals are recorded as sanitized `RefusedIgnoreSource{Tier, Reason}` — never file content or secret targets (`internal/fsx/ignore.go:253-278, 81-88`). Project-controlled rule files go through the same hard limits as ordinary reads (`readConfinedIgnoreFile`), so an ignore file cannot smuggle internal or credential content into explain-path output (`internal/fsx/ignore.go:229-244`). The hard limits (outside root, symlink, internal metadata, built-in secrets) run before every tier and can never be overridden by any negation or include pattern (`internal/fsx/ignore.go:18-20`, `internal/fsx/policy.go:107-114`). `ExplainPath` returns the full `PathExplanation` (allowed, reason, matched rule + source + line, active/refused sources, git-tracked flag) backing the `explain-path` CLI diagnostic (`internal/fsx/ignore.go:90-104`).

## Confined root access

`Root.Open` resolves the directory through `EvalSymlinks` and pins it with `os.OpenRoot`, loading ignore files when the policy has none (`internal/fsx/root.go:52-74`). `Clean` rejects NUL, backslash, absolute paths, drive-letter prefixes, and `..` escapes; under the Windows build tag it additionally rejects alternate data streams (`a.txt:x`), trailing dots/spaces (`.env.` opens `.env`), and 8.3 short names (`GIT~1` can be `.git`) (`internal/fsx/root.go:79-126`). Every accessor (`Stat`, `ReadFile`, `ReadDir`) re-checks the mode after opening: non-regular files, symlinks, and directories that changed while opening (`os.SameFile` mismatch) are refused; `ReadFile` enforces a byte limit (`ErrTooLarge`) and `ReadText` additionally requires `IsText` (`internal/fsx/root.go:285-329`). `ReadDir` prunes excluded children and treats hard-limit-excluded directories as errors rather than skippable entries (`internal/fsx/root.go:331-393`).

## Git plumbing

`Repo` captures the work tree (`Top`), its git dir, and the shared `CommonDir` (which differs for linked worktrees); `Find` obtains all three in one `git rev-parse` call (`internal/gitx/gitx.go:55-105`). `HooksDir` honors `core.hooksPath` and resolves any `..` parent through symlinks but deliberately leaves the final component unresolved so a hook-file fingerprint can refuse a symlinked hook (`internal/gitx/gitx.go:279-318`). `ListFiles` runs `ls-files -z --cached --others --exclude-standard --deduplicate` (deleted tracked files may be listed; callers check existence) while `TrackedFiles` runs bare `ls-files -z --cached` for the ignore engine's tracking semantics (`internal/gitx/gitx.go:336-358`).

## Atomic writes and platform variants

`atomicfs.WriteFile` creates a `.tmp-<name>-*` sibling, writes, `Sync`s the file, chmods, atomically replaces the target, then `SyncDir`s the containing directory (`internal/atomicfs/atomicfs.go:17-53`). The root variant `WriteFileInRoot` only writes a single leaf name inside a pinned root, refuses symlink/irregular existing targets via `Lstat`, allocates the temp name with `O_EXCL` plus random suffix, and renames within the root (`internal/atomicfs/atomicfs.go:77-124`). Platform differences live in build-tagged files: Unix `replaceFile` is a plain `os.Rename` and `syncDir` fsyncs the directory handle (`internal/atomicfs/atomicfs_unix.go:7-22`); Windows uses `root.Rename` (POSIX-semantic `NtSetInformationFile` rename with replace-if-exists) and retries with bounded backoff **only when contention is positively identified** (never for permanent ACL denials), with a 12-attempt cap and a 2-attempt zero-sleep recheck window for cleared sharing conflicts; `SyncDir` on Windows only verifies the directory exists and claims no durability guarantee (`internal/atomicfs/atomicfs_windows.go:17-59`). Entry file modes account for this too: `PublishedEntryState` reports `0o666` on Windows instead of Unix rwx bits, since Windows reports the DOS writable attribute (`internal/store/store.go:464-471`).

## Secret redaction and export safety

`secrets.Scan` is deliberately biased toward flagging — a false positive costs a rewrite, a false negative leaks a key. It matches twelve regex rules (private-key blocks, AWS/GitHub/GitLab/Slack/OpenAI/Google/Stripe tokens, JWT, URL-embedded credentials, `password=`/`api_key=`-style assignments); the last three classes also require the captured value to pass `looksRandom` (mixed letters/digits, entropy ≥ 3.3) so placeholders like `your-password-here` are skipped, and findings are redacted to their first four characters (`internal/secrets/secrets.go:1-66, 68-109`).

Export output is written through a confined `exportRoot`: symlink targets and non-directories are refused up front; a missing target is created through the deepest existing ancestor and re-verified with `EvalSymlinks` plus `os.SameFile` against the visible path so a concurrent directory swap is detected (`internal/export/root.go:45-116`). Each `writeFile` pins the parent directory, writes to a temp file inside it, syncs, then renames only if the destination is unchanged since the pre-check ("destination changed during export"), and refuses non-regular targets (`internal/export/root.go:305-373`).

## Publication flow

```mermaid
flowchart TD
  C[[]Change] --> P[Store.Publish]
  P --> L[lockInRoot: flock on .txn/lock]
  L --> R[recoverInRoot: finish/discard pending txns]
  R --> CK[check Check revisions → ErrConflict]
  CK --> ST[stage new/ files via atomicfs.WriteFileInRoot]
  ST --> BK[prepare full backup set]
  BK --> MF[install manifest.json atomically]
  MF --> AP[applyInRoot: rename into .rwiki/knowledge]
  AP --> CR[crash mid-apply → txn stays pending]
  CR -.next Publish or Recover.-> R
```

## Pitfalls

- Revision strings: `""` means "must not exist", `"unreadable"` is a literal marker, never a real revision — condition a delete only against `""` (`internal/store/store.go:550-559`).
- Do not add a retry loop around `Store.Publish` without re-reading the revision; `ErrConflict` means concurrent writer state, not a transient error (`internal/store/store.go:526-537`).
- `Root.Clean`'s Windows alias checks are gated by the `windowsNames` variable (a variable, not just the build tag, so tests exercise them everywhere); keep it that way if extending path validation (`internal/fsx/root.go:103-126`).
- Git-only ignore tiers must keep applying to untracked files only; RepoWiki tiers apply even to tracked files — mixing that up silently changes exclusion of committed files (`internal/fsx/ignore.go:63-68`).
- On Windows, `atomicfs.SyncDir` guarantees nothing about directory-entry durability; code must not rely on post-rename durability there (`internal/atomicfs/atomicfs_windows.go:44-59`).
- Ignore-file refusals must stay content-free: only tier + sanitized reason may be recorded in `RefusedIgnoreSource` (`internal/fsx/ignore.go:81-88`).

<details>
<summary>Cited Source Files (43)</summary>

- [`internal/store/store.go:63-85`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L63-L85)
- [`internal/store/store.go:526-537`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L526-L537)
- [`internal/store/store.go:550-559`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L550-L559)
- [`internal/store/store.go:588-611`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L588-L611)
- [`internal/store/store.go:1157-1171`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1157-L1171)
- [`internal/store/store.go:639-704`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L639-L704)
- [`internal/store/store.go:700-703`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L700-L703)
- [`internal/store/store.go:706-725`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L706-L725)
- [`internal/store/store.go:366-400`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L366-L400)
- [`internal/store/store.go:285-302`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L285-L302)
- [`internal/store/store.go:498-523`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L498-L523)
- [`internal/store/store.go:1129-1155`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1129-L1155)
- [`internal/flock/flock.go:1-5`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L1-L5)
- [`internal/flock/flock.go:41-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L41-L59)
- [`internal/flock/flock.go:61-96`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L61-L96)
- [`internal/fsx/policy.go:53-70`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L53-L70)
- [`internal/fsx/policy.go:8-17`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L8-L17)
- [`internal/fsx/policy.go:19-40`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L19-L40)
- [`internal/fsx/policy.go:42-51`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L42-L51)
- [`internal/fsx/policy.go:72-105`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L72-L105)
- [`internal/fsx/ignore.go:18-61`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L18-L61)
- [`internal/fsx/ignore.go:229-244`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L229-L244)
- [`internal/fsx/ignore.go:18-20`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L18-L20)
- [`internal/fsx/policy.go:107-114`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L107-L114)
- [`internal/fsx/ignore.go:90-104`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L90-L104)
- [`internal/fsx/root.go:52-74`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L52-L74)
- [`internal/fsx/root.go:79-126`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L79-L126)
- [`internal/fsx/root.go:285-329`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L285-L329)
- [`internal/fsx/root.go:331-393`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L331-L393)
- [`internal/gitx/gitx.go:55-105`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L55-L105)
- [`internal/gitx/gitx.go:279-318`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L279-L318)
- [`internal/gitx/gitx.go:336-358`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L336-L358)
- [`internal/atomicfs/atomicfs.go:17-53`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L17-L53)
- [`internal/atomicfs/atomicfs.go:77-124`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L77-L124)
- [`internal/atomicfs/atomicfs_unix.go:7-22`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_unix.go#L7-L22)
- [`internal/atomicfs/atomicfs_windows.go:17-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L17-L59)
- [`internal/store/store.go:464-471`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L464-L471)
- [`internal/export/root.go:45-116`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/root.go#L45-L116)
- [`internal/export/root.go:305-373`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/root.go#L305-L373)
- [`internal/fsx/root.go:103-126`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L103-L126)
- [`internal/fsx/ignore.go:63-68`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L63-L68)
- [`internal/atomicfs/atomicfs_windows.go:44-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs_windows.go#L44-L59)
- [`internal/fsx/ignore.go:81-88`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L81-L88)

</details>
