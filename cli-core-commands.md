# Core Knowledge & Status Commands

> The day-to-day rwiki commands agents and people use to read and maintain knowledge: init, status, overview, search, read, sources, explain-path, update, submit, verify. Read this before adding or changing a command, its flags, its JSON shape, or the exit-code contract documented in docs/CLI.md.

**Kind:** `interface` · **Entry ID:** `cli-commands/cli-core-commands` · **Tags:** `cli` `commands` `rwiki` `json` `exit-codes` `contract`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

`cmd/rwiki/main.go:1-12` is a one-line entry point: `os.Exit(cli.Main(...))`. All behavior lives in `internal/cli`. `Main` parses the global flags (`--json`, `-C DIR`, `-h`, `--version`) before the command name (`internal/cli/cli.go:90-139`), then dispatches through the `commands` table registered in `init()` (`internal/cli/cli.go:59-87`), where each command is a `{name, args, summary, run}` with `run` = `func(ctx, *Env, []string) error`. `Env` carries `Stdin/Stdout/Stderr`, `Dir` (working dir, overridable via `-C`), and the `JSON`/`JSONL` output switches (`internal/cli/cli.go:38-47`).

Every read-side command follows the same shape: parse flags with the tiny `flags` parser (flags may appear anywhere among positionals; `internal/cli/cli.go:304-319`), `openEngine` to get an `*engine.Engine`, call one engine method, then `output(env, res, humanRenderer)` which writes either the human rendering or the indented JSON document (`internal/cli/cli.go:294-301`).

```mermaid
flowchart LR
  main["cmd/rwiki main()"] --> Main["cli.Main: global flags + dispatch table"]
  Main --> cmd["cmdStatus / cmdSearch / cmdRead / cmdSources / cmdSubmit / cmdVerify"]
  cmd --> OE["openEngine"]
  OE --> ENG["internal/engine: Status Search Read Sources Submit Verify ExplainPath"]
  cmd --> OUT["output: human or --json"]
  cmd --> ERR["report: engine error code + exit code"]
  UPD["cmdUpdate"] --> GEN["internal/generate.Run via runTasks"]
```

## Command-by-command

