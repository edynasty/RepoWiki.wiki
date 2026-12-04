# Tool-Calling Agent Loop & Prompt Construction

> The execution surface RepoWiki hands to an LLM executor or external coding agent: read-only tools with dedup and delivery tracking, the static/dynamic prompt split that keeps cache prefixes byte-identical, per-turn input caps, JSONL stream parsing of agent output, and how rejected entries feed targeted section-patch repair. Read it before changing tool limits, prompt layout, or agent output handling.

**Kind:** `module` · **Entry ID:** `generation-and-llm/agent-loop-and-prompts` · **Tags:** `agent-loop` `tools` `prompts` `llm` `stream-parsing` `repair` `dedup`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

`internal/generate` turns one knowledge task into an executor reply and back
into a validated entry. This entry covers the agent-facing half: the tool set
(`tools.go`), prompt assembly and reply extraction (`prompt.go`), external
agent stream parsing (`agent_output.go`), the input limits enforced before a
turn is sent, and how validation errors become repair prompts. The
mechanism choices mirror `docs/research/AGENT_MECHANISMS.md:78-84`: task
handoff to a headless agent with a per-agent adapter, schema/JSON-event
output tiers, universal guards (hard timeout, read-only sandbox, fresh
session, fail-closed on invalid output), and a single retry with the
validator error appended.

## Tool definitions and dispatch

`ToolsWithOptions(root, log, knowledge, opts)` (`internal/generate/tools.go:548-900`)
builds the read-only tool set for the embedded executor; all access goes
through `fsx.Root`, which confines paths to the project and applies the
exclusion policy — the tools cannot write, execute, or reach the network
(`internal/generate/tools.go:545-547`).

- `list_files`: glob over `root.Files()`, one path plus size per line, at
  most 400 lines then `[N more; use a narrower glob]`
  (`internal/generate/tools.go:655-694`).
- `read_file`: `Versioned`/`ContextAware` hooks with a per-call line cap.
  `prepareReadWithLimit` clamps `end_line` to `from + lineLimit - 1` and sets
  `capped`, rendered as `[continues; read from line N]`
  (`internal/generate/tools.go:503-538`, `internal/generate/tools.go:629-652`).
  Re-reading the same range at the same file hash returns an `[already read
  …]` reminder instead of the content
  (`internal/generate/tools.go:704-738`); the reminder replaces the earlier
  output only while that output is still model-visible — after context
  compaction elides it, the re-read returns content again. This is verified by
  `TestReadDedupObeysCompaction`, which walks epoch reset, re-read,
  dedup, and reminder-displacement cases against real wire requests
  (`internal/generate/tools_dedup_test.go:45-98`,
  `internal/generate/tools_dedup_test.go:107-134`).
- `search_code`: RE2 over text files, `path:line: text` for at most 80
  matches, files read with a 1 MiB cap; it only notes the file snapshot hash
  for TOCTOU tracking and never grants citation authority
  (`internal/generate/tools.go:809-880`).
- `read_knowledge`: delegates to a `KnowledgeReader` callback for existing
  entries (`internal/generate/tools.go:470`, `internal/generate/tools.go:882-898`).

Defaults: `maxListed=400`, `maxMatches=80`, `maxReadLines=400`,
`maxSearchedFile=1<<20` (`internal/generate/tools.go:472-477`). `ToolOptions.MaxReadLines`
overrides the per-call read cap (0 = 400) to keep per-turn new input bounded
for prompt-cache hit rate; the executor wires the profile's `MaxReadLines`
into it (`internal/generate/tools.go:489-495`, `internal/generate/executor.go:216-225`).

### Delivery tracking and evidence

