# Hooks, Workspace, Skills & Doctor Commands

> Command reference for rwiki hooks (install/uninstall/status/trigger plus the hook event runner and detached auto-updater), rwiki workspace (init/add/remove/ status/search), rwiki skills (install/uninstall/status), and rwiki doctor (diagnostic checks and their exit codes). Read it before changing any of these command families or their flags, output shapes, or exit behavior.

## `rwiki hooks`

`cmdHooks` handles the subcommands `install`, `uninstall`, `status`, and
`trigger` ([`internal/cli/commands_hooks.go:69-190`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L69-L190)). Flags: `--mode` is `lazy`
(default, record changes only) or `auto` (also start a bounded background update
after git changes); `--branches` (default sentinel `"__unset__"`) sets a
comma-separated allowlist of branch names or globs such as
`main,master,release/*` (passing an empty string clears the filter); `--force`
permits installing into a hooks directory inside the work tree
(`core.hooksPath`) and only applies in lazy mode; passing `--mode`,
`--branches`, or `--force` to non-`install` subcommands fails with a usage error
([`internal/cli/commands_hooks.go:42-68`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L42-L68)). Installation requires a git repository
— without one it returns `CodeInvalidInput` with a hint that freshness is still
checked on query ([`internal/cli/commands_hooks.go:56-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L56-L59)). Auto mode
additionally requires a `default_executor` in the user config, otherwise
`CodeNoExecutor` ([`internal/cli/commands_hooks.go:74-83`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L74-L83)). When `--branches` is
explicitly passed, `hooks.ParseBranches` parses it and passes `Branches` and
`SetBranches: true` to `hooks.Install` ([`internal/cli/commands_hooks.go:84-95`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L84-L95)).
Conflicts installing into a shared or foreign-managed hooks directory map to
`CodeConflict` with hints to use `--force` (lazy) or call `rwiki hook <event>`
from your hook manager ([`internal/cli/commands_hooks.go:96-110`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L96-L110)).

`trigger` requires an initialized project, local auto-update authorization
(`hooks.AutoUpdateConfigured`, otherwise `CodeInvalidInput`), and a configured
`default_executor` (otherwise `CodeNoExecutor`); it records a `manual-trigger`
event in `hooks.Journal` and, if `autoRunning` is false, spawns a detached
updater with a `500ms` delay (`spawnAutoWithDelay`)
([`internal/cli/commands_hooks.go:119-160`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L119-L160)). It returns early with a JSON payload
(`action: "trigger"`, `triggered`, `alreadyRunning`, `event`, `hooks`,
`summary`, `pendingEvents`, `autoRunning`, `autoUpdateConfigured`, `stateDir`,
`events`, `autoHistory`, `logTail`) and a one-line status message
([`internal/cli/commands_hooks.go:161-187`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L161-L187)).

The hook mechanism itself lives in `modules/hooks`; the git-hook file layout,
modes, and journal are documented in that entry — this command is only the
entry point. `install`, `uninstall`, and `status` print a summary block: hooks
directory, per-event install state (`installed (lazy|auto)`, `NOT EXECUTABLE`
flag, `other hook content kept`), the `Summarize` line, the count of pending
journal events, and install-mode guidance (`install` only); their JSON output
also includes `branches` (`st.Branches`), `autoRunning`, `autoUpdateConfigured`,
`stateDir`, up to 50 `events`, up to 30 `autoHistory` entries, and `logTail`
(80 lines / 24 KiB) ([`internal/cli/commands_hooks.go:191-238`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L191-L238)).

Environment of the hook machinery: `RWIKI_HOOK_ACTIVE` prevents recursion,
`RWIKI_HOOK_DISABLE` turns hooks off for one command, `RWIKI_AUTO_DELAY`
overrides the updater's 5 s debounce ([`internal/cli/commands_hooks.go:27-40`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L27-L40)).

## `rwiki hook <event>` (hook runner)

`cmdHookEvent` is what the installed hook file invokes: `rwiki hook
<event> [--project rel] [--mode m] -- <git args>`
([`internal/cli/commands_hooks.go:263-345`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L263-L345)). It is deliberately fast, silent,
and never fails the git operation. `describeEvent` converts the call into a
journal event: `post-checkout` (branch checkouts only, file checkouts skip),
`post-commit` (suppressed while `rebase-merge`/`rebase-apply` exist, since
`post-rewrite` reports those commits), `post-merge` (detail `squash` when
argument is `1`), and `post-rewrite` ([`internal/cli/commands_hooks.go:349-385`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L349-L385)).
If `hooks.ConfiguredBranches` returns a non-empty allowlist and
`hooks.MatchBranch` rejects `ev.Branch`, the event is dropped before touching
any project journal ([`internal/cli/commands_hooks.go:306-310`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L306-L310)). Per discovered
project, wiki-only `post-commit` events (`repo.CommitOnlyTouchesWiki`) are
skipped so committing `.rwiki/` updates never loops; otherwise a copy of the
event is tagged with `SourceTree` via `repo.SourceTreeHash` when `Head` is
non-empty and recorded via `hooks.Journal.Record`. Automatic updates are only
spawned when the repository's *local* git config has auto-update configured
(`hooks.AutoUpdateConfigured`) and no updater currently holds the lock — a
committed hook file can therefore never authorize model-quota spending
([`internal/cli/commands_hooks.go:311-344`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L311-L344)).

`spawnAuto` delegates to `spawnAutoWithDelay`, which detaches `rwiki hook
auto-update --project <root>` via `hooks.Spawn` in a cleaned environment
(`autoEnviron` strips git location variables and sets `RWIKI_HOOK_ACTIVE=1`)
with an optional `RWIKI_AUTO_DELAY` override when unset
([`internal/cli/commands_hooks.go:411-439`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L411-L439)). `augmentEnvPath` (via
`commonUserBinDirs` and `augmentPath`) appends existing user bin directories
(`~/.local/bin`, `~/go/bin`, `~/.bun/bin`, `~/.cargo/bin`, `/opt/homebrew/bin`,
`/usr/local/bin`) to `PATH` so GUI git clients still resolve agent CLIs
([`internal/cli/commands_hooks.go:441-504`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L441-L504)). `autoUpdate` requires exactly one
`--project`, verifies project initialization and local-config authorization,
takes the exclusive auto lock (`flock.TryLock`), and prunes any leftover
detached worktrees under `<StateDir>/auto-worktrees` via
`PruneDetachedWorktrees` ([`internal/cli/commands_hooks.go:510-545`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L510-L545)). It then
coalesces pending events over up to 5 rounds: sleeping the delay, passing the
latest pending event to `runAutoOnce`, and saving each `AutoResult` with
`Journal.SaveAuto`; the loop stops on fatal setup/executor errors
(`res.Error != ""`) or when no newer events arrived (`j.LastSeq() == lastSeen`),
allowing a task-level failure with newer commits to continue into the next
round, and spawns a successor via `spawnAuto` if the last round succeeded
(`res.OK`) and newer events arrived before unlocking
([`internal/cli/commands_hooks.go:546-591`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L546-L591)). `runAutoOnce` records trigger
metadata (`TriggerEvent`, `Head`, `Branch`, `Executor`) and passes `triggerEv`
to `runAutoAttempt` — waiting up to 40 × 15 s and retrying on
`generate.ErrRunActive` while backfilling `Head` and `Branch` from the
returned snapshot ([`internal/cli/commands_hooks.go:593-634`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L593-L634)) — then records
`Run`, `Published`, `Failed`, `Stopped`, `Executor`, `Model`, `FailedTasks`,
and `DurationSeconds`, and on `res.OK` marks the journal via
`Journal.MarkUpdated` using the snapshot `Head` (`snapHead`, falling back to
`res.Head`) ([`internal/cli/commands_hooks.go:635-668`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L635-L668)).

`runAutoAttempt` extracts trimmed `pinnedHead`/`pinnedBranch` from `triggerEv`,
opens an engine with `openAutoEngineForCommit`, loads `syncCfg`
(`wikisync.LoadEffectiveConfig`) and `forceIDs` (`merge.ForceRegenerateIDs`),
and — when `head` is non-empty and `len(forceIDs) == 0` — skips cleanly with an
empty `auto-update` report if `manifest.json` already tracks a different
existing commit that descends from `head` (`IsAncestor`)
([`internal/cli/commands_hooks.go:670-694`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L670-L694)). Otherwise it builds the executor via
`buildExecutor`, checks whether a complete same-language catalog exists in
`observe.NewStore` (configured with portable dir and
`SetPortableAuthoritative(eng.P.Config.SyncEnabled())`), sets actions to
`refresh` + `extend` (adding `create` when `hasSavedCatalog &&
syncCfg.AutoEvolve`), and runs `generate.Run` (`Operation: "auto-update"`) with
`ProgressiveCatalog`, `EvolveCatalog`, `CreateOnlyEvolved: true`, `ForceIDs`,
`PriceOverrides`, and executor `PriceRoute`/`Subscription`
([`internal/cli/commands_hooks.go:696-729`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L696-L729)). When `generate.Run` finishes with no
error, zero failures/rejections, and empty `Stopped`, it removes published or
unchanged IDs via `merge.RemoveForceRegenerate` (when `len(forceIDs) > 0`),
refreshes the manifest via `wikisync.RefreshManifest` (when `rep.Published > 0
|| len(forceIDs) > 0`), and calls `wikisync.Push` on a newly opened main engine
when `rep.Published > 0`, `Role == RolePublisher`, `AutoPush` is enabled,
`Mode != ModeLocal`, `hooks.MatchBranch(branch, syncCfg.HookBranches)` matches,
and mode is `ModeGitBranch` or (`ModeInRepo` with `AutoCommitInRepo`); errors
from those three post-run steps are ignored
([`internal/cli/commands_hooks.go:730-755`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L730-L755)).

`openAutoEngine` delegates to `openAutoEngineForCommit` with empty pin values.
`openAutoEngineForCommit` pins the temporary detached git worktree to
`pinnedHead` (when non-empty and `CommitExists` succeeds, using `pinnedBranch`
or falling back to `mainProj.Git.Branch`), otherwise current `HEAD`, so branch
switches right after `git merge` cannot hijack an in-flight update. It creates
the worktree under `<StateDir>/auto-worktrees/wt-*/tree` (via
`AddDetachedWorktree`) with `StateDirOverride`, `StoreDirOverride`,
`CacheKeyRoot`, and `BranchOverride` targeting the canonical project —
isolating it from concurrent main-worktree edits or commits that would
otherwise cause `agent_tree_modified` failures — cleaning up the worktree on
return and falling back to `engine.OpenProject(mainProj)` if `HEAD` is unborn or
worktree setup fails ([`internal/cli/commands_hooks.go:758-828`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L758-L828)). Manual full
runs likewise mark completion through `markRunComplete`, but only when the run
was complete — partial (`--only`, `--max-tasks`), dry-run, failed, or rejected
runs do not ([`internal/cli/commands_hooks.go:851-858`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L851-L858)).

## `rwiki workspace`

Subcommands are `init`, `add`, `remove`, `status`, and `search`
([`internal/cli/commands_workspace.go:23-39`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L23-L39)). `workspace init` flags:
`--depth` (default 2, git-repo scan depth), `--name`, and `--knowledge` (also
create a project at the workspace root for cross-member knowledge)
([`internal/cli/commands_workspace.go:41-94`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L41-L94)). Initializing into an existing
workspace fails with `CodeConflict`. With `--knowledge`, `initWorkspaceProject`
creates the root project, declares one module glob per member, and excludes
top-level directories that are not members
([`internal/cli/commands_workspace.go:96-127`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L96-L127)). `add`/`remove` save the
workspace file then call `syncRootConfig`, which keeps only the generated
module/exclude declarations of the root project's read policy in step with
membership: adding a member widens its top-level directory, removing the last
member of a directory re-excludes it ([`internal/cli/commands_workspace.go:179-223`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L179-L223)).
`status` opens every member plus an initialised root project (a member
directory inside another project is reported uninitialised, not that
project) and prints per member: initialized, knowledge counts, stale entries,
dirty file count, or the open error ([`internal/cli/commands_workspace.go:285-346`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L285-L346)).
`search` takes a query plus flags `--kind`, `--limit` (default 8), `--budget`
(estimated tokens, default 2000, `-1` unlimited), `--member`; it searches every
member knowledge base, ranks hits by BM25 across bases, trims to the limit and
budget (each hit costs its tokens plus 8), and prints each hit with a ready
`rwiki -C <member> read <id>` command; uninitialised members are listed as
skipped ([`internal/cli/commands_workspace.go:354-432`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L354-L432)).

## `rwiki skills`

`cmdSkills` handles `install`, `uninstall`, `status`
([`internal/cli/commands_skills.go:15-81`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L15-L81)). Flags: `--agent` selects targets —
`auto` (default for install/uninstall: shared directory plus detected agents),
`all` (default for status), or a list among `claude, codex, opencode, omp,
cursor, agy, gemini`; `--project` installs into the project's
`.agents/skills` and `.claude/skills` instead of user directories; `--force`
replaces or removes directories RepoWiki did not install or that were edited.
Output lists each target's state (`missing/ok/outdated/foreign/modified`,
detected agents, edit marker). On an operational error, `--json` mode returns
exit code 1 with the error embedded in the output document; plain mode returns
a `CodeConflict` engine error ([`internal/cli/commands_skills.go:74-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L74-L79)).
Target detection and directory layout live in `modules/skillinstall`.

