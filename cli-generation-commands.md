# Generation & Plan Command Flows

> Walks through rwiki generate / update / plan: how runFlags feed executor resolution (model vs agent profiles), token/request budgets via internal/llm, the JSONL progress stream, and exit codes including ExitExecutor on budget exhaustion. Read before changing run flags, executor precedence, or CLI exit-code semantics.

**Kind:** `workflow` · **Entry ID:** `cli-commands/cli-generation-commands` · **Tags:** `cli` `generate` `update` `plan` `executor` `budget` `jsonl` `exit-codes`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

`rwiki generate`, `rwiki update` and `rwiki plan` are the commands that turn the knowledge plan into published entries. `generate` runs every planned task, `update` only `refresh`/`extend` (plus `create` with `--create`), and `plan` is a deterministic read-only preview that calls no executor. All generation logic lives in `internal/generate`; this entry covers the CLI surface in `internal/cli` and the hand-offs into `internal/generate`, `internal/llm` and `internal/observe`.

## Command entry points

- `cmdGenerate` (`internal/cli/commands_generate.go:74-78`) and `cmdUpdate` (`internal/cli/commands_generate.go:80-91`) register the shared flag set via `addRunFlags` (`internal/cli/commands_generate.go:47-72`): `--executor`, `--model`, `--reasoning-effort`, `--max-requests`, `--max-tokens`, `--only`, `--max-tasks`, `--concurrency`, `--output auto|plain|json|jsonl`, `--strategy`, `--dry-run`, `--overview-first`, `--progressive-catalog`, `--catalog-depth`, `--replan-catalog`, `--context-tokens`, `--max-read-lines`, `--max-tool-bytes`. Parsed values land in `runFlags` (`internal/cli/commands_generate.go:32-45`); its zero value inherits all settings.
- Both funnel into `parseRun` (`internal/cli/commands_generate.go:93-109`), which picks the output mode, applies the per-command action filter (`update` restricts to `refresh`/`extend`, `internal/cli/commands_generate.go:84-90`), and calls `runTasks`.

## The run pipeline (runTasks)

Ordered steps in `runTasks` (`internal/cli/commands_generate.go:111-253`):

1. Open the engine and require an initialised project (`internal/cli/commands_generate.go:112-119`).
2. Load user config; build `generate.Options` from the flags; default concurrency to the config value, else 2 (`internal/cli/commands_generate.go:120-144`).
3. Unless `--dry-run`, build an executor via `buildExecutor` (`internal/cli/commands_generate.go:147-192`). Special case: if no executor is resolvable and no `--executor`/`--model`/`--reasoning-effort` was passed, a dry-run pass checks whether the plan is empty; "nothing to do" then succeeds without an executor, otherwise the `no_executor` error surfaces (`internal/cli/commands_generate.go:149-166`).
4. The executor's resolved limits are copied into the options (`o.ContextTokens`, `MaxReadLines`, `MaxToolBytes`, price route) via a type switch over `*generate.ModelExecutor` and `*generate.AgentExecutor` (`internal/cli/commands_generate.go:168-192`).
5. An `observe.Bus` plus `observe.Monitor` are wired to the executor's meter for live output; in `--output jsonl` the monitor writes to stdout, otherwise stderr (`internal/cli/commands_generate.go:193-208`).
6. On `--dry-run` with explicit overrides, `resolveProfileWithOverrides` still runs so unsupported parameters fail before any quota is spent (`internal/cli/commands_generate.go:209-216`).
7. A journal sequence is read, then `generate.Run` executes the plan (`internal/cli/commands_generate.go:217-218`).
8. The bus is drained; a `generate.ErrRunActive` becomes a `busy` engine error describing the active run (`internal/cli/commands_generate.go:227-230`).
9. On success, the run is recorded via `markRunComplete` (feeds `rwiki runs`), then `renderRunOutput` prints the report (`internal/cli/commands_generate.go:234-241`).

## Executor selection: model vs agent

`resolveProfileWithOverrides` (`internal/cli/commands_generate.go:300-363`) freezes the precedence: CLI flags (`--model`, `--reasoning-effort`) > env overrides (`RWIKI_LLM_*`, Direct API only, never applied to agent CLIs) > selected executor profile > global `default_executor`/legacy `model:` block > built-in `codex` recommendation or agent native default. `--executor` accepts named config profiles, `codex`, `agent:<name>` (presets in `generate.AgentNames`), or legacy `model`; unknown names fail with a `no_executor` engine error listing the known options (`internal/cli/commands_generate.go:306-322`). Negative `--context-tokens`/`--max-read-lines`/`--max-tool-bytes` are usage errors; agent-type profiles additionally pass `validateAgent` (`internal/cli/commands_generate.go:329-361`).

