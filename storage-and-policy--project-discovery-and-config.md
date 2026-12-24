# Project Discovery and Configuration

> Locates project roots, per-user state and preview directories, and .rwiki/config.yaml; validates untrusted YAML strictly, initializes .rwiki/ through os.Root handles, and builds fsx.IgnoreOptions for confined policy-checked reads. Read it before changing discovery, state keying, config schema, or ignore wiring.

## Responsibility and Boundaries

Package `project` (`internal/project/`) resolves a repository's project root, its per-user derived state layout, its untrusted `.rwiki/config.yaml`, and the `fsx.Policy` used to read project files. Derived artifacts (index, caches, run records, previews) stay under the per-user RepoWiki home rather than in the repository working tree. All reads and writes inside `.rwiki/` delegate confinement and atomic replacement to `internal/fsx` and `internal/atomicfs`, while Git work-tree and global-excludes lookups go through `internal/gitx`.

```mermaid
flowchart TD
    D["Discover(ctx, dir)"] --> H["Home()"]
    D --> GF["gitx.Find(ctx, abs)"]
    D --> HPC["hasProjectConfig(d)"]
    D --> LC["LoadConfig(p.ConfigPath())"]
    LC --> FSR["fsx.OpenRealDir / ReadRegularInRoot"]
    LC --> SAN["sanitizeConfigYAMLError"]
    P["Project.Init / SaveConfig"] --> AT["atomicfs.WriteFileInRoot"]
    POL["Project.Policy()"] --> RGG["resolveGitGlobalIgnore"]
    POL --> LI["fsx.Policy.LoadIgnore(IgnoreOptions)"]
    OR["Project.OpenRoot()"] --> POL
    OR --> FO["fsx.Open(p.Root, policy, nil)"]
    LI --> BIE["fsx.buildIgnoreEngine"]
```

## Project Discovery, Home, and State Layouts

`Project` holds `Root`, `Git` (`*gitx.Repo`, nil outside Git), `Config`, `Initialized`, and `Home`, alongside constants `DirName = ".rwiki"` and sentinel `ErrNotInitialized` ([`internal/project/project.go:22-52`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L22-L52)). Helper methods `Dir`, `KnowledgeDir`, `ConfigPath`, `Name`, and `RelRoot` derive project-relative paths and display metadata; `Require` returns `ErrNotInitialized` when `Initialized` is false ([`internal/project/project.go:54-100`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L54-L100), [`internal/project/project.go:137-148`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L137-L148), [`internal/project/project.go:286-292`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L286-L292)).

`Discover(ctx, dir)` resolves `dir` with `filepath.Abs` and (best-effort) `filepath.EvalSymlinks`, calls `os.Stat`, and steps up to `filepath.Dir(abs)` when given a file path ([`internal/project/project.go:220-238`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L220-L238)). After resolving `Home()`, it calls `gitx.Find(ctx, abs)` and best-effort evaluates symlinks on `repo.Top` ([`internal/project/project.go:239-249`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L239-L249)). It then walks upward from `abs`, calling `hasProjectConfig(d)` at each ancestor, stopping at `p.Git.Top` when inside Git or at the filesystem root outside Git ([`internal/project/project.go:250-267`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L250-L267)). `hasProjectConfig` opens `<d>/.rwiki` via `fsx.OpenRealDir` (refusing symlinked or non-directory `.rwiki`) and checks `root.Lstat("config.yaml")` for `!info.IsDir()` ([`internal/project/config.go:92-109`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L92-L109)). The nearest matching ancestor wins so monorepos can host multiple independent projects. If no ancestor matches, `Root` defaults to `p.Git.Top` inside Git or `abs` outside Git (uninitialized); if `within(p.Git.Top, p.Root)` is false, `p.Git` is cleared ([`internal/project/project.go:268-277`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L268-L277), [`internal/project/project.go:333-336`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L333-L336)). Finally, `Discover` calls `LoadConfig(p.ConfigPath())` ([`internal/project/project.go:278-284`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L278-L284)).

`Home()` chooses the first usable state root in order ([`internal/project/project.go:294-313`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L294-L313)):
1. `$RWIKI_HOME`, converted with `filepath.Abs`.
2. `%LocalAppData%\rwiki` on Windows (`runtime.GOOS == "windows"`).
3. `$XDG_STATE_HOME/rwiki`, only when `XDG_STATE_HOME` is non-empty and absolute.
4. `~/.local/state/rwiki` via `os.UserHomeDir()`.