- **init** (`cmdInit`, `internal/cli/commands_core.go:17-54`): first-run setup. Discovers the project, and if not yet initialized and the CWD is not the git top, initialises at the git top instead (`internal/cli/commands_core.go:28-31`). Creates `.rwiki/config.yaml`, `.rwiki/knowledge/.gitkeep`, `.rwiki/.gitignore`; existing files are kept, so re-runs are idempotent and print "already initialised" with an empty `created` list. `--language` (BCP 47, default `en`) and `--private` (adds `.rwiki/` to `.git/info/exclude`) are the only flags. JSON shape: `{root, created[], private, knowledgeDir}`.
- **status** (`cmdStatus`, `internal/cli/commands_core.go:56-113`): `eng.Status()` plus `addStatusExtras` (`internal/cli/commands_plan.go:56`). Human output: project line with branch/HEAD and freshness counts (`printProjectLine`, `internal/cli/commands_core.go:115-138`), then plan missing/drifted counts, uncommitted changes that made entries stale, per-entry `stale`/`unknown`/`invalid` lists, hook state, pending recorded events, and `next:` suggestions. Never exits non-zero for missing knowledge.
- **overview** (`cmdOverview`, `internal/cli/commands_core.go:140-181`): L1 view. `--budget N` is estimated tokens (default 1500, `-1` unlimited), passed to `eng.Overview(ctx, *budget)`. Renders the project line, summaries of `overview`/`architecture` entries (`Intro`), a catalog grouped by kind with `[stale]`/`[unknown]` tags via `freshTag` (`internal/cli/commands_core.go:183-188`), and an `omitted` count pointing the reader to `search`. With zero entries it prints a pointer to `rwiki generate` / `rwiki plan`.
- **search** (`cmdSearch`, `internal/cli/commands_core.go:190-238`): L2. Positional words join into the query; `--kind` (repeatable, comma-separated), `--path` (entries citing/covering the path), `--limit` (default 8), `--budget` (default 2000). `eng.Search(ctx, engine.SearchOptions{...})`. Hits carry section anchors with line-numbered snippets; stale hits print "changed since written". No hits → suggestion to read the source directly and `rwiki submit` what you learn.
- **read** (`cmdRead`, `internal/cli/commands_core.go:240-312`): L3. Takes `id` or `id#section` (split by `engine.SplitRef`, `internal/cli/commands_core.go:250`); `--section`, `--toc`, `--budget` (default 4000), `--editable`. Budget truncation returns whole sections in order and prints `[continues: rwiki read id#anchor]` (`internal/cli/commands_core.go:304-306`). Stale and scope-drifted entries print a WARNING/NOTE line pointing to `rwiki sources --diff` and `rwiki plan`. `--editable` (mutually exclusive with the others, exit 2 on conflict) calls `eng.Editable` and prints the entry file as an author writes it, ready to edit and resubmit.
- **sources** (`cmdSources`, `internal/cli/commands_core.go:314-365`): L4 evidence. `--show` (cited lines at their current location), `--diff` (git diff since the entry's origin commit, only for `changed`/`missing` states; a file's diff is attached once, under its first changed source that fits budget), `--budget` (default 3000). Human output lists each source with state (`ok`, `in_place`, `moved`, `changed`, `missing`, ...) plus moved-location hints; over-budget text sets `truncated` and names the omitted sources.
- **explain-path** (`cmdExplainPath`, `internal/cli/commands_doctor.go:291-349`): diagnoses why a path is allowed or excluded from knowledge. For each path, prints `ALLOW`/`DENY`, the matched ignore rule (pattern, source file:line, tier, base dir), whether a parent dir is excluded, and whether the path is git-tracked. JSON: single-path object, or `{"paths": [...]}` for several.
- **update** (`cmdUpdate`, `internal/cli/commands_generate.go:80-91`): refreshes stale and drifted entries by running planned `refresh`+`extend` tasks through `internal/generate` (`runTasks`, `internal/cli/commands_generate.go:111-252`); `--create` also plans missing entries. Shares the executor flags with `generate` (`--executor`, `--model`, `--reasoning-effort`, `--max-requests`, `--max-tokens`, `--only`, `--max-tasks`, `--concurrency`, `--output auto|plain|json|jsonl`, `--dry-run`; defaults and help text in `addRunFlags`, `internal/cli/commands_generate.go:47-72`). A run with zero tasks needs no executor and succeeds without one (`internal/cli/commands_generate.go:150-164`). Progress lines go to stderr in human mode; the result document to stdout.
- **submit** (`cmdSubmit`, `internal/cli/commands_core.go:367-433`): validates, stamps and publishes entries written by an agent or person. Positionals are entry files or `-` for stdin (4 MB cap); relative files resolve against `-C` (`internal/cli/commands_core.go:384-391`). Input is one Markdown entry or a JSON entry/array/`{"entries":[...]}` via `engine.ParseSubmission` (trailing text and unknown fields rejected as `invalid_input`). All-or-nothing: nothing is published unless every entry is accepted. Flags: `--by` (default `agent`), `--curated`, `--force`, `--confirmed` (required for `basis: confirmed`), `--dry-run`, `--run` (record a generation run id in `origin`). Per-entry actions: `created`, `updated`, `unchanged` (byte-identical resubmit; keeps its old `origin`), `rejected` (with `issues`). In JSON mode with any rejection, the full result document is printed and the exit code is 1 with no stderr noise (`internal/cli/commands_core.go:428-431`).
- **verify** (`cmdVerify`, `internal/cli/commands_core.go:457-489`): CI gate. `eng.Verify(ctx, ids)` checks that entries parse, headers are valid, sources are allowed by policy, references resolve, and referenced ids exist; reports `stale` and `unknown` states. `--strict` makes staleness a failure. Exit outcomes: any integrity error → `ExitFailure` (1); `--strict` with stale entries → `ExitStale` (5); clean → 0. Unknown ids on the command line are exit 4.