`buildExecutor` (`internal/cli/commands_generate.go:365-404`) then branches on profile type: `type: api` constructs `generate.NewModelExecutorFromProfile` with an `llm.NewMeter(budgetFrom(...))`; `type: agent` builds an agent spec via `generate.BuildAgentSpecE` and `generate.NewAgentExecutor` with the worktree fingerprint and API key env vars. Both get a shared `llm.Meter` attached, which is the hand-off into `internal/llm` metering.

## Token budgets

`budgetFrom` (`internal/cli/commands_generate.go:290-298`) resolves the effective budget with precedence: CLI flags (`--max-requests`, `--max-tokens`) > executor profile `budget` > global user-config `budget` > built-in defaults (`defaultMaxRequests = 300`, `defaultMaxTokens = 3_000_000`, `internal/cli/commands_generate.go:24-28`). Semantics differ by executor type (documented in `docs/CLI.md:439-504`): for the Direct API the token cap is locally enforced (pre-reservation, `tokenBudgetEnforced: true`); for external agent CLIs it is only checked between tasks, never mid-task, and `tokenBudgetExhaustion` is reported as `false` with a `budgetNote`. `--max-tokens -1` and `--max-requests -1` mean unlimited.

## JSONL progress stream and report rendering

- `renderRunOutput` (`internal/cli/commands_generate.go:255-288`): with `env.JSONL` the command emits a terminal frame after the monitor stream — a `run.completed` event (statuses `noop`, `dry_run`, `complete`, `incomplete`) or a `run.evidence` receipt carrying `generate.Report.Evidence`; with `env.JSON` it writes the whole `generate.Report`; otherwise plain `renderRun`.
- `renderRun` (`internal/cli/commands_generate.go:406-499`) prints the one-line summary (`planned | published, unchanged, rejected, failed, skipped`), requested/observed model and reasoning effort, coverage percentages, the token-usage line selected by `llm.Stats.TokenMetering` (`exact`/`estimated`/`observed`/`unmeasured`), cache/cost lines, `budget note`, run-evidence completeness, per-task failure/rejection reasons, `stopped:` status, and a resume hint when tasks remain.
- During the run, live events come from the `observe.Monitor` subscription (`internal/cli/commands_generate.go:193-208`); `rwiki runs watch` and `rwiki logs --follow` re-stream the persisted `events.jsonl` later (`internal/cli/cli.go:73-75`, `docs/CLI.md:883-893`).

## Exit codes

At the end of `runTasks` (`internal/cli/commands_generate.go:242-252`): dry run → 0; `rep.Stopped == "budget exhausted"` → `exitError{ExitExecutor}`; `rep.Stopped == "interrupted"` → `ExitFailure`; any `failed > 0 || rejected > 0` → `ExitExecutor`. The constants live in `internal/cli/cli.go:27-34` (`ExitOK = 0`, `ExitFailure = 1`, `ExitUsage = 2`, `ExitExecutor = 7`). Engine error codes map to exit codes as documented in `docs/CLI.md:78-93`: `busy` → 6 (another generate/update holds the run lock), `no_executor`/`executor_failed`/`budget_exhausted` → 7. A drained-output failure after a successful run returns `ExitFailure` with a stderr note (`internal/cli/commands_generate.go:235-238`).

## The plan preview command

`cmdPlan` (`internal/cli/commands_plan.go:13-52`) opens the engine and calls `eng.Plan(ctx, *all)` — no executor, no model, fully deterministic. It prints the task count, module coverage percentage, and a numbered list of tasks with their `Action` (create/refresh/extend/…), stale paths or scope globs. `--all` adds `refresh` tasks for curated entries, which are never executed automatically by `generate`/`update` (`internal/cli/commands_plan.go:15`). The hint line points to `rwiki plan --json` and to writing entries and `rwiki submit`-ting them (the submit flow in `cmdSubmit`, `internal/cli/commands_core.go:367-430`) as the human/agent alternative to running `generate`. The same plan is embedded in `rwiki status` via `addStatusExtras` (`internal/cli/commands_plan.go:54-64`).

## Flow overview

