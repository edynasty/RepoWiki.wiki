# Executor Configuration and Budgets

> Contract for RepoWiki's per-user YAML configuration in internal/userconfig: path resolution, strict single-document validation with secret-scrubbed YAML errors, named Direct API and Agent CLI profiles, legacy compatibility, RWIKI_LLM_* isolation, layered budget resolution, credential env collection, and exact-model reference pricing validation. Read before changing executor selection, env overrides, budget limits, or pricing config.

## Trust Boundary and File Loading

`internal/userconfig` owns per-user settings that decide where source code is sent, which agent CLI executes, and what may spend money ([`internal/userconfig/userconfig.go:1-58`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L1-L58)). Repositories never supply these settings; a project can only narrow what RepoWiki reads ([`internal/userconfig/userconfig.go:659-725`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L659-L725)).

`Path` selects the first matching location ([`internal/userconfig/userconfig.go:174-202`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L174-L202)):
1. `$RWIKI_CONFIG` (returned via `filepath.Abs`).
2. `$RWIKI_HOME/config.yaml` (returned via `filepath.Abs`).
3. `<os.UserConfigDir()>/rwiki/config.yaml`.

`Load` starts from `Config{Version: 1}` when the file does not exist (`fs.ErrNotExist`), otherwise reads and decodes exactly one YAML document with `dec.KnownFields(true)` ([`internal/userconfig/userconfig.go:204-247`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L204-L247)). A second document causes an explicit error. All `RWIKI_*` environment overrides (`EnvHome`, `EnvConfig`, `EnvBaseURL`, `EnvModel`, `EnvAPIKey`, `EnvProtocol`, `EnvReasoningEffort`, `EnvExecutor`) avoid colliding with unrelated `REPOWIKI_*` variables ([`internal/userconfig/userconfig.go:174-185`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L174-L185)). After decoding, `Load` writes `RWIKI_LLM_BASE_URL`, `RWIKI_LLM_MODEL`, `RWIKI_LLM_PROTOCOL`, and `RWIKI_LLM_REASONING_EFFORT` onto `cfg.Model` (legacy block) and writes `RWIKI_EXECUTOR` onto both `cfg.DefaultExecutor` and `cfg.Executor`, then calls `cfg.Validate(path)`. `RWIKI_LLM_API_KEY` is never stored in `Config`; `ExecutorProfile.APIKey` and `Config.APIKey` read it directly from the environment ahead of `api_key_env` ([`internal/userconfig/userconfig.go:402-469`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L402-L469)).

Decode failures pass through `configYAMLError` ([`internal/userconfig/userconfig.go:249-275`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L249-L275)), which inspects `*yaml.TypeError` and emits only `line <n>: unknown field <name>` (when `<name>` contains only letters, digits, `_`, or `-`) or `line <n>: incompatible value or duplicate field`, falling back to `<path>: invalid YAML configuration`. Raw scalar values are never echoed, preventing accidental secret leakage in error output.

```mermaid
flowchart LR
  Path["Path (RWIKI_CONFIG / RWIKI_HOME / UserConfigDir)"] --> Load["Load (KnownFields, single doc, configYAMLError)"]
  Load --> Validate["Config.Validate (api / agent / pricing)"]
  Validate --> Resolve["ResolveExecutor"]
  Resolve -->|"type: api"| APIEnv["applyEnvToAPIProfile (RWIKI_LLM_*)"]
  APIEnv --> ModelExec["generate.NewModelExecutorFromProfile"]
  Resolve -->|"type: agent"| AgentSpec["generate.BuildAgentSpecE"]
  AgentSpec --> AgentEnv["AgentExecutor.environment (strip RWIKI_LLM_*, REPOWIKI_LLM_*, AllAPIKeyEnvs)"]
  Validate --> Budget["ResolveBudget (flag > executor > global > default)"]
  Validate --> Price["observe.LookupPrice / EstimateCost"]
```

## Config Schema and Profile Validation

`Config` holds `version` (must be `1`), `default_executor`, `executors` (named `ExecutorProfile` map), global `budget`, `concurrency`, `pricing` (`map[string]observe.PriceEntry`), and legacy v1 fields `executor`, `model`, and `agents` ([`internal/userconfig/userconfig.go:60-88`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L60-L88), [`internal/userconfig/userconfig.go:122-172`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L122-L172)). The `Agent` struct also declares two `yaml:"-"` fields not populated from the config file: `ResumeAGYRepairs bool`, described as a capability of the built-in stream-json preset only, and `OMPCacheMode string` (auto/on/off for the built-in OMP preset; a custom command may emit the same JSONL but owns its own tools and routing) ([`internal/userconfig/userconfig.go:154-165`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L154-L165)).

