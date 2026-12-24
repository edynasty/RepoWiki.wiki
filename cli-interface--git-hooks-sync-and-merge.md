# Git Hooks, Sync, and Merge Commands

> Documents the CLI layer for managed Git hooks, hidden hook and auto-update entrypoints, Git Wiki synchronization and isolated branch previews, and the Git merge driver and conflict-resolution commands. Read this before changing hooks, auto-update, sync orchestration, preview isolation, or merge CLI flows.

Then body exact. Need maybe update the summary? no.

One subtlety: "Correct the entry id: cli-interface/git-hooks-sync-and-merge, kind: workflow. Keep this id and kind." It might be a generic instruction; existing already has id. Fine.

Let's double-check all ranges and claims around sync bullet:
- `cmdSyncStatus` line 49 `checkRemote := f.Bool("remote", "query remote branch ref via git ls-remote")`, line 50 fast. line 59 `InspectStatus(... StatusOptions{CheckRemote: *checkRemote, Fast: *fast})`. Good.

Should we mention exact help string "skip full-repository plan scan for faster status checks"? Yes useful. Keep concise.

Potential concern: "Every citation path:start-end must be clean repository-relative path with NO leading /" — yes.

"avoid re-citing other entries' files" — existing entry cites `cli.go`, `commands_hooks.go`, `commands_sync.go`, `commands_merge.go`, all inside scope `/internal/cli/`. Good.

Now let's make sure no code blocks unclosed. There is a mermaid block, closed. Good.

Let's craft final exactly.=== BEGIN RWIKI ENTRY ===
---
schema: 1
id: cli-interface/git-hooks-sync-and-merge
kind: workflow
title: Git Hooks, Sync, and Merge Commands
summary: >-
  Documents the CLI layer for managed Git hooks, hidden hook and auto-update
  entrypoints, Git Wiki synchronization and isolated branch previews, and the
  Git merge driver and conflict-resolution commands. Read this before changing
  hooks, auto-update, sync orchestration, preview isolation, or merge CLI flows.
tags:
  - cli
  - hooks
  - auto-update
  - sync
  - preview
  - merge-driver
  - git
scope:
  - /internal/cli/
related:
  - cli-interface
  - git-sync-and-hooks/git-plumbing-and-worktrees
  - git-sync-and-hooks/git-hooks-and-event-journal
  - git-sync-and-hooks/wiki-sync-and-manifest
  - git-sync-and-hooks/merge-driver-and-conflicts
basis: source
managed: true
---

## Overview and Command Registration

