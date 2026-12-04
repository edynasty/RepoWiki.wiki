# CLI Contracts: Flags, Output & Exit Codes

> The cross-cutting contract every CLI command chapter points back to: the exit-code table 0-7 defined in cli.go and pinned by docs/CLI.md, global flags (--json, -C) and the shared Env struct, the flags-anywhere parser, JSON/JSONL output-mode selection, user-config validation, and the shared token-budget flags of generate/update. Read before changing any command's flags, output format, error codes, or run budgets.

**Kind:** `decision` · **Entry ID:** `cli-commands/cli-contracts` · **Tags:** `cli` `exit-codes` `flags` `output` `json` `jsonl` `budgets` `env`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Decision

The CLI treats its exit codes, machine-readable output framing, and flag
parsing rules as a stable contract for scripting agents. The full code
table (0-7) and the error-code table are defined once as `Exit*` constants in
`internal/cli/cli.go` and pinned by the contract document
`docs/CLI.md:74-93`; `docs/CLI.md:1-93` also pins the global-flag and
flag-parsing rules. Changing any of these without updating the table and
`report` breaks agents that script on codes.

## Context

`cmd/rwiki/main.go:1-12` is a two-line entry: `os.Exit(cli.Main(os.Args[1:], os.Stdin, os.Stdout, os.Stderr))`. `Main`
(`internal/cli/cli.go:89-139`) builds one `Env` (`internal/cli/cli.go:38-47`)
holding the three streams, `Dir` (working directory, `-C` overrides it), and
`JSON`/`JSONL` output-mode booleans. Global flags (`--json`, `-C DIR`,
`-C=DIR`, `--dir=DIR`, `-h`, `--version`) are consumed only **before** the
command name; everything else is dispatched through the `commands` table
(`internal/cli/cli.go:59-87`), 25 visible commands plus the hidden `hook`.
`--json` is additionally accepted anywhere after the command via
`extractBool` (`internal/cli/cli.go:131`); `--json=false` is not supported.
Each `command` entry carries its `args` synopsis string, which is what
`rwiki help` and `f.helpErr()` print (`internal/cli/cli.go:491-509`).

## The exit-code table

```
0 ExitOK  1 ExitFailure  2 ExitUsage  3 ExitNotInitialized
4 ExitNotFound  5 ExitStale  6 ExitBusy  7 ExitExecutor
```
(`internal/cli/cli.go:25-35`). `report`
(`internal/cli/cli.go:157-223`) is the single place that maps errors to
codes: `usage` errors → 2; engine codes `not_initialized` → 3,
`not_found` → 4, `busy` → 6, and `no_executor`/`executor_failed`/
`budget_exhausted` → 7 (`internal/cli/cli.go:194-206`); every other engine
code → 1. Commands can override via `exitError{code}` (plain exit with no
message, used e.g. by `verify --strict` for 5/`ExitStale` and by
`renderRunOutput` for run results). `helpError` always exits 0.

In JSON mode, errors print one document on stdout —
`{"error": {"code", "message", "hint"}}` (`internal/cli/cli.go:212-215`) —
while the human message and hint still go to stderr. In JSONL mode the
failure is a single `run_failed` event
(`internal/cli/cli.go:208-211`). `docs/CLI.md:44-72` documents the same
conventions and the stable error-code set.

## Output-mode framing

`selectOutput` (`internal/cli/cli.go:265-285`) fixes framing **before**
project discovery or executor resolution: `--output` accepts
`auto|plain|json|jsonl`, and an explicit mode plus global `--json` must
agree or it is a usage error, so stdout never mixes document and stream
formats. JSON output is two-space indented, HTML-escaping off
(`writeJSON`); JSONL keeps per-line escaping. `outputWriter`
(`internal/cli/cli.go:247-263`) captures the first write failure (including
short writes) from human renderers so broken pipes surface as `ExitFailure`.
On a usage error, `flags.outputMode` (`internal/cli/cli.go:425-449`) rescans
the raw arguments for `--output` so the requested framing is honored even
when `Parse` stopped early.

## Flag parsing rules

