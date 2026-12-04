# Run History & Observation Commands

> The read-only `rwiki runs` (list/show/watch), `rwiki logs`, and `rwiki progress` commands that inspect persisted generation runs. Read this before changing output shapes, flags, or how these commands read `observe.Store` state.

**Kind:** `interface` · **Entry ID:** `cli-commands/cli-runs-observation` · **Tags:** `cli` `runs` `logs` `progress` `observation` `read-only` `jsonl` `cache`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

`internal/cli/commands_runs.go` implements the inspection half of the CLI: it reads back what `generate`/`update` runs persisted under the user state directory and never re-triggers generation. `help.go` states the contract explicitly: the `runs` family is "strictly read-only inspection of recorded generate/update runs … (never starts a model, agent CLI, or spends quota)" (`internal/cli/help.go:102-108`), and `logs` is a "read-only query over redacted structured runtime events (events.jsonl)" where "raw prompts, source code, tool outputs and API keys are never stored in default logs" (`internal/cli/help.go:109-115`). `docs/CLI.md:886-895` repeats both guarantees.

## What a run record persists

All reads go through `observe.Store`, scoped to one worktree at `<stateHome>/worktrees/<worktree>/runs/<run-id>/` containing a summary plus an optional `events.jsonl`; legacy single-file `<run-id>.json` records are also listed. Retention is `DefaultMaxRuns = 50`, `events.jsonl` is capped at `DefaultMaxEventsBytes` = 32 MiB, and per-record size limits are 16 MiB / 64 KiB (`internal/observe/store.go:20-25`, `:84-92`). The persisted metadata is `observe.RunMeta` (`internal/observe/store.go:36-64`): status, pid, operation/executor, requested vs observed model, concurrency, task counters (`planned/published/unchanged/rejected/failed/skipped`), duration, `CacheHitRate *float64`, `Cost *CostSummary`, an `EvidenceReceipt` for recording health, and a `Legacy` flag. `RunRecord` wraps it with `Dir`, `SummaryPath`, `EventsPath` and raw `SummaryBytes` (`internal/observe/store.go:66-74`).

Opening history deliberately bypasses the knowledge engine — the comment at `internal/cli/commands_runs.go:75-86` notes that opening the engine can recover pending publication transactions and create state directories; `openRunHistory` instead discovers the project and returns `observe.NewWorktreeStore(p.Home, filepath.Base(p.StateDir))`.

## Command shapes and flags

Dispatch: `cmdRuns` maps the subcommand token `list|show|watch` (`internal/cli/commands_runs.go:92-112`).

- **`runs list [--limit N]`** (default 20, `:114-140`): JSON mode emits `{"active": <string>, "runs": [RunMeta]}`; plain mode prints an `active:` line then a table of RUN, STATUS, OP, EXECUTOR, TASKS (`published+unchanged/planned`), CACHE HIT (or `unmeasured`), DURATION seconds via `printRunList` (`:142-164`).
- **`runs show [latest|<run-id>]`** (`:166-253`): resolves through `st.Resolve`, mapping `fs.ErrNotExist` to `engine.CodeNotFound`. JSON shape is `{runId, meta, legacy}` plus optional `report` (`generate.ReadRunReport`, with `rep.Evidence` overwritten from meta) and `eventsDiagnostics` when `EventsPath` is set. Plain mode renders the report, a per-worker breakdown line (`reqs= prompt= cached= hit= tools=`), and an events line reporting valid lines, corrupt line numbers, `[truncated at size cap]`, missing events, and `[terminal event missing]` when status is not `running`.
- **`runs watch [latest|<run-id>]`** (`:255-298`): `--output auto|plain|jsonl` (default auto) and `--interval` in ms (default 250, clamped 1–60000; `--output json` is rejected because watch is a stream). A historical global `--json` with no explicit mode is downgraded to JSONL streaming (`:261-265`). Tailing uses `observe.NewMonitor` with `MaxConcurrency` from the run's meta, and a poll floor of 50 ms.

## `logs` and event stream semantics

`cmdLogs` (`:300-373`) filters with `--run` (default `latest`), `--task`, `--worker` (numeric input gets a `W` prefix; matching is case-insensitive — `normalizeWorkerFilter`, `:450-459`), `--type` (event-type prefix), `--follow`, and `--limit N` (last N matching events, held in a ring buffer rotated by `slicesRotate`, `:375-379`). JSON mode buffers into `{"runId", "events", "diagnostics"}`; JSONL mode (`--json` + `--follow` auto-switches, `:309-311`) emits one redacted `observe.Event` per line. Plain rows come from `printLogEvent` (`:461-492`): `HH:MM:SS #seq type worker task` plus `status=`, `tool=`, `dur=`, token counts, cache hit rate, and message. `textColumn` (`:497-512`) pads CJK characters as two cells.

The tailing loop `readRunEvents` (`:402-429`) pins the `events.jsonl` file, then samples `st.ActiveID()` before each pass so the first pass after the writer releases its holder drains final bytes; it stops when not following, when the run is no longer active, or when a terminal event is seen. `openRunEvents` (`:381-398`) is the shared lookup and surfaces "run X has no events.jsonl" as `CodeNotFound`. Diagnostics warnings (corrupt lines, truncated/missing events) go to stderr via `warnEventDiagnostics` (`:431-438`). `observerOutputError` (`:440-448`) routes post-stream errors to stderr rather than emitting a fabricated sequence-1 JSONL failure frame.

## `progress`

`cmdProgress` (`:514-539`) prints a live snapshot from `st.ReadProgress()` without scanning the repository: `run= stage= active= done=x/y (pct) running= failed=`, or `{"progress": <snap>}` in JSON mode; a nil snapshot prints "No generation progress recorded yet."

## Output-shape note: JSON vs JSONL

`json` is a single snapshot document (list/show/progress/logs-without-follow) written by `outputResult`; `jsonl` is an append-only event stream (watch, logs `--follow`, `--json`) of redacted `observe.Event` objects terminated by a terminal frame — the reason watch rejects `--output json` and `observerOutputError` avoids fake stream frames.

```mermaid
flowchart LR
  A["rwiki runs/logs/progress"] --> B["openRunHistory (observe.NewWorktreeStore)"]
  B --> C["Store.List / Resolve / Lookup / ReadProgress"]
  B --> D["openRunEvents → st.OpenEvents"]
  D --> E["readRunEvents poll loop (ActiveID sample)"]
  E --> F["Monitor / printLogEvent / outputResult"]
```

<details>
<summary>Cited Source Files (8)</summary>

- [`internal/observe/store.go:20-25`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/store.go#L20-L25)
- [`docs/CLI.md:886-895`](https://github.com/edynasty/RepoWiki/blob/main/docs/CLI.md#L886-L895)
- [`internal/cli/help.go:102-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/help.go#L102-L108)
- [`internal/cli/help.go:109-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/help.go#L109-L115)
- [`internal/observe/store.go:36-64`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/store.go#L36-L64)
- [`internal/observe/store.go:66-74`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/store.go#L66-L74)
- [`internal/cli/commands_runs.go:75-86`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L75-L86)
- [`internal/cli/commands_runs.go:92-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L92-L112)

</details>