Six commands in [`internal/cli/cli.go:73-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L73-L90) expose Git automation on top of the shared CLI dispatcher (`cli-interface`): `hooks`, `sync`, `git`, and `merge-resolve` are user-facing, while `hook` (`cmdHookEvent`) and `merge-driver` (`cmdMergeDriver`) are registered with `hidden: true` for Git itself to invoke. Their domain logic lives in sibling packages (`git-sync-and-hooks/git-hooks-and-event-journal`, `git-sync-and-hooks/wiki-sync-and-manifest`, `git-sync-and-hooks/merge-driver-and-conflicts`, and `git-sync-and-hooks/git-plumbing-and-worktrees`); this layer handles flag validation, safety gates, environment hygiene, detached engine isolation, and CLI output framing.

```mermaid
flowchart TD
  Git["Git hook / manual trigger"] --> HookCmd["cmdHookEvent (hook &lt;event&gt;)"]
  HookCmd --> Filter["RWIKI_HOOK_DISABLE, describeEvent,<br/>branch allowlist, wiki-only check"]
  Filter --> Journal["hooks.Journal (pending events)"]
  Journal -->|"local AutoUpdateConfigured<br/>&amp; !autoRunning"| Spawn["spawnAutoWithDelay<br/>(autoEnviron + augmentEnvPath)"]
  Spawn --> Auto["autoUpdate (auto.lock, &lt;=5 rounds)"]
  Auto --> WT["openAutoEngineForCommit<br/>(detached worktree at trigger HEAD)"]
  WT --> Guard["manifest.json ancestor guard"]
  Guard --> Gen["generate.Run (auto-update)"]
  Gen --> Push["wikisync.Push (publisher + autoPush)"]
  Sync["cmdSync / cmdSyncOrchestrate"] --> Pull["PullIntoProject -&gt; generate.Run -&gt; Push"]
  Preview["cmdSyncPreview"] --> Iso["StoreDirOverride + DisablePreviewOverlay"]
  Merge["cmdMergeDriver / cmdMergeResolve"] --> ForceQ["ForceRegenerate queue"]
  ForceQ -.->|"bypasses ancestor skip"| Guard
```

## Hook Management (`rwiki hooks`)

`cmdHooks` ([`internal/cli/commands_hooks.go:42-119`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L42-L119)) requires a Git repository (`engine.CodeInvalidInput` otherwise) and accepts exactly one subcommand (`install`, `uninstall`, `status`, or `trigger`). Flags `--mode` (default `hooks.ModeLazy`), `--branches` (sentinel `"__unset__"` so `--branches ""` explicitly clears the filter via `hooks.ParseBranches`), and `--force` (lazy mode inside a work-tree `core.hooksPath`) are rejected on every subcommand except `install`.

- `install` requires an initialized project (`eng.P.Require()`). In `auto` mode it calls `loadUserConfig()` and fails with `engine.CodeNoExecutor` if `cfg.EffectiveDefault()` is empty. `hooks.ErrAutoSharedHooksDir`, `hooks.ErrSharedHooksDir`, and `hooks.ErrForeignHook` are mapped to `engine.CodeConflict` with mode-specific hints ([`internal/cli/commands_hooks.go:68-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L68-L112)).
- `uninstall` and `status` call `hooks.Uninstall` and `hooks.Inspect` ([`internal/cli/commands_hooks.go:113-119`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L113-L119)).
- `trigger` ([`internal/cli/commands_hooks.go:120-189`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L120-L189)) requires an initialized project, `hooks.AutoUpdateConfigured(ctx, eng.P.Git)` (`engine.CodeInvalidInput` if unset), and a configured default executor (`engine.CodeNoExecutor`). It records a `manual-trigger` event in `hooks.Journal` (`Detail: "manual-<HHMMSS.mmm>"`) and spawns a detached updater with a `"500ms"` delay override only if `autoRunning(j)` is false.

Both `trigger` and the other subcommands render `summary`, `pendingEvents`, `autoRunning`, `autoUpdateConfigured`, `stateDir`, recent `events` (50), `autoHistory` (30), and `logTail` (80 lines, 24 KiB); non-`trigger` responses also include `branches` ([`internal/cli/commands_hooks.go:190-238`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L190-L238)). `statusHooks` ([`internal/cli/commands_hooks.go:241-258`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L241-L258)) attaches pending-event counts and hook summaries to `status`, and `markRunComplete` ([`internal/cli/commands_hooks.go:853-858`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L853-L858)) advances the journal only after complete, clean manual runs (excluding dry runs, failures, rejections, stopped runs, `--only`, and `--max-tasks`).

## Hidden Hook Event Flow (`rwiki hook`)

Three environment variables control hook behavior ([`internal/cli/commands_hooks.go:27-41`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L27-L41)): `RWIKI_HOOK_ACTIVE` marks everything started by a hook to prevent recursion, `RWIKI_HOOK_DISABLE` disables hook handling for a single command when non-empty, and `RWIKI_AUTO_DELAY` overrides `defaultAutoDelay` (5s) with a Go duration.

`cmdHookEvent` ([`internal/cli/commands_hooks.go:263-345`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L263-L345)) parses repeatable `--project` values, skips advisory `--mode` arguments (repository hook files are untrusted input and cannot grant quota spend), and forwards arguments after `--` as Git hook args. When `event == "auto-update"` it delegates to `autoUpdate`; otherwise it exits silently when `RWIKI_HOOK_DISABLE` is set, bounds execution to a 10-second context, and swallows errors so Git operations never fail.

