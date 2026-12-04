# User Config, Executor Profiles & Budgets

> Per-user RepoWiki configuration at <UserConfigDir>/rwiki/config.yaml: named executor profiles (Direct API and Agent CLI), default executor, budgets and cache pricing. Read it before changing how RepoWiki picks or resolves an executor, reads API keys from environment, or enforces per-run limits.

**Kind:** `interface` · **Entry ID:** `config-workspaces-skill/user-executor-config` · **Tags:** `userconfig` `executor` `profile` `budget` `pricing` `api` `agent-cli` `validation`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

`internal/userconfig` loads the per-user configuration that decides where
source code is sent and what may spend money, so it deliberately never comes
from a repository — a project may only narrow what RepoWiki reads
(`internal/userconfig/userconfig.go:1-6`). The package exposes one config
type, executor resolution, budget combination, and strict validation of
executor/cache/pricing settings.

## File location and loading

`Path()` resolves in order: `$RWIKI_CONFIG` (absolute path), then
`$RWIKI_HOME/config.yaml` when set, then the platform user configuration
directory `<UserConfigDir>/rwiki/config.yaml`
(`internal/userconfig/userconfig.go:182-197`). `Load()` treats a missing file
as defaults (`Config{Version: 1}`), decodes strictly with
`KnownFields(true)`, rejects multi-document YAML, then applies env overrides
(`RWIKI_LLM_BASE_URL`, `RWIKI_LLM_MODEL`, `RWIKI_LLM_PROTOCOL`,
`RWIKI_LLM_REASONING_EFFORT`, `RWIKI_EXECUTOR`) and runs
`(*Config).Validate` (`internal/userconfig/userconfig.go:199-242`). YAML
decoder errors are sanitized so raw scalar values (potentially secrets) never
reach the message — `configYAMLError` keeps only line numbers and unknown
field names (`internal/userconfig/userconfig.go:244-270`).

## Types

`Config` (`internal/userconfig/userconfig.go:60-88`) holds `version` (must be
1), `default_executor`, the `executors` profile map, a global `budget`,
`concurrency` (default 2), `pricing` (reference rates keyed by exact observed
model), and legacy v1 fields `executor` / `model` / `agents`.

`ExecutorProfile` (`internal/userconfig/userconfig.go:91-120`) has two
valid types:

- **`api`** (const `ExecutorAPI`): `protocol` (`openai-chat` default or
  `openai-responses`, constants at
  `internal/userconfig/userconfig.go:33-37`, decoupled from model vendors),
  `base_url`, `model`, `api_key_env` (name of an env var — the key is never
  stored in a file), plus `headers`, `context_tokens`, `max_output_tokens`,
  `temperature`, `reasoning_effort`, `max_steps`, `final_tool_choice`.
- **`agent`** (const `ExecutorAgent`): an external Agent CLI, either a
  `preset` (`codex`, `omp`, `claude`, `opencode`, `agy`, `cursor`) with
  optional `model`/`reasoning_effort` overrides, or a custom `command` with
  `env`; agent CLIs reuse their own login/auth, so agent profiles must not
  set `base_url`, `api_key_env`, `protocol`, `headers`, or
  `final_tool_choice`.

Shared fields: `timeout_seconds`, `max_read_lines`, `max_tool_bytes`,
`budget`, `cache` (`CacheConfig` at
`internal/userconfig/userconfig.go:122-129`: `enabled` is `auto`/`on`/`off`,
plus `key`, `retention`, `account` — the latter three only valid on API
profiles). `billing_mode: subscription` is accepted only on agent profiles.

## Executor resolution

`(*Config).ResolveExecutor`
(`internal/userconfig/userconfig.go:494-579`) turns a `--executor` choice
(or `EffectiveDefault`, itself `default_executor` falling back to legacy
`executor`) into a `ResolvedExecutor` whose `Source` is one of
`profile`, `recommended`, `agent-native`, or `legacy`
(`internal/userconfig/userconfig.go:50-57`). Precedence:

