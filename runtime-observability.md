# Runtime Observability: Events, Progress & Redaction

> The internal/observe package: versioned Event records, the non-blocking ordered Bus, secret redaction, the durable redacted JSONL run journal with gap/truncation diagnostics, live terminal Monitor output modes, progress snapshots, and reference-cost pricing. Read before changing event shapes, the runs/ storage layout, redaction rules, or cost reporting.

**Kind:** `module` · **Entry ID:** `generation-and-llm/runtime-observability` · **Tags:** `observability` `events` `bus` `redaction` `journal` `pricing` `monitor` `progress`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

`internal/observe` is RepoWiki's stdlib-only observability plane. It defines one versioned `Event` schema, a bounded non-blocking publish/subscribe bus, secret redaction, a durable per-run JSONL event journal, live terminal progress rendering, caller-facing progress snapshots, and token-to-cost reference pricing. Its package contract at `internal/observe/events.go:1-6` states it never starts a daemon, never writes raw prompts/source/secrets by default, and never blocks model execution. `docs/RUNTIME_OBSERVABILITY.md:1-5` names this package the single source of truth for the event model, metering, monitor, and persistent redacted logs.

## Event taxonomy and the bus

All events carry `SchemaVersion = 1`, a strictly monotonic `sequence` assigned atomically by the bus, UTC timestamps, and sanitized labels. The canonical types are declared at `internal/observe/events.go:13-68`: lifecycle (`run.started`, `run.completed`, `run.failed`, `run.interrupted`, plus `log.gap`, `log.truncated`, `run.evidence`), workers, tasks, sessions, HTTP/tool, external-agent (`agent.invocation.*`, `agent.turn.*`, `agent.usage.observed` with separate `invocation_id`/`turn_id`), cache/context (`cache.observed`, `context.compacted`, `context.epoch_reset`), and validation/publication/budget events. `IsRunTerminal` marks the three terminal run types (`internal/observe/events.go:66-68`). `Event` with its usage/cache/budget snapshots lives at `internal/observe/events.go:135-150`; `CacheSnapshot.HitRate` is a pointer so an unmeasured rate is never rendered as 0% (`internal/observe/events.go:84-96`).

`Bus.Emit` stamps defaults, assigns the sequence number, sanitizes via `SanitizeEvent`, and enqueues to per-subscriber bounded queues of 4096 drained on dedicated goroutines in strict sequence order (`internal/observe/bus.go:35-59`, `internal/observe/bus.go:130-150`). A full queue retains the queued prefix, then the drain goroutine delivers one `log.gap` event carrying `dropped_events`, and always delivers the preserved terminal run event (`internal/observe/bus.go:100-128`); a stalled observer therefore cannot hold up execution. `Bus.Record` hands the durable `EventWriter` to the bus and returns an `EvidenceReceipt` channel that no other subscriber can delay (`internal/observe/bus.go:90-98`). The receipt is deliberately separate from the execution result: a gap, truncation, or drain timeout is not evidence that publication failed, and vice versa (`docs/RUNTIME_OBSERVABILITY.md:19-23`).

Which layers emit which events: the executor in `internal/generate/run.go` emits `run.started` and the terminal run event (`internal/generate/run.go:650-675` region; terminal at `internal/generate/run.go:661`), and agent dispatch in `internal/generate/executor.go:823-854` emits `agent.invocation.started` and `budget.exhausted`. The scheduler in `internal/generate/scheduler.go:194-235` emits `task.queued`, `worker.started`/`idle`/`stopped`, and `task.skipped` on stop or budget exhaustion. The external-agent stream parser in `internal/generate/agent_output.go` emits `session.*`, `agent.turn.*`, `agent.usage.observed`, and `tool.completed` (sites at `internal/generate/agent_output.go:312-480`). Request and tool HTTP metering events come from the `internal/llm` metering layer; see `docs/RUNTIME_OBSERVABILITY.md:11-17` for the full taxonomy.

## Redaction pipeline

Before anything is persisted or displayed, `SanitizeEvent` clips control and format characters, runs `RedactText` over the message (512-byte cap), validates every string label through `SafeLabel` (or `SafeExecutorLabel`), allowlists at most 8 fixed cache-field names on `Cache` snapshots, and rebuilds `Meta` from a fixed allowlist of int/bool/string keys (`internal/observe/redact.go:97-150`; label rules at `internal/observe/redact.go:54-95`). `RedactText` applies regex patterns covering `Authorization`/`Bearer` headers, header-style API keys, OpenAI/Anthropic/GitHub/Slack/Google/AWS token prefixes, JWTs, and PEM private-key blocks, replacing matches with `[REDACTED]` (`internal/observe/redact.go:16-52`). Native session IDs become `SessionLabel` hashes (SHA-256, 12-hex prefix) so runs stay correlatable without leaking IDs. Historical labels are re-checked on read and invalid ones omitted, without rewriting old files (`docs/RUNTIME_OBSERVABILITY.md:101-104`).

## Durable run journal and crash recovery

