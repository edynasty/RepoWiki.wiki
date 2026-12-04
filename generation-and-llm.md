# Generation Pipeline, LLM Executors & Observability

> How knowledge entries are (re)generated: task planning and progressive catalog, the embedded tool-calling agent loop with context epochs, the unified executor profiles (interactive skill, agent CLI, direct API), and runtime observability (event bus, progress, pricing, redaction). Read it before changing generation, executor selection, prompt caching, or runtime metering.

**Kind:** `module` · **Entry ID:** `generation-and-llm` · **Tags:** `generation` `executor` `llm` `tool-loop` `observability` `pricing` `catalog` `sse`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

This entry covers `internal/generate` (task execution, executors, prompts, tool loop, catalog planning), `internal/llm` (OpenAI-compatible HTTP client, tool loop, SSE parsing, metering, responses protocol), and `internal/observe` (runtime event bus, progress files, redacted JSONL logs, run records, reference pricing). All three execution modes from `docs/AGENT_INTEGRATION.md:1-15` — interactive skill, agent CLI executor, direct API executor — share the same contract: plan → draft → validate → publish.

## Execution modes and executor profiles

`docs/AGENT_INTEGRATION.md:11-15` defines who spends the model budget in each mode; `docs/AGENT_INTEGRATION.md:57-87` lists the agent CLI presets (codex, omp, claude, opencode, agy, cursor, custom command).

The unified `Executor` interface is `internal/generate/executor.go:26-39`: `Name`, `By` (publish author), `Begin` (starts a `Session` with `Draft`/`Repair`), `Meter`, and `VerifiesReads` — the flag that says whether RepoWiki can observe the executor's own file reads (embedded model executor: yes; external agent CLI: no, only the work-tree fingerprint applies). `MetaProvider` and `ObserverAware` are optional interfaces (`internal/generate/executor.go:49-69`); `TextCompleter` provides single-shot completions for catalog planning.

- `ModelExecutor` (`internal/generate/executor.go:85-95`) targets direct API endpoints (`openai-chat` / `openai-responses`) via `userconfig.ExecutorProfile`; `NewModelExecutorFromProfile` wires the client, loop options, cache identity, and input limits.
- `AgentExecutor` (`internal/generate/executor.go:451-477`) runs one headless CLI invocation per task; `StripEnv` removes model-credential variables, `Fingerprint` verifies read-only behavior, and the omp overlay caps per-read lines and enables compaction (`buildOmpOverlayYAML`, `internal/generate/executor.go:581-605`).
- `AgentSession.Draft`/`Repair` (`internal/generate/executor.go:607-629`) place the static prompt prefix in the cached system prompt for omp (`invokeWithPrefix` with `AgentStaticPrefix`); repair appends the previous draft and `RepairPrompt`.
- `AgentExecutor.CompleteText` (`internal/generate/executor.go:659-675`) disables tools/LSP/MCP for catalog planning.

Preset override logic: `ResolveAgent` and `BuildAgentSpecE` (`internal/generate/executor.go:307-448`) map `type: agent` profiles to concrete `userconfig.Agent` commands; unsupported model/effort/profile overrides fail loudly rather than being silently ignored.

## Catalog planning and task scheduling

`Run` (`internal/generate/run.go:176-300`) plans via `eng.Plan`, writes a `ProgressSnapshot` to `progress.json`, and optionally drives `PlanProgressiveCatalog` when `ProgressiveCatalog` is enabled. `PlanProgressiveCatalog` (`internal/generate/catalog.go:55-300`) builds a Qoder-style multi-level catalog by calling `TextCompleter.CompleteText` at Level 0, then expanding expandable parents to Levels 1..MaxDepth; each level streams into `progress.json` and persists `catalog.json` for Pause/Resume. `CatalogToTasks` (`internal/generate/catalog.go:306-343`) converts catalog nodes into `plan.Task`s; `scopeStats`, `buildRepoDigest`, `buildScopeDigest`, `buildLevel0Prompt`, `buildChildLevelPrompt`, `parseCatalogNodes`, `sanitizeCatalogNode`, and `fallbackReadFiles` handle scope statistics, digest rendering, and LLM output validation.

Task scheduling: `Options` (`internal/generate/run.go:56-107`) exposes `Concurrency`, `Strategy` (`prefix-affinity`, `independent`, `module-group`), `ColdStartStaggerTimeout`, `MaxReadLines`, `MaxToolBytes`, `ContextTokens`, and `Progress`. `runTask` (`internal/generate/run.go:907-1024`) allocates a session ID, affinity group, emits lifecycle events, prepares the request, calls `Draft`, and on rejection loops through up to `Repairs` correction rounds before marking the task rejected.