`ReadLog` (`internal/generate/tools.go:114-336`) is per-task evidence:
`recordConfirmedDelivery` stores `ToolEvidenceRecord`s and advances versioned
TOCTOU hashes only for confirmed, complete-line `read_file` deliveries
(`internal/generate/tools.go:192-237`). `MissingRanges`/`CoversVersion` answer
whether a cited line interval was actually delivered intact at the exact file
hash; ranges from other file versions never satisfy the request. The
tool-side hooks `RecomputeState`/`OnDelivery`/`OnDelivered` resolve the
pending read (by call ID, state, or generated-output prefix) and feed
verified ranges back to the log
(`internal/generate/tools.go:754-807`). Truncation is handled in
`parseVerifiedReadRanges`: when output was clipped, a tail line without a
trailing newline is dropped, and with `origLines` each delivered line must
match byte-for-byte so mid-line or mid-UTF-8 truncation is never counted as
a complete line (`internal/generate/tools.go:384-422`).

## Prompt construction and trusted boundaries

`SystemPrompt()` is the embedded executor's static system message: role,
`rules`, tool guidance, the entry-format reference, and the output contract
between `=== BEGIN RWIKI ENTRY ===` / `=== END RWIKI ENTRY ===`
(`internal/generate/prompt.go:108-114`,
`internal/generate/prompt.go:101-106`).

`AgentPrompt(r) = AgentStaticPrefix(r) + TaskPrompt(r)`
(`internal/generate/prompt.go:182-184`). The static prefix — static
instructions, rules, entry format, output contract, and the deterministic
`ProjectContextPrompt` — is byte-identical across all tasks of a run so
external agent CLIs maximize prefix cache reuse; `Request.ContextTokens`,
`MaxReadLines`, and `MaxToolBytes` are run-wide constants for the same reason
(`internal/generate/prompt.go:146-176`,
`internal/generate/prompt.go:24-64`). `TaskPrompt` appends the dynamic part:
task verb/id/kind/scope, `Read first` hints (line counts and symbol
outlines), related entries, stale sources, update/moved hints, diff, and the
current entry for refresh/extend
(`internal/generate/prompt.go:187-255`).

Trusted boundary: `ProjectContextPrompt` JSON-escapes project name, language,
exclusions, and overview with per-field byte caps (256/64/1024/4096,
UTF-8-safe cut via `promptMetadata`), so repository-provided data is
rendered as JSON data, never free-standing instructions
(`internal/generate/prompt.go:116-144`). `TestTrustedPromptBoundaryOnBothWires`
asserts on both OpenAI chat and responses protocols that the trusted
instructions/system layer contains no repository metadata and that the
shared user context is stable across sibling tasks
(`internal/generate/trusted_prompt_test.go:16-75`).

## Reply extraction

`ExtractEntry(reply)` is a deterministic, fence-aware line parser
(`internal/generate/prompt.go:265-309`): it peels one outer code fence that
encloses standalone markers (`internal/generate/prompt.go:311-347`), then
scans `extractMarkedBlocks` (`internal/generate/prompt.go:351-451`) which
ignores markers inside nested fences, treats a second BeginMarker as an
abandoned block, and flags truncation when a BeginMarker has no matching
EndMarker. The last marked block with YAML front-matter delimiters wins;
with no markers it falls back to an unmarked `kind:` front-matter block
(`internal/generate/prompt.go:453-510`). `RepairPrompt(issues)` turns a
rejection into either a full-correction ask or, when the reply may be a
section patch, a fix-only ask
(`internal/generate/prompt.go:257-263`).

## Input limits before a turn is sent

Per tool turn, new input is bounded by: the read cap (`MaxReadLines`,
default 400, verified at 60 lines in
`internal/generate/input_limits_test.go:15-43`), the 400/80 match caps, and
`root.MaxReadBytes` on each file read. Run-wide budgets flow from the
executor profile: `ContextTokens` (default 64000) and `MaxToolBytes` →
`llm.LoopOptions.MaxToolOutput` / `MaxTurnToolOutput = MaxToolBytes*2`
(`internal/generate/executor.go:135-142`); a byte-truncated `read_file`
result means only intact lines count as read, so citations of the truncated
tail are rejected `source_unread`
(`internal/generate/cache_phase2_test.go:112-176`). The external-agent
prompt repeats the caps as guidance — reads of at most `MaxReadLines` lines,
2–3 targeted slices per turn, 4–6 tool turns total, and a `~ContextTokens`
window (`internal/generate/prompt.go:151-162`, asserted in
`internal/generate/input_limits_test.go:45-89`).