`StateDir()` keys derived state by `filepath.Join(p.Home, "worktrees", sanitize(filepath.Base(p.Root))+"-"+hex.EncodeToString(sum[:6]))`, using the first 6 bytes of SHA-256 over `p.Root` so a moved checkout gets fresh state ([`internal/project/project.go:102-111`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L102-L111), [`internal/project/project.go:338-352`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L338-L352)). `PreviewDir(stateDir, branch)` isolates branch previews outside the working tree under `<stateDir>/previews/<slug>-<hex[:8]>`, replacing `/` with `-`, sanitizing characters, capping `slug` at 32 bytes, and appending the first 4 bytes of SHA-256 over the trimmed branch name; `PreviewKnowledgeDir` appends `knowledge` ([`internal/project/project.go:113-135`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L113-L135)).

Four override fields support temporary detached worktrees ([`internal/project/project.go:40-52`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L40-L52), [`internal/project/project.go:57-86`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L57-L86), [`internal/project/project.go:105-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L105-L108)):
- `StateDirOverride`: returned by `StateDir()` to pin derived state to the canonical checkout.
- `StoreDirOverride`: returned by `StoreDir()` so knowledge reads and publishes target the canonical `.rwiki` directory instead of `Dir()`.
- `CacheKeyRoot`: returned by `PromptCacheRoot()` to keep prompt cache keys stable across temporary worktree paths.
- `BranchOverride`: returned by `EffectiveBranch(ctx)` when detached `HEAD` yields an empty `gitx.Repo.Branch(ctx)`.

## Configuration Schema, Validation, and Persistence

`Config` models `.rwiki/config.yaml` at `ConfigVersion = 1` with `maxConfigBytes = 1 << 20` (1 MiB) ([`internal/project/config.go:20-58`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L20-L58)). Because the file is committed repository content, it is treated as untrusted: it may set `Version`, `Name`, `Language`, `Exclude`, `Include`, `IgnoreFiles`, `Modules`, and `Sync`, but cannot select model endpoints, agent commands, quota-spending update modes, or re-admit secret files. `SyncConfig` stores shared Git sync topology (`Mode`, `TargetType`, `Remote`, `RemoteURL`, `Branch`, `SourceBranch`, `HookBranches`); `SyncEnabled()` returns true only when `Mode` is `"in-repo"` or `"git-branch"` ([`internal/project/config.go:60-85`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L60-L85)). `DefaultConfig()` returns `Version: 1` and `Language: "en"` ([`internal/project/config.go:87-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L87-L90)).

`LoadConfig(path)` enforces confined reads and strict decoding ([`internal/project/config.go:139-187`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L139-L187)):
- Opens `filepath.Dir(path)` with `fsx.OpenRealDir` (missing dir returns `DefaultConfig()`) and reads `filepath.Base(path)` with `fsx.ReadRegularInRoot(root, base, maxConfigBytes)` (missing file returns `DefaultConfig()`).
- Decodes into `DefaultConfig()` using `yaml.NewDecoder` with `KnownFields(true)`, ignoring `io.EOF` for empty files.
- Runs a second `dec.Decode(new(any))` and rejects any result other than `io.EOF` so multi-document YAML fails.
- Passes decode errors through `sanitizeConfigYAMLError`, which retains `yaml.TypeError` line numbers and alphanumeric/`_`/`-` unknown field names while dropping raw scalar values ([`internal/project/config.go:111-137`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L111-L137)).
- Rejects `cfg.Version > ConfigVersion` and defaults empty `cfg.Language` to `"en"`.
- Compiles every entry in `Exclude`, `Include`, and `Modules` with `fsx.CompileGlob`, and validates every `IgnoreFiles` entry with `fsx.Clean` (rejecting errors and `"."`).

`SaveConfig(path, cfg)` prepends the config comment header, encodes 2-space indented YAML, opens the parent directory with `fsx.OpenRealDir` (requiring it to exist), and writes atomically with `atomicfs.WriteFileInRoot` at mode `0o644` ([`internal/project/config.go:189-216`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L189-L216)).

`Project.Init(opts)` idempotently creates `.rwiki/knowledge/.gitkeep`, `.rwiki/config.yaml`, and `.rwiki/.gitignore` (`gitignoreBody`: `.txn/` and `.tmp-*`) ([`internal/project/config.go:218-307`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L218-L307)). It rejects `opts.Private` outside Git, calls `checkDirs()` (`os.Lstat` rejecting non-directory or symlinked `.rwiki` and `knowledge`; [`internal/project/project.go:315-331`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L315-L331)), opens `p.Root` via `os.OpenRoot`, creates `.rwiki` and `knowledge` via `fsx.EnsureRealDir` (`0o755`), and writes only missing files via `atomicfs.WriteFileInRoot` (`0o644`), recording created relative paths in `InitResult.Created` via `rel` ([`internal/project/config.go:326-332`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L326-L332)). When `opts.Private` is true, `addExclude` appends `"/"+strings.TrimPrefix(p.RelRoot()+"/"+DirName+"/", "/")` (deduplicated by trimmed line) to `<Git.CommonDir>/info/exclude` via `os.ReadFile` and `atomicfs.WriteFile` ([`internal/project/config.go:300-324`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L300-L324)).

