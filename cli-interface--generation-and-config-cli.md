# Generation, Update, and Config Commands

> Documents the rwiki generate, update, and config commands, including shared runFlags, parseRun output-framing rules, 5-level executor override precedence, budget defaults, user-config validation, runTasks orchestration with noop/dry-run/busy/post-run handling, JSONL terminal event framing, exit codes, and atomic config initialization. Read this before modifying generation flags, executor resolution, run exit codes, or user configuration output.

## Execution Flow

`cmdGenerate` and `cmdUpdate` share `addRunFlags`, `parseRun`, and `runTasks` ([`internal/cli/commands_generate.go:88-124`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L88-L124)). `cmdGenerate` leaves `actions` as `nil` to run all planned actions; `cmdUpdate` enables `plan.ActionRefresh` and `plan.ActionExtend`, and adds `plan.ActionCreate` when either `--create` or `--evolve-catalog` is set. Background auto-updates call `buildExecutor` directly with a zero-value `runFlags{}` ([`internal/cli/commands_hooks.go:696-756`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L696-L756)).

```mermaid
flowchart TD
  Cmd["cmdGenerate / cmdUpdate"] --> Parse["parseRun: f.Parse + f.outputMode + selectOutput"]
  Parse --> Setup["runTasks: openEngine + loadUserConfig + validate strategy/prompt"]
  Setup --> Mode{"DryRun?"}
  Mode -- "no" --> Build["buildExecutor: resolveProfileWithOverrides + budgetFrom"]
  Build -- "no_executor + empty overrides + 0 tasks" --> Noop["renderRunOutput (noop)"]
  Build -- "executor" --> Obs["observe.Bus + observe.Monitor"]
  Mode -- "yes, overrides set" --> Val["resolveProfileWithOverrides (no PATH check)"]
  Obs --> Run["generate.Run"]
  Val --> Run
  Run --> Drain["bus.Close + mon.Close"]
  Drain --> Post["ErrRunActive->CodeBusy; RemoveForceRegenerate; RefreshManifest; markRunComplete"]
  Post --> Out["renderRunOutput: EventRunCompleted / EventRunEvidence / JSON / plain"]
```

For general command dispatch, global flags, and the `Exit*` contract, see `cli-interface`.

## Shared Run Flags and Prompt Caps

`addRunFlags` registers the shared `runFlags` surface ([`internal/cli/commands_generate.go:26-86`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L26-L86)):

- Executor overrides: `--executor`, `--model`, `--reasoning-effort`.
- Budgets and scheduling: `--max-requests`, `--max-tokens` (`-1` means unlimited), `--only` (comma-separated task IDs), `--max-tasks`, `--concurrency` (falls back to `cfg.Concurrency`, then `2`), `--strategy` (`prefix-affinity`, `module-group`, or `independent`), `--overview-first`, `--dry-run`, `--output` (`auto`, `plain`, `json`, or `jsonl`).
- Progressive catalog flags: `--progressive-catalog`, `--catalog-depth` (default `3`), `--replan-catalog`, `--evolve-catalog`, `--no-evolve-catalog`.
- Context and tool caps: `--context-tokens`, `--max-read-lines`, `--max-tool-bytes` (negatives fail with `usageError`; `0` inherits profile/executor defaults).
- Operator instructions: `--prompt` and `--prompt-file`, resolved by `resolveCustomPrompt` ([`internal/cli/commands_generate.go:740-767`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L740-L767)), which forbids setting both, rejects directories, trims whitespace, and enforces `maxCustomPromptBytes` (`16 << 10`, 16 KiB).

## Parse-Time Output Framing

`parseRun` parses arguments, calls `f.outputMode(args, rf.outputMode, parseErr)` and `selectOutput` before returning `parseErr` ([`internal/cli/commands_generate.go:108-124`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L108-L124)). When `Parse` stops early on a usage error, `(*flags).outputMode` still scans `args` up to `--` (skipping values of known string, int, and list flags) to recover `--output` ([`internal/cli/cli.go:431-453`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L431-L453)). `selectOutput` validates the mode, sets `env.JSONL` when `--output jsonl` is selected, and rejects conflicts between global `--json` and `--output plain|jsonl` before project discovery or config loading runs ([`internal/cli/cli.go:270-289`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L270-L289)).

## User Config Validation, Precedence, and Budgets