## `rwiki doctor`

`cmdDoctor` collects `check` rows — each with `area`, `status`
(`ok`/`warn`/`fail`/`info`), `detail`, and optional `hint`
([`internal/cli/commands_doctor.go:61-67`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L61-L67)). The global checks
([`internal/cli/commands_doctor.go:69-151`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L69-L151)):

| area | status | condition |
|---|---|---|
| `rwiki` | info | version, OS/arch, always |
| `git` | ok / warn | `git --version` found / not found |
| `state` | ok / fail | `RWIKI_HOME` (or default) resolves / missing, with "set RWIKI_HOME" hint |
| `config` | ok / info / fail | user config has a default executor / no default (info; names profiles, notes agent sessions need none) / unreadable file |
| `executor` | ok / fail | API executor: fail when model or API key unconfigured; agent executor: fail when the resolved command is missing on PATH |
| `model` | ok / fail | legacy top-level endpoint/model config (fail when empty) |
| `agents` | ok / info | supported agent CLIs found on PATH |
| `skills` | ok / warn | global skill install state; warn on outdated/foreign/modified or missing `agents` skill |

Project-scoped checks (`doctorProject`, [`internal/cli/commands_doctor.go:207-276`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L207-L276)):

| area | status | condition |
|---|---|---|
| `project` | fail / info / ok | engine cannot open / not initialised (hint `rwiki init`) / open, noting git vs linked worktree and state dir |
| `store` | fail / warn | transaction journal error (hint: inspect `.rwiki/.txn`); warn lists damaged publication records or publications in progress |
| `knowledge` | fail / warn / ok | `verify` errors / stale entries / clean; prints checked/errors/warnings/stale/unknown counts, hint `rwiki verify; rwiki update` |
| `ignore` | info | active ignore sources |
| `run` | info | an active generate/update run description |
| `hooks` | ok / warn / info | hook summary incomplete/not covering, or auto updater last run not ok; info shows `core.hooksPath` |

