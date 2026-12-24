# Storage, Security, and Ignore Policy

> Umbrella layer governing project discovery, strict .rwiki/config.yaml loading, os.Root-confined file access, the two-phase Universal Ignore Policy Engine, credential scanning, atomic file replacement, OS-backed locks, and transactional knowledge storage. Read it before modifying how RepoWiki locates repositories, filters or reads source files, enforces security boundaries, or publishes and recovers knowledge entries.

## Responsibility and Module Boundaries

Six packages form RepoWiki's trusted boundary for repository access and durable knowledge persistence. `internal/project` resolves project roots, per-user state directories, and untrusted `.rwiki/config.yaml` files; `internal/fsx` confines every read, directory walk, and ignore decision through `os.Root` and a two-phase ignore engine; `internal/store` owns atomic multi-file publications and crash recovery under `.rwiki/knowledge/` and `.rwiki/.txn/`; `internal/atomicfs` and `internal/flock` supply crash-safe leaf replacement and kernel-released exclusive locks; and `internal/secrets` scans text for leaked credentials before content enters entries or prompts.

```mermaid
flowchart TD
    PROJ["internal/project (Discover, LoadConfig, Project.Policy)"]
    FSX["internal/fsx (Root, os.Root, Policy, ignoreEngine)"]
    STORE["internal/store (Store, Publish, Recover, applyInRoot)"]
    ATOMIC["internal/atomicfs (WriteFileInRoot, SyncRoot)"]
    FLOCK["internal/flock (AcquireInRoot, TryLockInRoot, HeldInRoot)"]
    SEC["internal/secrets (Scan, looksRandom, redact)"]
    GITX["internal/gitx (external collaborator)"]
    KNOW["internal/knowledge (external collaborator)"]

    PROJ -->|OpenRealDir, ReadRegularInRoot, Open| FSX
    PROJ -->|Find, TrackedFiles, GlobalExcludesFile| GITX
    PROJ -->|Init, SaveConfig| ATOMIC
    STORE -->|OpenRealDir, ReadRegularStateInRoot, HashBytes| FSX
    STORE -->|WriteFileInRoot, SyncRoot| ATOMIC
    STORE -->|AcquireInRoot| FLOCK
    STORE -->|ValidID, FileName, Parse| KNOW
    SEC -.->|content scan before prompt or entry publish| FSX
```

Detailed package-level contracts live in the linked child entries under `related`.

## Project Discovery, Configuration, and State Keying

`Discover` ([`internal/project/project.go:220-285`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L220-L285)) resolves and symlink-evaluates the starting directory, locates an enclosing Git work tree via `gitx.Find`, and walks upward—bounded by `git.Top` when present—to pick the nearest ancestor passing `hasProjectConfig` ([`internal/project/config.go:92-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L92-L138)), allowing multiple projects inside a monorepo. Outside Git, the starting directory becomes an uninitialized root; if a discovered root falls outside `git.Top`, `Project.Git` is cleared.

`Home` ([`internal/project/project.go:295-314`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L295-L314)) resolves per-user state storage from `$RWIKI_HOME`, `%LocalAppData%\rwiki` on Windows, `$XDG_STATE_HOME/rwiki`, or `~/.local/state/rwiki`. `Project.StateDir` ([`internal/project/project.go:101-137`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L101-L137)) keys derived state by a sanitized directory basename plus the first 6 bytes of SHA-256 over `Project.Root`; `PreviewDir` and `PreviewKnowledgeDir` isolate branch previews beneath `previews/` using a truncated slug and 4-byte SHA-256 suffix. For detached worktrees, `Project` accepts `StateDirOverride`, `StoreDirOverride`, `CacheKeyRoot`, and `BranchOverride` ([`internal/project/project.go:28-54`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L28-L54)).

`Config` and `SyncConfig` ([`internal/project/config.go:20-78`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L20-L78)) treat `.rwiki/config.yaml` as untrusted repository content capped at `maxConfigBytes` (1 MiB) and format `ConfigVersion` 1. `LoadConfig` ([`internal/project/config.go:140-218`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L140-L218)) reads through `fsx.OpenRealDir` and `fsx.ReadRegularInRoot`, decodes with `yaml.Decoder.KnownFields(true)`, requires exactly one YAML document, rejects future versions, compiles `Exclude`, `Include`, and `Modules` globs, and validates `IgnoreFiles` via `fsx.Clean`. Parse failures pass through `sanitizeConfigYAMLError` ([`internal/project/config.go:92-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L92-L138)) to retain line numbers and unknown field names without echoing scalar values. `SaveConfig` ([`internal/project/config.go:140-218`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L140-L218)) writes via `atomicfs.WriteFileInRoot`; `Project.Init` ([`internal/project/config.go:230-307`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L230-L307)) idempotently creates `.rwiki/{config.yaml,knowledge/,.gitignore}` through pinned handles and, with `InitOptions.Private`, appends the project `.rwiki/` path to `<git-common-dir>/info/exclude`.

