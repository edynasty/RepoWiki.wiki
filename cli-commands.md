# CLI Reference & Command Surface

> The full `rwiki` command surface: command table, flag syntax, exit codes, JSON shapes, and which internal package each command dispatches into. Read it before changing any command's flags, output, or error handling — docs/CLI.md is the normative contract this surface implements.

**Kind:** `interface` · **Entry ID:** `cli-commands` · **Tags:** `cli` `commands` `exit-codes` `json` `executor` `flags` `hooks`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Entry point & command table

`cmd/rwiki/main.go:1-12` is the whole binary: it calls `cli.Main(os.Args[1:], os.Stdin, os.Stdout, os.Stderr)` and exits with its return code. All behavior lives in `internal/cli`, dispatched through the table built in `init` (`internal/cli/cli.go:59-87`): `init status overview search read sources plan submit delete verify generate update runs progress logs hooks skills workspace export config explain-path doctor version help`, plus the hidden `hook` (invoked by installed git hooks).

`Main` (`internal/cli/cli.go:89-139`) reads only global flags before the command name — `--json`, `-C DIR` / `-C=DIR` / `--dir=DIR` (`env.Dir`, like `git -C`), `-h`/`--help`, `--version` (`internal/cli/cli.go:100-122`); an unknown global flag is a usage error routed through the same formatter as commands. `--json` is also accepted anywhere after the command via `extractBool` (`internal/cli/cli.go:130-132`). No command prints the command list and exits 0.

Per-command flags are parsed by the custom `flags` type: accessors `Bool`/`String`/`Int`/`List` (`internal/cli/cli.go:321-347`) and `Parse` (`internal/cli/cli.go:349-423`), which accepts flags anywhere among positionals, `--name value` ≡ `--name=value`, comma-split repeatable lists, `--` to end parsing, and `-` as a positional (`submit` reads stdin, `internal/cli/commands_core.go:382-383`). `-h`/`--help` returns a `helpError` that `report` prints to stdout and exits 0 (`internal/cli/cli.go:489`, `internal/cli/cli.go:170-178`). `f.outputMode(args, ...)` resolves the `--output auto|plain|json|jsonl` selector for run commands (`internal/cli/cli.go:427-449`).

## Output & error contract

- Human output (default) goes to stdout; `--json` emits one two-space-indented JSON document per invocation via `output`/`writeOutput` (`internal/cli/cli.go:225-263`), optional keys omitted when empty.
- Errors in JSON mode emit `{"error":{"code","message","hint"}}` on stdout **and** the message/hint on stderr; in JSONL mode they emit a single `run.failed`-shaped event. `report` (`internal/cli/cli.go:170-223`) maps engine codes to exit codes: `not_initialized`→3, `not_found`→4, `busy`→6, `no_executor`/`executor_failed`/`budget_exhausted`→7, `usage`→2, everything else 1. Commands can override via `exitError{code}` (`internal/cli/cli.go:168`).
- `report` also sanitizes messages through `observe.SanitizeEvent`, so secret-looking values never reach output.

Exit constants and their meanings are the CLI contract documented in `docs/CLI.md:74-108`; stable error codes (`not_initialized`, `conflict`, `busy`, `internal`, …) come from `internal/engine` and are listed in `docs/CLI.md`.

## Core knowledge commands

These open an engine via `openEngine` (project discovery + `.rwiki/config.yaml` requirement) and dispatch into `internal/engine`:

- **init** (`internal/cli/commands_core.go:17-54`): `--language`, `--private` (adds `.rwiki/` to `.git/info/exclude`); initialises at the git work-tree top unless already inside a project.
- **status** (`:56-113`): freshness counts, plan summary, uncommitted changes making entries stale, hook/pending-event lines (`addStatusExtras`, `internal/cli/commands_plan.go:54-64`; `statusHooks`, `internal/cli/commands_hooks.go:139-156`).
- **overview / search / read / sources** (`:140-181`, `:190-238`, `:240-312`, `:314-365`): the L1–L4 progressive-load levels, each with `--budget N` in estimated tokens (defaults 1500/2000/4000, `-1` unlimited; over-budget content is truncated with a `rerun with --budget -1` note, `:360-362`). `read <id>#section`, `--toc`, `--section`, and `--editable` (whole entry file, never combined with section/toc/budget, `:254-256`). `sources` shows state per ref (`fresh|changed|missing|moved`) plus `--show`/`--diff` excerpts.
- **plan** (`internal/cli/commands_plan.go:13-52`): lists create/refresh/extend/extend-scope tasks with changed files; `--all` includes curated refreshes (never auto-executed). This is the briefs command agents consume before writing entries.
- **submit** (`internal/cli/commands_core.go:367-433`): one or more files or `-` (stdin, capped 4 MiB); `--by WHO` (default `agent`), `--curated`, `--force`, `--confirmed` (admit `basis: confirmed`), `--dry-run`, `--run ID`. Relative paths resolve against `-C`. On rejection it prints the result document (per-entry issues), then fails via `exitError{ExitFailure}` in JSON mode (`:428-431`).
- **delete / verify** (`:435-455`, `:457-489`): `delete` takes ids plus `--force` for curated entries; `verify` reports issues, `--strict` exits 5 on stale, exits 1 on errors (CI-friendly).
- **explain-path** (`internal/cli/commands_doctor.go:291-337`): per-path ALLOW/DENY verdict with the matched ignore rule (pattern, source, tier, base dir), git-tracked marker, and hard-limit flags; single path emits a bare object, multiple emit `{"paths":[...]}`.