1. `describeEvent` ([`internal/cli/commands_hooks.go:349-385`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L349-L385)) filters events: `post-checkout` ignores file checkouts (`arg(2) == "0"`) and no-op checkouts (`arg(0) == arg(1)`); `post-commit` skips commits during rebase (`rebase-merge` or `rebase-apply` present in `repo.GitDir`) so `post-rewrite` reports them once; `post-merge` marks `Detail: "squash"` when `arg(0) == "1"`; `post-rewrite` stores `arg(0)` as `Detail`. Unknown events return `ok = false`.
2. Branch allowlisting rejects the event silently when `hooks.ConfiguredBranches(ctx, repo)` is non-empty and `hooks.MatchBranch(ev.Branch, allowed)` is false ([`internal/cli/commands_hooks.go:303-307`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L303-L307)).
3. Auto-update authorization is checked strictly from local Git config via `hooks.AutoUpdateConfigured(ctx, repo)` ([`internal/cli/commands_hooks.go:308-311`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L308-L311)).
4. For each `--project` whose discovered root matches via symlink-aware `sameDir`, `post-commit` skips commits where `repo.CommitOnlyTouchesWiki(ctx, ev.Head, p.RelRoot())` is true to prevent update loops on `.rwiki/` commits ([`internal/cli/commands_hooks.go:313-325`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L313-L325)). Surviving events gain `SourceTreeHash` when available, are recorded in `hooks.Journal`, and queue `spawnAuto` if `auto && !autoRunning(j)`.

`autoRunning` probes `flock.TryLock(j.AutoLockPath())` and unlocks immediately if acquired ([`internal/cli/commands_hooks.go:399-409`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L399-L409)). `spawnAutoWithDelay` ([`internal/cli/commands_hooks.go:411-432`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L411-L432)) launches `rwiki hook auto-update --project <root>` via `hooks.Spawn`, writing output to `j.LogPath()`. It builds the child environment using `augmentEnvPath(autoEnviron(os.Environ()))`: `autoEnviron` ([`internal/cli/commands_hooks.go:437-440`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L437-L440)) runs `gitx.StripLocation` (so inherited `GIT_DIR` or `GIT_INDEX_FILE` cannot misdirect Git calls) and sets `RWIKI_HOOK_ACTIVE=1`; `augmentEnvPath`, `commonUserBinDirs`, and `augmentPath` ([`internal/cli/commands_hooks.go:444-504`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L444-L504)) append existing user bin directories (`~/.local/bin`, `~/go/bin`, `~/.bun/bin`, `~/.cargo/bin`, `/opt/homebrew/bin`, `/usr/local/bin`) without duplicates so GUI Git clients find agent CLIs. `RWIKI_AUTO_DELAY` is injected only when unset in the parent environment.

## Detached Auto-Update and Worktree Pinning

`autoUpdate` ([`internal/cli/commands_hooks.go:510-591`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L510-L591)) accepts exactly one `--project`, re-checks `p.Initialized` and `hooks.AutoUpdateConfigured(ctx, p.Git)` (preventing direct calls from committed hook managers from spending quota), and acquires an exclusive non-blocking `flock.TryLock(j.AutoLockPath())`. If another updater holds the lock it exits `nil`. After pruning stale worktrees under `StateDir()/auto-worktrees`, it runs up to 5 coalescing rounds:

1. Sleep for `delay` via `sleepCtx` ([`internal/cli/commands_hooks.go:837-849`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L837-L849)), return if no pending events remain, capture `lastSeen = j.LastSeq()` and the latest pending event as `triggerEv`.
2. Call `runAutoOnce` ([`internal/cli/commands_hooks.go:593-668`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L593-L668)), persist the `hooks.AutoResult` via `j.SaveAuto`, and break if `res.Error != ""` (setup or fatal executor error) or `j.LastSeq() == lastSeen`. A task-level failure with a newer event still arriving proceeds to the next round within the 5-round cap.
3. After unlocking, if `ok && j.LastSeq() > lastSeen && lastSeen > 0`, spawn a follow-up updater so events recorded while the lock was held are not dropped.

`runAutoOnce` retries up to 40 times at 15-second intervals on `generate.ErrRunActive` so background updates wait for manual runs rather than skipping. It calls `j.MarkUpdated(seq, markHead, "auto")` only when `Failed == 0 && Rejected == 0 && Stopped == ""`.