`Project.Policy` ([`internal/project/project.go:150-219`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L150-L219)) populates `fsx.IgnoreOptions` from `Config` and Git metadata. `resolveGitGlobalIgnore` respects `GIT_CONFIG_GLOBAL=/dev/null` and sets `GitGlobalConfigError` rather than falling back when Git's path lookup fails. `Project.OpenRoot` passes that policy to `fsx.Open` so discovery, reads, and citation checks share identical rules.

## Confinement and Universal Ignore Policy Engine

`internal/fsx` is the sole gateway to repository files. `Open` opens the target directory via `os.OpenRoot`, attaches a loaded `Policy` if absent, and defaults `MaxReadBytes` to `DefaultMaxReadBytes` (256 KiB); `Clean` rejects NUL bytes, backslashes, leading slashes, absolute or drive-prefixed paths, `..` traversal, and Windows alias forms ([`internal/fsx/root.go:43-101`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L43-L101)). `OpenRealDir`, `OpenRootReadOnly`, and `OpenRootDirReadOnly` ([`internal/fsx/root.go:540-588`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L540-L588)) open handles without following links or blocking on Unix FIFOs/devices. `ReadRegularStateInRoot` ([`internal/fsx/root.go:650-712`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L650-L712)) checks every parent directory and the leaf via `Lstat`, opens non-blockingly, re-verifies `IsRegular` and `os.SameFile`, and reads bounded by `maxBytes`.

Policy evaluation runs in two phases ([`internal/fsx/policy.go:10-76`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L10-L76), [`internal/fsx/policy.go:113-180`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L113-L180)):