Output prints each check as `STATUS AREA detail` plus hints for non-ok rows
([`internal/cli/commands_doctor.go:189-197`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L189-L197)). **Exit code: 0 when no check has
status `fail`; 1 (`ExitFailure`) otherwise** — `warn` and `info` statuses do
not fail doctor ([`internal/cli/commands_doctor.go:198-204`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L198-L204)). Exit code values
are defined in [`internal/cli/cli.go:25-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L25-L35) (`ExitOK`=0, `ExitFailure`=1).

## Data flow

```mermaid
flowchart LR
  subgraph hooks
    GIT["git post-commit / post-merge / post-checkout / post-rewrite"] --> HR["rwiki hook <event> (branch filter, skip wiki-only)"]
    HT["rwiki hooks trigger"] --> J["hooks.Journal.Record"]
    HR --> J
    J -->|"local git config: auto enabled"| SA["spawnAuto / spawnAutoWithDelay → detached 'hook auto-update'"]
    SA --> AU["autoUpdate (flock, prune worktrees, coalesce ≤5 rounds)"]
    AU --> RA["runAutoOnce → runAutoAttempt → openAutoEngineForCommit (detached worktree)"]
    RA --> GR["generate.Run (refresh+extend, optional create)"]
    GR --> MU["RefreshManifest + conditional Push + MarkUpdated + SaveAuto"]
  end
  subgraph workspace
    WI["rwiki workspace init/add/remove"] --> W["workspace file + Save()"]
    W --> SRC["syncRootConfig (root project read policy)"]
    WS["rwiki workspace status / search"] --> OM["openMembers → engine.Open per member"]
    OM --> SS["Status / Search per member, merged + budget-trimmed"]
  end
  D["rwiki doctor"] --> DPC["global checks + doctorProject"]
  DPC -->|any fail| EX["exit 1 (ExitFailure)"]
```

## Pitfalls

- The `--mode` argument to `rwiki hook` is advisory only: local git config,
  not the hook file, decides whether quota may be spent
  ([`internal/cli/commands_hooks.go:275-279`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L275-L279), [`internal/cli/commands_hooks.go:311-314`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L311-L314)).
- `workspace add`/`remove` only edit *generated* declarations in the root
  project config; user-authored module/exclude entries are never touched
  ([`internal/cli/commands_workspace.go:179-184`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L179-L184)).
- Doctor exits 1 on `fail` but not on `warn`; scripts should not conflate
  the two ([`internal/cli/commands_doctor.go:198-204`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L198-L204)).
- Skills errors in `--json` mode surface inside the JSON document and still
  exit 1; plain mode surfaces them as an engine error instead
  ([`internal/cli/commands_skills.go:74-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L74-L79)).

## Related Pages

- [CLI Reference & Command Surface](cli-commands)
