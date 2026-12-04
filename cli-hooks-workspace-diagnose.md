# Hooks, Workspace, Skills & Doctor Commands

> Command reference for rwiki hooks (install/uninstall/status plus the hook event runner and detached auto-updater), rwiki workspace (init/add/remove/ status/search), rwiki skills (install/uninstall/status), and rwiki doctor (diagnostic checks and their exit codes). Read it before changing any of these command families or their flags, output shapes, or exit behavior.

**Kind:** `interface` · **Entry ID:** `cli-commands/cli-hooks-workspace-diagnose` · **Tags:** `cli` `hooks` `workspace` `skills` `doctor` `diagnostics` `auto-update`

---

> Freshness when exported: **fresh**. The source files are the authority.

## `rwiki hooks`

`cmdHooks` handles the subcommands `install`, `uninstall`, and `status`
(`internal/cli/commands_hooks.go:36-136`). Flags: `--mode` is `lazy` (default,
record changes only) or `auto` (also start a bounded background update after
git changes); `--force` permits installing into a hooks directory inside the
work tree (`core.hooksPath`) and only applies in lazy mode. Installation
requires a git repository — without one it returns `CodeInvalidInput` with a
hint that freshness is still checked on query (`internal/cli/commands_hooks.go:49-52`).
Auto mode additionally requires a `default_executor` in the user config,
otherwise `CodeNoExecutor` (`internal/cli/commands_hooks.go:66-75`). Conflicts
installing into a shared or foreign-managed hooks directory map to
`CodeConflict` with hints to use `--force` (lazy) or call `rwiki hook <event>`
from your hook manager (`internal/cli/commands_hooks.go:77-91`).

The hook mechanism itself lives in `modules/hooks`; the git-hook file layout,
modes, and journal are documented in that entry — this command is only the
entry point. All three subcommands print a summary block: hooks directory,
per-event install state (`installed (lazy|auto)`, `NOT EXECUTABLE` flag,
`other hook content kept`), the `Summarize` line, and the count of pending
journal events (`internal/cli/commands_hooks.go:103-135`).

Environment of the hook machinery: `RWIKI_HOOK_ACTIVE` prevents recursion,
`RWIKI_HOOK_DISABLE` turns hooks off for one command, `RWIKI_AUTO_DELAY`
overrides the updater's 5 s debounce (`internal/cli/commands_hooks.go:21-34`).

## `rwiki hook <event>` (hook runner)

`cmdHookEvent` is what the installed hook file invokes: `rwiki hook
<event> [--project rel] [--mode m] -- <git args>`
(`internal/cli/commands_hooks.go:161-228`). It is deliberately fast, silent,
and never fails the git operation. `describeEvent` converts the call into a
journal event: `post-checkout` (branch checkouts only, file checkouts skip),
`post-commit` (suppressed while `rebase-merge`/`rebase-apply` exist, since
`post-rewrite` reports those commits), `post-merge` (detail `squash` when
argument is `1`), and `post-rewrite` (`internal/cli/commands_hooks.go:232-268`).
Events are recorded per discovered project via the journal
(`hooks.Journal.Record`). Automatic updates are only spawned when the
repository's *local* git config has auto-update configured
(`hooks.AutoUpdateConfigured`) and no updater currently holds the lock — a
committed hook file can therefore never authorize model-quota spending
(`internal/cli/commands_hooks.go:204-227`).

`spawnAuto` detaches `rwiki hook auto-update --project <root>` in a clean
environment (git location variables stripped, `RWIKI_HOOK_ACTIVE=1`)
(`internal/cli/commands_hooks.go:294-314`). `autoUpdate` requires exactly one
project, re-checks the local-config authorization, takes the auto lock, then
coalesces: sleep the delay, drain pending events with up to 5 rounds of
`runAutoOnce`, and spawn a successor if events arrived while holding the lock
(`internal/cli/commands_hooks.go:320-388`). `runAutoOnce` runs
`generate.Run` with actions `refresh` + `extend`, waits up to 40 × 15 s for a
concurrent manual run, and on success marks the journal via
`Journal.MarkUpdated` (`internal/cli/commands_hooks.go:390-451`). Manual full
runs likewise mark completion through `markRunComplete`, but only when the
run was complete — partial (`--only`, `--max-tasks`), dry-run, failed, or
rejected runs do not (`internal/cli/commands_hooks.go:474-481`).