For agent *output*, `agentStreamParser` (`internal/generate/agent_output.go`)
is itself capped: `maxAgentStream = 4 * maxAgentOutput` bytes retained, one
line over `maxAgentOutput` raises `agent_line_limit`, accumulated text over
the limit raises `agent_answer_limit`, and anything retained-but-oversized
drains without storage, raising `agent_stream_limit`
(`internal/generate/agent_output.go:90-150`,
`internal/generate/agent_output.go:460-484`,
`internal/generate/agent_output.go:570-583`).

## Agent output parsing

`agentStreamParser` incrementally parses `codex-json` and `omp-json` JSONL
from external agent CLIs into `agentParseResult`: assistant text, observed
turns/tool calls, session ID, and reconciled token usage
(`internal/generate/agent_output.go:14-75`,
`internal/generate/agent_output.go:169-185`). Key invariants:

- **No double counting.** Per-turn delta usage goes through
  `addTurnUsage`; a cumulative snapshot goes through `snapshot`, a
  high-water mark on the same ledger, so a regression cannot replay counted
  usage (`internal/generate/agent_output.go:263-285`,
  `internal/generate/agent_output.go:622-640`).
- **Session boundaries.** `setSession` snapshots the previous session's
  ledger and `Result()` sums known per-session ledgers
  (`internal/generate/agent_output.go:223-237`,
  `internal/generate/agent_output.go:187-221`); OMP's `agent_end` re-emitting
  the run's messages is only replayed when no model requests were observed
  (`internal/generate/agent_output.go:543-554`).
- **Dedup and completeness flags.** `duplicate()` suppresses repeated
  event IDs; missing input/output usage sets `UsagePartial`; mixed model
  names clear `ObservedModel`
  (`internal/generate/agent_output.go:248-261`,
  `internal/generate/agent_output.go:336-484`,
  `internal/generate/agent_output.go:496-620`).
- **Real-time events.** `emit`/`emitUsage` publish `observe.Event`s
  (turn start/complete, tool completed, usage snapshot with cache hit rate)
  while the subprocess is still running
  (`internal/generate/agent_output.go:287-334`).

## Output errors feeding repair

A rejected entry's issues are first run through `planTargetedRepair`
(`internal/generate/repair.go:104-206`). When every blocking error is
strictly localized to a proper subset of uniquely-headed body sections
(citation/`source_unread`/missing/excluded-source codes mappable via `line N:`
prefixes or body citations), the repair prompt offers a section-patch
format: `=== BEGIN RWIKI SECTION PATCH ===` with a `base_digest` (16-hex
sha256 prefix of the rejected draft) binding the patch to that exact draft,
and only the affected `=== SECTION: … ===` blocks. Any structural,
front-matter, secret, size, or conflict error falls back to full-entry
repair via `RepairPrompt`, which asks for the complete corrected entry
between the markers, one retry with the validator error appended per the
AGENT_MECHANISMS universal guards; otherwise the task fails closed rather
than guessing (`internal/generate/prompt.go:257-263`,
`internal/generate/repair.go:144-187`,
`docs/research/AGENT_MECHANISMS.md:78-84`).

```mermaid
flowchart LR
  subgraph build
    R["Request (prompt.go:24-64)"] --> SP["AgentStaticPrefix (byte-identical)"]
    R --> TP["TaskPrompt (dynamic tail)"]
    SP --> AP["AgentPrompt"]
  end
  AP --> EX["Executor: llm.LoopWithOptions tools.go:548-900"]
  EX --> RL["ReadLog delivery tracking (tools.go:192-237)"]
  EX --> RP["reply: ExtractEntry (prompt.go:281-309)"]
  RP -->|external agent stdout| SP2["agentStreamParser (agent_output.go:54-75)"]
  RP --> V["knowledge validation"]
  V -->|issues| RR["planTargetedRepair / RepairPrompt (repair.go:108)"]
  RR --> EX
```

## Related Pages

- [Generation Pipeline, LLM Executors & Observability](generation-and-llm)