## Prompt construction and input limits

The embedded executor's prompt layers are `internal/generate/prompt.go:109-114` (`SystemPrompt`), `ProjectContextPrompt` (`internal/generate/prompt.go:116-133` — task-independent JSON metadata), `AgentStaticPrefix` (`internal/generate/prompt.go:146-176` — the byte-identical cross-task prefix placed in the cached system prompt), `TaskPrompt` (`internal/generate/prompt.go:187-255` — per-task id, scope, read hints, stale sources, diffs, related entries, and the current entry body), and `RepairPrompt` (`internal/generate/prompt.go:258-263`). `ExtractEntry` (`internal/generate/prompt.go:281-309`) uses a fence-aware line parser to recover the entry from a model reply, preferring standalone `=== BEGIN RWIKI ENTRY ===` markers and falling back to unmarked YAML front-matter blocks.

Input limits: `MaxReadLines` bounds per-read line counts; `MaxToolBytes` caps one tool result (default 24000) and `MaxTurnToolOutput` caps cumulative per-turn tool output; `ContextTokens` (default 64000) drives context-epoch resets. `LoopOptions` (`internal/llm/loop.go:111-138`) exposes all of these; `NewModelExecutorFromProfile` wires `prof.MaxReadLines` and `prof.MaxToolBytes` into the loop.

## Tool-calling agent loop

The embedded executor exposes four read-only tools via `Tools`/`ToolsWithOptions` (`internal/generate/tools.go:541-680`): `list_files` (glob up to 400 paths), `read_file` (with versioned evidence tracking and read-range deduplication), `search_code` (regex search with capped results), and `read_knowledge` (fetch existing entries by id). All file access goes through `fsx.Root`, which confines paths to the project and applies exclusion policy; the tools cannot write, execute, or reach the network.

`ReadLog` (`internal/generate/tools.go:94-141`) records per-call read provenance with hash, line ranges, delivery epoch, and `DeliveryStatus` (from `internal/llm/loop.go:14-26`). Only `DeliveryConfirmed` of a complete `read_file` output advances the TOCTOU hash and grants citation authority; partial or truncated reads do not. `parseVerifiedReadRanges` (`internal/generate/tools.go:384-422`) extracts exact 1-based line numbers from a read's wire output, dropping partial tail lines when truncated. `authorizeEvidence` (`internal/generate/run.go:1164-1237`) is called on the stamped entry at publication time so a successful check cannot publish a different file version observed later.

The tool loop itself is `Client.Run` (`internal/llm/loop.go:249-600`): within each context epoch, sent messages are strictly append-only to preserve the KV prefix cache; when the request approaches the context budget an epoch reset evicts older turns while preserving the immutable static prefix and the latest protected tool batch. `LoopResult.VisibleToolStates` (`internal/llm/loop.go:152-156`) exposes which tool results the model actually saw in the final request.

## LLM client: SSE, responses protocol, retry, and usage

`llm.NewClient` (`internal/llm/client.go:395-432`) configures the HTTP client: no redirect following (3xx surfaces as non-retryable `StatusError`), gzip disabled by default, and cache-capability detection. `retryable` (`internal/llm/client.go:521-532`) retries 408/409/429/5xx and network errors; `ProtocolError` (malformed JSON, invalid gzip, SSE framing errors) is non-retryable.

SSE parsing (`internal/llm/sse.go:1-112`): `walkSSE` handles standard SSE framing plus legacy gateway framing where a bare JSON data line can precede the next `data:` line without a blank separator. Capped at 4 MiB per line, 8 MiB per event, 32768 events, 128 choices, and 128 tool calls. `isSSEPayload` detects SSE from the `Content-Type` header or a `data:`/`event:` prefix in the first 4096 bytes.

Responses protocol: `responsesBody` (`internal/llm/responses.go:8-90`) maps the shared transcript into `/responses` wire format (instructions, input messages, function_call / function_call_output tool events, tools, `tool_choice`, `max_output_tokens`, temperature, reasoning effort, cache params). `parseResponsesPayload` extracts the assistant message, finish reason, usage, and observed model. `Client.Complete` (`internal/llm/client.go:602-826`) unifies the chat-completions and responses paths behind a single `Request`/`Response` shape.

## Observability: event bus, progress, pricing, redaction