## Ignore Policy Construction and Confined Root Access

`Project.Policy()` constructs an `*fsx.Policy` seeded with `Config.Exclude`, `Config.Include`, and `Config.IgnoreFiles`, then populates `fsx.IgnoreOptions` ([`internal/project/project.go:150-185`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L150-L185), [`internal/fsx/ignore.go:109-135`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L109-L135)):
- When `p.Git != nil`, sets `GitTop`, `GitCommonDir`, `GitGlobalIgnore`/`GitGlobalConfigError` from `resolveGitGlobalIgnore(ctx, p.Git)`, and `TrackedFiles` from `p.Git.TrackedFiles(ctx, p.Root)` (if error is nil).
- When `p.Git == nil` and `gitx.Available()`, probes `(&gitx.Repo{Top: p.Root}).GlobalExcludesFile(context.Background())` so invalid Git config paths set `GitGlobalConfigError = true` rather than falling back to a default file; otherwise calls `resolveGitGlobalIgnore(ctx, nil)`.

`resolveGitGlobalIgnore` queries `g.GlobalExcludesFile(ctx)` when `g != nil`, returning `("", true)` on error (never falling back) or `(p, false)` when explicitly configured ([`internal/project/project.go:187-209`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L187-L209)). Otherwise it returns `("", false)` when `GIT_CONFIG_GLOBAL` equals `os.DevNull`, else `<XDG_CONFIG_HOME>/git/ignore` when `XDG_CONFIG_HOME` is absolute, else `~/.config/git/ignore`.

Inside `internal/fsx/ignore.go`, `buildIgnoreEngine` turns `GitGlobalConfigError: true` into `RefusedIgnoreSource{Tier: "git_global", Reason: "git_config_path_error"}`, loads `GitGlobalIgnore` and `<GitCommonDir>/info/exclude` via `readTrustedGitIgnoreFile` (recording sanitized refusal reasons without exposing content), and loads project/monorepo-ancestor rule files under `os.Root` ([`internal/fsx/ignore.go:206-278`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L206-L278), [`internal/fsx/ignore.go:564-632`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L564-L632)). `evaluate`, `evalSingle`, and `shouldPruneDir` keep RepoWiki ignore tiers active on `TrackedFiles` while exempting them from Git-only tiers ([`internal/fsx/ignore.go:828-938`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L828-L938), [`internal/fsx/ignore.go:1001-1028`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L1001-L1028)). `Project.OpenRoot()` passes `p.Policy()` directly to `fsx.Open(p.Root, p.Policy(), nil)`, enforcing uniform ignore semantics across discovery, reads, citations, and verification rather than delegating listing to `git ls-files --exclude-standard` ([`internal/project/project.go:211-218`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L211-L218)).

## Pitfalls

- `Project.Policy()` dereferences `p.Config` directly ([`internal/project/project.go:154-163`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L154-L163)); callers constructing a `Project` without `Discover` must populate `Config` (for example with `DefaultConfig()`).
- `hasProjectConfig` only verifies `.rwiki` is a real directory and checks `!info.IsDir()` on `config.yaml` ([`internal/project/config.go:95-109`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L95-L109)), so a symlinked `config.yaml` is detected and rejected in `LoadConfig` via `fsx.ReadRegularInRoot`, not skipped during ancestor traversal.
- `LoadConfig` silently ignores `cfg.Version < ConfigVersion` (including omitted `version: 0`) and only rejects `cfg.Version > ConfigVersion` ([`internal/project/config.go:169-171`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L169-L171)).
- `Project.OpenRoot()` returns a view anchored at `p.Root`, while `StoreDir()` honors `StoreDirOverride`; callers working with detached worktrees must not confuse `Dir()` with `StoreDir()` ([`internal/project/project.go:55-65`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L55-L65), [`internal/project/project.go:216-218`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L216-L218)).
- `addExclude` uses `os.ReadFile` and `atomicfs.WriteFile` directly on `<Git.CommonDir>/info/exclude` rather than a project `os.Root` handle because `CommonDir` can reside outside `p.Root` in linked worktrees ([`internal/project/config.go:300-324`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L300-L324)).

## Related Pages

- [Storage, Security, and Ignore Policy](storage-and-policy)
- [Ignore Policy, Globbing, and Secrets](storage-and-policy--ignore-policy-and-secrets)
- [Atomic I/O and File Locking](storage-and-policy--atomic-io-and-file-locking)
- [Git Plumbing and Detached Worktrees](git-sync-and-hooks--git-plumbing-and-worktrees)
- [Executor Configuration and Budgets](generation-and-runtime--executor-config-and-budgets)