`openAutoEngineForCommit` ([`internal/cli/commands_hooks.go:768-828`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L768-L828)) pins a temporary detached worktree under `StateDir()/auto-worktrees/wt-*/tree` to `pinnedHead` (when it exists in Git, otherwise current `HEAD`) so rapid branch switches cannot hijack an in-flight update. It keeps `StateDirOverride: mainProj.StateDir()`, `StoreDirOverride: mainProj.Dir()`, `CacheKeyRoot: mainProj.Root`, and `BranchOverride: branch`, cleaning up the worktree on return; if worktree creation fails it falls back to `engine.OpenProject(mainProj)`.

Inside `runAutoAttempt` ([`internal/cli/commands_hooks.go:670-700`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L670-L700)), a `manifest.json` ancestor guard skips generation cleanly when `head != ""`, `merge.ForceRegenerateIDs` is empty, `m.Source.Commit != head`, `CommitExists` is true, and `IsAncestor(ctx, head, m.Source.Commit)` is true—preventing an older background job from overwriting newer Wiki output. Otherwise `runAutoAttempt` ([`internal/cli/commands_hooks.go:701-756`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L701-L756)) configures portable observability flags, enables `plan.ActionCreate` only when a complete same-language catalog exists and `syncCfg.AutoEvolve` is true (`CreateOnlyEvolved: true`), and runs `generate.Run` with `Operation: "auto-update"`. On clean success it clears finished IDs from the force-regenerate queue, refreshes `manifest.json` when `Published > 0 || len(forceIDs) > 0`, and calls `wikisync.Push` only when `Published > 0`, `Role == RolePublisher`, `AutoPush` is true, `Mode != ModeLocal`, `hooks.MatchBranch(branch, syncCfg.HookBranches)` holds, and mode is `git-branch` or `in-repo` with `AutoCommitInRepo`.

## Sync Subcommands and Preview Isolation (`rwiki sync`)

`cmdSync` ([`internal/cli/commands_sync.go:20-45`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L20-L45)) routes an empty argument list or leading flag to `cmdSyncOrchestrate`; otherwise it dispatches `status`, `pull`, `push`, `test`, `config`, `migrate-check`, `history`, or `preview`.