## Generation commands (run / update)

`generate` and `update` share `runFlags` + `addRunFlags` (`internal/cli/commands_generate.go:32-72`): executor profiles (`--executor <profile|codex|agent:<name>|model>`, `--model`, `--reasoning-effort`), budgets (`--max-requests`, `--max-tokens`), task selection (`--only`, `--max-tasks`, `--concurrency` default 2), scheduling (`--strategy prefix-affinity|module-group|independent`, `--overview-first`, `--progressive-catalog`, `--catalog-depth`, `--replan-catalog`), caps (`--context-tokens`, `--max-read-lines`, `--max-tool-bytes`), and `--dry-run`/`--output`. `update` restricts actions to refresh+extend, plus create only with `--create` (`:80-91`); both funnel through `parseRun` → `runTasks` (`:93-109`, `:111-253`).

`runTasks` dispatches into `internal/generate` (`generate.Run`) with an `internal/observe` Bus+Monitor for live output: mode `auto` = TTY dashboard / plain when piped; `jsonl` streams events to stdout; progress lines otherwise go to stderr while the final report (and `--json`) goes to stdout (`:189-208`). Key error paths:
- `generate.ErrRunActive` → `busy` (exit 6) with a hint that rerunning resumes the interrupted run (`:227-230`).
- `rep.Stopped == "budget exhausted"`, `Failed>0`, or `Rejected>0` → exit 7 (`:242-251`).
- No executor configured **and** nothing to do: a plain `update` on a current project succeeds by probing a dry run; explicit `--executor/--model/--reasoning-effort` still validate and can fail (`:148-165`, `:209-216`).

Executor selection is `resolveProfileWithOverrides` (`:306-363`): named profile from user config → built-in `codex` recommendation → `agent:<name>` preset (`generate.AgentNames`) → legacy `model`; unresolvable selection is `no_executor` (exit 7) with a hint listing configured profiles and agent presets. `buildExecutor` (`:365-404`) produces either `generate.ModelExecutor` (Direct API, budget meter via `llm.NewMeter`) or `generate.AgentExecutor` (external coding CLI, with work-tree fingerprint guard so a run that mutates the tree fails as `executor_failed`).

`config` (`internal/cli/commands_generate.go:501-577`): `show` (default) / `path` / `init`; `init` refuses an existing file with `conflict`. Output shows default executor, named profiles, legacy model block (API key never printed — only `apiKeySet`), budget, and available agent presets.

## Run history & observation (read-only)

`runs` dispatches subcommands `list|show|watch` (`internal/cli/commands_runs.go:92-112`) against `internal/observe` history in the project's state dir:
- `runs list [--limit N]` prints a table: run id, status, op, executor, published/planned, cache-hit rate, duration; JSON emits `{active, runs:[meta]}` (`:114-164`).
- `runs show [latest|RUN_ID]` re-renders the run report plus per-worker request/cache/tool breakdowns and event-log diagnostics (corrupt lines, missing events, terminal-event check) (`:166-253`).
- `runs watch` tails a live run with `--output auto|plain|jsonl` (`--output json` is rejected, `--json` implies jsonl) and `--interval` 1–60000 ms (`:255-298`).
- `logs [--run ID] [--task ID] [--worker W] [--type PREFIX] [--follow] [--limit N]` filters redacted events; `--follow` (or `--json --follow`) switches the stream to JSONL, `--limit N` keeps only the last N of a window before following (`:300-373`).
- `progress` (`:516-539`) is a live progressive-catalog/generation snapshot.

## Hooks, skills, workspace, doctor