`observe.Bus` (`internal/observe/bus.go:35-128`) is a concurrency-safe, non-blocking ordered dispatcher: every `Emit` atomically assigns a strictly increasing `Sequence` number, sanitizes the event, and dispatches to bounded per-subscriber queues (default 4096 events) on dedicated drain goroutines. A stalled observer cannot hold model execution. `Bus.Record` hands a writer to the bus and returns an `EvidenceReceipt` (complete/incomplete/unavailable) independently of the run outcome.

`WorktreeStore` (`internal/observe/store.go`) persists run records (meta, summary, events JSONL) under `DefaultMaxRuns=50` with a 32 MiB event budget. `RunMeta` (`internal/observe/store.go:36-64`) captures executor, profile source, requested/observed model, protocol, cache hit rate, cost, and evidence receipt.

Progress: `ProgressSnapshot` (`internal/observe/progress.go:14-83`) is written to `progress.json` at every stage transition (`StageInitializing`, `StageCatalogPlanning`, `StageGenerating`, `StageCompleted`, `StagePaused`, `StageFailed`) and per-task status update; `CatalogNode` and `CatalogPlan` support multi-level catalog persistence in `catalog.json`.

Pricing: `EstimateCost` (`internal/observe/pricing.go:79-165`) computes a `CostSummary` with explicit `Basis` (`confirmed_billing`, `reference`, `conservative_estimate`, `subscription`, `unmeasured`); reference rates match on exact route + observed model (`LookupPrice`, `internal/observe/pricing.go:71-74`) and never inherit across aliases. Subscription CLI runs are labelled as quota, not API billing.

Redaction: `RedactText` (`internal/observe/redact.go:36-52`) scrubs bearer tokens, API-key header values, vendor token prefixes (OpenAI, Anthropic, GitHub, Slack, Google, AWS), JWTs, and PEM private keys before any event or log line is written. `SafeLabel` (`internal/observe/redact.go:54-66`) limits identifiers to short printable labels and omits credential-shaped values; `SessionLabel` (`internal/observe/redact.go:88-95`) hashes session IDs before logging.

## External agent CLI streaming

`agentStreamParser` (`internal/generate/agent_output.go:14-90`) incrementally parses `codex-json` and `omp-json` JSONL streams from agent CLI stdout, distinguishing per-turn delta usage from cumulative snapshots to avoid double-counting, and recording `agent.turn.*` and `agent.usage.observed` events onto the bus in real time. `maxAgentStream` caps the total stream size at 4× the 8 MiB `maxAgentOutput` bound.

```mermaid
flowchart TD
    A[Plan: eng.Plan] --> B[Catalog: PlanProgressiveCatalog]
    B --> C[Scheduler: runTask per task]
    C --> D{Executor type}
    D -->|ModelExecutor| E[Client.Run tool loop]
    E -->|read_file| F[fsx.Root + ReadLog]
    F -->|DeliveryConfirmed| G[authorizeEvidence]
    D -->|AgentExecutor| H[headless CLI invocation]
    H --> I[agentStreamParser JSONL]
    G --> J[Store: atomic publish]
    I --> J
    J --> K[observe.Bus: events + progress.json + JSONL log]
    K --> L[RunRecord + EvidenceReceipt]
```

## Extension points and pitfalls

- To add a new agent CLI preset, add an entry to `Presets` in `internal/generate/executor.go` and handle its override flags in `BuildAgentSpecE`; unsupported flags must return an error, not a silent default.
- To add a new executor profile type, implement `Executor` plus optional `MetaProvider`, `ObserverAware`, and `TextCompleter`; `Run` picks up the capabilities via interface assertions.
- Context-epoch resets in `Client.Run` evict older turns; tools that rely on prior reads must use `Versioned`/`ContextAware` delivery callbacks so clipped or evicted results are re-fetched rather than assumed visible.
- `ReadLog` only grants citation authority on `DeliveryConfirmed` of a complete `read_file` call; `search_code` and `list_files` results are localization summaries, not evidence.
- SSE parsing rejects responses exceeding the per-line/event caps; gateways that misframe SSE will surface `ProtocolError` and will not be retried.

## Related Pages

- [System Architecture & Design Decisions](architecture)

<details>
<summary>Cited Source Files (57)</summary>