The custom `flags` parser (`internal/cli/cli.go:303-423`) accepts flags
anywhere among positionals: `--name value` ≡ `--name=value`; booleans
accept `--flag` or `--flag=false`; list flags (`List`, comma-split) may be
repeated; `--` ends flag parsing and the rest is positional; a lone `-` is
positional (used by `submit` for stdin); unknown flags, missing values, and
positional count bounds (`posMin`/`posMax`) are usage errors (exit 2)
(`internal/cli/cli.go:349-423`).

## User-config flag loading

`loadUserConfig` (`internal/cli/user_config.go:12-51`) validates the user
configuration **before** any model/agent starts, so `config show`,
`doctor`, Auto, and manual execution agree: executor presets are checked via
`validateAgent` (`internal/cli/user_config.go:53-66`, including codex's
closed `reasoning_effort` value set) and the effective default executor is
resolved and checked (API executors need `base_url` + `model`). All
failures are `invalid_input` engine errors with a `rwiki config path`
hint — exit 1, never a silent fallback.

## Shared token-budget flags

`addRunFlags` (`internal/cli/commands_generate.go:47-72`) is the single
registration of the run flags shared by `generate` and `update`:
`--executor`, `--model`, `--reasoning-effort`, `--max-requests`,
`--max-tokens`, `--only`, `--max-tasks`, `--concurrency` (default 2),
`--output`, `--strategy`, `--dry-run`, plus context caps. Budget
precedence is fixed in `budgetFrom`
(`internal/cli/commands_generate.go:290-298`): CLI flags > per-executor
config budget > global config budget > built-in defaults; the same order
applies to executor resolution
(`internal/cli/commands_generate.go:300-305`).

## Consequences / pitfalls

- Adding an exit code requires: a new `Exit*` constant, a `report` mapping
  or command-level `exitError`, a row in `docs/CLI.md:78-87`, and a stable
  error code in `docs/CLI.md:95-109` if it carries one.
- Commands that print a result document then fail (e.g. `verify --strict`)
  must return an `exitError` so stdout carries only that document
  (`internal/cli/cli.go:179-182`).
- `help` with no topic and a bare `rwiki` invocation deliberately stay
  human text even under `--json` (`internal/cli/cli.go:123-125`,
  `docs/CLI.md:25-29`).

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

<details>
<summary>Cited Source Files (29)</summary>

- [`internal/cli/cli.go:25-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L25-L35)
- [`docs/CLI.md:1-93`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L1-L93)
- [`docs/CLI.md:74-93`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L74-L93)
- [`cmd/rwiki/main.go:1-12`](https://github.com/edynasty/RepoWiki/blob/main/cmd/rwiki/main.go#L1-L12)
- [`internal/cli/cli.go:89-139`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L89-L139)
- [`internal/cli/cli.go:38-47`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L38-L47)
- [`internal/cli/cli.go:59-87`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L59-L87)
- [`internal/cli/cli.go:131`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L131)
- [`internal/cli/cli.go:491-509`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L491-L509)
- [`internal/cli/cli.go:157-223`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L157-L223)
- [`internal/cli/cli.go:194-206`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L194-L206)
- [`internal/cli/cli.go:212-215`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L212-L215)
- [`internal/cli/cli.go:208-211`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L208-L211)
- [`docs/CLI.md:44-72`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L44-L72)
- [`internal/cli/cli.go:265-285`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L265-L285)
- [`internal/cli/cli.go:247-263`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L247-L263)
- [`internal/cli/cli.go:425-449`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L425-L449)
- [`internal/cli/cli.go:303-423`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L303-L423)
- [`internal/cli/cli.go:349-423`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L349-L423)
- [`internal/cli/user_config.go:12-51`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/user_config.go#L12-L51)
- [`internal/cli/user_config.go:53-66`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/user_config.go#L53-L66)
- [`internal/cli/commands_generate.go:47-72`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L47-L72)
- [`internal/cli/commands_generate.go:290-298`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L290-L298)
- [`internal/cli/commands_generate.go:300-305`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L300-L305)
- [`docs/CLI.md:78-87`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L78-L87)
- [`docs/CLI.md:95-109`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L95-L109)
- [`internal/cli/cli.go:179-182`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L179-L182)
- [`internal/cli/cli.go:123-125`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L123-L125)
- [`docs/CLI.md:25-29`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L25-L29)

</details>