- **Phase 1 (non-overridable hard limits):** `Root.Explain` checks `Clean` (`outside`) and walks every path segment with `Lstat` for symlinks or irregular reparse points (`symlink`) ([`internal/fsx/root.go:129-185`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L129-L185)). `normalizeSecurityPath` strips platform prefixes, Windows trailing dots/spaces, and alternate data streams before `hardLimit` checks `isInternalSegment` (`internal`: `.git`, `.hg`, `.svn`, `.jj`, `.rwiki`, `.repowiki`) and `DefaultSecretPatterns` minus `secretAllow` (`secret`) ([`internal/fsx/policy.go:290-364`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L290-L364), [`internal/fsx/ignore.go:1001-1056`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L1001-L1056)). Neither ignore negations nor `include` rules can override Phase 1.
- **Phase 2 (10-tier layered ignore rules):** `IgnoreTier` orders `TierGenerated` (1) through `TierConfig` (10), with `isGitOnlyTier` distinguishing Git tiers (`git_global`, `git_local`, `gitignore`) from RepoWiki tiers (`ignore_file`, `dot_ignore`, `rgignore`, `repowikiignore`, `rwikiignore`, `configured`) ([`internal/fsx/ignore.go:22-105`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L22-L105)). `buildIgnoreEngine` collects tracked paths, Git global/local excludes, optional `ignore_files`, monorepo ancestor files, nested ignore files, and config rules ([`internal/fsx/ignore.go:206-278`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L206-L278)), recording sanitized rejections in `RefusedSources` (`RefusedIgnoreSource`). Project-controlled rule files go through `readConfinedIgnoreFile` ([`internal/fsx/ignore.go:505-547`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L505-L547)) under full Phase 1 limits, `os.Root`, and a 2 MiB cap; Git-designated files use `readTrustedGitIgnoreFile` ([`internal/fsx/ignore.go:564-632`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L564-L632)), exempting only canonical `<resolved-git-common-dir>/info/exclude` from the internal-metadata check while still enforcing secret, regular-file, `os.SameFile`, and 2 MiB checks. `evaluate` and `evalSingle` ([`internal/fsx/ignore.go:828-938`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L828-L938)) check ancestor directories first, evaluate `nonGitRules` for Git-tracked files (keeping RepoWiki tiers effective even on tracked files), honor higher-tier negations (`higherTierInclude`), and apply last-match-wins precedence. `shouldPruneDir` avoids pruning directories containing tracked files or potential higher-tier negations, and `PromptSummary` formats bounded guidance ([`internal/fsx/ignore.go:1001-1056`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L1001-L1056)).

## Transactional Knowledge Store, Atomic I/O, and Locking