```mermaid
flowchart LR
  G[cmdGenerate / cmdUpdate] --> P[parseRun / runFlags]
  P --> R[runTasks]
  P2[cmdPlan --all] --> E[engine.Plan preview, no executor]
  R --> X[buildExecutor]
  X --> Y[resolveProfileWithOverrides]
  X --> M1[generate.ModelExecutor, type api]
  X --> M2[generate.AgentExecutor, type agent]
  M1 --> LL[internal/llm Meter + budgetFrom]
  M2 --> LL
  R --> O[observe.Bus + Monitor jsonl]
  R --> RUN[generate.Run Options]
  RUN --> OUT[renderRunOutput / renderRun]
  OUT --> EC[exit codes: 0, 1, 7]
```

## Pitfalls

- `--dry-run` with explicit `--executor`/`--model`/`--reasoning-effort` still validates the profile (`internal/cli/commands_generate.go:209-216`); removing that check reintroduces silent quota-wasting failures.
- Agent CLIs never leak `RWIKI_LLM_*` env overrides or `--model` overrides (frozen precedence, `internal/cli/commands_generate.go:300-328`); the report's `observedModel` is only what the CLI/API reported, never inferred.
- The empty-plan no-executor escape (`internal/cli/commands_generate.go:149-166`) means `update` can exit 0 without any executor configured; `generate` with planned creation still requires one.
- JSONL consumers must read the terminal frame plus `stopped`/`failed`/`pending` fields, not only the `error` object: executor runtime failures are folded into the report, and exit 7 signals budget exhaustion even when most tasks published (`docs/CLI.md:506-519`).

<details>
<summary>Cited Source Files (39)</summary>

- [`internal/cli/commands_generate.go:24-45`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L24-L45)
- [`internal/cli/commands_generate.go:74-78`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L74-L78)
- [`internal/cli/commands_generate.go:80-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L80-L91)
- [`internal/cli/commands_generate.go:47-72`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L47-L72)
- [`internal/cli/commands_generate.go:32-45`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L32-L45)
- [`internal/cli/commands_generate.go:93-109`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L93-L109)
- [`internal/cli/commands_generate.go:84-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L84-L90)
- [`internal/cli/commands_generate.go:111-253`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L111-L253)
- [`internal/cli/commands_generate.go:112-119`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L112-L119)
- [`internal/cli/commands_generate.go:120-144`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L120-L144)
- [`internal/cli/commands_generate.go:147-192`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L147-L192)
- [`internal/cli/commands_generate.go:149-166`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L149-L166)
- [`internal/cli/commands_generate.go:168-192`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L168-L192)
- [`internal/cli/commands_generate.go:193-208`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L193-L208)
- [`internal/cli/commands_generate.go:209-216`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L209-L216)
- [`internal/cli/commands_generate.go:217-218`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L217-L218)
- [`internal/cli/commands_generate.go:227-230`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L227-L230)
- [`internal/cli/commands_generate.go:234-241`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L234-L241)
- [`internal/cli/commands_generate.go:300-363`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L300-L363)
- [`internal/cli/commands_generate.go:306-322`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L306-L322)
- [`internal/cli/commands_generate.go:329-361`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L329-L361)
- [`internal/cli/commands_generate.go:365-404`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L365-L404)
- [`internal/cli/commands_generate.go:290-298`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L290-L298)
- [`internal/cli/commands_generate.go:24-28`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L24-L28)
- [`docs/CLI.md:439-504`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L439-L504)
- [`internal/cli/commands_generate.go:255-288`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L255-L288)
- [`internal/cli/commands_generate.go:406-499`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L406-L499)
- [`internal/cli/cli.go:73-75`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L73-L75)
- [`docs/CLI.md:883-893`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L883-L893)
- [`internal/cli/commands_generate.go:242-252`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L242-L252)
- [`internal/cli/cli.go:27-34`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L27-L34)
- [`docs/CLI.md:78-93`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L78-L93)
- [`internal/cli/commands_generate.go:235-238`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L235-L238)
- [`internal/cli/commands_plan.go:13-52`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_plan.go#L13-L52)
- [`internal/cli/commands_plan.go:15`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_plan.go#L15)
- [`internal/cli/commands_core.go:367-430`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L367-L430)
- [`internal/cli/commands_plan.go:54-64`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_plan.go#L54-L64)
- [`internal/cli/commands_generate.go:300-328`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L300-L328)
- [`docs/CLI.md:506-519`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L506-L519)

</details>