Each run records `<RWIKI_HOME>/worktrees/<project>-<hash>/runs/<run-id>/` containing atomic `run.json`, append-only `events.jsonl` (0600, 32 MiB cap), and atomic `summary.json`; rotation retains the newest 50 finished runs by start time and never deletes an active or unrecognized run; the store refuses links and special files in that tree (`docs/RUNTIME_OBSERVABILITY.md:92-108`). `EventWriter.Handle` appends sanitized JSON lines, enforces the 4 MiB `maxEventRecord` and `maxBytes` caps by emitting a `log.truncated` marker, and stops accepting writes after a terminal event or write error (`internal/observe/eventlog.go:16-53`). `Close` joins `Sync`/`Close` errors, and `finish` produces an `EvidenceReceipt` whose `Events` field is `incomplete` whenever records were dropped, the stream truncated, the terminal event missing, or a write failed (`internal/observe/eventlog.go:55-78`).

Recovery reads pin-then-validate: `Store.OpenEvents` re-`Lstat`s, refuses non-regular files, opens read-only under the safe-FS root, and re-checks `os.SameFile` to guard against swapped files; legacy flat-file runs return `fs.ErrNotExist` so callers fall back (`internal/observe/eventlog.go:100-126`). `EventLog.Read` streams over a section reader bounded by `DefaultMaxEventsBytes`, accepts only complete, parseable, in-run, in-sequence records, and reports `JSONLDiagnostics` distinguishing corrupt lines (up to 20 line numbers), missing-event counts (from both sequence gaps and `log.gap` `dropped_events`), truncation, and whether a terminal event was seen (`internal/observe/eventlog.go:80-197`). The caller performs one final read after the run exits to catch the tail.

## Progress reporting and the live monitor

`ProgressSnapshot` with per-task `ProgressTask` is what callers watch: it carries stage (`idle` through `failed`), counts, percent, token totals, and the active/PID/finished state (`internal/observe/progress.go:14-80`). `Recompute` derives aggregates from task statuses and `Store.WriteProgress` persists it atomically as `progress.json` in the worktree state directory outside the repo tree (`internal/observe/progress.go:111-158`). `CatalogPlan` persists the hierarchical catalog so pause/resume and single-entry generation reuse the same tree without re-discovery (`internal/observe/progress.go:82-109`).

`Monitor` implements `Sink` and renders four `--output` modes: `auto` (default) detects a TTY via `IsTTY` — character device plus no `CI`/`NO_COLOR`/`TERM=dumb` — and renders an in-place dashboard refreshed every 150 ms, degrading to `plain` in pipes/CI with zero ANSI; `plain` is deterministic line-by-line stderr plus a stdout summary; `json` stays silent until the final report; `jsonl` streams redacted events in real time (`internal/observe/monitor.go:14-74`, `internal/observe/monitor.go:124-165`; documented at `docs/RUNTIME_OBSERVABILITY.md:75-85`). Counters use signed deltas so resumed or replayed sequences stay consistent (`addUsage` at `internal/observe/monitor.go:363-382`). Plain-mode lines are limited to run start, task results, epoch resets, budget exhaustion, and observation-incomplete warnings (`internal/observe/monitor.go:394-413`). `FormatDashboard` returns the current frame as plain text for the ANSI wrapper (`internal/observe/monitor.go:417-421`).

```mermaid
flowchart LR
  EX["Executor/scheduler<br/>run.go, scheduler.go, agent_output.go"] --> EM["Bus.Emit<br/>sequence + SanitizeEvent"]
  EM --> MO["Monitor sink<br/>auto/plain/json/jsonl"]
  EM --> EW["EventWriter<br/>runs/id/events.jsonl"]
  EW --> RC["Bus.Record → EvidenceReceipt"]
  EW --> RL["EventLog.Read (pin, SameFile)"]
  RL --> DG["JSONLDiagnostics<br/>gaps / truncation / terminal"]
  PR["Store.WriteProgress → progress.json"]
```

## Pricing contract

`EstimateCost` converts `CostInput` token counts into a `CostSummary` and strictly separates cost provenance via `Basis`: `confirmed_billing` is reserved for provider-confirmed data; `reference` comes from user-configured per-1M rates; `conservative_estimate` applies to local reservation settlement or unreported cache reads; `subscription` requires the Agent CLI profile's `billing_mode: subscription`; and `unmeasured` applies whenever the inputs cannot support a defensible total (`internal/observe/pricing.go:5-18`, `docs/RUNTIME_OBSERVABILITY.md:56-65`). A rate is only usable when `LookupPrice` finds an exact observed-model entry whose `route`, `provider`, `currency`, `price_source`, and `effective_date` are all set — aliases and unmatched routes never inherit rates (`internal/observe/pricing.go:70-74`). Inconsistent token partitions, missing cache-write telemetry, unknown cache-write modes, and cache writes exceeding eligible input all degrade to `unmeasured` with a `Note` rather than producing a number (`internal/observe/pricing.go:100-121`). `cache_write_mode` distinguishes `replacement` (writes displace uncached input) from `surcharge` (additive); net savings always include the write charge, and these totals are reference estimates, not invoices (`internal/observe/pricing.go:112-149`).

## Pitfalls