- **hooks** (`internal/cli/commands_hooks.go:36-91`): `install|uninstall|status [--mode lazy|auto] [--force]`. Needs a git repository, else `invalid_input` with a hint. Auto mode requires a `default_executor` in user config and spawns detached `rwiki update` runs after commits/merges/checkouts/rebases; lazy mode only records events to `hooks.Journal` (pending count surfaced in `status`/`hooks status`). Shared or foreign hooks directories produce `conflict` with `--force` or `rwiki hook <event>` alternatives (`:80-91`, `:96-136`). The installed hook runs the hidden `hook <event>` command (`cmdHookEvent`, `:161-228`), which must be fast, silent, and never fail the git operation.
- **skills** (`internal/cli/commands_skills.go:15-51`): `install|uninstall|status` of the RepoWiki skill for coding agents; `--agent auto|all|claude,codex,opencode,omp,cursor,agy,gemini`, `--project`, `--force`. Conflicts are reported inside the result document's `error` key with non-zero exit, not as thrown errors.
- **workspace** (`internal/cli/commands_workspace.go:23-94`): `init|add|remove|status|search` over a `.rwiki/workspace`-style file (`workspace.Workspace`); `init` scans N levels (default `--depth 2`) for git repos, errors `conflict` if already a workspace, and `--knowledge` also initialises a root-level project whose entries may cite any member.
- **doctor** (`internal/cli/commands_doctor.go:69-103`): emits a `check` list (area/status ok|warn|fail|info/detail/hint): version+arch, git availability, `RWIKI_HOME` writability, user-config/executor state; exit reflects findings.
- **export** (`internal/cli/commands_doctor.go:25-59`): `--to DIR` (required), `--format markdown|json`, `--force`; a non-empty target dir that is not a previous export is `conflict`.

## Pitfalls

- Flags are only parsed where a command calls `f.Parse`; a stray positional on `version` is a usage error, not ignored (`internal/cli/commands_core.go:491-499`).
- `--json=false` is not supported anywhere; `--json` after the command is accepted as a bare flag only.
- In `runs watch`, passing `--output json` is a usage error, and `--json` silently downgrades to jsonl streaming.
- `submit` in JSON mode returns the printed result document **and** exit code 1 on rejection — consumers must check the exit code, not the presence of JSON.
- Generation exit code 7 covers three distinct causes (`no_executor`, `executor_failed`, `budget_exhausted`); the run report's `Stopped` field and `runs show` distinguish them.

```mermaid
flowchart LR
  args["rwiki [--json] [-C DIR] <cmd>"] --> main["cli.Main\ninternal/cli/cli.go:89"]
  main --> core["core commands\ninit/status/overview/search/read/\nsources/plan/submit/delete/verify/\nexplain-path"]
  main --> gen["generate / update\ninternal/cli/commands_generate.go"]
  main --> obs["runs / progress / logs"]
  main --> hook["hooks / skills / workspace /\ndoctor / config / export"]
  core --> eng["internal/engine"]
  eng --> store["internal/store + knowledge"]
  gen --> g["internal/generate\nExecutor + observe.Bus"]
  g --> store
  obs --> o["internal/observe\nrun history, event logs"]
  hook --> h["internal/hooks\nJournal + git hooks"]
```

## Related Pages

- [System Architecture & Design Decisions](architecture)

<details>
<summary>Cited Source Files (31)</summary>

- [`cmd/rwiki/main.go:1-12`](https://github.com/edynasty/RepoWiki/blob/main/cmd/rwiki/main.go#L1-L12)
- [`docs/CLI.md:74-108`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L74-L108)
- [`internal/cli/commands_hooks.go:96-136`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L96-L136)
- [`internal/cli/commands_workspace.go:23-94`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L23-L94)
- [`internal/cli/cli.go:59-87`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L59-L87)
- [`internal/cli/cli.go:89-139`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L89-L139)
- [`internal/cli/cli.go:100-122`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L100-L122)
- [`internal/cli/cli.go:130-132`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L130-L132)
- [`internal/cli/cli.go:321-347`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L321-L347)
- [`internal/cli/cli.go:349-423`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L349-L423)
- [`internal/cli/commands_core.go:382-383`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L382-L383)
- [`internal/cli/cli.go:489`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L489)
- [`internal/cli/cli.go:170-178`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L170-L178)
- [`internal/cli/cli.go:427-449`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L427-L449)
- [`internal/cli/cli.go:225-263`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L225-L263)
- [`internal/cli/cli.go:170-223`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L170-L223)
- [`internal/cli/cli.go:168`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L168)
- [`internal/cli/commands_core.go:17-54`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L17-L54)
- [`internal/cli/commands_plan.go:54-64`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_plan.go#L54-L64)
- [`internal/cli/commands_hooks.go:139-156`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L139-L156)
- [`internal/cli/commands_plan.go:13-52`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_plan.go#L13-L52)
- [`internal/cli/commands_core.go:367-433`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L367-L433)
- [`internal/cli/commands_doctor.go:291-337`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L291-L337)
- [`internal/cli/commands_generate.go:32-72`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L32-L72)
- [`internal/cli/commands_generate.go:501-577`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L501-L577)
- [`internal/cli/commands_runs.go:92-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L92-L112)
- [`internal/cli/commands_hooks.go:36-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L36-L91)
- [`internal/cli/commands_skills.go:15-51`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L15-L51)
- [`internal/cli/commands_doctor.go:69-103`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L69-L103)
- [`internal/cli/commands_doctor.go:25-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L25-L59)
- [`internal/cli/commands_core.go:491-499`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L491-L499)

</details>