## `rwiki workspace`

Subcommands are `init`, `add`, `remove`, `status`, and `search`
(`internal/cli/commands_workspace.go:23-39`). `workspace init` flags:
`--depth` (default 2, git-repo scan depth), `--name`, and `--knowledge` (also
create a project at the workspace root for cross-member knowledge)
(`internal/cli/commands_workspace.go:41-94`). Initializing into an existing
workspace fails with `CodeConflict`. With `--knowledge`, `initWorkspaceProject`
creates the root project, declares one module glob per member, and excludes
top-level directories that are not members
(`internal/cli/commands_workspace.go:96-127`). `add`/`remove` save the
workspace file then call `syncRootConfig`, which keeps only the generated
module/exclude declarations of the root project's read policy in step with
membership: adding a member widens its top-level directory, removing the last
member of a directory re-excludes it (`internal/cli/commands_workspace.go:179-223`).
`status` opens every member plus an initialised root project (a member
directory inside another project is reported uninitialised, not that
project) and prints per member: initialized, knowledge counts, stale entries,
dirty file count, or the open error (`internal/cli/commands_workspace.go:285-346`).
`search` takes a query plus flags `--kind`, `--limit` (default 8), `--budget`
(estimated tokens, default 2000, `-1` unlimited), `--member`; it searches every
member knowledge base, ranks hits by BM25 across bases, trims to the limit and
budget (each hit costs its tokens plus 8), and prints each hit with a ready
`rwiki -C <member> read <id>` command; uninitialised members are listed as
skipped (`internal/cli/commands_workspace.go:354-432`).

## `rwiki skills`

`cmdSkills` handles `install`, `uninstall`, `status`
(`internal/cli/commands_skills.go:15-81`). Flags: `--agent` selects targets —
`auto` (default for install/uninstall: shared directory plus detected agents),
`all` (default for status), or a list among `claude, codex, opencode, omp,
cursor, agy, gemini`; `--project` installs into the project's
`.agents/skills` and `.claude/skills` instead of user directories; `--force`
replaces or removes directories RepoWiki did not install or that were edited.
Output lists each target's state (`missing/ok/outdated/foreign/modified`,
detected agents, edit marker). On an operational error, `--json` mode returns
exit code 1 with the error embedded in the output document; plain mode returns
a `CodeConflict` engine error (`internal/cli/commands_skills.go:74-79`).
Target detection and directory layout live in `modules/skillinstall`.

## `rwiki doctor`

`cmdDoctor` collects `check` rows — each with `area`, `status`
(`ok`/`warn`/`fail`/`info`), `detail`, and optional `hint`
(`internal/cli/commands_doctor.go:61-67`). The global checks
(`internal/cli/commands_doctor.go:69-151`):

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

Project-scoped checks (`doctorProject`, `internal/cli/commands_doctor.go:207-276`):

| area | status | condition |
|---|---|---|
| `project` | fail / info / ok | engine cannot open / not initialised (hint `rwiki init`) / open, noting git vs linked worktree and state dir |
| `store` | fail / warn | transaction journal error (hint: inspect `.rwiki/.txn`); warn lists damaged publication records or publications in progress |
| `knowledge` | fail / warn / ok | `verify` errors / stale entries / clean; prints checked/errors/warnings/stale/unknown counts, hint `rwiki verify; rwiki update` |
| `ignore` | info | active ignore sources |
| `run` | info | an active generate/update run description |
| `hooks` | ok / warn / info | hook summary incomplete/not covering, or auto updater last run not ok; info shows `core.hooksPath` |

