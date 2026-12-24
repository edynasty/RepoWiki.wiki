# Git Plumbing, Hooks, Sync, and Merge

> Coordinates RepoWiki's Git integration across four packages: safe git plumbing and worktree discovery (internal/gitx), managed hook blocks with a per-work-tree event journal and branch-scoped lazy or detached auto updates (internal/hooks), Wiki sync configuration, validation, and status inspection (internal/sync), and the merge=rwiki driver plus post-conflict resolver (internal/merge). Read this before changing hook behavior, sync modes/targets, or Wiki merge semantics; dive into the linked child entries for package internals.

## Architecture and Data Flow

Four packages connect Git repository state, local automation, remote Wiki synchronization, and merge conflict handling. `internal/gitx` provides the isolated subprocess layer consumed by all other packages; `internal/hooks` installs non-blocking triggers and records local events; `internal/sync` layers team-shared and machine-local sync configuration plus status checks over both; and `internal/merge` handles `merge=rwiki` invocations and post-conflict resolution for `.rwiki/` artifacts.

```mermaid
flowchart LR
  Git["Git work tree and hooks"] -->|"post-commit / merge / checkout / rewrite"| Hooks["internal/hooks (Install, Inspect, renderBlock)"]
  Hooks -->|"RWIKI_HOOK_ACTIVE=1"| Journal["Journal (events.jsonl, updated.json)"]
  Journal -->|"ModeAuto + rwiki.autoupdate=auto"| Spawn["Spawn (detached updater, auto.log)"]
  Sync["internal/sync (config.go, status.go)"] -->|"LoadEffectiveConfig / ValidateTarget"| GitX["internal/gitx (Repo, gitEnv, configGetPath)"]
  Sync -->|"InspectStatus, TestConnection, History"| GitX
  Sync -->|"hooks.SetBranches / MatchBranch"| Hooks
  Sync -->|"auto.lock check"| Journal
  Git -->|"merge=rwiki"| Driver["internal/merge (RunMergeDriver)"]
  Driver -->|"catalog.json"| Catalog["wikisync.MergeCatalogThreeWay"]
  Driver -->|"manifest.json"| Manifest["wikisync.ReadManifest / WriteManifest"]
  Driver -->|"managed: true .md"| Queue["AddForceRegenerate (force-regenerate.json)"]
  Driver -->|"managed: false / other"| MergeFile["git merge-file"]
  Resolve["internal/merge (ResolveConflicts)"] -->|"UnmergedPaths, ShowStageBlob 1/2/3"| GitX
  Resolve -->|"manual .md"| Manual["ApplyManualResolution"]
```

## Safe Git Plumbing (`internal/gitx`)

Every Git call goes through `gitEnv()` and `run`, which enforce repository isolation and prevent lock contention ([`internal/gitx/gitx.go:25-50`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L25-L50), [`internal/gitx/gitx.go:130-207`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L130-L207)):

- **Environment stripping**: `StripLocation` removes `locationVars` (`GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_PREFIX`, `GIT_COMMON_DIR`, `GIT_OBJECT_DIRECTORY`, `GIT_ALTERNATE_OBJECT_DIRECTORIES`, `GIT_NAMESPACE`, and all `*_PATHSPECS` variables) so processes spawned from linked-worktree hooks locate the repository from their working directory rather than inheriting pinned hook variables.
- **Subprocess flags**: `gitEnv` appends `GIT_OPTIONAL_LOCKS=0`, `LC_ALL=C`, `GIT_TERMINAL_PROMPT=0`, and `GIT_LITERAL_PATHSPECS=1` so untrusted paths from entries are never parsed as globs or `:(magic)` pathspecs. `run` applies a default 2-minute timeout when the context lacks a deadline and wraps errors in `gitError`.
- **Object-name validation**: `CommitExists` rejects anything failing `isObjectName` (4–64 lowercase hex digits) before invoking `git cat-file -e` ([`internal/gitx/gitx.go:130-207`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L130-L207)).