1. A named `executors:` profile always wins; API profiles get `RWIKI_LLM_*`
   env overrides via `applyEnvToAPIProfile`
   (`internal/userconfig/userconfig.go:581-595`), agent profiles do not, so
   Direct API settings cannot leak into external CLIs.
2. Shorthand `"model"` resolves the legacy `model:` block
   (`LegacyModelProfile`, `internal/userconfig/userconfig.go:448-464`) with
   `SourceLegacy`/`FromLegacy`.
3. Shorthand `"agent:<name>"` resolves a named agent profile, a legacy
   `agents.<name>` command, else a built-in preset that inherits the CLI's
   native model/reasoning (`SourceAgentNative`).
4. Shorthand `"codex"` with no user-defined profile resolves to the
   recommended low-cost Codex default: `gpt-6-luna`, `medium` reasoning
   effort, `TimeoutSeconds` 0 — no timeout override is imposed, the CLI's
   native timeout behavior applies (constants
   `RecommendedCodexModel`/`RecommendedCodexReasoningEffort`/
   `RecommendedCodexTimeoutSeconds` at
   `internal/userconfig/userconfig.go:39-48`, `SourceRecommended`).

An unknown name is an error; an empty default returns
`(zero, false, nil)`. `DefaultExecutor` being empty is meaningful:
interactive Skill sessions need no executor, while unattended `generate`/
`update` commands require `--executor`
(`internal/userconfig/userconfig.go:63-67`).

```mermaid
flowchart LR
  CLI["--executor / default_executor"] --> R["ResolveExecutor"]
  R --> P["named executors profile (SourceProfile)"]
  R --> M["legacy 'model' block (SourceLegacy)"]
  R --> A["'agent:<preset>' native (SourceAgentNative)"]
  R --> C["'codex' recommended: gpt-6-luna/medium, no timeout override (SourceRecommended)"]
  P --> ENV["RWIKI_LLM_* overrides (api only)"]
  ENV --> OUT["ResolvedExecutor"]
  M --> OUT
  A --> OUT
  C --> OUT
```

## Keys, budgets, pricing

API keys resolve as `RWIKI_LLM_API_KEY` first, then the profile's
`api_key_env` (`ExecutorProfile.APIKey`,
`internal/userconfig/userconfig.go:413-423`; legacy equivalent at
`internal/userconfig/userconfig.go:430-440`). `AllAPIKeyEnvs`
(`internal/userconfig/userconfig.go:597-615`) collects every referenced
key-env name so spawned agent subprocesses can strip them all
(`internal/userconfig/userconfig_test.go:81-85`).

`ResolveBudget` (`internal/userconfig/userconfig.go:627-652`) combines flag,
executor-level, global, and built-in budgets field by field with precedence
flag > executor > global > default; a negative value means unlimited
(returned as 0), zero inherits. The test pins the behavior: executor
`max_requests: 80` beats global 200 while global `max_tokens: 2000000`
fills the unset executor field, and a flag `-1` yields 0
(`internal/userconfig/userconfig_test.go:86-94`). `pricing` entries are
validated as non-negative, non-NaN/Inf rates and `cache_write_mode` as
`replacement` or `surcharge` (`internal/userconfig/userconfig.go:377-389`).
The `Example` config constant written by `rwiki config init` shows the
intended shape (`internal/userconfig/userconfig.go:654-720`).

## Validation behavior (test-pinned)

`(*Config).Validate` rejects, loudly: wrong `version`; empty
`agents.<n>.command`; profile names that are empty, `"model"`, or start with
`agent:`; type mismatches; `type: api` setting `preset`/`profile`/`command`;
`type: agent` missing both `preset` and `command` or setting API-only
fields; unknown protocols; malformed `base_url` (must be HTTP(S), no
credentials, query, or fragment); and bad `cache.enabled` values
(`internal/userconfig/userconfig.go:328-391`, `283-304`, `306-326`).