- `cmdSyncStatus` ([`internal/cli/commands_sync.go:47-100`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L47-L100)): accepts `--remote` (query remote branch ref via `git ls-remote`) and `--fast` (skip full-repository plan scan for faster status checks), passing `CheckRemote` and `Fast` in `wikisync.StatusOptions` to `wikisync.InspectStatus`.
- `cmdSyncPull` and `cmdSyncPush` ([`internal/cli/commands_sync.go:102-156`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L102-L156)): `pull` accepts `--force` and `--dry-run` (`wikisync.PullIntoProject`); `push` accepts `--dry-run` and `--message` (`wikisync.Push`). Both return `exitError{ExitFailure}` when `!res.OK`.
- `cmdSyncTest` ([`internal/cli/commands_sync.go:158-199`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L158-L199)): overrides `Mode`, `TargetType`, `Remote`, `RemoteURL`, and `Branch` in memory from flags before calling `wikisync.TestConnection`; returns `ExitFailure` when `!res.OK`.
- `cmdSyncConfig` ([`internal/cli/commands_sync.go:201-346`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L201-L346)): defaults to `show`. `set` accepts string flags (`--mode`, `--target-type`, `--remote`, `--remote-url`, `--branch`, `--source-branch`, `--hook-branches` with `"__unset__"` sentinel, `--role`), boolean-string flags accepting `true|1|yes` or `false|0|no` (`--auto-pull`, `--auto-update`, `--auto-evolve`, `--auto-push`, `--auto-check-remote`, `--auto-commit-in-repo`, `--exclude-locally`), and `--apply-hooks`. Invalid configs map to `engine.CodeInvalidInput`. Note that although `--apply-hooks` help text mentions "install/uninstall", the implementation calls `hooks.Install` with `ModeAuto` when `saved.AutoUpdate && saved.Role != wikisync.RoleReader` and with `ModeLazy` otherwise, surfacing hook errors as `hookWarning` without failing the command.
- `cmdSyncMigrateCheck` and `cmdSyncHistory` ([`internal/cli/commands_sync.go:348-396`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L348-L396)): `migrate-check` takes `--to` (default `wikisync.ModeGitBranch`) and calls `wikisync.CheckMigration`; `history` takes `--limit` (default `20`) and calls `wikisync.History`.
- `cmdSyncPreview` ([`internal/cli/commands_sync.go:398-463`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L398-L463), [`internal/cli/commands_sync.go:464-525`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L464-L525)): takes `--clean`, `--status`, `--executor`, `--model`, and `--reasoning-effort`. It requires an initialized project, a Git repository, and a non-empty `EffectiveBranch` (detached `HEAD` is rejected). `--clean` calls `wikisync.CleanPreview`; `--status` reports affected chapters without generating; zero affected entries and zero `NewModules` returns early. To avoid mutating canonical `.rwiki/knowledge/`, it creates `project.PreviewDir(eng.P.StateDir(), branch)/knowledge`, seeds missing copies of affected entries, clones `*eng.P` with `StoreDirOverride = previewStoreDir`, opens `previewEng`, and sets `previewEng.DisablePreviewOverlay = true`. It then runs `generate.Run` (`Operation: "preview"`, `Only` and `ForceIDs` set to `st.AffectedEntries`, actions refresh/extend/create). Note that generation failures are reported via JSON `"ok": false` rather than a non-zero exit code.
- `cmdSyncOrchestrate` ([`internal/cli/commands_sync.go:527-639`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L527-L639)): accepts `--dry-run` and runs three stages:
  1. Calls `PullIntoProject` when `Mode != ModeLocal && (AutoPull || !p.Initialized)`, exiting `ExitFailure` on conflicts (`!pullRes.OK && len(pullRes.Conflicts) > 0`); returns `nil` if the project remains uninitialized.
  2. Opens the engine, inspects status (`CheckRemote: Mode == ModeGitBranch`), and for `RolePublisher` with `AutoUpdate` and `OnSourceBranch` plus pending delta (`BehindCommits`, `AffectedPages`, `NewModules`, or `ForceRegenerate`), runs `generate.Run` (`Operation: "sync-update"`, `ProgressiveCatalog: true`, `EvolveCatalog: cfg.AutoEvolve`, `CreateOnlyEvolved: true`). On clean success it clears finished force-regenerate IDs and calls `RefreshManifest`. Config, executor, or generation errors in this stage are ignored rather than failing the command.
  3. Calls `wikisync.Push` when `Mode != ModeLocal && Role == RolePublisher && AutoPush && st.OnSourceBranch`, returning `ExitFailure` if `!pushRes.OK`.

## Merge Driver and Git Setup Commands

- `cmdMergeDriver` ([`internal/cli/commands_merge.go:20-39`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_merge.go#L20-L39)): hidden `rwiki merge-driver <base> <ours> <theirs> <path>`. Requires at least four positional arguments, discovers project state best-effort (falling back to `env.Dir` and empty `stateDir`), delegates to `merge.RunMergeDriver`, and returns `exitError{code}` for non-zero outcomes.
- `cmdMergeResolve` ([`internal/cli/commands_merge.go:41-103`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_merge.go#L41-L103)): requires a Git repository and accepts `--apply-path` and `--file`. When `--apply-path` is set, it reads confirmed Markdown from `--file` (or `env.Stdin` when empty or `"-"`) and calls `merge.ApplyManualResolution` (wrapping errors as `engine.CodeInvalidInput`). Without `--apply-path`, it runs `merge.ResolveConflicts` to resolve managed conflicts automatically, print entries queued in `ForceRegenerate`, and list human-authored `ManualRequired` conflicts.
- `cmdGit` ([`internal/cli/commands_merge.go:105-162`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_merge.go#L105-L162)): requires a Git repository and supports `setup-merge [--uninstall]` (calls `merge.SetupMergeDriver` with `hooks.Binary()` and attaches `ForceRegenerateIDs`) and `status` (calls `merge.InspectStatus` to show current branch, merge-driver and `.gitattributes` installation flags, managed/unmanaged/metadata conflict counts, and queued `ForceRegenerate` IDs).
=== END RWIKI ENTRY ===
