# Unified Executor Profiles: Skills, Agent CLIs & API Executors

> The Executor abstraction in internal/generate with per-user named profiles: three interchangeable entry producers (in-agent interactive skill, headless agent CLI, direct OpenAI-compatible API) and the llm.Client's two wire protocols. Read before changing how entries are generated, how executors are resolved and launched, or how model requests are metered and budgeted.

**Kind:** `architecture` · **Entry ID:** `generation-and-llm/unified-executor-profiles` · **Tags:** `executor` `llm` `profiles` `openai` `agent-cli` `metering` `budget`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Executor abstraction

The engine plans and validates knowledge but never runs a model itself: ADR-0005 (`docs/adr/0005-executors-decoupled-from-the-engine.md:11-35`) fixes three interchangeable producers — the user's agent (interactive skill, zero RepoWiki model calls), an external agent CLI run headless, and an embedded API executor. Nothing an executor returns is trusted; all entries pass the same validation and atomic publication.

The contract is `Executor` plus `Session` (`internal/generate/executor.go:24-47`): `Name`/`By` (report and authorship), `Begin(req, log) Session`, and `Session.Draft(ctx)` / `Session.Repair(ctx, issues)` returning the entry text, and a corrected draft after a rejection. `Meter()` shares the run-wide `llm.Meter`; `VerifiesReads()` states whether the executor's file reads are observable — true for `ModelExecutor` (every read goes through a hash-logging tool), false for `AgentExecutor` (the agent's own tools are unobservable, so only the work-tree fingerprint applies). Optional capabilities: `MetaProvider` returns `ExecutorMeta` distinguishing requested vs observed model and `profileSource`, `ObserverAware` wires an `observe.Bus`, and `TextCompleter` runs one tool-free completion for catalog planning (`internal/generate/executor.go:49-79`).

## Profile resolution

Profiles live in per-user config (`executors:` + `default_executor`), never in the repository. ADR-0009 freezes the selection precedence: CLI `--model` / `--reasoning-effort` > `RWIKI_LLM_*` env (api profiles only, never applied to agents) > selected profile > legacy `model:` / global defaults > the built-in recommended codex default (`docs/adr/0009-unified-executor-profiles.md:23-47`). Legacy `executor:`/`agents:` fields remain as fallbacks.

- **Agent side.** `ResolveAgent` checks `cfg.Executors[name]` for `type: agent` (building via `BuildAgentSpec`), then legacy `cfg.Agents`, then the built-in `Presets` map (`internal/generate/executor.go:305-318`). `BuildAgentSpecE` expands a `type: agent` profile onto a preset: codex inserts `-m`/`-c model_reasoning_effort=…`/`-p` before the `-` stdin sentinel; omp inserts `--model`/`--thinking`/`--profile` before `{prompt}`; claude/opencode accept only `--model`; agy/cursor/custom `command` accept no overrides, which are hard errors (CLI exit 2) rather than silently dropped flags (`internal/generate/executor.go:336-448`).
- **API side.** `NewModelExecutorFromProfile` turns a `type: api` profile into a `ModelExecutor`: it errors when `base_url`+`model` are unset, resolves `api_key_env`, applies defaults (64k context tokens, 8192 max output, 12 max tool steps), derives `CacheIdentity` from profile name + key env + cache account, and validates cache config (`internal/generate/executor.go:104-153`). The CLI wires both: `internal/cli/commands_generate.go` picks `NewModelExecutorFromProfile` or `BuildAgentSpecE` from the resolved profile.

Built-in presets run agents read-only with RepoWiki config disabled (`--no-tools --no-rules --no-skills …`): codex (`codex exec --sandbox read-only --ephemeral … -C {dir} -o {out} -` with JSONL stdout), omp (`omp -p --mode json --tools read,grep,glob --cwd {dir} {prompt}`), plus claude, opencode, agy, cursor (`internal/generate/executor.go:287-300`).

## What each executor owns

**ModelExecutor** owns process-less model routing: `Begin` constructs the confined read-only tools bound to the task's `ReadLog`; `modelSession.Draft` builds the static system/project-context prefix plus task prompt and runs the client's tool loop; `Repair` appends the rejection feedback and re-runs with a reduced `MaxSteps` (`internal/generate/executor.go:217-272`). `CompleteText` issues one tool-free completion reusing the executor's client and cache key (`internal/generate/executor.go:199-214`).

