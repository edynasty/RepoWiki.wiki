# CLI Command Surface and Contracts

> Defines the rwiki command dispatcher, global and per-command flag parsing, human/JSON/JSONL output framing, stable exit-code and error contracts, the 29 registered commands (including hidden hook and merge-driver entries), and embedded topic help. Read this before adding commands, changing flags, or scripting rwiki from agents and CI.

## Dispatcher and Invocation Flow

`Main(args, stdin, stdout, stderr)` in [`internal/cli/cli.go:94-143`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L94-L143) is the process entry point for `rwiki`. It binds an interrupt-canceling context, initializes `Env` (`Stdin`, `Stdout`, `Stderr`, `Dir`, `JSON`, `JSONL`, [`internal/cli/cli.go:38-47`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L38-L47)), consumes global flags before the command name, looks up the command in the `commands` slice registered in `init()` ([`internal/cli/cli.go:59-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L59-L91)), strips trailing `--json` via `extractBool`, invokes `c.run`, and routes any error through `report`.

```mermaid
flowchart LR
  Args["argv + Env"] --> Main["Main (global flags)"]
  Main --> Dispatch["commands[] (29 entries)"]
  Dispatch --> Extract["extractBool --json"]
  Extract --> Handler["cmd* handler"]
  Handler --> Parse["flags.Parse / selectOutput"]
  Parse --> Engine["engine.Open / project.Discover"]
  Parse --> Obs["openRunHistory (observe.NewWorktreeStore)"]
  Parse --> Help["cmdHelp -> skills.Reference"]
  Handler --> Out["output / writeOutput (JSON or JSONL)"]
  Handler --> Err["report (Exit* + SanitizeEvent)"]
```

With no command, `Main` prints the non-hidden command list via `printUsage` and returns `ExitOK` ([`internal/cli/cli.go:124-127`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L124-L127), [`internal/cli/cli.go:145-160`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L145-L160)). An unknown global flag or unknown command produces a `usageError` routed through `report`, preserving JSON error formatting when `--json` was already parsed ([`internal/cli/cli.go:118-142`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L118-L142)).

## Global Flags and Flag Parsing Rules

Global flags accepted before `<command>` ([`internal/cli/cli.go:100-123`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L100-L123)):

- `--json`: switches output to machine-readable JSON; also accepted after `<command>` as bare `--json` only (not `--json=false`) and stops at `--` via `extractBool` ([`internal/cli/cli.go:135`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L135), [`internal/cli/cli.go:470-482`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L470-L482)).
- `-C DIR`, `-C=DIR`, `--dir=DIR`: overrides `Env.Dir` for project discovery and relative file arguments such as `submit` inputs ([`internal/cli/cli.go:105-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L105-L113), [`internal/cli/commands_core.go:388-395`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L388-L395)). Missing `-C` value is a usage error.
- `-h`, `--help`: rewrites args to `help`.
- `--version`: rewrites args to `version`.

Per-command parsing uses the custom `flags` type (`Bool`, `String`, `Int`, `List`, [`internal/cli/cli.go:304-351`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L304-L351)) and `flags.Parse` ([`internal/cli/cli.go:353-427`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L353-L427)):

- Flags may appear anywhere among positional arguments.
- `--name value` and `--name=value` are equivalent; `strings.TrimLeft(a, "-")` strips leading dashes.
- Boolean flags accept `--flag` or `--flag=true|false` via `strconv.ParseBool`.
- List flags split on commas, trim whitespace, drop empty items, and may be repeated.
- `--` terminates flag parsing; standalone `-` is preserved as a positional argument (used by `submit` for stdin).
- `-h`/`--help` returns `helpError`, which `report` prints to stdout (or emits as `{"type":"help","text":...}` in JSONL mode) with exit code `0` ([`internal/cli/cli.go:175-182`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L175-L182), [`internal/cli/cli.go:488-513`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L488-L513)).
- Unknown flags, missing flag values, invalid integers, or out-of-bounds positional counts return `usageError` (exit `2`).