- Invalid type, protocol `grpc`, agent with `api_key_env`, agent without
  `preset`/`command`, api with `command`, and the reserved name `model` all
  fail `Load` (`internal/userconfig/userconfig_test.go:132-155`).
- Agent profiles reject API-only cache `key`/`retention` ("only valid for
  Direct API"), and ineffective gateway cache flags must not be silently
  accepted (`internal/userconfig/cache_pricing_test.go:71-90`).
- A negative price fails `Load` with "negative price"
  (`internal/userconfig/cache_pricing_test.go:92-102`).
- Legacy configs keep working: `executor: model` + `model:` +
  `agents.custom` resolves with `FromLegacy`
  (`internal/userconfig/userconfig_test.go:97-130`).

## Pitfalls

- Agent profiles deliberately ignore `RWIKI_LLM_*` overrides; do not add
  env inheritance to them.
- `cache.key`/`retention`/`account` on an agent profile is a config error,
  not a no-op — validation was chosen over silent ignoring
  (`internal/userconfig/cache_pricing_test.go:83-90`).
- The recommended `codex` defaults only apply when the user has defined no
  `executors.codex` and no legacy `agents.codex`
  (`internal/userconfig/userconfig.go:550-577`).

<details>
<summary>Cited Source Files (30)</summary>

- [`internal/userconfig/userconfig.go:33-58`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L33-L58)
- [`internal/userconfig/userconfig.go:91-120`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L91-L120)
- [`internal/userconfig/userconfig.go:1-6`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L1-L6)
- [`internal/userconfig/userconfig.go:182-197`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L182-L197)
- [`internal/userconfig/userconfig.go:199-242`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L199-L242)
- [`internal/userconfig/userconfig.go:244-270`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L244-L270)
- [`internal/userconfig/userconfig.go:60-88`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L60-L88)
- [`internal/userconfig/userconfig.go:33-37`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L33-L37)
- [`internal/userconfig/userconfig.go:122-129`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L122-L129)
- [`internal/userconfig/userconfig.go:494-579`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L494-L579)
- [`internal/userconfig/userconfig.go:50-57`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L50-L57)
- [`internal/userconfig/userconfig.go:581-595`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L581-L595)
- [`internal/userconfig/userconfig.go:448-464`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L448-L464)
- [`internal/userconfig/userconfig.go:39-48`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L39-L48)
- [`internal/userconfig/userconfig.go:63-67`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L63-L67)
- [`internal/userconfig/userconfig.go:413-423`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L413-L423)
- [`internal/userconfig/userconfig.go:430-440`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L430-L440)
- [`internal/userconfig/userconfig.go:597-615`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L597-L615)
- [`internal/userconfig/userconfig_test.go:81-85`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig_test.go#L81-L85)
- [`internal/userconfig/userconfig.go:627-652`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L627-L652)
- [`internal/userconfig/userconfig_test.go:86-94`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig_test.go#L86-L94)
- [`internal/userconfig/userconfig.go:377-389`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L377-L389)
- [`internal/userconfig/userconfig.go:654-720`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L654-L720)
- [`internal/userconfig/userconfig.go:328-391`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L328-L391)
- [`internal/userconfig/userconfig_test.go:132-155`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig_test.go#L132-L155)
- [`internal/userconfig/cache_pricing_test.go:71-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/cache_pricing_test.go#L71-L90)
- [`internal/userconfig/cache_pricing_test.go:92-102`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/cache_pricing_test.go#L92-L102)
- [`internal/userconfig/userconfig_test.go:97-130`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig_test.go#L97-L130)
- [`internal/userconfig/cache_pricing_test.go:83-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/cache_pricing_test.go#L83-L90)
- [`internal/userconfig/userconfig.go:550-577`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L550-L577)

</details>