**AgentExecutor** owns process management. `invokeWithOptions` (a) refuses `{prompt}` argv over `maxArgvPrompt` (32 KiB, clear of Linux `MAX_ARG_STRLEN`), (b) fingerprints the work tree before running — a fingerprint failure fails the task, it is never skipped, (c) substitutes `{dir}`/`{out}`/`{prompt}`, injects omp-specific read-line caps and a compaction overlay YAML, and appends `--append-system-prompt` for static prefixes, (d) starts the child in its own process group with the configured timeout (unset means no per-task timeout; callers cancel via ctx), and (e) parses stdout through `newAgentStreamParser` for `codex-json`/`omp-json` usage or caps plain stdout at 8 MiB (`internal/generate/executor.go:631-637, 684-896`). Afterwards it re-fingerprints the tree even after timeout/cancellation and fails with `agent_tree_modified` on any change; `{out}` files are read back through `fsx` (symlink-safe) (`internal/generate/executor.go:919-972`). Credential isolation: every `RWIKI_LLM_*`/`REPOWIKI_LLM_*` variable and each profile's `api_key_env` is stripped from the subprocess via `StripEnv` (`internal/generate/executor.go:466-477`).

**The engine** owns the rest: task planning, prompts, `Request` contents, repair issues, evidence validation, and publication — executors merely return text. The integration contract (who runs the model, who writes entries, where tokens spend) is mapped in `docs/AGENT_INTEGRATION.md:11-15`.

## Direct-API path in internal/llm

`Client` speaks two protocols per `Config.Protocol`: `openai-chat` (`/chat/completions`) and `openai-responses` (`/responses`), both stateless, sharing one tool loop and retry policy; `body` dispatches and `endpointURL` picks the path suffix (`internal/llm/client.go:828-881`).

Request shaping:
- `chatBody` emits `stream:false`, `tools`/`tool_choice` (default `auto`), `max_tokens`, `temperature`, `reasoning_effort`, plus cache params; `ToolChoice:"none"` with tools is rejected when the endpoint cannot support it (`internal/llm/client.go:828-874`).
- `responsesBody` maps the shared transcript onto the Responses wire: system messages collapse into `instructions`, assistant tool calls become `function_call` items, tool results become `function_call_output`, and `reasoning_effort` becomes `reasoning:{effort}` (`internal/llm/responses.go:8-90`).
- `Message.MarshalJSON` emits `"content": null` for tool-only assistant messages (strict servers) and preserves `reasoning_content` across tool turns; `StaticMessage`/`ProjectContextMessage`/`RepairMessage` mark the prefix-stability boundaries the cache logic uses (`internal/llm/client.go:35-94`). `Request` carries per-call overrides (`MaxTokens`, `ContextTokens`, `ToolChoice`, `PromptCacheKey`, `Scope`) that never enlarge client-level caps (`internal/llm/client.go:296-330`).

Admission and settlement: `Complete` refuses requests whose client-side `EstimateRequestTokens` exceeds `effectiveContextTokens` (a request may tighten, never enlarge, the configured budget), then for every attempt calls `Meter.Dispatch` (reserving prompt + max output) before any HTTP; exhaustion emits `EventBudgetExhausted` and returns `ErrBudget`. On success, `Meter.EndWithScope` settles against reported usage — missing or partial usage charges the reservation — and the observed model is recorded for `ExecutorMeta` (`internal/llm/client.go:599-729`).

Transport: `NewClient` clones the default transport with `DisableCompression: true` (so gateways default to `Accept-Encoding: identity`) and never follows redirects, keeping `api-key`-style headers on the original host. `once` adds Bearer auth, caps responses at 32 MiB, transparently decompresses in-cap gzip, and rejects unexpected SSE on the Responses API. Retries use exponential backoff honoring `Retry-After` for 408/409/429/5xx only; `ProtocolError` (malformed JSON, provider error, unsupported tool choice) is non-retryable (`internal/llm/client.go:395-432, 511-543, 883-945`). `parseResponsesPayload` normalizes `output` items into one `Message` with text parts, tool calls, finish reason and `Usage` (`internal/llm/responses.go:92-185`).

## Metering honesty