## Output and error contract

Human output goes to stdout by default; `--json` replaces it with one two-space-indented JSON document per invocation, optional empty keys omitted (`internal/cli/cli.go:287-301`). Exit codes are the CLI contract (`internal/cli/cli.go:25-35`, table in `docs/CLI.md:74-93`): 0 ok, 1 failure/validation, 2 usage, 3 not initialized, 4 not found, 5 stale (`verify --strict`), 6 busy, 7 executor/budget. `report` maps engine error codes to these (`internal/cli/cli.go:170-223`): `not_initialized`→3 with a "run: rwiki init" hint, `not_found`→4, `busy`→6, executor codes→7, `usage`→2, everything else→1. In JSON mode the error object also lands on stdout; in JSONL mode a single `run_failed` event is written instead.

## Pitfalls

- `-C DIR` changes the working dir for discovery *and* the resolution base for relative file arguments (`submit`, `export --to`), like `git -C` (`docs/CLI.md:10-43`).
- `--json` is accepted both before and after the command name, but only as the bare boolean; `--json=false` is not supported (`docs/CLI.md:16-43`, `internal/cli/cli.go:131`).
- `read --editable` conflicts with `--section`, `--toc`, `--budget` (exit 2); `verify --strict` is the only path to exit 5; `update`/`generate` are the only commands that may exit 6 or 7.
- `status` never fails for missing knowledge; it reports what needs work. `verify` is the CI-facing check; `status` is the human-facing one.

## Related Pages

- [System Architecture & Design Decisions](architecture)

<details>
<summary>Cited Source Files (34)</summary>

- [`internal/cli/cli.go:59-87`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L59-L87)
- [`cmd/rwiki/main.go:1-12`](https://github.com/edynasty/RepoWiki/blob/main/cmd/rwiki/main.go#L1-L12)
- [`internal/cli/cli.go:90-139`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L90-L139)
- [`internal/cli/cli.go:38-47`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L38-L47)
- [`internal/cli/cli.go:304-319`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L304-L319)
- [`internal/cli/cli.go:294-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L294-L301)
- [`internal/cli/commands_core.go:17-54`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L17-L54)
- [`internal/cli/commands_core.go:28-31`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L28-L31)
- [`internal/cli/commands_core.go:56-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L56-L113)
- [`internal/cli/commands_plan.go:56`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_plan.go#L56)
- [`internal/cli/commands_core.go:115-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L115-L138)
- [`internal/cli/commands_core.go:140-181`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L140-L181)
- [`internal/cli/commands_core.go:183-188`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L183-L188)
- [`internal/cli/commands_core.go:190-238`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L190-L238)
- [`internal/cli/commands_core.go:240-312`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L240-L312)
- [`internal/cli/commands_core.go:250`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L250)
- [`internal/cli/commands_core.go:304-306`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L304-L306)
- [`internal/cli/commands_core.go:314-365`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L314-L365)
- [`internal/cli/commands_doctor.go:291-349`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_doctor.go#L291-L349)
- [`internal/cli/commands_generate.go:80-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L80-L91)
- [`internal/cli/commands_generate.go:111-252`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L111-L252)
- [`internal/cli/commands_generate.go:47-72`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L47-L72)
- [`internal/cli/commands_generate.go:150-164`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go#L150-L164)
- [`internal/cli/commands_core.go:367-433`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L367-L433)
- [`internal/cli/commands_core.go:384-391`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L384-L391)
- [`internal/cli/commands_core.go:428-431`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L428-L431)
- [`internal/cli/commands_core.go:457-489`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L457-L489)
- [`internal/cli/cli.go:287-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L287-L301)
- [`internal/cli/cli.go:25-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L25-L35)
- [`docs/CLI.md:74-93`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L74-L93)
- [`internal/cli/cli.go:170-223`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L170-L223)
- [`docs/CLI.md:10-43`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L10-L43)
- [`docs/CLI.md:16-43`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L16-L43)
- [`internal/cli/cli.go:131`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L131)

</details>
