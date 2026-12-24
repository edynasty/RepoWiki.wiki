# Run History, Progress, and Log Commands

> Read-only CLI contract for `rwiki runs` (`list`, `show`, `watch`), `rwiki progress`, and `rwiki logs`, covering lock-free store opening, pinned-file event tailing, `--output`/`--json` stream framing, filtering, cache/cost rendering, diagnostics, and CJK-aware table formatting. Read this before changing observability commands or scripting live run inspection.

## Command Surface and Read-Only Store Access

`init()` registers `runs`, `progress`, and `logs` as read-only inspection commands ([`internal/cli/cli.go:59-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L59-L91)), building on the dispatcher, `Env`, and exit-code contract ([`internal/cli/cli.go:25-47`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L25-L47), documented in `cli-interface` and `cli-interface/dispatch-flags-and-help`). None of them invokes `engine.Open`: instead, all three call `openRunHistory` ([`internal/cli/commands_runs.go:75-89`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L75-L89)), which runs `project.Discover(ctx, env.Dir)`, requires an initialized project via `p.Require()`, opens `observe.NewWorktreeStore(p.Home, filepath.Base(p.StateDir()))`, and configures `SetPortableDir(p.StoreDir())` and `SetPortableAuthoritative(p.Config.SyncEnabled())`. Bypassing `engine.Open` guarantees that inspecting history never recovers pending publication transactions or creates state directories.

```mermaid
flowchart LR
  Main["Main (signal.NotifyContext)"] --> Runs["cmdRuns (list/show/watch)"]
  Main --> Prog["cmdProgress"]
  Main --> Logs["cmdLogs"]
  Runs --> Hist["openRunHistory (project.Discover -> observe.NewWorktreeStore)"]
  Prog --> Hist
  Logs --> Hist
  Runs --> Show["st.Resolve -> ReadRunReport / log.Read"]
  Runs --> OpenEv["openRunEvents (st.Lookup + st.OpenEvents)"]
  Logs --> OpenEv
  OpenEv --> Poll["readRunEvents (poll st.ActiveID)"]
  Poll --> Out["observe.NewMonitor / printLogEvent / outputResult"]
  Poll --> Err["observerOutputError (stderr + ExitFailure)"]
  Prog --> Snap["st.ReadProgress + optional st.ReadCatalog"]
```

Interrupt handling is wired in `Main` through `signal.NotifyContext(context.Background(), os.Interrupt)` ([`internal/cli/cli.go:94-143`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L94-L143)), so Ctrl+C cancels `ctx` and stops polling loops cleanly.

## `rwiki runs` Subcommands

`cmdRuns` defaults to `list` when invoked with no arguments or a leading flag, dispatches `list`, `show`, and `watch`, returns `helpErr()` for `-h`/`--help`, and fails with `usageError` (exit `2`) for unknown subcommands ([`internal/cli/commands_runs.go:95-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L95-L115)).

