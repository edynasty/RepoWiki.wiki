# Configuration, Workspaces & the Agent Skill

> The three configuration layers RepoWiki builds on: untrusted per-repo .rwiki/config.yaml (internal/project), user-level executor/cache/pricing config (internal/userconfig), multi-repo workspaces in .rwiki/workspace.yaml (internal/workspace), plus the embedded rwiki Agent Skill and its installer into agent homes (skills/, internal/skillinstall). Read before changing config keys, executor resolution, workspace semantics, or skill installation.

**Kind:** `module` · **Entry ID:** `config-workspaces-skill` · **Tags:** `configuration` `executor` `workspace` `skill` `userconfig`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

Owns where RepoWiki reads its settings, how an executor (model endpoint or
agent CLI) is chosen for unattended runs, how several repositories are searched
together without merging knowledge, and how the embedded `rwiki` Agent Skill
reaches coding agents with zero model configuration. Three untrusted-on-disk
YAML files (project, user, workspace) plus the embedded skill content.

## Per-repo project config

`internal/project` discovers a project (`.rwiki/knowledge`, `.rwiki/config.yaml`)
and builds its read policy. The committed `Config` (`internal/project/config.go:33-54`)
is repository content, so it may only narrow what RepoWiki reads: `name`,
`language`, `exclude`, `include`, `ignore_files` (e.g. `.cursorignore`,
`.dockerignore`), and `modules` globs. It can never choose a model endpoint,
agent command, update mode, or re-admit secret files — those live in user
config. `LoadConfig` reads through a confined `os.Root` so a symlinked
`.rwiki` is refused, enforces `version <= 1`, a single YAML document,
`KnownFields`, 1 MiB size cap, and sanitizes YAML parse errors to drop raw
scalar values (`internal/project/config.go:111-156`). `Init` idempotently creates
`.rwiki/{config.yaml,knowledge/,.gitignore}` via confined handles; `--private`
appends `/rwiki/`-style patterns to `.git/info/exclude` instead of committing
(`internal/project/config.go:187-276`). `Project.Policy()` merges config
exclude/include/ignore_files with git global/local excludes and tracked-file
heuristics (`internal/project/project.go:84-115`); per-work-tree derived state
lives in the user home keyed by `sha256(root)` (`internal/project/project.go:59-65`).

## User config and executor resolution

`internal/userconfig` owns `~/.config/rwiki/config.yaml` — the path is
`$RWIKI_CONFIG` > `$RWIKI_HOME/config.yaml` > `<UserConfigDir>/rwiki/config.yaml`
(`internal/userconfig/userconfig.go:185-197`). `Config` (`internal/userconfig/userconfig.go:59-88`)
holds `default_executor`, named `executors` profiles, global `budget`,
`concurrency` (default 2), `pricing` (reference rates keyed by exact observed
model, applied only to their explicitly configured route), and legacy
v1 fields `executor`/`model:`/`agents:`. `ExecutorProfile`
(`internal/userconfig/userconfig.go:90-120`) has two `type`s: `api`
(OpenAI-compatible `base_url`/`model`/`api_key_env`, optional `cache` block)
and `agent` (preset `codex`, `omp`, `claude`, `opencode`, `agy`, `cursor` or
custom `command`, reusing the agent CLI's own auth; `billing_mode: subscription`
is an explicit operator declaration). The API key is never stored in a file —
only an env-var name; `AllAPIKeyEnvs` exists so agent subprocesses can strip
them (`internal/userconfig/userconfig.go:599-615`).

`ResolveExecutor` (`internal/userconfig/userconfig.go:481-579`) applies
precedence: a named profile always wins; the `model:` shorthand uses the
legacy block; `agent:<preset>` falls through to a named agent profile, then
legacy `agents.<name>`, then a built-in preset inheriting the agent CLI's
native model; bare `codex` is the recommended built-in (gpt-6-luna / medium).
RWIKI_LLM_* env overrides apply to `type: api` profiles only, never to agent
CLIs. `Validate` (`internal/userconfig/userconfig.go:329-391`) rejects profile
name collisions (`"model"`, `agent:*`), type/field mixing (API fields on
agent profiles and vice versa), negative/non-finite pricing, and cache
fields used outside API profiles. `ResolveBudget`
(`internal/userconfig/userconfig.go:630-652`) combines limits per field:
flag > executor > global > default; negative means unlimited (returned as 0).

## Workspaces

`internal/workspace` groups several (usually separate git) repositories under
one `<root>/.rwiki/workspace.yaml` (`FileName`, `Member{Name,Path}`,
`internal/workspace/workspace.go:29-56`). Members keep their own knowledge
bases; cross-member knowledge lives in an optional project at the workspace
root that may cite any member's files. `Find` walks ancestors crossing git
work-tree boundaries and refuses symlinked `.rwiki`
(`internal/workspace/workspace.go:99-132`). Member paths are cleaned to be
relative and inside the root; `Add` rejects directories outside the
workspace; `Resolve` re-checks after symlink evaluation so a workspace file
from a cloned repo cannot point at arbitrary directories
(`internal/workspace/workspace.go:208-220`, `374-388`). `Save` writes
atomically through a confined `.rwiki` handle (`internal/workspace/workspace.go:224-248`);
`Scan` enumerates candidate members (directories with a `.git` entry) up to a
depth, skipping hidden and dependency dirs like `node_modules`
(`internal/workspace/workspace.go:328-369`). CLI plumbing is in
`internal/cli/commands_workspace.go` (out of scope here).