Per ADR-0009 §5: direct-API metering is `exact`/`estimated` (pre-reserved, conservatively settled); agent CLIs report `observed` usage parsed from their JSONL via `meter.AddObservedTurnsWithScope`, or `unmeasured` when the CLI emits no usage (`internal/generate/executor.go:890-896`). RepoWiki cannot halt an external CLI mid-turn, so a positive budget is never claimed as enforced for them (`docs/adr/0009-unified-executor-profiles.md:76-82`).

## Pitfalls

- Unsupported overrides (`--reasoning-effort` on claude/opencode, any override on agy/cursor/custom commands) are hard errors by design; do not "fix" by silently dropping flags (`internal/generate/executor.go:405-436`).
- `{prompt}` argv is visible in `ps` to local users; prefer stdin-based commands and keep prompts under `maxArgvPrompt` (`internal/generate/executor.go:694-696`).
- Fingerprint failures must fail the task, not be skipped, including after timeout or cancellation (`internal/generate/executor.go:919-932`).
- `Request.ContextTokens` only shrinks the client cap; `EffectiveProtocol`/precedence changes break the frozen order in ADR-0009.

```mermaid
flowchart LR
  cfg["user config: executors / default_executor"] --> cli["CLI: resolve profile + --model/--reasoning-effort"]
  cli -->|type: api| m["ModelExecutor + llm.Client (openai-chat / openai-responses)"]
  cli -->|type: agent| b["BuildAgentSpecE -> Presets (codex, omp, claude, ...)"]
  b --> a["AgentExecutor: subprocess + JSONL stream parser + fingerprint"]
  m --> s1["Session.Draft / Repair"]
  a --> s2["Session.Draft / Repair"]
  s1 --> eng["engine: validate, stamp evidence, publish"]
  s2 --> eng
```

Profile expansion, override rejection, and dual-protocol construction are covered by `internal/generate/executor_profiles_test.go` (`internal/generate/executor_profiles_test.go:39-65, 232-313`).

<details>
<summary>Cited Source Files (28)</summary>

- [`docs/adr/0005-executors-decoupled-from-the-engine.md:11-35`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0005-executors-decoupled-from-the-engine.md#L11-L35)
- [`docs/adr/0009-unified-executor-profiles.md:23-64`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0009-unified-executor-profiles.md#L23-L64)
- [`internal/generate/executor.go:24-47`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L24-L47)
- [`internal/generate/executor.go:49-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L49-L79)
- [`docs/adr/0009-unified-executor-profiles.md:23-47`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0009-unified-executor-profiles.md#L23-L47)
- [`internal/generate/executor.go:305-318`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L305-L318)
- [`internal/generate/executor.go:336-448`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L336-L448)
- [`internal/generate/executor.go:104-153`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L104-L153)
- [`internal/cli/commands_generate.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_generate.go)
- [`internal/generate/executor.go:287-300`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L287-L300)
- [`internal/generate/executor.go:217-272`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L217-L272)
- [`internal/generate/executor.go:199-214`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L199-L214)
- [`internal/generate/executor.go:919-972`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L919-L972)
- [`internal/generate/executor.go:466-477`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L466-L477)
- [`docs/AGENT_INTEGRATION.md:11-15`](https://github.com/edynasty/RepoWiki/blob/main/docs/AGENT_INTEGRATION.md#L11-L15)
- [`internal/llm/client.go:828-881`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/client.go#L828-L881)
- [`internal/llm/client.go:828-874`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/client.go#L828-L874)
- [`internal/llm/responses.go:8-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/responses.go#L8-L90)
- [`internal/llm/client.go:35-94`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/client.go#L35-L94)
- [`internal/llm/client.go:296-330`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/client.go#L296-L330)
- [`internal/llm/client.go:599-729`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/client.go#L599-L729)
- [`internal/llm/responses.go:92-185`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/responses.go#L92-L185)
- [`internal/generate/executor.go:890-896`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L890-L896)
- [`docs/adr/0009-unified-executor-profiles.md:76-82`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0009-unified-executor-profiles.md#L76-L82)
- [`internal/generate/executor.go:405-436`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L405-L436)
- [`internal/generate/executor.go:694-696`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L694-L696)
- [`internal/generate/executor.go:919-932`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L919-L932)
- [`internal/generate/executor_profiles_test.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor_profiles_test.go)

</details>
