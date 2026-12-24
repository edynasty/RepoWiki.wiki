# CLI Contracts: Flags, Output & Exit Codes

> The cross-cutting contract every CLI command chapter points back to: the exit-code table 0-7 defined in cli.go and pinned by docs/CLI.md, global flags (--json, -C) and the shared Env struct, the flags-anywhere parser, JSON/JSONL output-mode selection, user-config validation, and the shared token-budget flags of generate/update. Read before changing any command's flags, output format, error codes, or run budgets.

## Decision

The CLI treats its exit codes, machine-readable output framing, and flag
parsing rules as a stable contract for scripting agents. The full code
table (0-7) and the error-code table are defined once as `Exit*` constants in
`internal/cli/cli.go` and pinned by the contract document
[`docs/CLI.md:74-93`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L74-L93); [`docs/CLI.md:1-93`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L1-L93) also pins the global-flag and
flag-parsing rules. Changing any of these without updating the table and
`report` breaks agents that script on codes.

## Context

[`cmd/rwiki/main.go:1-12`](https://github.com/edynasty/RepoWiki/blob/main/cmd/rwiki/main.go#L1-L12) is a two-line entry: `os.Exit(cli.Main(os.Args[1:], os.Stdin, os.Stdout, os.Stderr))`. `Main`
([`internal/cli/cli.go:93-143`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L93-L143)) builds one `Env` ([`internal/cli/cli.go:38-47`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L38-L47))
holding the three streams, `Dir` (working directory, `-C` overrides it), and
`JSON`/`JSONL` output-mode booleans. Global flags (`--json`, `-C DIR`,
`-C=DIR`, `--dir=DIR`, `-h`, `--version`) are consumed only **before** the
command name; everything else is dispatched through the `commands` table
([`internal/cli/cli.go:59-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L59-L91)), 27 visible commands plus the hidden
`merge-driver` and `hook`.
`--json` is additionally accepted anywhere after the command via
`extractBool` ([`internal/cli/cli.go:135`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L135)); `--json=false` is not supported.
Each `command` entry carries its `args` synopsis string, which is what
`rwiki help` and `f.helpErr()` print ([`internal/cli/cli.go:495-513`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L495-L513)).

## The exit-code table

```
0 ExitOK  1 ExitFailure  2 ExitUsage  3 ExitNotInitialized
4 ExitNotFound  5 ExitStale  6 ExitBusy  7 ExitExecutor
```
([`internal/cli/cli.go:25-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L25-L35)). `report`
([`internal/cli/cli.go:161-227`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L161-L227)) is the single place that maps errors to
codes: `usage` errors → 2; engine codes `not_initialized` → 3,
`not_found` → 4, `busy` → 6, and `no_executor`/`executor_failed`/
`budget_exhausted` → 7 ([`internal/cli/cli.go:198-210`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L198-L210)); every other engine
code → 1. Commands can override via `exitError{code}` (plain exit with no
message, used e.g. by `verify --strict` for 5/`ExitStale` and by
`renderRunOutput` for run results). `helpError` always exits 0.

In JSON mode, errors print one document on stdout —
`{"error": {"code", "message", "hint"}}` ([`internal/cli/cli.go:216-219`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L216-L219)) —
while the human message and hint still go to stderr. In JSONL mode the
failure is a single `run_failed` event
([`internal/cli/cli.go:212-215`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L212-L215)). [`docs/CLI.md:44-72`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L44-L72) documents the same
conventions and the stable error-code set.

## Output-mode framing

`selectOutput` ([`internal/cli/cli.go:269-289`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L269-L289)) fixes framing **before**
project discovery or executor resolution: `--output` accepts
`auto|plain|json|jsonl`, and an explicit mode plus global `--json` must
agree or it is a usage error, so stdout never mixes document and stream
formats. JSON output is two-space indented, HTML-escaping off
(`writeJSON`); JSONL keeps per-line escaping. `outputWriter`
([`internal/cli/cli.go:251-267`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L251-L267)) captures the first write failure (including
short writes) from human renderers so broken pipes surface as `ExitFailure`.
On a usage error, `flags.outputMode` ([`internal/cli/cli.go:429-453`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L429-L453)) rescans
the raw arguments for `--output` so the requested framing is honored even
when `Parse` stopped early.

## Flag parsing rules

The custom `flags` parser ([`internal/cli/cli.go:307-427`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L307-L427)) accepts flags
anywhere among positionals: `--name value` ≡ `--name=value`; booleans
accept `--flag` or `--flag=false`; list flags (`List`, comma-split) may be
repeated; `--` ends flag parsing and the rest is positional; a lone `-` is
positional (used by `submit` for stdin); unknown flags, missing values, and
positional count bounds (`posMin`/`posMax`) are usage errors (exit 2)
([`internal/cli/cli.go:353-427`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L353-L427)).

## User-config flag loading

`loadUserConfig` ([`internal/cli/user_config.go:12-51`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/user_config.go#L12-L51)) validates the user
configuration **before** any model/agent starts, so `config show`,
`doctor`, Auto, and manual execution agree: executor presets are checked via
`validateAgent` ([`internal/cli/user_config.go:53-66`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/user_config.go#L53-L66), including codex's
closed `reasoning_effort` value set) and the effective default executor is
resolved and checked (API executors need `base_url` + `model`). All
failures are `invalid_input` engine errors with a `rwiki config path`
hint — exit 1, never a silent fallback.

## Shared token-budget flags

`addRunFlags` ([`internal/cli/commands_generate.go:55-86`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L55-L86), populating
`runFlags` at [`internal/cli/commands_generate.go:34-51`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L34-L51)) is the single
registration of the run flags shared by `generate` (`cmdGenerate`,
[`internal/cli/commands_generate.go:88-92`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L88-L92)) and `update` (`cmdUpdate`,
[`internal/cli/commands_generate.go:94-106`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L94-L106), which adds `--create` and also
enables `plan.ActionCreate` when `--evolve-catalog` is set):
`--executor`, `--model`, `--reasoning-effort`, `--max-requests`,
`--max-tokens`, `--only`, `--max-tasks`, `--concurrency` (falls back to
`cfg.Concurrency` or `2` when `<= 0` in `runTasks` at
[`internal/cli/commands_generate.go:150-218`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L150-L218)), `--output` (default `"auto"`),
`--strategy`, `--dry-run`, catalog flags (`--overview-first`,
`--progressive-catalog`, `--catalog-depth` default `3`, `--replan-catalog`,
`--evolve-catalog`, `--no-evolve-catalog`),
context/tool caps (`--context-tokens`, `--max-read-lines`, `--max-tool-bytes`),
and operator prompt flags (`--prompt`, `--prompt-file`).

In `resolveProfileWithOverrides` ([`internal/cli/commands_generate.go:354-411`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L354-L411)),
negative `--context-tokens`, `--max-read-lines`, or `--max-tool-bytes` values
fail as usage errors (exit 2), while positive values override the resolved
profile fields before `ValidateModelOptions()`; `buildExecutor`
([`internal/cli/commands_generate.go:413-452`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L413-L452)) forwards them to the executor,
and `runTasks` ([`internal/cli/commands_generate.go:150-218`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L150-L218)) inherits the
executor's values whenever those CLI flags are `<= 0` (on `--dry-run`,
`resolveProfileWithOverrides` runs only if `--executor`, `--model`, or
`--reasoning-effort` is set, [`internal/cli/commands_generate.go:235-242`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L235-L242)).
When running `update` without `--only`, `runTasks` loads
`merge.ForceRegenerateIDs` from the state directory into
`generate.Options.ForceIDs` ([`internal/cli/commands_generate.go:150-164`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L150-L164)); on
non-dry runs it clears published and unchanged task IDs via
`merge.RemoveForceRegenerate` and, when `rep.Published > 0`, calls
`wikisync.RefreshManifest`, ignoring errors from both
([`internal/cli/commands_generate.go:260-273`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L260-L273)).
`resolveCustomPrompt` ([`internal/cli/commands_generate.go:740-767`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L740-L767)) enforces
mutually exclusive `--prompt` and `--prompt-file`, rejects directories and
prompts exceeding `maxCustomPromptBytes` (`16 << 10`,
[`internal/cli/commands_generate.go:53`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L53)) as usage errors (exit 2), and
surfaces stat/read errors as exit 1.

Budget precedence is fixed in `budgetFrom`
([`internal/cli/commands_generate.go:330-346`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L330-L346), called by `buildExecutor` with
`resolved.Profile.Type` at [`internal/cli/commands_generate.go:413-452`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L413-L452)): CLI
flags (`--max-requests`, `--max-tokens`) > per-executor config budget > global
config budget > built-in defaults (`defaultMaxRequests` = 300, and
`defaultMaxTokens` = 3,000,000 for Direct API executors,
[`internal/cli/commands_generate.go:27-30`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L27-L30); for `userconfig.ExecutorAgent`,
`budgetFrom` sets the built-in token default `defTokens` to `0` so the 3M
Direct-API token cap is not imposed unless `max_tokens` is explicitly
configured, leaving `defaultMaxRequests` = 300 invocations to bound runs).
Executor resolution follows the 5-tier precedence in
`resolveProfileWithOverrides` ([`internal/cli/commands_generate.go:348-353`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L348-L353),
[`internal/cli/commands_generate.go:354-411`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L354-L411)): CLI flags > `RWIKI_LLM_*` env
overrides (Direct API only) > selected executor profile > global
`default_executor` or legacy `model:` block > built-in `'codex'` or agent CLI
native default.

## Consequences / pitfalls

- Adding an exit code requires: a new `Exit*` constant, a `report` mapping
  or command-level `exitError`, a row in [`docs/CLI.md:78-87`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L78-L87), and a stable
  error code in [`docs/CLI.md:95-109`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L95-L109) if it carries one.
- Commands that print a result document then fail (e.g. `verify --strict`)
  must return an `exitError` so stdout carries only that document
  ([`internal/cli/cli.go:183-186`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L183-L186)).
- `help` with no topic and a bare `rwiki` invocation deliberately stay
  human text even under `--json` ([`internal/cli/cli.go:127-129`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L127-L129),
  [`docs/CLI.md:25-29`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L25-L29)).

```mermaid
flowchart LR
  M["cmd/rwiki/main.go"] --> MAIN["cli.Main"]
  MAIN --> G{"global flags<br/>(--json, -C, -h, --version)"}
  G --> TBL["commands dispatch table"]
  TBL --> RUN["c.run(ctx, *Env, rest)"]
  RUN -->|nil| OK["exit 0 ExitOK"]
  RUN -->|error| REP["report(env, err)"]
  REP -->|"usage→2, not_initialized→3,<br/>not_found→4, busy→6, executor/budget→7,<br/>other→1, exitError passthrough"| EXIT["exit code"]
  REP --> JSON["JSON/JSONL error document on stdout + stderr hint"]
```

## Related Pages

- [System Architecture & Design Decisions](architecture)
