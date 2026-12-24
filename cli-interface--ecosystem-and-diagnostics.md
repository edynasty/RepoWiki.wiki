# Workspace, Skills, Export, and Diagnostics

> Contracts for rwiki workspace, skills, export, doctor, and explain-path: flags, output shapes, error codes, root-config synchronization, global-versus-project skill targets, export conflict handling, ignore-policy trace output, and diagnostic check statuses. Read this before changing these commands or automating multi-repo discovery, skill installation, exports, or health checks.

## Overview and Dispatch

This entry covers five commands registered in `init()` ([`internal/cli/cli.go:79-86`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L79-L86)): `workspace`, `skills`, `export`, `explain-path`, and `doctor`. Shared flag parsing, JSON framing, and `report` exit-code mapping live in `cli-interface` ([`internal/cli/cli.go:170-210`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L170-L210)). Help text extensions for `workspace`, `skills`, and `explain-path` live in `commandDetails` ([`internal/cli/help.go:67-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/help.go#L67-L93)); `export` and `doctor` rely on their registry summary and flag descriptions alone.

```mermaid
flowchart LR
  Main["Main (dispatcher)"] --> WS["cmdWorkspace"]
  Main --> SK["cmdSkills"]
  Main --> EX["cmdExport"]
  Main --> DR["cmdDoctor"]
  Main --> EP["cmdExplainPath"]
  WS --> WSP["workspace + openMembers"]
  WSP --> RootCfg["initWorkspaceProject / syncRootConfig"]
  SK --> SKP["skillTargets + skillinstall"]
  EX --> EXP["export.Export"]
  DR --> DRP["doctorProject (store, verify, hooks)"]
  EP --> EPP["eng.ExplainPath"]
  WS & SK & EX & DR & EP --> Rep["report (Exit* codes)"]
```

## Multi-Repository Workspaces (`workspace`)

`cmdWorkspace` ([`internal/cli/commands_workspace.go:20-39`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L20-L39)) prints `workspace` help on empty args or `-h`/`--help`, dispatches `init`, `add`, `remove`, `status`, and `search`, and rejects any other subcommand with `usageError` (exit `2`). Because each subcommand instantiates `newFlags("workspace", ...)`, subcommand `--help` displays the parent `workspace` help alongside that subcommand's flags.

| Subcommand | Args and flags | Key behavior and errors |
|---|---|---|
| `init` | `--depth` (default `2`), `--name` (default dir name), `--knowledge` | Resolves `env.Dir` via `filepath.Abs` and `filepath.EvalSymlinks`; fails with `engine.CodeConflict` (exit `1`) if `workspace.Exists` is true. Scans with `workspace.Scan`, writes `workspace.FileName`, and optionally calls `initWorkspaceProject` ([`internal/cli/commands_workspace.go:41-94`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L41-L94)). |
| `add` / `remove` | `<dir>...` / `<name>...` (1+ positionals) | Loads workspace via `findWorkspace` (`workspace.ErrNoWorkspace` maps to `engine.CodeNotFound`, exit `4`). Calls `w.Add(env.Dir, pos...)` or `w.Remove(pos...)`; errors map to `engine.CodeInvalidInput` (exit `1`). Saves and runs `syncRootConfig` ([`internal/cli/commands_workspace.go:138-177`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L138-L177)). |
| `status` | no positionals or extra flags | Opens members with `openMembers`, calls `m.Eng.Status(ctx)`, and emits `memberStatus` rows (`name`, `path`, `initialized`, `project`, `knowledge`, `stale`, `dirtyFiles`, `error`) ([`internal/cli/commands_workspace.go:274-346`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L274-L346)). |
| `search` | `<query>...`, `--kind`, `--limit`, `--budget`, `--member` | Queries matching initialized members with `Budget: -1`, sorts globally by BM25 `Score`, caps to `limit` and `budget`, and prints `rwiki -C <dir> read <id>` hints ([`internal/cli/commands_workspace.go:348-413`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L348-L413)). |

### Root Project Synchronization

When `workspace init --knowledge` runs, `initWorkspaceProject` ([`internal/cli/commands_workspace.go:99-136`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L99-L136)) discovers the root, explicitly sets `p.Root = w.Root` before `p.Init(project.InitOptions{})`, appends `"/"+m.Path+"/"` to `cfg.Modules` (via `appendUnique`), and appends `"/"+e.Name()+"/"` to `cfg.Exclude` for every non-dot top-level directory containing no member, then saves via `project.SaveConfig`.

On `add` and `remove`, `syncRootConfig` ([`internal/cli/commands_workspace.go:185-231`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L185-L231)) returns immediately unless a root project is initialized at `sameDir(p.Root, w.Root)`. Otherwise it ensures every current member path is in `cfg.Modules` and removes `"/"+top+"/"` from `cfg.Exclude` so newly added members are citable; for removed members it deletes `"/"+m.Path+"/"` from `cfg.Modules` and re-adds `"/"+top+"/"` to `cfg.Exclude` only when no remaining member shares that top-level directory. Adding a nested member clears the whole top-level exclude because directory-based membership has no narrower glob.

### Member Opening and Cross-Member Search

`openMembers` ([`internal/cli/commands_workspace.go:234-272`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L234-L272)) prepends the initialized root project under `rootMember` (`"(workspace)"`, `Path: "."`) when `sameDir(p.Root, w.Root)`, then resolves and opens each member via `engine.Open`. If a member directory falls inside an enclosing project (`!sameDir(me.Eng.P.Root, me.Dir)`), `openMembers` closes that outer engine and sets `me.Eng, me.Err = nil, project.ErrNotInitialized`, preventing the enclosing project from impersonating an uninitialized member. `closeMembers` closes every non-nil engine.

In `workspaceSearch` ([`internal/cli/commands_workspace.go:348-448`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L348-L448)):

- Defaults come from `engine.DefaultSearchLimit` (when `--limit <= 0`) and `engine.DefaultSearchBudget` (when `--budget == 0`; `-1` means unlimited).
- `--member` filters against `m.Name`, so the root project matches `"(workspace)"`. Members with errors or uninitialized projects are appended to `skipped` (JSON key `uninitialised`).
- Results are combined as `workspaceHit` (`member`, `dir`, embedded `engine.SearchHit`) and sorted with `sort.SliceStable` by `Score` descending; as the source comment notes, BM25 scores from separate knowledge bases are only roughly comparable.
- Budget capping reserves `40` tokens initially, charges `h.Cost() + 8` per hit, and always keeps at least one hit (`len(kept) > 0`) before breaking on `limit` or `budget`.
- Human output formats read hints with `shellArg(h.Dir)`, wrapping values containing whitespace or shell metacharacters (` \t'"$`\`) in single quotes and escaping `'` as `'\''`.

## Agent Skill Installation (`skills`)

`cmdSkills` ([`internal/cli/commands_skills.go:15-54`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L15-L54)) requires exactly one positional action (`install`, `uninstall`, or `status`) and accepts `--agent`, `--project`, and `--force` (note that the compact registry line in [`internal/cli/cli.go:80`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L80) omits `--force`).

- `skillTargets` ([`internal/cli/commands_skills.go:55-96`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L55-L96)) selects targets: with `--project`, it calls `project.Discover(ctx, env.Dir)` and `skillinstall.ProjectTargets(p.Root)`; otherwise it builds `skillinstall.DefaultEnv` using `exec.LookPath` and calls `skillinstall.GlobalTargets(e)`.
- Default `--agent` selection is `"auto"` for `install`/`uninstall` and `"all"` for `status`; invalid selectors return `usageError` (`usagef("skills: %v", err)`).
- `install` passes `Version` and `*force` to `skillinstall.Install`; `uninstall` passes `*force`; `status` calls `skillinstall.Inspect`.
- JSON output emits `action`, `skill: "rwiki"`, `contentHash` (`skillinstall.ContentHash()`), `targets`, and `error` when `opErr != nil`. Human output prints each target's state, directory, agents, `(agent not detected)`, and `(<Changed> edited)`.

Error handling differs by output mode when `opErr != nil` ([`internal/cli/commands_skills.go:55-96`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L55-L96)):

- With `--json`, `cmdSkills` returns `exitError{ExitFailure}` because `"error"` is already embedded in the stdout JSON document, avoiding a second JSON error object from `report`.
- Without `--json`, it returns `&engine.Error{Code: engine.CodeConflict, Msg: opErr.Error()}`, which prints `rwiki: <msg>` to stderr and exits `1`.

## Snapshot Export (`export`)

`cmdExport` ([`internal/cli/commands_doctor.go:25-58`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L25-L58)) accepts no positionals and supports:

- `--to DIR` (required; empty value returns `usageError`). Relative paths are joined with `env.Dir` so `-C` controls the base directory.
- `--format` (default `export.FormatMarkdown`; `markdown` or `json`).
- `--force` (allows writing into a non-empty directory that is not a previous export; omitted from the registry summary in [`internal/cli/cli.go:82`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L82)).

It opens the engine via `openEngine` and calls `export.Export`. `export.ErrNotEmpty` is mapped to `engine.CodeConflict` (exit `1`). JSON mode outputs `res` directly; human mode prints the exported count, format, destination, and any `skipped invalid entries`.

## Diagnostics (`doctor`)

`cmdDoctor` ([`internal/cli/commands_doctor.go:60-206`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L60-L206)) accepts no arguments or extra flags, collects `check{Area, Status, Detail, Hint}` items (`ok`, `warn`, `fail`, `info`), prints `{"checks": checks}` in JSON mode or aligned status lines in human mode (suppressing hints when `Status == "ok"`), and returns `exitError{ExitFailure}` if any check has status `"fail"`.

| Area | Check source | Status behavior |
|---|---|---|
| `rwiki` | `Version`, `runtime.GOOS`/`GOARCH` | Always `info` ([`internal/cli/commands_doctor.go:60-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L60-L93)). |
| `git` | `git --version` | `ok`, or `warn` if not found ([`internal/cli/commands_doctor.go:60-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L60-L93)). |
| `state` | `project.Home()` + `writable(home)` | Creates and removes `.doctor-*` temp file ([`internal/cli/commands_doctor.go:256-291`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L256-L291)); `fail` if missing or unwritable. |
| `config` | `loadUserConfig()` | `fail` on load error; `info` when `EffectiveDefault()` is empty (lists named profile count/names); else `ok` ([`internal/cli/commands_doctor.go:94-151`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L94-L151)). |
| `executor` / `model` | `cfg.ResolveExecutor` or `cfg.Model` | API profile checks `ModelConfigured()`; agent profile calls `generate.BuildAgentSpecE` and `lookPath(spec.Command[0])` (`fail` if missing). Legacy `model` fallback runs only when `defExec == ""` and `cfg.Model.BaseURL != ""`, failing if `Name` is empty ([`internal/cli/commands_doctor.go:94-151`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L94-L151)). |
| `agents` | `agentView(cfg)` | Substitutes `&userconfig.Config{}` when `cfg == nil` so CLI discovery still runs; `ok` if any agent is `"on PATH"`, else `info` ([`internal/cli/commands_doctor.go:152-206`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L152-L206)). |
| `skills` | `skillinstall.Inspect(GlobalTargets(se))` | Checks user-global targets only; skips undetected missing entries; `warn` on `outdated`, `foreign`, `modified`, or missing `agents` ([`internal/cli/commands_doctor.go:152-206`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L152-L206)). |

`doctorProject` ([`internal/cli/commands_doctor.go:208-291`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L208-L291)) adds repository-scoped checks:

- `project`: `fail` if `openEngine` errors, `info` if uninitialized, else `ok` with VCS mode (`no git`, `git`, or `git linked worktree`) and `StateDir()`.
- `store`: calls `eng.Store.TxnStatus()`; `fail` on error, `warn` for `.corrupt` or pending publication records.
- `knowledge`: calls `eng.Verify(ctx, nil)`; `fail` on error or `res.Errors > 0`, `warn` when `len(res.Stale) > 0`, else `ok`.
- `ignore`: `info` if `eng.Root.Policy.ActiveIgnoreSources()` is non-empty.
- `run`: `info` if `observe.NewWorktreeStore(eng.P.Home, filepath.Base(eng.P.StateDir())).ActiveDescription()` is non-empty.
- `hooks`: if `eng.P.Git != nil`, runs `hooks.Inspect` and `hooks.Summarize` (`warn` when `Mode != "none"` and `!Complete || !Covers`, or `Auto != nil && !Auto.OK`); emits an extra `info` row if `gitx.Available()` and `core.hooksPath` is non-empty.

## Ignore-Policy Trace (`explain-path`)

`cmdExplainPath` ([`internal/cli/commands_doctor.go:293-351`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L293-L351)) requires one or more repository-relative paths (`newFlags("explain-path", 1, -1)`), opens the engine, and evaluates each path with `eng.ExplainPath`.

- JSON mode returns the single result object when one path is given, or `{"paths": results}` for multiple paths.
- Human mode prints `ALLOW` or `DENY`, path, optional `[<Reason>]` (appending `, hard limit` when `HardLimit` is true), `(git tracked)` when `GitTracked` is set, then indented lines for `MatchedRule` (`Pattern`, `Source[:Line]`, `Tier`, `BaseDir`), `ParentExcluded`, `Note`, and `ActiveSources` (printed once on the final path). Note that the human renderer re-invokes `eng.ExplainPath(pos[i])` instead of reusing the already collected `results[i]` slice.

## Related Pages

- [CLI Command Surface and Contracts](cli-interface)
- [Skills, Workspaces, and Publishing](skills-workspace-export)
- [Multi-Repository Workspaces](skills-workspace-export--multi-repo-workspaces)
- [Embedded Agent Skill and Installation](skills-workspace-export--rwiki-skill-and-install)
- [Snapshot Export and GitHub Pages Publishing](skills-workspace-export--export-and-pages-publishing)
- [Ignore Policy, Globbing, and Secrets](storage-and-policy--ignore-policy-and-secrets)
- [Managed Git Hooks and Event Journal](git-sync-and-hooks--git-hooks-and-event-journal)
- [Executor Configuration and Budgets](generation-and-runtime--executor-config-and-budgets)