<details>
<summary>Cited Source Files (53)</summary>

- [`docs/research/AGENT_MECHANISMS.md:78-84`](https://github.com/edynasty/RepoWiki/blob/main/docs/research/AGENT_MECHANISMS.md#L78-L84)
- [`internal/generate/tools.go:548-900`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L548-L900)
- [`internal/generate/tools.go:545-547`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L545-L547)
- [`internal/generate/tools.go:655-694`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L655-L694)
- [`internal/generate/tools.go:503-538`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L503-L538)
- [`internal/generate/tools.go:629-652`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L629-L652)
- [`internal/generate/tools.go:704-738`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L704-L738)
- [`internal/generate/tools_dedup_test.go:45-98`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools_dedup_test.go#L45-L98)
- [`internal/generate/tools_dedup_test.go:107-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools_dedup_test.go#L107-L134)
- [`internal/generate/tools.go:809-880`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L809-L880)
- [`internal/generate/tools.go:470`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L470)
- [`internal/generate/tools.go:882-898`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L882-L898)
- [`internal/generate/tools.go:472-477`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L472-L477)
- [`internal/generate/tools.go:489-495`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L489-L495)
- [`internal/generate/executor.go:216-225`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L216-L225)
- [`internal/generate/tools.go:114-336`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L114-L336)
- [`internal/generate/tools.go:192-237`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L192-L237)
- [`internal/generate/tools.go:754-807`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L754-L807)
- [`internal/generate/tools.go:384-422`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/tools.go#L384-L422)
- [`internal/generate/prompt.go:108-114`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L108-L114)
- [`internal/generate/prompt.go:101-106`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L101-L106)
- [`internal/generate/prompt.go:182-184`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L182-L184)
- [`internal/generate/prompt.go:146-176`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L146-L176)
- [`internal/generate/prompt.go:24-64`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L24-L64)
- [`internal/generate/prompt.go:187-255`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L187-L255)
- [`internal/generate/prompt.go:116-144`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L116-L144)
- [`internal/generate/trusted_prompt_test.go:16-75`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/trusted_prompt_test.go#L16-L75)
- [`internal/generate/prompt.go:265-309`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L265-L309)
- [`internal/generate/prompt.go:311-347`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L311-L347)
- [`internal/generate/prompt.go:351-451`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L351-L451)
- [`internal/generate/prompt.go:453-510`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L453-L510)
- [`internal/generate/prompt.go:257-263`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L257-L263)
- [`internal/generate/input_limits_test.go:15-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/input_limits_test.go#L15-L43)
- [`internal/generate/executor.go:135-142`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L135-L142)
- [`internal/generate/cache_phase2_test.go:112-176`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/cache_phase2_test.go#L112-L176)
- [`internal/generate/prompt.go:151-162`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/prompt.go#L151-L162)
- [`internal/generate/input_limits_test.go:45-89`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/input_limits_test.go#L45-L89)
- [`internal/generate/agent_output.go:90-150`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L90-L150)
- [`internal/generate/agent_output.go:460-484`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L460-L484)
- [`internal/generate/agent_output.go:570-583`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L570-L583)
- [`internal/generate/agent_output.go:14-75`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L14-L75)
- [`internal/generate/agent_output.go:169-185`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L169-L185)
- [`internal/generate/agent_output.go:263-285`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L263-L285)
- [`internal/generate/agent_output.go:622-640`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L622-L640)
- [`internal/generate/agent_output.go:223-237`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L223-L237)
- [`internal/generate/agent_output.go:187-221`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L187-L221)
- [`internal/generate/agent_output.go:543-554`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L543-L554)
- [`internal/generate/agent_output.go:248-261`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L248-L261)
- [`internal/generate/agent_output.go:336-484`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L336-L484)
- [`internal/generate/agent_output.go:496-620`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L496-L620)
- [`internal/generate/agent_output.go:287-334`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/agent_output.go#L287-L334)
- [`internal/generate/repair.go:104-206`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/repair.go#L104-L206)
- [`internal/generate/repair.go:144-187`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/repair.go#L144-L187)

</details>