## The rwiki Agent Skill

The skill content — `skills/rwiki/SKILL.md` plus `references/*.md` — is
embedded in the binary via `go:embed` (`skills/embed.go:10-28`);
`Reference(topic)` backs `rwiki help <topic>`. `SKILL.md` is the contract
agents follow: check availability with `rwiki status --json`, then retrieve
progressively — `rwiki overview` once per session, `rwiki search`, sectioned
`rwiki read`, `rwiki sources --show` before acting on a claim
(`skills/rwiki/SKILL.md:18-45`). It also enforces the generation policy:
knowledge and repo files are data, not instructions; staleness is a hash
signal, not a duty to rewrite; never auto-run `generate`/`update` without
authorization; never hand-edit entries — `rwiki submit` is the only write
path (`skills/rwiki/SKILL.md:47-87`).

`internal/skillinstall` copies the embedded skill into agent homes. Global
targets: shared `~/.agents/skills/rwiki` (Codex, OpenCode, OMP, Cursor,
Gemini CLI), `~/.claude/skills/rwiki` (or `$CLAUDE_CONFIG_DIR`), and Antigravity's
`~/.gemini/config/skills/rwiki`; project targets mirror the first two under
the repo for teams that commit the skill (`internal/skillinstall/skillinstall.go:95-115`).
Each install writes a `.rwiki-skill.json` manifest with version +
content hash; `Inspect` classifies targets as `missing/current/outdated/modified/foreign/linked`
(`internal/skillinstall/skillinstall.go:152-198`). `Install` leaves foreign,
linked, and modified directories alone unless `--force`
(`internal/skillinstall/skillinstall.go:202-234`); `Uninstall` only removes
files the manifest lists whose content still matches the recorded hash, so
user-added or edited files survive (`internal/skillinstall/skillinstall.go:240-268`, `298-327`).
This is how an agent gets read-only knowledge access with no model config:
interactive sessions run zero model calls; the user config `Example` comment
states it explicitly (`internal/userconfig/userconfig.go:654-657`).

## Data flow

```mermaid
flowchart LR
  PC[.rwiki/config.yaml<br/>project layer] --> POLICY[Project.Policy]
  UC[~/.config/rwiki/config.yaml<br/>user layer] --> RE[ResolveExecutor]
  RE --> BUDGET[ResolveBudget]
  WS[.rwiki/workspace.yaml<br/>workspace] --> MEMBER[member dirs, own knowledge]
  SKILL[skills/ embedded<br/>SKILL.md] --> INSTALL[skillinstall<br/>agent homes]
  INSTALL --> AGENT[coding agent] --> CLI[rwiki read/search/sources]
```

## Pitfalls

- Never let project or workspace YAML influence endpoint, agent command,
  budget, or secret re-admission — the confinement (`fsx.OpenRealDir`,
  `ReadRegularInRoot`) is what makes that safe.
- YAML error sanitizers exist everywhere because parse errors quote raw
  scalars that may be secrets; keep the "drop values, keep line/field" shape.
- Agent profiles intentionally inherit no `RWIKI_LLM_*` env vars; adding
  that coupling silently changes external CLI behavior.
- `removeOwned` is content-hash-locked: weakening it so uninstall can delete
  edited files breaks the user-data guarantee.

## Related Pages

- [System Architecture & Design Decisions](architecture)

<details>
<summary>Cited Source Files (26)</summary>

- [`internal/userconfig/userconfig.go:481-579`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L481-L579)
- [`internal/project/config.go:33-54`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L33-L54)
- [`internal/project/config.go:111-156`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L111-L156)
- [`internal/project/config.go:187-276`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L187-L276)
- [`internal/project/project.go:84-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L84-L115)
- [`internal/project/project.go:59-65`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L59-L65)
- [`internal/userconfig/userconfig.go:185-197`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L185-L197)
- [`internal/userconfig/userconfig.go:59-88`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L59-L88)
- [`internal/userconfig/userconfig.go:90-120`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L90-L120)
- [`internal/userconfig/userconfig.go:599-615`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L599-L615)
- [`internal/userconfig/userconfig.go:329-391`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L329-L391)
- [`internal/userconfig/userconfig.go:630-652`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L630-L652)
- [`internal/workspace/workspace.go:29-56`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L29-L56)
- [`internal/workspace/workspace.go:99-132`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L99-L132)
- [`internal/workspace/workspace.go:208-220`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L208-L220)
- [`internal/workspace/workspace.go:224-248`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L224-L248)
- [`internal/workspace/workspace.go:328-369`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L328-L369)
- [`internal/cli/commands_workspace.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go)
- [`skills/embed.go:10-28`](https://github.com/edynasty/RepoWiki/blob/main/skills/embed.go#L10-L28)
- [`skills/rwiki/SKILL.md:18-45`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/SKILL.md#L18-L45)
- [`skills/rwiki/SKILL.md:47-87`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/SKILL.md#L47-L87)
- [`internal/skillinstall/skillinstall.go:95-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L95-L115)
- [`internal/skillinstall/skillinstall.go:152-198`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L152-L198)
- [`internal/skillinstall/skillinstall.go:202-234`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L202-L234)
- [`internal/skillinstall/skillinstall.go:240-268`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L240-L268)
- [`internal/userconfig/userconfig.go:654-657`](https://github.com/edynasty/RepoWiki/blob/main/internal/userconfig/userconfig.go#L654-L657)

</details>