`ExecutorProfile` defines two mutually exclusive profile types ([`internal/userconfig/userconfig.go:91-120`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L91-L120), [`internal/userconfig/userconfig.go:333-396`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L333-L396)):

- **Direct API (`type: api`)**: supports `protocol` (`openai-chat` default via `EffectiveProtocol`, or `openai-responses`), `base_url` (HTTP/HTTPS with hostname and no userinfo, query, or fragment), `model`, `api_key_env` (no `=`, NUL, CR/LF, space, or tab), `headers`, `context_tokens`, `max_output_tokens`, `temperature`, `reasoning_effort`, `max_steps`, `final_tool_choice`, and `cache` (`CacheConfig`). Must not set `preset`, `profile`, or `command`. Validation invokes `llm.ValidateCacheConfig` ([`internal/userconfig/userconfig.go:277-331`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L277-L331)) against `llm.Config` and `llm.CacheConfig` ([`internal/llm/client.go:332-377`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/client.go#L332-L377)). Note `cache.account` is not passed to `llm.ValidateCacheConfig`; `generate.NewModelExecutorFromProfile` folds `profileName`, `api_key_env`, and `cache.account` into `CacheIdentity` while defaulting `context_tokens` to `64000`, `max_output_tokens` to `8192`, `max_steps` to `12`, and scaling `max_tool_bytes` into `MaxToolOutput` / `2 * MaxTurnToolOutput` ([`internal/generate/executor.go:105-154`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L105-L154)).
- **Agent CLI (`type: agent`)**: requires `preset` or `command` (with non-blank `command[0]` when set), and supports `profile`, `model`, `reasoning_effort`, `env`, and `billing_mode: subscription` (the only accepted value, rejected on API profiles). Must not set `base_url`, `api_key_env`, `protocol`, `headers`, or `final_tool_choice`. `CacheConfig.Validate(false)` still permits `cache.enabled` (`""`, `"auto"`, `"on"`, `"off"`, case-insensitive) on agent profiles, while forbidding `cache.key`, `cache.retention`, and `cache.account` ([`internal/userconfig/userconfig.go:277-331`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L277-L331)).

Shared rules in `Config.Validate` ([`internal/userconfig/userconfig.go:333-396`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L333-L396)):
- Profile names cannot be blank, `"model"`, or start with `"agent:"`.
- `ValidateModelOptions` rejects leading `-`, whitespace, or control characters in `model`, `reasoning_effort`, and `profile`; `CacheConfig.Validate` applies the same token syntax check to `cache.key`, `cache.retention`, and `cache.account`.
- Legacy `model` is checked via `LegacyModelProfile().validateAPI()` (which omits `final_tool_choice` and shared limits absent from `Model`), and each legacy `agents.<name>` must have a non-blank `command[0]` ([`internal/userconfig/userconfig.go:333-396`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L333-L396), [`internal/userconfig/userconfig.go:402-469`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L402-L469)).
- `Config.Validate` does not constrain `default_executor`, `concurrency`, `budget`, `temperature`, or preset names; `generate.BuildAgentSpecE` rejects unknown presets and unsupported overrides at execution time ([`internal/generate/executor.go:353-391`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L353-L391)).

## Executor Resolution and Environment Isolation

`ResolveExecutor` resolves `choice` (or `EffectiveDefault`, which prefers `default_executor` over legacy `executor`) into a `ResolvedExecutor{Name, Profile, Source, FromLegacy}` ([`internal/userconfig/userconfig.go:471-513`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L471-L513)), returning `(zero, false, nil)` when unset and an error on unknown names ([`internal/userconfig/userconfig.go:514-584`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L514-L584)):

| Order | Match | Result `Source` | `FromLegacy` | `RWIKI_LLM_*` applied? |
|---|---|---|---|---|
| 1 | `executors[choice]` | `SourceProfile` (`"profile"`) | `false` | Only if `type: api` |
| 2 | `choice == "model"` | `SourceLegacy` (`"legacy"`) if `ModelConfigured()` or fallback unset; `SourceProfile` if falling back to an API `default_executor` | `true` (or `false` on named fallback) | Yes (via `Load` or `applyEnvToAPIProfile`) |
| 3 | `agent:<name>` | `SourceProfile` (`executors[name]` with `type: agent`), else `SourceLegacy` (`agents[name]`), else `SourceAgentNative` (`"agent-native"`, bare preset) | `false` / `true` / `true` | No |
| 4 | `choice == "codex"` | `SourceLegacy` if `agents["codex"]` exists; else `SourceRecommended` (`"recommended"`: `gpt-6-luna`, `medium`, timeout `0`) | `true` / `false` | No |

Note the subtle difference between the built-in unconfigured `codex` shorthand (`RecommendedCodexTimeoutSeconds = 0`, no per-task timeout) and the commented `Example` written by `rwiki config init` (`timeout_seconds: 300`) ([`internal/userconfig/userconfig.go:1-58`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L1-L58), [`internal/userconfig/userconfig.go:659-725`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L659-L725)).

`applyEnvToAPIProfile` injects `RWIKI_LLM_BASE_URL`, `RWIKI_LLM_MODEL`, `RWIKI_LLM_PROTOCOL`, and `RWIKI_LLM_REASONING_EFFORT` exclusively into Direct API profiles ([`internal/userconfig/userconfig.go:586-620`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L586-L620)). For subprocess isolation, `AllAPIKeyEnvs` returns a sorted, deduplicated list of every `api_key_env` referenced by legacy `model` or any `executors` profile ([`internal/userconfig/userconfig.go:586-620`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L586-L620)). `AgentExecutor.environment` drops every `RWIKI_LLM_*` and `REPOWIKI_LLM_*` variable from `os.Environ()` along with `StripEnv`, sets isolation defaults (`RWIKI_AGENT=1`, `OPENVIKING_MEMORY_ENABLED=false`, `OPENVIKING_BYPASS_SESSION=1`), and then applies profile `Spec.Env` entries on top so explicit overrides win ([`internal/generate/executor.go:1099-1138`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L1099-L1138)).

## Budgets and Reference Pricing

`ResolveBudget(flag, execBudget, globalBudget, defaults)` resolves `MaxRequests` and `MaxTokens` independently with precedence `flag > executor > global > default` ([`internal/userconfig/userconfig.go:632-657`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L632-L657)). At each level, `0` inherits from the next lower level and any negative value (conventionally `-1`) selects unlimited, returned as `0`. For external Agent CLIs, `max_requests` bounds invocations while token usage is post-hoc observed or unmeasured ([`internal/userconfig/userconfig.go:659-725`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L659-L725)).

`Config.Pricing` maps an exact observed model string to `observe.PriceEntry` ([`internal/userconfig/userconfig.go:60-88`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L60-L88), [`internal/observe/pricing.go:15-33`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/pricing.go#L15-L33)). `Config.Validate` rejects blank keys, non-finite (`NaN`/`Inf`) or negative rates across all five rate fields (`uncached_input_per_m`, `cached_input_per_m`, `cache_write_per_m`, `output_per_m`, `reasoning_per_m`), and any `cache_write_mode` other than `""`, `"replacement"` (`observe.WriteReplacement`), or `"surcharge"` (`observe.WriteSurcharge`) ([`internal/userconfig/userconfig.go:333-396`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L333-L396)).

Metadata completeness is enforced at lookup/estimation time rather than config load: `observe.LookupPrice` requires a non-empty exact match on `route`, `provider`, `currency`, `price_source`, and `effective_date`, and `observe.EstimateCost` returns `CostUnmeasured` if `cache_write > 0` without a `cache_write_mode`, if cache-write reporting is absent when a mode is configured, or if `replacement` writes exceed uncached input ([`internal/observe/pricing.go:70-121`](https://github.com/edynasty/RepoWiki/blob/main/internal/observe/pricing.go#L70-L121)). Under `replacement`, `cacheWrite` is subtracted from `uncached` before multiplying; under `surcharge`, it is billed on top of uncached input.

## Related Pages

- [Generation, LLM Client, and Observability](generation-and-runtime)
- [Task Orchestration and Executors](generation-and-runtime--generation-orchestration)
- [Direct API Client, Caching, and Metering](generation-and-runtime--llm-client-and-metering)
- [Observability Bus, Events, and Logs](generation-and-runtime--observability-and-run-logs)
