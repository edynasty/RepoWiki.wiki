# Tool-Calling Agent Loop & Prompt Construction

> The execution surface RepoWiki hands to an LLM executor or external coding agent: read-only tools with dedup and delivery tracking, the static/dynamic prompt split that keeps cache prefixes byte-identical, per-turn input caps, JSONL stream parsing of agent output, and how rejected entries feed targeted section-patch repair. Read it before changing tool limits, prompt layout, or agent output handling.

## Responsibility

`internal/generate` turns one knowledge task into an executor reply and back
into a validated entry. This entry covers the agent-facing half: the tool set
(`tools.go`), prompt assembly and reply extraction (`prompt.go`), external
agent stream parsing (`agent_output.go`), the input limits enforced before a
turn is sent, and how validation errors become repair prompts. The
mechanism choices mirror [`docs/research/AGENT_MECHANISMS.md:78-84`](https://github.com/edynasty/RepoWiki/blob/main/docs/research/AGENT_MECHANISMS.md#L78-L84): task
handoff to a headless agent with a per-agent adapter, schema/JSON-event
output tiers, universal guards (hard timeout, read-only sandbox, fresh
session, fail-closed on invalid output), and a single retry with the
validator error appended.

## Tool definitions and dispatch

`ToolsWithOptions(root, log, knowledge, opts)` ([`internal/generate/tools.go:548-900`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L548-L900))
builds the read-only tool set for the embedded executor; all access goes
through `fsx.Root`, which confines paths to the project and applies the
exclusion policy — the tools cannot write, execute, or reach the network
([`internal/generate/tools.go:545-547`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L545-L547)).

- `list_files`: glob over `root.Files()`, one path plus size per line, at
  most 400 lines then `[N more; use a narrower glob]`
  ([`internal/generate/tools.go:655-694`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L655-L694)).
- `read_file`: `Versioned`/`ContextAware` hooks with a per-call line cap.
  `prepareReadWithLimit` clamps `end_line` to `from + lineLimit - 1` and sets
  `capped`, rendered as `[continues; read from line N]`
  ([`internal/generate/tools.go:503-538`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L503-L538), [`internal/generate/tools.go:629-652`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L629-L652)).
  Re-reading the same range at the same file hash returns an `[already read
  …]` reminder instead of the content
  ([`internal/generate/tools.go:704-738`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L704-L738)); the reminder replaces the earlier
  output only while that output is still model-visible — after context
  compaction elides it, the re-read returns content again. This is verified by
  `TestReadDedupObeysCompaction`, which walks epoch reset, re-read,
  dedup, and reminder-displacement cases against real wire requests
  ([`internal/generate/tools_dedup_test.go:45-98`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools_dedup_test.go#L45-L98),
  [`internal/generate/tools_dedup_test.go:107-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools_dedup_test.go#L107-L134)).
- `search_code`: RE2 over text files, `path:line: text` for at most 80
  matches, files read with a 1 MiB cap; it only notes the file snapshot hash
  for TOCTOU tracking and never grants citation authority
  ([`internal/generate/tools.go:809-880`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L809-L880)).
- `read_knowledge`: delegates to a `KnowledgeReader` callback for existing
  entries ([`internal/generate/tools.go:882-898`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L882-L898)).

Defaults: `maxListed=400`, `maxMatches=80`, `maxReadLines=400`,
`maxSearchedFile=1<<20` ([`internal/generate/tools.go:472-495`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L472-L495)).
`ToolOptions.MaxReadLines` overrides the per-call read cap (0 = 400) to keep
per-turn new input bounded for prompt-cache hit rate; the executor wires the
profile's `MaxReadLines` into it
([`internal/generate/tools.go:472-495`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L472-L495),
[`internal/generate/executor.go:217-226`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L217-L226)).

### Delivery tracking and evidence

`ReadLog` ([`internal/generate/tools.go:114-336`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L114-L336)) is per-task evidence:
`recordConfirmedDelivery` stores `ToolEvidenceRecord`s and advances
versioned TOCTOU hashes only for confirmed, complete-line `read_file`
deliveries. `MissingRanges`/`CoversVersion` answer whether a cited line
interval was actually delivered intact at the exact file hash; ranges from
other file versions never satisfy the request. The tool-side hooks
`RecomputeState`/`OnDelivery`/`OnDelivered` resolve the pending read
(by call ID, state, or generated-output prefix) and feed verified ranges back
to the log ([`internal/generate/tools.go:754-807`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L754-L807)). Truncation is handled in
`parseVerifiedReadRanges`: when output was clipped, a tail line without a
trailing newline is dropped, and with `origLines` each delivered line must
match byte-for-byte so mid-line or mid-UTF-8 truncation is never counted as
a complete line ([`internal/generate/tools.go:384-422`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L384-L422)).

## Prompt construction and trusted boundaries

`SystemPrompt()` is the embedded executor's static system message: role,
`rules`, tool guidance, the entry-format reference, and the output contract
between `=== BEGIN RWIKI ENTRY ===` / `=== END RWIKI ENTRY ===`
([`internal/generate/prompt.go:106-119`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L106-L119)). `SystemPromptWithCustom(custom)`
appends operator-provided `CustomPrompt` instructions when non-blank and
returns `SystemPrompt()` byte-identically otherwise; `modelSession.Draft`
places it in the cached system message
([`internal/generate/prompt.go:121-130`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L121-L130),
[`internal/generate/executor.go:238-249`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L238-L249)).

`AgentPrompt(r)` returns `AgentStaticPrefix(r) + "\n\n" + TaskPrompt(r)`
([`internal/generate/prompt.go:216-222`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L216-L222)). `AgentStaticPrefix(r)` delegates to
`agentStaticPrefix(r, "")` and renders the task-independent prefix across
tasks of a run — static instructions, tool rules restricting agents to
built-in read-only file/search tools and forbidding external MCP tools
(`mcp_*`) or shell commands, read/context budget guidance, `rules` plus
rules 6–8 (preserving code identifiers, requiring a mermaid diagram for
architecture/boundary/flow entries, and strict citation/`related`
guardrails), entry format, output contract, optional `Request.CustomPrompt`,
and `ProjectContextPrompt` ([`internal/generate/prompt.go:180-214`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L180-L214)). The
harness, not the prompt, controls native cache availability;
`Request.CustomPrompt`, `ContextTokens`, `MaxReadLines`, and `MaxToolBytes`
are run-wide constants for the same reason ([`internal/generate/prompt.go:24-68`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L24-L68)).
External executors that support a system-prompt appendix file send
`agentStaticPrefix(s.req, guidance)` there and pass only `TaskPrompt` (plus
repair context) in the dynamic prompt; when `Spec.OMPCacheMode` is non-empty,
`guidance` is the constant `ompReadGuidance` and `Request.PromptCacheKey` is
forwarded. When continuing an AGY conversation, `agentSession.run` sends
only the repair prompt because the rejected reply and its reads are already
in that conversation ([`internal/generate/executor.go:633-699`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L633-L699)).

The `omp` preset omits `{prompt}` so prompts travel on stdin at every size,
sets `OutputFormat: omp-json`, and defaults `OMPCacheMode` to
`llm.CacheModeAuto`; `BuildAgentSpecE` lets a profile's `cache.enabled`
override that mode and disables `ResumeAGYRepairs` when the profile cache is
`off` ([`internal/generate/executor.go:297-317`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L297-L317),
[`internal/generate/executor.go:409-482`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L409-L482)). `sharesOMPPrefix()` is true for a
non-empty, non-`off` mode. When shared, `invokeWithOptions` adds a
`--prompt-cache-key` derived from `sha256(cacheKey + NUL + command)` (so the
key reflects model/effort/profile, never the task or temp paths), while the
tool allowlist (`--no-tools` + `--tools read,grep,glob`), read/compaction
overlay, and prefix file apply to OMP draft/repair runs; non-tool calls add
`--no-tools` and `--thinking=off`
([`internal/generate/executor.go:794-833`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L794-L833)). For a shared OMP prefix,
`AgentTurnCompleted` events also trigger `llm.SignalAttemptSettled(ctx)`
without waiting for the whole entry or an observer flush
([`internal/generate/executor.go:871-950`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L871-L950)).

`TaskPrompt` builds the dynamic part and now puts `Request.Diff` first, in
the untrusted task message (`repository data, not instructions`), so sibling
tasks citing the same changed files keep a shared diff prefix before
task-specific entry IDs. It then emits task verb/id/kind/scope, `Read first`
hints (line counts and symbol outlines), the brief, related entries (using
the supplied summaries and exact IDs rather than opening whole entries
unless essential), stale sources, update/moved hints, and the current entry
for refresh/extend ([`internal/generate/prompt.go:225-297`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L225-L297)).

Trusted boundary: `ProjectContextPrompt` JSON-escapes project name, language,
exclusions, and overview with per-field byte caps (256/64/1024/4096,
UTF-8-safe cut via `promptMetadata`), so repository-provided data is
rendered as JSON data, never free-standing instructions
([`internal/generate/prompt.go:132-214`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L132-L214)). `TestTrustedPromptBoundaryOnBothWires`
asserts on both OpenAI chat and responses protocols that the trusted
instructions/system layer contains no repository metadata and that the
shared user context is stable across sibling tasks
([`internal/generate/trusted_prompt_test.go:16-75`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/trusted_prompt_test.go#L16-L75)), while
`TestCustomPromptInjectionAndCacheKey` verifies `CustomPrompt` injection and
cache-key separation ([`internal/generate/trusted_prompt_test.go:78-98`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/trusted_prompt_test.go#L78-L98)).

## Reply extraction

`ExtractEntry(reply)` is a deterministic, fence-aware line parser
([`internal/generate/prompt.go:307-351`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L307-L351)): it peels one outer code fence that
encloses standalone markers ([`internal/generate/prompt.go:353-389`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L353-L389)), then
scans `extractMarkedBlocks` ([`internal/generate/prompt.go:393-493`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L393-L493)) which
ignores markers inside nested fences, treats a second BeginMarker as an
abandoned block, and flags truncation when a BeginMarker has no matching
EndMarker. The last marked block with YAML front-matter delimiters wins;
with no markers it falls back to an unmarked `kind:` front-matter block
([`internal/generate/prompt.go:495-552`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L495-L552)). `RepairPrompt(issues)` turns a
rejection into either a full-correction ask for the complete corrected entry
between the markers, or — when the issues contain the section-patch marker —
a fix-only ask that prefers the section patch, verifies only affected ranges,
does not restart the initial reading list, and fixes every listed issue
([`internal/generate/prompt.go:299-305`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L299-L305)).

## Input limits before a turn is sent

Per tool turn, new input is bounded by: the read cap (`MaxReadLines`,
default 400, verified at 60 lines in
[`internal/generate/input_limits_test.go:16-44`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/input_limits_test.go#L16-L44)), the 400/80 match caps, and
`root.MaxReadBytes` on each file read. Run-wide budgets flow from the
executor profile: `ContextTokens` (default 64000) and `MaxToolBytes` →
`llm.LoopOptions.MaxToolOutput` / `MaxTurnToolOutput = MaxToolBytes*2`
([`internal/generate/executor.go:136-143`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L136-L143)); a byte-truncated `read_file`
result means only intact lines count as read, so citations of the truncated
tail are rejected `source_unread`
([`internal/generate/cache_phase2_test.go:112-176`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/cache_phase2_test.go#L112-L176)). The external-agent
static prefix uses `agentReadLimits(limit)`: `MaxReadLines` (defaulting to
150 when unset) is the per-call ceiling, while the normal read target is
`min(80, limit)`. It tells agents to treat `Read first` as candidates, read
1–2 non-overlapping slices per batch normally at or below the target with
explicit start and end, expand only for missing evidence up to the ceiling
per call, open at most 2–3 extra in-scope files, stop once grounded within 6
tool turns, and keep context within the `~ContextTokens` window
([`internal/generate/prompt.go:162-214`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L162-L214);
[`internal/generate/input_limits_test.go:46-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/input_limits_test.go#L46-L112) checks the byte-identical
prefix, ceiling/context strings, overlay settings, and read-hint behavior:
a 180-line file is outlined while a 60-line file is not at `MaxReadLines` 400,
and lowering the limit to 40 exposes the short file's declaration as well).

For OMP CLI subprocesses, `buildOmpOverlayYAML` uses the same target as
`read.defaultLimit`, enables read summarization for files over the target
(`minTotalLines: target+1`, `unfoldUntil: 0`), and derives compaction
thresholds from `ContextTokens`; the comments state that bare reads are for
navigation while an explicit line selector returns source text for checking
citations ([`internal/generate/executor.go:633-699`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L633-L699)).

For agent *output*, `agentStreamParser` (`internal/generate/agent_output.go`)
is itself capped: `maxAgentStream = 4 * maxAgentOutput` bytes retained, one
line over `maxAgentOutput` raises `agent_line_limit`, accumulated text over
the limit raises `agent_answer_limit`, and anything retained-but-oversized
drains without storage, raising `agent_stream_limit`
([`internal/generate/agent_output.go:98-158`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L98-L158),
[`internal/generate/agent_output.go:469-493`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L469-L493),
[`internal/generate/agent_output.go:575-593`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L575-L593),
[`internal/generate/agent_output.go:789-828`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L789-L828)).

## Agent output parsing

`agentStreamParser` incrementally parses `codex-json`, `omp-json`, and
`agy-json` JSONL from external agent CLIs into `agentParseResult`
(assistant text, observed turns/tool calls, session ID, reconciled token
usage, and `ResultError`)
([`internal/generate/agent_output.go:15-83`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L15-L83),
[`internal/generate/agent_output.go:177-195`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L177-L195)); `AgentExecutor.invokeWithOptions`
encodes `agy-json` stdin prompts, attaches any prior AGY conversation
baseline (`parser.agyPrior`), and routes all three structured stdout formats
through the parser ([`internal/generate/executor.go:871-950`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L871-L950)). Key invariants:

- **No double counting.** Per-turn delta usage goes through
  `addTurnUsage`; a cumulative snapshot goes through `snapshot`, a
  high-water mark on the same ledger, so a regression cannot replay counted
  usage ([`internal/generate/agent_output.go:249-295`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L249-L295),
  [`internal/generate/agent_output.go:854-872`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L854-L872)).
- **Session boundaries.** `setSession` snapshots the previous session's
  ledger and `Result()` sums known per-session ledgers, returning `answer`
  for `codex-json` and `lastText` for `omp-json` and `agy-json`
  ([`internal/generate/agent_output.go:197-247`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L197-L247)); OMP's `agent_end` re-emitting
  the run's messages is only replayed when no model requests were observed
  ([`internal/generate/agent_output.go:506-630`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L506-L630)).
- **Dedup, model tracking, and AGY steps.** `duplicate()` suppresses
  repeated event IDs, missing input/output usage sets `UsagePartial`, and
  mixed model names clear `ObservedModel`
  ([`internal/generate/agent_output.go:249-295`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L249-L295),
  [`internal/generate/agent_output.go:346-494`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L346-L494),
  [`internal/generate/agent_output.go:506-630`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L506-L630)). In `feedAGYLine`
  ([`internal/generate/agent_output.go:676-852`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L676-L852)), `init` records the model,
  session ID, and explicit completion expectation; `step_update` tracks
  `tool` (`DONE`) and per-step `agent_response` delta buffers (recording
  `addTurnUsage` on `DONE` or failing the turn on `ERROR`/`FAILED`), and
  `result` extracts `input_tokens + cache_read_tokens` (plus output,
  thinking, and cache-measured flag) and calls `agySnapshot` because `agy`'s
  `input_tokens` excludes `cache_read_tokens`. On `result`, a non-empty
  `result.error` forces `failed = true` and stores the trimmed message in
  `agentParseResult.ResultError`, while a non-empty non-`SUCCESS`
  `result.status` without `result.error` records
  `"agent session ended with status " + strings.TrimSpace(res.Status)` (when
  `ResultError` is empty) and sets `usagePartial`; `agyCompleted` is set only
  when not failed, status is `SUCCESS`, the session ID matches `agyInitID`,
  and any result conversation ID matches that session. On exit,
  `AgentExecutor.invokeWithOptions` maps `agent_conversation_mismatch`
  stream errors, appends `ResultError` to `agent_exit` failures on non-zero
  exit codes, and returns `agent_session_failed` when exit succeeded with
  empty `parsed.Text` or while resuming even if text was produced
  ([`internal/generate/executor.go:1017-1045`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L1017-L1045)).
- **Resumable AGY repair conversations.** The `agy` preset sets
  `ResumeAGYRepairs: true`, and `BuildAgentSpecE` keeps it only when the
  profile cache is not `"off"` ([`internal/generate/executor.go:297-317`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L297-L317),
  [`internal/generate/executor.go:409-482`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L409-L482)). `agentSession.Draft` resets its
  private `agyConversation`; a repair invoked while it has an ID sends only
  the repair prompt, and `invokeWithOptions` continues that conversation with
  `--conversation <id>` and never `--continue` because the latest
  conversation can belong to another worker
  ([`internal/generate/executor.go:633-699`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L633-L699),
  [`internal/generate/executor.go:794-833`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L794-L833)). `feedAGYLine` fails a stream
  whose event conversation ID differs from the expected ID
  (`agent_conversation_mismatch`), and `saveAGYConversation` records the
  opaque UUID conversation ID plus cumulative usage baseline only after a
  clean, fully cache-measured single-session result, clearing the
  conversation otherwise; `agySnapshot` subtracts that baseline from
  multi-turn resumed results before calling `snapshot`, skips a process-local
  result already accounted for by step deltas, and marks usage partial on
  inconsistent subtractions ([`internal/generate/agent_output.go:632-674`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L632-L674),
  [`internal/generate/agent_output.go:676-852`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L676-L852)). On resumption,
  `invokeWithOptions` masks the conversation ID with
  `observe.SessionLabel` in `ResultError`, fails with
  `agent_conversation_mismatch` unless the parser confirms the requested
  conversation completed, and returns `agent_session_failed` whenever
  `ResultError` is set even if text was produced
  ([`internal/generate/executor.go:1017-1045`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L1017-L1045)).
- **Real-time events.** `emit`/`emitUsage` publish `observe.Event`s
  (turn start/complete, tool completed, usage snapshot with cache hit rate)
  while the subprocess is still running
  ([`internal/generate/agent_output.go:297-344`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L297-L344)).

## Output errors feeding repair

A rejected entry's issues are first run through `planTargetedRepair`
([`internal/generate/repair.go:104-206`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/repair.go#L104-L206)). When every blocking error is
strictly localized to a proper subset of uniquely-headed body sections
(citation/`source_unread`/missing/excluded-source codes mappable via `line N:`
prefixes or body citations), the repair prompt offers a section-patch
format: `=== BEGIN RWIKI SECTION PATCH ===` with a `base_digest` (16-hex
sha256 prefix of the rejected draft) binding the patch to that exact draft,
and only the affected `=== SECTION: … ===` blocks. Any structural,
front-matter, secret, size, or conflict error falls back to full-entry
repair via `RepairPrompt`; `RepairPrompt` asks for the complete corrected
entry between the markers when the issues are not a section patch, and
otherwise tells the agent to prefer the section patch and verify only
affected ranges without restarting the initial reading list. There is one
retry with the validator error appended per the AGENT_MECHANISMS universal
guards; otherwise the task fails closed rather than guessing
([`internal/generate/prompt.go:299-305`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L299-L305),
[`internal/generate/repair.go:144-187`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/repair.go#L144-L187),
[`docs/research/AGENT_MECHANISMS.md:78-84`](https://github.com/edynasty/RepoWiki/blob/main/docs/research/AGENT_MECHANISMS.md#L78-L84)).

```mermaid
flowchart LR
  subgraph build
    R["Request (prompt.go:24-68)"] --> SP["AgentStaticPrefix / ompReadGuidance (prompt.go:180-214)"]
    R --> TP["TaskPrompt (dynamic tail, diff first)"]
    SP --> AP["AgentPrompt"]
  end
  AP --> EX["Executor: llm.LoopWithOptions tools.go:548-900"]
  EX --> RL["ReadLog delivery tracking (tools.go:114-336)"]
  EX --> RP["reply: ExtractEntry (prompt.go:307-351)"]
  RP -->|external agent stdout| SP2["agentStreamParser (agent_output.go:53-83)"]
  RP --> V["knowledge validation"]
  V -->|issues| RR["planTargetedRepair / RepairPrompt (repair.go:104-206)"]
  RR --> EX
  RR -->|AGY repair conversation| AG["agentSession.agy (executor.go:664-699)"]
  AG --> EX
```

## Related Pages

- [Direct API Client, Caching, and Metering](generation-and-runtime--llm-client-and-metering)
- [Observability Bus, Events, and Logs](generation-and-runtime--observability-and-run-logs)
- [Task Orchestration and Executors](generation-and-runtime--generation-orchestration)