For commands supporting streaming output, `flags.outputMode` recovers `--output` even when `Parse` stops early on an error ([`internal/cli/cli.go:431-453`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L431-L453)), and `selectOutput` rejects invalid modes or conflicts between global `--json` and `--output plain|jsonl` before project discovery runs ([`internal/cli/cli.go:270-289`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L270-L289)). See `cli-interface/dispatch-flags-and-help` for deeper mechanics.

## Output Framing, Errors, and Exit Codes

Structured output is written by `writeOutput` and `outputResult` using `outputWriter`, which records the first write error and turns short writes into `io.ErrShortWrite` ([`internal/cli/cli.go:229-268`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L229-L268)). JSON mode emits a single two-space-indented document with HTML escaping disabled; JSONL mode emits unindented lines.

Exit codes are fixed constants in [`internal/cli/cli.go:25-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L25-L35):

| Code | Constant | Trigger in `report` / commands |
|---|---|---|
| `0` | `ExitOK` | success, `--help`, `version`, empty invocation |
| `1` | `ExitFailure` | unmapped engine errors (`invalid_input`, `invalid_entry`, `validation_failed`, `conflict`, `internal`), rejected `submit` in JSON mode, `verify` errors, failing `doctor` checks, write failures |
| `2` | `ExitUsage` | `usageError` (bad flags, unknown command, missing/extra args, `--json` framing conflict) |
| `3` | `ExitNotInitialized` | `engine.CodeNotInitialized` (default hint `run: rwiki init`) |
| `4` | `ExitNotFound` | `engine.CodeNotFound` |
| `5` | `ExitStale` | returned directly via `exitError{ExitStale}` by `verify --strict` ([`internal/cli/commands_core.go:484-488`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L484-L488)) |
| `6` | `ExitBusy` | `engine.CodeBusy` |
| `7` | `ExitExecutor` | `engine.CodeNoExecutor`, `engine.CodeExecutor`, `engine.CodeBudget`, or executor failure reports |

`report` ([`internal/cli/cli.go:174-227`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L174-L227)) sanitizes messages through `observe.SanitizeEvent` before printing:

- In JSON mode: writes `{"error": {"code": ..., "message": ..., "hint": ...}}` to stdout, plus `rwiki: <message>` (and optional `hint: ...`) to stderr.
- In JSONL mode: writes a redacted `observe.EventRunFailed` event (`schema_version`, `sequence: 1`, `status: "failed"`, `error_code`, `message`) to stdout, plus the stderr line.
- `exitError` suppresses extra error output when a command has already emitted its structured result (for example, `submit` rejections with `--json` at [`internal/cli/commands_core.go:428-431`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L428-L431) or `verify --strict` at [`internal/cli/commands_core.go:484-488`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L484-L488)).
- After streaming begins in `runs watch` or `logs --follow`, `observerOutputError` prints the sanitized error to stderr and returns `exitError{ExitFailure}` rather than injecting a synthetic failure frame into the stream ([`internal/cli/commands_runs.go:443-451`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L443-L451)).

## Command Surface

`init()` registers 29 commands ([`internal/cli/cli.go:59-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L59-L91)), grouped below by responsibility. Consult the linked child entries for full per-command flag contracts.

### Core Knowledge Lifecycle (`cli-interface/knowledge-lifecycle-commands`)

| Command | Summary and key contract |
|---|---|
| `init` | `[--language TAG] [--private]`; initializes at `p.Git.Top` when not inside an existing project ([`internal/cli/commands_core.go:17-54`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L17-L54)). |
| `status` | Knowledge freshness, uncommitted drift, plan summary, hooks summary, pending events, and next steps. |
| `overview` | L1 summary and kind-grouped catalog (`--budget N`). |
| `search` | L2 BM25 search (`<query>`, `--kind`, `--path`, `--limit`, `--budget`). |
| `read` | L3 entry/section reader (`<id>[#section]`, `--section`, `--toc`, `--budget`, `--no-drift`, `--editable`; `--editable` rejects section/`--toc`/`--budget`, [`internal/cli/commands_core.go:240-313`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L240-L313)). |
| `sources` | L4 evidence state, excerpts (`--show`), git diffs (`--diff`), and `--budget`. |
| `plan` | `[--all]`; deterministic missing, stale, and drifted task plan. |
| `submit` | `<file\|->...` (4 MiB stdin cap; `-C`-relative paths), `--by`, `--curated`, `--force`, `--confirmed`, `--dry-run`, `--run`; atomic batch validation ([`internal/cli/commands_core.go:368-434`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L368-L434)). |
| `delete` | `<id>... [--force]`; removes entries (curated entries require `--force`). |
| `verify` | `[<id>...] [--strict]`; integrity errors exit `1`, staleness exits `5` only with `--strict` ([`internal/cli/commands_core.go:458-490`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L458-L490)). |