- **`runs [list] [--limit N]`** ([`internal/cli/commands_runs.go:117-167`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L117-L167)): defaults `--limit` to `20` and truncates only when `*limit > 0`. Queries `st.List()` and `st.ActiveDescription()`. JSON mode emits `{"active": active, "runs": metas}` with a non-nil slice (`[]` when empty) via `outputResult`. Human mode prints optional `active: ...`, `"No runs recorded for this project."` when empty, or columns `RUN`, `STATUS`, `OP` (`observe.SafeLabel`), `EXECUTOR` (`textColumn(..., 18)`), `TASKS` (`Published+Unchanged/Planned`), `CACHE HIT` (`"unmeasured"` if nil, else `%.1f%%`), and `DURATION` (`%.1fs`).
- **`runs show [latest|<run-id>]`** ([`internal/cli/commands_runs.go:169-222`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L169-L222), [`internal/cli/commands_runs.go:224-256`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L224-L256)): defaults target to `"latest"` and calls `st.Resolve(target)`, mapping `fs.ErrNotExist` to `engine.CodeNotFound` (exit `4`). Loads `generate.ReadRunReport(rec)` (copying `rec.Meta.Evidence` onto `rep.Evidence` when non-nil) and, if `rec.EventsPath != ""`, reads diagnostics via `log.Read(rec.Meta.Status != "running", nil)`. JSON mode returns `{"runId", "meta", "legacy"}` plus optional `"report"` and `"eventsDiagnostics"`. Human mode uses `outputWriter` ([`internal/cli/cli.go:251-289`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L251-L289)) to run `renderRun(w, rep)` and list per-worker `reqs`, `prompt`, `cached`, `hit`, and `tools` when `rep.Breakdown.Workers` is non-empty (falling back to a one-line `rec.Meta` summary if `rep == nil`), followed by an `events:` line including `[terminal event missing]` when `rec.Meta.Status != "running" && !diag.TerminalSeen`.
- **`runs watch [latest|<run-id>] [--output auto|plain|jsonl] [--interval MS]`** ([`internal/cli/commands_runs.go:258-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L258-L301)): defaults `--output` to `"auto"`, `--interval` to `250`, and target to `"latest"`. Validates `--interval` in `1–60000`, though it clamps the poll duration passed to `readRunEvents` to `max(*intervalMs, 50)` ms (so values `1–49` are accepted and silently polled at `50ms`). Renders events via `observe.NewMonitor` with `MaxConcurrency: max(rec.Meta.Concurrency, 1)`, joins `mon.Close()` with any stream error, calls `warnEventDiagnostics` on `env.Stderr` only when `err == nil`, and finishes via `observerOutputError`.

## `rwiki progress`

`cmdProgress` accepts no flags or follow mode ([`internal/cli/commands_runs.go:517-559`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L517-L559)). It reads `st.ReadProgress()`. In `--json` mode, it returns `{"progress": snap}` and best-effort calls `st.ReadCatalog()`; when `catErr == nil && cat != nil && len(cat.Nodes) > 0`, it builds `catalog_order` (`map[string]int`) mapping each non-empty `n.ID` to `n.Order` (falling back to 1-based index `i + 1` when `n.Order <= 0`) and attaches `"catalog_order"` if non-empty. Catalog read errors are ignored so progress remains available without a catalog. Human mode prints `"No generation progress recorded yet.\n"` when `snap == nil`, or a single line `run=%s stage=%s active=%v done=%d/%d (%.1f%%) running=%d failed=%d`.

## `rwiki logs`, Filtering, and Ring Buffer

`cmdLogs` exposes `--run` (`"latest"`), `--task`, `--worker`, `--type`, `--follow`, and `--limit` (`0` = all; negative values return a usage error) ([`internal/cli/commands_runs.go:303-376`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L303-L376)). Note a minor help mismatch: `commandDetails["logs"]` documents `[--limit N]` ([`internal/cli/help.go:102-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/help.go#L102-L115)), whereas the command registration summary in `init()` omits `--limit` ([`internal/cli/cli.go:59-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L59-L91)).

Filtering happens inside `consume` ([`internal/cli/commands_runs.go:303-376`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L303-L376)):

- `--task`: exact match against `ev.TaskID`.
- `--worker`: `normalizeWorkerFilter` trims whitespace, prepends `"W"` if the first byte is an ASCII digit (`2` becomes `W2`), and otherwise uppercases ([`internal/cli/commands_runs.go:434-462`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L434-L462)); comparison uses `strings.EqualFold`.
- `--type`: prefix match via `strings.HasPrefix(ev.Type, *typeFilter)`.

When `env.JSON || *limit > 0`, matching events enter `batch`. Once `*limit > 0 && len(batch) == *limit`, new events overwrite `batch[next]` modulo `len(batch)` as a ring buffer. In non-JSON mode with buffering, `firstDone` flushes entries in chronological order `(next+i)%len(batch)` after the first read pass and clears `batch, collect = nil, false` so followed events stream live. In JSON mode, `slicesRotate(batch, next)` restores chronological order before emitting `{"runId": rec.ID, "events": batch, "diagnostics": diag}` ([`internal/cli/commands_runs.go:378-432`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L378-L432)). Unlike `cmdRunsList`, an empty `batch` remains `nil` (serializes as `null` in JSON).

## Event Tailing and Stream Framing

`openRunEvents` differs from `cmdRunsShow`: it uses `st.Lookup(target)` rather than `st.Resolve(target)`, then opens `st.OpenEvents(*rec)`, mapping `fs.ErrNotExist` in either step to `engine.CodeNotFound` ([`internal/cli/commands_runs.go:378-432`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L378-L432)). `readRunEvents` reads from the pinned file handle, recomputing `active := rec.Meta.Status == "running" && st.ActiveID() == rec.ID` before each `log.Read(!active, consume)` call. Sampling `st.ActiveID()` before reading ensures the first pass after a run finishes or changes holder runs with `complete = true` and drains trailing bytes before returning. A `time.Ticker` is allocated only if another poll is needed; `<-ctx.Done()` returns `(diag, nil)`.

Framing rules prevent mixing JSON documents and JSONL streams:

- **`runs watch`**: `flags.outputMode` recovers `--output` even when `flags.Parse` stops early on an error ([`internal/cli/cli.go:429-453`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L429-L453)). For historical compatibility, `--json` with omitted/`auto`/`jsonl` `--output` clears `env.JSON` and promotes `mode` to `observe.OutputJSONL` ([`internal/cli/commands_runs.go:258-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L258-L301)). `selectOutput` then rejects invalid modes or `--json` combined with `--output plain` before discovery ([`internal/cli/cli.go:251-289`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L251-L289)), and `mode == observe.OutputJSON` is rejected as a usage error.
- **`logs --follow`**: when both `env.JSON` and `*follow` are set, `env.JSON` is cleared and `env.JSONL` is enabled before checking `parseErr` ([`internal/cli/commands_runs.go:303-376`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L303-L376)), ensuring parse failures emit JSONL error frames via `report` ([`internal/cli/cli.go:174-227`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L174-L227)). In JSONL mode, each `observe.Event` is encoded via `json.NewEncoder(&outputWriter{Writer: env.Stdout})`.

When read or write errors occur in observability commands, `observerOutputError` prints the sanitized message to `env.Stderr` via `observe.SanitizeEvent` and returns `exitError{ExitFailure}` ([`internal/cli/commands_runs.go:434-462`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L434-L462)). Returning `exitError` prevents `report` ([`internal/cli/cli.go:174-227`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L174-L227)) from appending a fabricated sequence-one `EventRunFailed` frame that would corrupt an already-started stream.

## Rendering Helpers and Diagnostics

- **`renderCacheAndCostLines`** ([`internal/cli/commands_runs.go:23-73`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L23-L73)): formats `cache:` and `cost:` summary lines for a `*generate.Report` (no-op if nil; `formatOptPct` renders nil pointers as `"n/a"` and values as `"%.2f%%"`). Handles `llm.CacheTelemetryMeasured`/`CacheTelemetryPartial` (with optional `cache_write`, `reasoning`, and `epoch_resets` counters) and `CacheTelemetryUnmeasured`, plus `observe.CostReference`/`CostConservativeEstimate`/`CostConfirmedBilling` (optional `cache_write`), `CostSubscription`, and `CostUnmeasured` (only when `Note != ""`).
- **`warnEventDiagnostics`** ([`internal/cli/commands_runs.go:434-462`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L434-L462)): writes stderr warnings for corrupt JSONL line numbers (`d.CorruptLines > 0`) and incomplete streams (`d.MissingEvents > 0 || d.Truncated`). `cmdRunsShow` prints diagnostics inline on stdout instead.
- **`printLogEvent` and `textColumn`** ([`internal/cli/commands_runs.go:464-515`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_runs.go#L464-L515)): `printLogEvent` emits `HH:MM:SS #seq type worker task details` (using `"-"` for empty worker/task and joining `status=`, `tool=`, `dur=`, token usage, `hit=`, and `ev.Message`). `textColumn` truncates at a rune boundary with `"…"` and pads to a fixed cell width, counting `unicode.Han`, `unicode.Hiragana`, `unicode.Katakana`, `unicode.Hangul`, and `0xff01–0xff60` as width 2 and all other runes as width 1 (explicitly not a general grapheme or terminal-width implementation). It formats `EXECUTOR` (width `18`) in `printRunList` and `task` (width `24`) in `printLogEvent`.

## Related Pages

- [CLI Command Surface and Contracts](cli-interface)
- [Dispatcher, Flags, Exit Codes, and Help](cli-interface--dispatch-flags-and-help)
- [Observability Bus, Events, and Logs](generation-and-runtime--observability-and-run-logs)