Output prints each check as `STATUS AREA detail` plus hints for non-ok rows
(`internal/cli/commands_doctor.go:189-197`). **Exit code: 0 when no check has
status `fail`; 1 (`ExitFailure`) otherwise** — `warn` and `info` statuses do
not fail doctor (`internal/cli/commands_doctor.go:198-204`). Exit code values
are defined in `internal/cli/cli.go:25-35` (`ExitOK`=0, `ExitFailure`=1).

## Data flow

```mermaid
flowchart LR
  subgraph hooks
    GIT["git post-commit / post-merge / post-checkout / post-rewrite"] --> HR["rwiki hook <event>"]
    HR --> J["hooks.Journal.Record"]
    J -->|"local git config: auto enabled"| SA["spawnAuto → detached 'hook auto-update'"]
    SA --> AU["autoUpdate (flock, 5s coalesce, ≤5 rounds)"]
    AU --> GR["generate.Run (refresh+extend)"]
    GR --> MU["Journal.MarkUpdated"]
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
  (`internal/cli/commands_hooks.go:173-177`, `:204-207`).
- `workspace add`/`remove` only edit *generated* declarations in the root
  project config; user-authored module/exclude entries are never touched
  (`internal/cli/commands_workspace.go:179-184`).
- Doctor exits 1 on `fail` but not on `warn`; scripts should not conflate
  the two (`internal/cli/commands_doctor.go:198-204`).
- Skills errors in `--json` mode surface inside the JSON document and still
  exit 1; plain mode surfaces them as an engine error instead
  (`internal/cli/commands_skills.go:74-79`).

## Related Pages

- [CLI Reference & Command Surface](cli-commands)

<details>
<summary>Cited Source Files (32)</summary>

- [`internal/cli/commands_hooks.go:21-34`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L21-L34)
- [`internal/cli/commands_hooks.go:36-136`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L36-L136)
- [`internal/cli/commands_hooks.go:161-228`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L161-L228)
- [`internal/cli/commands_hooks.go:232-268`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L232-L268)
- [`internal/cli/commands_hooks.go:294-314`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L294-L314)
- [`internal/cli/commands_hooks.go:320-388`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L320-L388)
- [`internal/cli/commands_hooks.go:390-451`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L390-L451)
- [`internal/cli/commands_workspace.go:23-94`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L23-L94)
- [`internal/cli/commands_workspace.go:96-127`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L96-L127)
- [`internal/cli/commands_workspace.go:179-223`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L179-L223)
- [`internal/cli/commands_workspace.go:285-346`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L285-L346)
- [`internal/cli/commands_workspace.go:354-432`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L354-L432)
- [`internal/cli/commands_skills.go:15-81`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L15-L81)
- [`internal/cli/commands_doctor.go:61-109`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L61-L109)
- [`internal/cli/commands_doctor.go:153-205`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L153-L205)
- [`internal/cli/commands_doctor.go:207-276`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L207-L276)
- [`internal/cli/cli.go:25-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L25-L35)
- [`internal/cli/commands_hooks.go:49-52`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L49-L52)
- [`internal/cli/commands_hooks.go:66-75`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L66-L75)
- [`internal/cli/commands_hooks.go:77-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L77-L91)
- [`internal/cli/commands_hooks.go:103-135`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L103-L135)
- [`internal/cli/commands_hooks.go:204-227`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L204-L227)
- [`internal/cli/commands_hooks.go:474-481`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L474-L481)
- [`internal/cli/commands_workspace.go:23-39`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L23-L39)
- [`internal/cli/commands_workspace.go:41-94`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L41-L94)
- [`internal/cli/commands_skills.go:74-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L74-L79)
- [`internal/cli/commands_doctor.go:61-67`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L61-L67)
- [`internal/cli/commands_doctor.go:69-151`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L69-L151)
- [`internal/cli/commands_doctor.go:189-197`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L189-L197)
- [`internal/cli/commands_doctor.go:198-204`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L198-L204)
- [`internal/cli/commands_hooks.go:173-177`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L173-L177)
- [`internal/cli/commands_workspace.go:179-184`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L179-L184)

</details>