`Find` discovers `Repo{Top, GitDir, CommonDir}` via `rev-parse --show-toplevel --absolute-git-dir --git-common-dir`, resolving `CommonDir` through `filepath.EvalSymlinks`; `LinkedWorktree` compares symlink-resolved `GitDir` and `CommonDir` ([`internal/gitx/gitx.go:56-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L56-L112)).

Path-typed config keys are read via `configGetPath` using `git config --path --null --get` to preserve trailing spaces, Unix trailing CRs, and native tilde/prefix expansion, while distinguishing unset keys (exit code 1) from empty values; `trimGitPathLine` strips CR only on Windows ([`internal/gitx/gitx.go:237-271`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L237-L271)). On top of that:

- `HooksDir` checks `core.hooksPath` and falls back to `rev-parse --git-path hooks`, passing the result through `resolveHooksParent`, which symlink-resolves parent directories containing `..` while leaving the leaf unresolved; `DefaultHooksDir` returns `<CommonDir>/hooks` ([`internal/gitx/gitx.go:279-325`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L279-L325)).
- `ListFiles` lists cached plus unignored untracked paths (`-z --deduplicate`), `TrackedFiles` lists only indexed paths, and `GlobalExcludesFile` returns `core.excludesFile` without lexical cleaning ([`internal/gitx/gitx.go:339-368`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L339-L368)).

For `DiffNames`, `CommitChanges`, `Status`, and detached snapshot worktree helpers, see `git-sync-and-hooks/git-plumbing-and-worktrees`.

## Managed Hooks and Event Journal (`internal/hooks`)

RepoWiki installs managed shell blocks delimited by `# >>> rwiki >>>` and `# <<< rwiki <<<` into four post-action hooks: `post-commit`, `post-merge`, `post-checkout`, and `post-rewrite` ([`internal/hooks/hooks.go:29-68`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L29-L68)). Two repository-local Git config keys act as sole local authority:

- `rwiki.autoupdate` (`AutoUpdateKey`): `Inspect` downgrades a hook block's recorded `ModeAuto` to `ModeLazy` whenever `AutoUpdateConfigured` is false, preventing committed hook files or global settings from silently authorizing model spend ([`internal/hooks/hooks.go:132-198`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L132-L198)).
- `rwiki.hooks.branches` (`BranchesKey`): comma-separated branch names or `path.Match` globs parsed by `ParseBranches` and evaluated by `MatchBranch`. An empty list matches all branches (including detached `HEAD`); a non-empty list matches detached `HEAD` (`""`) only when `"HEAD"` is explicitly listed ([`internal/hooks/hooks.go:201-265`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L201-L265)).

`Install` validates all targets before mutating any file ([`internal/hooks/hooks.go:306-331`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L306-L331)): it refuses in-work-tree hook directories unless `Force` is set (`ErrSharedHooksDir`), restricts `ModeAuto` strictly to `<CommonDir>/hooks` (`ErrAutoSharedHooksDir`), and rejects non-shell hooks (`ErrForeignHook`). When checks pass, `Install` inserts the block immediately after the shebang so later `exit`/`exec` statements cannot skip it, writes with `atomicfs.WriteFile`, chmods `0o755`, updates `rwiki.autoupdate`, and optionally updates `rwiki.hooks.branches` ([`internal/hooks/hooks.go:332-388`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L332-L388)).

The rendered snippet guards against recursion via `RWIKI_HOOK_ACTIVE=1`, redirects stdin from `/dev/null`, discards stdout/stderr, and ends with `|| :` so Git never blocks or fails; `Uninstall` removes only the marker block, deletes files containing no user text (preserving comments), and clears `rwiki.autoupdate` ([`internal/hooks/hooks.go:393-444`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L393-L444)).

Each work tree's `Journal` in its local state directory records `events.jsonl` under `events.lock`, deduplicating consecutive identical `(event, head, prev, detail)` records and compacting above 256 KiB without dropping uncovered events past `updated.json` ([`internal/hooks/journal.go:60-133`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L60-L133)). In `auto` mode, `Spawn` rotates `auto.log` over 1 MiB, calls `detach(cmd)` to detach into its own session (process group on Windows), appends output to `auto.log`, and releases the child handle ([`internal/hooks/journal.go:363-388`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L363-L388)). For `Binary`, cross-platform `detach` implementations, and journal summaries, see `git-sync-and-hooks/git-hooks-and-event-journal`.

## Wiki Synchronization Workflow (`internal/sync`)

Sync supports three modes (`local`, `in-repo`, `git-branch`), two `git-branch` target types (`same-repo-branch`, `external-repo`), and three per-machine roles (`reader`, `maintainer`, `publisher`), defaulting to Wiki branch `rwiki-docs` and remote `origin` ([`internal/sync/config.go:24-95`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L24-L95)).

1. **Resolve (`config`)**: `LoadEffectiveConfig` combines defaults, `.rwiki/config.yaml` (`Sync`), machine-local `StateDir()/sync-local.json` (used as overrides when `.rwiki/config.yaml` has no `Sync` section, such as on a fresh clone), and `rwiki.hooks.branches` ([`internal/sync/config.go:132-211`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L132-L211)).
2. **Normalize and validate**: `normalizeEffectiveConfig` defaults `Branch` to `main` for `external-repo` or `rwiki-docs` otherwise, and forces `AutoUpdate`, `AutoPush`, `AutoCheckRemote`, and `AutoCommitInRepo` to `false` for `reader` ([`internal/sync/config.go:297-339`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L297-L339)). `ValidateConfig` and `ValidateTarget` reject `main`, `master`, `dev`, `develop`, `head`, `release/*`, the currently checked-out branch, and the default branch in `same-repo-branch` mode ([`internal/sync/config.go:342-389`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L342-L389)). `ValidateRemoteURL` rejects leading `-`, control characters, `ext::`, and `file://`, permitting only SCP-style `user@host:path` and `https`/`http`/`ssh` URLs with a host ([`internal/sync/config.go:415-490`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L415-L490)).
3. **Persist**: `SaveEffectiveConfig` writes team-shared topology to `.rwiki/config.yaml`, machine-local authorization (`0600`) to `sync-local.json`, local hook branch filters via `hooks.SetBranches`, and a `# >>> rwiki-exclude >>>` block in `<CommonDir>/info/exclude` when `ModeGitBranch` and `ExcludeLocally` are both enabled ([`internal/sync/config.go:223-295`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L223-L295)).
4. **Pre-migration check (`migrate-check`)**: `CheckMigration` never deletes or untracks files; it lists tracked `.rwiki/` files and dirty Wiki changes and suggests running `rwiki sync push` followed by `git rm -r --cached .rwiki` before switching to `git-branch` ([`internal/sync/config.go:415-490`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L415-L490)).
5. **Status (`status`)**: `InspectStatus` collects branch/remote metadata, whether local `merge.rwiki.driver` is configured, tracked `.rwiki/` count, and unmerged `.rwiki` paths ([`internal/sync/status.go:110-165`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L110-L165)), then compares manifest provenance, `SyncBaseline` (in `git-branch` mode) or `p.Git.Status`, branch divergence, and `SourceTreeHash`-gated `BehindCommits` ([`internal/sync/status.go:166-238`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L166-L238)). With `StatusOptions.CheckRemote`, it queries `ls-remote` and classifies `StatusReport.Status` in strict precedence: `conflict` > `updating` > `local` (`outdated`/`local_only`) > `remote_ahead` > `branch_diverged` > `outdated` > `local_modified` > `synced` ([`internal/sync/status.go:26-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L26-L79), [`internal/sync/status.go:270-310`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L270-L310)).
6. **Connectivity (`test`), `history`, and `preview`**: `TestConnection` validates config and runs `ls-remote --heads` for `in-repo` or `git-branch` targets ([`internal/sync/status.go:313-356`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L313-L356)). `History` reads up to 100 commits via a shallow bare clone in `git-branch` mode or `git log -- <wikiPath>` otherwise; `ListPreviewEntries` and `CleanPreview` inspect and remove the per-branch preview overlay ([`internal/sync/status.go:359-430`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L359-L430)).

The `pull` and `push` transport commands, `Manifest` read/write helpers, and `MergeCatalogThreeWay` are outside the files summarized above; see `git-sync-and-hooks/wiki-sync-and-manifest` and `cli-interface`.

## Merge Driver and Conflict Resolution (`internal/merge`)

Git invokes `RunMergeDriver` for `merge=rwiki` paths, writing the merged result in place to `oursPath` and returning exit code `0` when clean or non-zero when conflict markers remain ([`internal/merge/driver.go:18-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L18-L59)):

- **`.rwiki/catalog.json`**: parsed and merged via `wikisync.MergeCatalogThreeWay`, falling back to `git merge-file` on parse or merge errors ([`internal/merge/driver.go:114-149`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L114-L149)).
- **`.rwiki/manifest.json`**: selects whichever manifest has the newer `GeneratedAt`, falling back to `git merge-file` if either side cannot be read ([`internal/merge/driver.go:114-149`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L114-L149)).
- **`.rwiki/knowledge/**/*.md`**: `IsManagedMarkdown` checks YAML frontmatter (scanning up to 16 KiB if no closing `\n---` is found) for `managed: true` and errs `false` on missing or unparseable headers to protect human edits. When both sides are `managed: true`, `mergeKnowledgeFiles` keeps `ours` cleanly, queues the entry ID from `EntryIDFromRelPath` via `AddForceRegenerate(stateDir, id, "merge_conflict")`, and returns `0`; otherwise it delegates to `git merge-file` ([`internal/merge/driver.go:61-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L61-L112)).

When conflicts already exist in the Git index under `.rwiki/`, `ResolveConflicts` walks `repo.UnmergedPaths(ctx, ".rwiki")`, resolves `catalog.json`, `manifest.json`, and dual-`managed: true` entries from index stages `1`/`2`/`3`, stages resolved files with `git add --`, populates `ForceRegenerate` and `NeedsUpdate`, and returns unmanaged (`managed: false`) or failed entries in `ManualRequired` with `base`/`ours`/`theirs`/`current` content ([`internal/merge/resolve.go:44-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L44-L113)). `ApplyManualResolution` writes user- or agent-merged content only to non-symlink paths inside `.rwiki/knowledge/*.md` (checked against `..` traversal and `os.Lstat`) using `atomicfs.WriteFile`, then stages the file with `git add --` ([`internal/merge/resolve.go:115-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L115-L134)). For force-queue persistence details, see `git-sync-and-hooks/merge-driver-and-conflicts`.

## Related Pages

- [Git Plumbing and Detached Worktrees](git-sync-and-hooks--git-plumbing-and-worktrees)
- [Managed Git Hooks and Event Journal](git-sync-and-hooks--git-hooks-and-event-journal)
- [Wiki Sync, Config, and Manifests](git-sync-and-hooks--wiki-sync-and-manifest)
- [Merge Driver and Conflict Resolution](git-sync-and-hooks--merge-driver-and-conflicts)
- [System Architecture & Design Decisions](architecture)
- [CLI Command Surface and Contracts](cli-interface)