- Events past a subscriber's 4096 queue are summarized into one `log.gap`; the journal is then `incomplete` — never treat a complete publication as a complete log (`docs/RUNTIME_OBSERVABILITY.md:19-23`).
- `EventWriter` silently drops any event after `lastErr`, truncation, or a terminal event; the only signal is the `EvidenceReceipt` fields (`internal/observe/eventlog.go:27-53`).
- `SanitizeEvent` allowlists `Meta` keys — new metadata that must reach the journal or monitor dashboards needs an entry in that switch, or it is dropped on write and again on read (`internal/observe/redact.go:128-150`).
- The monitor's `Cost` option reads the executor's ledger rather than an independent estimate (`internal/observe/monitor.go:52-61`).

<details>
<summary>Cited Source Files (43)</summary>

- [`internal/observe/events.go:1-6`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/events.go#L1-L6)
- [`docs/RUNTIME_OBSERVABILITY.md:1-5`](https://github.com/edynasty/RepoWiki/blob/main/docs/RUNTIME_OBSERVABILITY.md#L1-L5)
- [`internal/observe/events.go:13-68`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/events.go#L13-L68)
- [`internal/observe/events.go:66-68`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/events.go#L66-L68)
- [`internal/observe/events.go:135-150`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/events.go#L135-L150)
- [`internal/observe/events.go:84-96`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/events.go#L84-L96)
- [`internal/observe/bus.go:35-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/bus.go#L35-L59)
- [`internal/observe/bus.go:130-150`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/bus.go#L130-L150)
- [`internal/observe/bus.go:100-128`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/bus.go#L100-L128)
- [`internal/observe/bus.go:90-98`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/bus.go#L90-L98)
- [`docs/RUNTIME_OBSERVABILITY.md:19-23`](https://github.com/edynasty/RepoWiki/blob/main/docs/RUNTIME_OBSERVABILITY.md#L19-L23)
- [`internal/generate/run.go:650-675`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L650-L675)
- [`internal/generate/run.go:661`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L661)
- [`internal/generate/executor.go:823-854`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L823-L854)
- [`internal/generate/scheduler.go:194-235`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/scheduler.go#L194-L235)
- [`internal/generate/agent_output.go:312-480`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L312-L480)
- [`docs/RUNTIME_OBSERVABILITY.md:11-17`](https://github.com/edynasty/RepoWiki/blob/main/docs/RUNTIME_OBSERVABILITY.md#L11-L17)
- [`internal/observe/redact.go:97-150`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/redact.go#L97-L150)
- [`internal/observe/redact.go:54-95`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/redact.go#L54-L95)
- [`internal/observe/redact.go:16-52`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/redact.go#L16-L52)
- [`docs/RUNTIME_OBSERVABILITY.md:101-104`](https://github.com/edynasty/RepoWiki/blob/main/docs/RUNTIME_OBSERVABILITY.md#L101-L104)
- [`docs/RUNTIME_OBSERVABILITY.md:92-108`](https://github.com/edynasty/RepoWiki/blob/main/docs/RUNTIME_OBSERVABILITY.md#L92-L108)
- [`internal/observe/eventlog.go:16-53`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/eventlog.go#L16-L53)
- [`internal/observe/eventlog.go:55-78`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/eventlog.go#L55-L78)
- [`internal/observe/eventlog.go:100-126`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/eventlog.go#L100-L126)
- [`internal/observe/eventlog.go:80-197`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/eventlog.go#L80-L197)
- [`internal/observe/progress.go:14-80`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/progress.go#L14-L80)
- [`internal/observe/progress.go:111-158`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/progress.go#L111-L158)
- [`internal/observe/progress.go:82-109`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/progress.go#L82-L109)
- [`internal/observe/monitor.go:14-74`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/monitor.go#L14-L74)
- [`internal/observe/monitor.go:124-165`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/monitor.go#L124-L165)
- [`docs/RUNTIME_OBSERVABILITY.md:75-85`](https://github.com/edynasty/RepoWiki/blob/main/docs/RUNTIME_OBSERVABILITY.md#L75-L85)
- [`internal/observe/monitor.go:363-382`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/monitor.go#L363-L382)
- [`internal/observe/monitor.go:394-413`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/monitor.go#L394-L413)
- [`internal/observe/monitor.go:417-421`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/monitor.go#L417-L421)
- [`internal/observe/pricing.go:5-18`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/pricing.go#L5-L18)
- [`docs/RUNTIME_OBSERVABILITY.md:56-65`](https://github.com/edynasty/RepoWiki/blob/main/docs/RUNTIME_OBSERVABILITY.md#L56-L65)
- [`internal/observe/pricing.go:70-74`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/pricing.go#L70-L74)
- [`internal/observe/pricing.go:100-121`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/pricing.go#L100-L121)
- [`internal/observe/pricing.go:112-149`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/pricing.go#L112-L149)
- [`internal/observe/eventlog.go:27-53`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/eventlog.go#L27-L53)
- [`internal/observe/redact.go:128-150`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/redact.go#L128-L150)
- [`internal/observe/monitor.go:52-61`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/monitor.go#L52-L61)

</details>