`loadUserConfig` wraps `userconfig.Load` errors with `invalidUserConfig` (`engine.CodeInvalidInput`, hinting `rwiki config path`) and validates runtime rules before any run or diagnostic starts ([`internal/cli/user_config.go:12-66`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/user_config.go#L12-L66)):

- Validates every `ExecutorAgent` entry in `cfg.Executors` via `validateAgent`.
- Validates `cfg.EffectiveDefault()`: agent defaults go through `validateAgent`; API defaults must satisfy `ModelConfigured()` (`base_url` and `model`).
- `validateAgent` calls `generate.BuildAgentSpecE` and, when `profile.Preset == "codex"`, restricts trimmed `profile.ReasoningEffort` to `""`, `"none"`, `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`, or `"max"`.

`resolveProfileWithOverrides` enforces the 5-level override precedence ([`internal/cli/commands_generate.go:348-411`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L348-L411)):

1. CLI flags (`--model`, `--reasoning-effort`).
2. Applicable environment overrides (`RWIKI_LLM_*` for Direct API only; never applied to agent CLIs).
3. Selected executor profile.
4. Global `default_executor` or legacy `model:` block.
5. Built-in recommended `codex` default or agent CLI native default.

`ResolveExecutor` errors return `usageError` with configured profile and preset hints; missing selection (`!ok`) returns `engine.CodeNoExecutor`. Positive `--context-tokens`, `--max-read-lines`, and `--max-tool-bytes` override profile values, followed by `ValidateModelOptions()` and (for `ExecutorAgent`) `validateAgent`—mapping `"unknown agent preset"` errors to `engine.CodeNoExecutor` and other failures to `usageError`.

`budgetFrom` resolves limits through `userconfig.ResolveBudget` in order: CLI flags, executor profile budget, global `cfg.Budget`, and defaults ([`internal/cli/commands_generate.go:26-30`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L26-L30), [`internal/cli/commands_generate.go:330-346`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L330-L346)). Default `max_requests` is `defaultMaxRequests` (`300`). Default `max_tokens` is `defaultMaxTokens` (`3_000_000`) for Direct API executors, but `0` for `ExecutorAgent` so cumulative multi-turn cached prompt counts from external CLIs are not capped unless `max_tokens` is explicitly set.

`buildExecutor` instantiates the meter and executor ([`internal/cli/commands_generate.go:413-452`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L413-L452)):

- `ExecutorAPI`: builds a `generate.ModelExecutor` via `generate.NewModelExecutorFromProfile` with a store-reader closure for `eng.Store.Read`.
- `ExecutorAgent`: builds a spec via `generate.BuildAgentSpecE` (spec errors become `usageError`) and creates a `generate.AgentExecutor` with `generate.WorkTreeFingerprint(eng)` and `cfg.AllAPIKeyEnvs()...`, recording `PriceRoute` as `"agent:" + resolved.Name` and `Subscription` when `BillingMode == "subscription"`.

## `runTasks` Orchestration and Exit Codes

`runTasks` executes in this sequence ([`internal/cli/commands_generate.go:126-293`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L126-L293)):

1. Opens and requires the project engine, loads user config, lowercases/trims and checks `--strategy`, and calls `resolveCustomPrompt`.
2. For `op == "update"` with empty `--only`, loads `forceIDs` via `merge.ForceRegenerateIDs(eng.P.StateDir())` (`git-sync-and-hooks/merge-driver-and-conflicts`).
3. Applies concurrency fallback (`rf.concurrency == 0` -> `cfg.Concurrency`; `<= 0` -> `2`).
4. When `!o.DryRun`, calls `buildExecutor`. If it fails with `engine.CodeNoExecutor` while `--executor`, `--model`, `--reasoning-effort`, and `cfg.EffectiveDefault()` are all empty, runs a dry-run probe; when zero tasks are planned, clears `DryRun` and renders a noop success so an up-to-date `rwiki update` does not fail.
5. Copies `PriceRoute`, `Subscription` (agents), and unset `ContextTokens`/`MaxReadLines`/`MaxToolBytes` from the built executor, then attaches `observe.Bus` (labeled via `observe.SafeExecutorLabel`) and `observe.Monitor` (writing to `env.Stderr`, or `env.Stdout` in `jsonl` mode) with a `generate.EstimateRunCost` callback.
6. When `o.DryRun` is true and any of `--executor`, `--model`, or `--reasoning-effort` is set, calls `resolveProfileWithOverrides` without checking `PATH`, catching unsupported overrides before quota is spent.
7. Captures `seq := hooks.Journal{Dir: eng.P.StateDir()}.LastSeq()`, runs `generate.Run(ctx, eng, o)`, then closes `bus` and `mon`; a false `bus.Close()` records `"live output did not drain"` as `outputErr`.
8. Maps `generate.ErrRunActive` to `engine.CodeBusy` (`ExitBusy`) with `observe.NewWorktreeStore(...).ActiveDescription()`.
9. For non-dry-run reports with `Published > 0 || Unchanged > 0`, removes `StatusPublished`/`StatusUnchanged` IDs via `merge.RemoveForceRegenerate` (error ignored); when `Published > 0`, calls `wikisync.RefreshManifest` (error ignored; `git-sync-and-hooks/wiki-sync-and-manifest`).
10. Calls `markRunComplete` ([`internal/cli/commands_hooks.go:830-858`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L830-L858)), which calls `hooks.Journal.MarkUpdated(seq, headOf(ctx, eng), op)` only when `!rep.DryRun`, `Failed == 0`, `Rejected == 0`, `Stopped == ""`, `len(rf.only) == 0`, and `rf.maxTasks == 0`.
11. If `outputErr != nil`, logs to stderr and returns `exitError{ExitFailure}`. Otherwise calls `renderRunOutput` and returns ([`internal/cli/cli.go:25-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L25-L35)):
    - `rep.DryRun` -> `ExitOK` (`0`)
    - `rep.Stopped == "budget exhausted"` or `rep.Failed > 0 || rep.Rejected > 0` -> `ExitExecutor` (`7`)
    - `rep.Stopped == "interrupted"` -> `ExitFailure` (`1`)

## Run Output Framing

`renderRunOutput` dispatches by output mode ([`internal/cli/commands_generate.go:295-328`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L295-L328)):

- `env.JSONL`: emits one terminal `observe.Event` at `Sequence: rep.TerminalSequence + 1`. When `rep.TerminalSequence == 0`, it emits `observe.EventRunCompleted` with `status: "noop"` (plus `meta.planned`) or, for dry runs, `status: "dry_run"` with `ev.Plan`. Otherwise it emits `observe.EventRunEvidence` with `status: "complete"`, downgraded to `"incomplete"` if `rep.Evidence.Events != "complete" || rep.Evidence.RecordsError != ""`.
- `env.JSON`: writes the full `generate.Report` via `writeOutput`.
- Plain/auto: writes via `outputWriter` into `renderRun` and routes write errors through `observerOutputError`.

`renderRun` prints dry-run task lists or `"Nothing to do: knowledge is up to date with the plan."` for empty runs, otherwise emits run summary, optional requested/observed model line, optional coverage line, and metering-specific usage wording for `MeteringUnmeasured`, `MeteringObserved`, `MeteringEstimated`, or default ([`internal/cli/commands_generate.go:454-517`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L454-L517)). It then delegates to `renderCacheAndCostLines`, prints optional budget notes and `observe.SafeLabel`-sanitized degraded evidence warnings, lists failed/rejected tasks with `error`-severity issues, prints `stopped:` if set, and appends a resume hint when work remains ([`internal/cli/commands_generate.go:518-547`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L518-L547)).

## Config Subcommands and Views

`cmdConfig` accepts zero or one positional argument: `show` (default), `path`, or `init`; any other value returns `usageError` ([`internal/cli/commands_generate.go:549-625`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L549-L625)):

- `path`: resolves `userconfig.Path()` (wrapped with `invalidUserConfig` on error) and prints the path or `{"path": path}`.
- `init`: returns `engine.CodeConflict` if the file already exists, creates parent directories with `0o755`, and writes `userconfig.Example` atomically with mode `0o600` via `atomicfs.WriteFile`.
- `show`: runs `loadUserConfig()`, emits JSON keys (`path`, `defaultExecutor`, `executor`, `executors`, `model`, `budget`, `concurrency`, `agents`) via `output` (which uses `writeJSON` and ignores encode errors; [`internal/cli/cli.go:291-305`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L291-L305)), and never exposes raw API keys—only `apiKeyFrom` and `apiKeySet`. Human output formats limits with `limitText` (`<0` -> `"unlimited"`, `>0` -> value, `0` -> `"<def> (default)"`) and keys with `keyState` ([`internal/cli/commands_generate.go:711-738`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L711-L738)).

`executorViews` formats each profile from `cfg.ExecutorNames()` ([`internal/cli/commands_generate.go:627-686`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L627-L686)): API rows include `protocol` (`EffectiveProtocol()`), `baseURL`, `model`, `reasoningEffort`, `apiKeyFrom`, `apiKeySet`, and `summary`; agent rows resolve `generate.BuildAgentSpecE`, check `filepath.Base(spec.Command[0])` via `lookPath` (`exec.LookPath`), and set `available` to `"on PATH"`, `"missing"`, `"invalid"`, or `"unknown"` (labeling empty `model` with a preset and no custom command as `"(native CLI default)"`).

`agentView` lists `generate.AgentNames` followed by custom `cfg.Agents` keys absent from `generate.Presets` (in Go map order), resolving each with `generate.ResolveAgent` and reporting `name`, `available` (`"invalid"`, `"missing"`, or `"on PATH"`), and `command` ([`internal/cli/commands_generate.go:688-709`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L688-L709)).

## Related Pages

- [CLI Command Surface and Contracts](cli-interface)
- [Generation, LLM Client, and Observability](generation-and-runtime)
- [Executor Configuration and Budgets](generation-and-runtime--executor-config-and-budgets)
- [Task Orchestration and Executors](generation-and-runtime--generation-orchestration)
- [Observability Bus, Events, and Logs](generation-and-runtime--observability-and-run-logs)
- [Managed Git Hooks and Event Journal](git-sync-and-hooks--git-hooks-and-event-journal)
- [Merge Driver and Conflict Resolution](git-sync-and-hooks--merge-driver-and-conflicts)
- [Wiki Sync, Config, and Manifests](git-sync-and-hooks--wiki-sync-and-manifest)