`Store` ([`internal/store/store.go:63-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L63-L93)) manages `Dir` (`.rwiki/knowledge`), `TxnDir` (`.rwiki/.txn`), optional `BackupDir` (`KeepBackups` defaulting to 20), and `LockTimeout` (defaulting to 10s), exposing sentinels `ErrNotFound`, `ErrBusy`, and `ErrUnsafe` (plus `ErrConflict` for conditional writes) and 4 MiB limits (`MaxEntryBytes`, `maxManifestBytes`). `openProjectRoot` ([`internal/store/store.go:114-173`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L114-L173)) requires `Dir` and `TxnDir` to share a verified real `.rwiki` `*os.Root` and immediately refuses symlinked or non-directory `knowledge/` or `.txn/`.

In `Publish` ([`internal/store/store.go:588-655`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L588-L655), [`internal/store/store.go:656-725`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L656-L725)):
1. Validate unique IDs, `knowledge.ValidID`, `MaxEntryBytes`, and absence of parent-entry/child-directory collisions.
2. Acquire `.txn/lock` via `flock.AcquireInRoot`, then run `recoverInRoot` before checking optimistic `Change.Check` revisions (`ErrConflict`).
3. Marshal and bound `manifest.json` (`maxManifestBytes`), stage puts under `.txn/<id>/new/<n>` via `atomicfs.WriteFileInRoot`, and validate via `checkManifestInRoot`.
4. Capture pre-image backups (`prepareBackups`) before commit; any failure discards only this writer's backup set and staging directory.
5. Atomically write `manifest.json` as the commit point via `atomicfs.WriteFileInRoot`.
6. Execute `applyInRoot` ([`internal/store/store.go:1000-1046`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1000-L1046)): re-verify parent chains, replace targets via confined `projectRoot.Rename` (replacing a leaf link itself rather than following it), remove deleted files and empty parent directories, close handles inside `.txn/<id>` (required on Windows), remove the transaction directory, sync `txnRoot`, and prune backups.

`Recover` ([`internal/store/store.go:656-725`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L656-L725)) locks `.txn/lock` and runs `recoverInRoot` ([`internal/store/store.go:727-802`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L727-L802)), which discards uncommitted staging directories lacking `manifest.json`, rolls valid committed manifests forward (preparing backups for legacy transactions lacking them), and renames invalid or unbackable (`fsx.ErrTooLarge`) manifests to `*.corrupt`. `backupRegularInRoot` and `pruneBackups` ([`internal/store/store.go:1056-1126`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L1056-L1126)) ignore missing or unsafe targets, keep the first backup per publication ID, and retain the newest timestamp-sorted backups.

Supporting primitives enforce durability and concurrency without stale-lock files:
- `internal/atomicfs` ([`internal/atomicfs/atomicfs.go:55-145`](https://github.com/edynasty/RepoWiki/blob/main/internal/atomicfs/atomicfs.go#L55-L145)): `WriteFileInRoot` rejects symlink/non-regular existing targets, allocates `.tmp-<base>-<hex>` with up to 10 `O_EXCL` attempts, executes `Sync`, `Close`, and `Chmod`, re-checks the target via `Lstat`, replaces the leaf, and calls `SyncRoot` (a no-op on Windows where directory handles cannot be fsynced).
- `internal/flock` ([`internal/flock/flock.go:61-171`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L61-L171)): `TryLockInRoot` rejects non-regular targets, retries transient macOS `ENOENT` up to 8 times during concurrent `O_CREAT`, verifies `os.SameFile` both before and after acquiring the OS lock (`flock` on Unix, `LockFileEx` on Windows), and leaves the lock file in place on `Unlock` so waiters never split across inodes. `HeldInRoot` performs a nonblocking read-only shared probe, and `AcquireInRoot` retries with 5 ms to 100 ms exponential backoff.

## Content Credential Scanning

`internal/secrets` ([`internal/secrets/secrets.go:13-109`](https://github.com/edynasty/RepoWiki/blob/main/internal/secrets/secrets.go#L13-L109)) complements path-based exclusions by scanning text line by line in `Scan`, returning `Finding` values (`Rule`, `Line`, `Redacted`). Eleven compiled rules catch private key headers, AWS access keys, GitHub/GitLab/Slack tokens, OpenAI-style keys, Google API keys, Stripe live keys, JWTs, URL credentials, and assigned secrets. The `url-credentials` and `assigned-secret` rules require `looksRandom` to filter placeholders: length >= 12, at least one letter and one digit, and Shannon entropy >= 3.3. `redact` masks values to `****` (length <= 4) or the first 4 characters plus 8 asterisks.

## Pitfalls

- `internal/store` guarantees atomic single-file renames and crash recovery, not multi-file snapshot isolation for concurrent readers ([`internal/store/store.go:114-173`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L114-L173), [`internal/store/store.go:656-725`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L656-L725)).
- In Git repositories, `.gitignore`, `git_global`, and `git_local` do not exclude Git-tracked files from RepoWiki; use `.rwikiignore`, `.repowikiignore`, or `.rwiki/config.yaml` `exclude` instead ([`internal/fsx/ignore.go:828-938`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L828-L938)).
- Never bypass `os.Root` or `Lstat`/`os.SameFile` checks when reading `.rwiki/` or ignore files; a symlink inside the project root defeats name-based policy checks ([`internal/fsx/root.go:650-712`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L650-L712), [`internal/fsx/ignore.go:505-547`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L505-L547)).
- Removing a lock file after `Unlock` breaks mutual exclusion across waiters ([`internal/flock/flock.go:61-171`](https://github.com/edynasty/RepoWiki/blob/main/internal/flock/flock.go#L61-L171)).

## Related Pages

- [System Architecture & Design Decisions](architecture)
- [Project Discovery and Configuration](storage-and-policy--project-discovery-and-config)
- [Ignore Policy, Globbing, and Secrets](storage-and-policy--ignore-policy-and-secrets)
- [Transactional Knowledge Store](storage-and-policy--transactional-knowledge-store)
- [Atomic I/O and File Locking](storage-and-policy--atomic-io-and-file-locking)
- [Knowledge Entry Contract and Validation](knowledge-engine--knowledge-entry-contract)
- [Git Plumbing and Detached Worktrees](git-sync-and-hooks--git-plumbing-and-worktrees)