### Generation, Monitoring, Config, and Diagnostics

See `cli-interface/generation-and-config-cli`, `cli-interface/runs-progress-and-logs`, and `cli-interface/ecosystem-and-diagnostics`.

| Command | Summary and key contract |
|---|---|
| `generate` | Runs planned tasks with `--executor`, `--model`, `--reasoning-effort`, `--max-requests`, `--max-tokens`, `--only`, `--max-tasks`, `--concurrency`, `--output auto\|plain\|json\|jsonl`, `--dry-run` ([`internal/cli/cli.go:70`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L70)). |
| `update` | Same execution surface as `generate` plus `--create` for missing planned entries ([`internal/cli/cli.go:71`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L71)). |
| `runs` | Read-only `list`, `show`, `watch [latest\|RUN_ID]`; opens `observe.NewWorktreeStore` via `openRunHistory` instead of `engine.Open` so no transaction recovery or state writes occur ([`internal/cli/commands_runs.go:75-116`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L75-L116), [`internal/cli/commands_runs.go:403-432`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L403-L432)). |
| `progress` | Read-only live progressive catalog/generation snapshot; `--json` attaches `catalog_order` when a catalog exists ([`internal/cli/commands_runs.go:517-559`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L517-L559)). |
| `logs` | Read-only redacted `events.jsonl` reader (`--run`, `--task`, `--worker`, `--type`, `--follow`; [`internal/cli/cli.go:74`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L74), [`docs/CLI.md:887-896`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L887-L896)). |
| `config` | `[show\|path\|init]` for per-user executor profiles, budgets, and agent CLIs ([`internal/cli/cli.go:83`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L83)). |
| `explain-path` | `<path>...`; evaluates ignore-policy tiers, hard limits, and matched rules ([`internal/cli/cli.go:84`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L84)). |
| `doctor` | Checks installation, git, state writability, config, executors, skills, project, store, verification, ignore rules, active runs, and hooks ([`internal/cli/cli.go:85`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L85)). |
| `version` | Prints `rwiki <Version>` or `{"version": ...}`; rejects stray args ([`internal/cli/commands_core.go:492-500`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L492-L500)). |
| `help` | `[command\|topic]`; see Embedded Help below ([`internal/cli/help.go:117-143`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/help.go#L117-L143)). |

### Git Integration, Sync, and Ecosystem Commands

See `cli-interface/git-hooks-sync-and-merge` and `cli-interface/ecosystem-and-diagnostics`.

| Command | Summary and key contract |
|---|---|
| `hooks` | `install\|uninstall\|status\|trigger` with `--mode lazy\|auto`, `--branches`, `--force` ([`internal/cli/commands_hooks.go:42-68`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L42-L68)). Uses `RWIKI_HOOK_ACTIVE`, `RWIKI_HOOK_DISABLE`, and `RWIKI_AUTO_DELAY` ([`internal/cli/commands_hooks.go:27-39`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L27-L39)). |
| `sync` | Subcommands `status`, `pull`, `push`, `test`, `config`, `migrate-check`, `history`, `preview`; omitting a subcommand (or passing flags directly) runs `cmdSyncOrchestrate` ([`internal/cli/commands_sync.go:20-45`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L20-L45), [`internal/cli/commands_sync.go:526-570`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L526-L570)). `preview` isolates writes via `StoreDirOverride` and `DisablePreviewOverlay` ([`internal/cli/commands_sync.go:460-490`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_sync.go#L460-L490)). |
| `git` | `setup-merge [--uninstall]` and `status` for `merge=rwiki` setup and conflict inspection ([`internal/cli/commands_merge.go:105-162`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_merge.go#L105-L162)). |
| `merge-resolve` | Auto-resolves AI-managed conflicts, queues force regeneration, or applies a manual resolution with `--apply-path P --file F` ([`internal/cli/commands_merge.go:41-103`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_merge.go#L41-L103)). |
| `skills` | `install\|uninstall\|status [--agent A] [--project]` ([`internal/cli/cli.go:80`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L80)). |
| `workspace` | `init\|add\|remove\|status\|search ...` for multi-repository workspaces ([`internal/cli/cli.go:81`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L81)). |
| `export` | `--to DIR [--format markdown\|json]` snapshot export ([`internal/cli/cli.go:82`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L82)). |

## Hidden Commands

Two entries set `hidden: true` so `printUsage` omits them, though `Main` still dispatches them directly ([`internal/cli/cli.go:79`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L79), [`internal/cli/cli.go:88`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L88), [`internal/cli/cli.go:145-156`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L145-L156)):

- `merge-driver <base> <ours> <theirs> <path>`: invoked by Git for `merge=rwiki`; delegates to `merge.RunMergeDriver` and maps non-zero results through `exitError` ([`internal/cli/commands_merge.go:17-39`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_merge.go#L17-L39)).
- `hook <event> [args]`: invoked by installed Git hooks; accepts `--mode` (advisory only—local Git config controls auto-updates) and `--project` flags, handles `auto-update` specially, honors `RWIKI_HOOK_DISABLE`, and swallows operational errors after best-effort logging so Git operations are not blocked ([`internal/cli/commands_hooks.go:255-335`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L255-L335)).

## Embedded Help and Topic Guides

`cmdHelp` ([`internal/cli/help.go:117-143`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/help.go#L117-L143)) serves three modes:

1. No arguments (or `-h`/`--help`): prints `printUsage` plus the topic list `entry`, `retrieval`, `evidence`, `maintenance`, `generation`.
2. Topic name: looks up `helpTopics` ([`internal/cli/help.go:11-21`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/help.go#L11-L21)) mapping `entry` → `entry-format`, `retrieval` → `retrieval`, `evidence` → `evidence`, `maintenance` → `maintenance`, `generation` → `generation`, and writes `skills.Reference(ref)` directly to stdout.
3. Command name: dispatches `c.run(ctx, env, []string{"--help"})`, causing `flags.helpErr` to combine the command's registry line, optional `commandDetails` prose, sorted flag help, and `--json` ([`internal/cli/cli.go:495-513`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L495-L513)).

## Stability Guarantees and Deliberate Omissions

- The `Exit*` constants (`0`–`7`), JSON error object keys (`code`, `message`, `hint`), and JSONL `EventRunFailed` framing form the stable CLI contract ([`internal/cli/cli.go:25-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L25-L35), [`internal/cli/cli.go:210-220`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L210-L220)).
- Read-only observability commands (`runs`, `progress`, `logs`) never call `engine.Open`, never trigger transaction recovery, and never invoke an executor ([`internal/cli/commands_runs.go:75-89`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L75-L89), [`internal/cli/commands_runs.go:517-531`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L517-L531)).
- RepoWiki intentionally omits standalone `diff` (handled by `sources --diff`), `lint` (handled by `verify --strict`), `import` (handled by batch `submit`), and any daemon/persistent-index command ([`docs/CLI.md:864-879`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L864-L879)).

## Related Pages

- [System Architecture & Design Decisions](architecture)
- [Dispatcher, Flags, Exit Codes, and Help](cli-interface--dispatch-flags-and-help)
- [Core Knowledge Lifecycle Commands](cli-interface--knowledge-lifecycle-commands)
- [Generation, Update, and Config Commands](cli-interface--generation-and-config-cli)
- [Run History, Progress, and Log Commands](cli-interface--runs-progress-and-logs)
- [Git Hooks, Sync, and Merge Commands](cli-interface--git-hooks-sync-and-merge)
- [Workspace, Skills, Export, and Diagnostics](cli-interface--ecosystem-and-diagnostics)
- [Knowledge Engine: Entries, Search & Freshness](knowledge-engine)
- [Generation, LLM Client, and Observability](generation-and-runtime)
- [Git Plumbing, Hooks, Sync, and Merge](git-sync-and-hooks)
- [Skills, Workspaces, and Publishing](skills-workspace-export)