- [`internal/generate/run.go:176-300`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L176-L300)
- [`internal/generate/executor.go:26-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L26-L79)
- [`internal/generate/executor.go:307-448`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L307-L448)
- [`internal/generate/executor.go:451-477`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L451-L477)
- [`internal/generate/executor.go:607-675`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L607-L675)
- [`internal/generate/catalog.go:55-120`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L55-L120)
- [`internal/generate/prompt.go:109-263`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L109-L263)
- [`internal/generate/tools.go:94-141`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L94-L141)
- [`internal/generate/tools.go:541-600`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L541-L600)
- [`internal/generate/tools.go:384-422`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L384-L422)
- [`internal/generate/agent_output.go:14-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L14-L90)
- [`internal/llm/client.go:395-432`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/client.go#L395-L432)
- [`internal/llm/client.go:511-564`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/client.go#L511-L564)
- [`internal/llm/loop.go:111-168`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/loop.go#L111-L168)
- [`internal/llm/loop.go:249-268`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/loop.go#L249-L268)
- [`internal/llm/responses.go:8-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/responses.go#L8-L90)
- [`internal/llm/sse.go:1-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/sse.go#L1-L112)
- [`internal/observe/bus.go:35-128`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/bus.go#L35-L128)
- [`internal/observe/pricing.go:1-98`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/pricing.go#L1-L98)
- [`internal/observe/redact.go:11-95`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/redact.go#L11-L95)
- [`internal/observe/store.go:20-73`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/store.go#L20-L73)
- [`internal/observe/progress.go:14-83`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/progress.go#L14-L83)
- [`docs/AGENT_INTEGRATION.md:1-83`](https://github.com/edynasty/RepoWiki/blob/main/docs/AGENT_INTEGRATION.md#L1-L83)
- [`docs/RUNTIME_OBSERVABILITY.md:1-83`](https://github.com/edynasty/RepoWiki/blob/main/docs/RUNTIME_OBSERVABILITY.md#L1-L83)
- [`docs/AGENT_INTEGRATION.md:1-15`](https://github.com/edynasty/RepoWiki/blob/main/docs/AGENT_INTEGRATION.md#L1-L15)
- [`docs/AGENT_INTEGRATION.md:11-15`](https://github.com/edynasty/RepoWiki/blob/main/docs/AGENT_INTEGRATION.md#L11-L15)
- [`docs/AGENT_INTEGRATION.md:57-87`](https://github.com/edynasty/RepoWiki/blob/main/docs/AGENT_INTEGRATION.md#L57-L87)
- [`internal/generate/executor.go:26-39`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L26-L39)
- [`internal/generate/executor.go:49-69`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L49-L69)
- [`internal/generate/executor.go:85-95`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L85-L95)
- [`internal/generate/executor.go:581-605`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L581-L605)
- [`internal/generate/executor.go:607-629`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L607-L629)
- [`internal/generate/executor.go:659-675`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L659-L675)
- [`internal/generate/catalog.go:55-300`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L55-L300)
- [`internal/generate/catalog.go:306-343`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L306-L343)
- [`internal/generate/run.go:56-107`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L56-L107)
- [`internal/generate/run.go:907-1024`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L907-L1024)
- [`internal/generate/prompt.go:109-114`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L109-L114)
- [`internal/generate/prompt.go:116-133`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L116-L133)
- [`internal/generate/prompt.go:146-176`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L146-L176)
- [`internal/generate/prompt.go:187-255`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L187-L255)
- [`internal/generate/prompt.go:258-263`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L258-L263)
- [`internal/generate/prompt.go:281-309`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L281-L309)
- [`internal/llm/loop.go:111-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/loop.go#L111-L138)
- [`internal/generate/tools.go:541-680`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L541-L680)
- [`internal/llm/loop.go:14-26`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/loop.go#L14-L26)
- [`internal/generate/run.go:1164-1237`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1164-L1237)
- [`internal/llm/loop.go:249-600`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/loop.go#L249-L600)
- [`internal/llm/loop.go:152-156`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/loop.go#L152-L156)
- [`internal/llm/client.go:521-532`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/client.go#L521-L532)
- [`internal/llm/client.go:602-826`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/client.go#L602-L826)
- [`internal/observe/store.go:36-64`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/store.go#L36-L64)
- [`internal/observe/pricing.go:79-165`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/pricing.go#L79-L165)
- [`internal/observe/pricing.go:71-74`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/pricing.go#L71-L74)
- [`internal/observe/redact.go:36-52`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/redact.go#L36-L52)
- [`internal/observe/redact.go:54-66`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/redact.go#L54-L66)
- [`internal/observe/redact.go:88-95`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/redact.go#L88-L95)

</details>
