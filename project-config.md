# Per-Repo Project Config (.rwiki/config.yaml)

> The Config schema (version, name, language, exclude/include globs, ignore_files, modules) and the confined load/save lifecycle of .rwiki/config.yaml. Read before touching internal/project, project discovery, or the trust boundary between repo content and user config.

**Kind:** `interface` · **Entry ID:** `config-workspaces-skill/project-config` · **Tags:** `config` `project` `trust-boundary` `glob` `ignore-files`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Schema

`Config` (`internal/project/config.go:33-54`) is a flat YAML document, format
`ConfigVersion = 1` with a 1 MiB bound `maxConfigBytes = 1 << 20`
(`internal/project/config.go:20-24`):

- `version` — must not exceed the build's `ConfigVersion`; newer files error
  with "upgrade rwiki" (`internal/project/config.go:138-140`).
- `name` — display override; `Project.Name()` falls back to the root's base
  dir name when empty (`internal/project/project.go:51-57`).
- `language` — BCP 47 tag for generated knowledge, defaulting to `"en"`
  (`internal/project/config.go:141-143`, `56-59`).
- `exclude` — path globs RepoWiki must never read or cite.
- `include` — re-admits paths under default generated directories or ignore
  files.
- `ignore_files` — extra ecosystem/custom ignore files (`.cursorignore`,
  `.dockerignore`, …) or a confined project-relative path; each entry passes
  `fsx.Clean` and `.` is rejected (`internal/project/config.go:149-154`).
- `modules` — explicit path globs that override automatic module discovery.

All `exclude`/`include`/`modules` globs are compiled with `fsx.CompileGlob`
during load and a bad glob fails the whole load
(`internal/project/config.go:144-148`).

## Load: a confined, untrusted read

`LoadConfig` (`internal/project/config.go:111-156`) opens the parent
directory through `fsx.OpenRealDir`, so a **symlinked `.rwiki` directory or
symlinked `config.yaml` is refused before any read** — missing directory or
file silently yields `DefaultConfig()` instead of an error. The decoder runs
with `KnownFields(true)` and accepts exactly one YAML document
(`internal/project/config.go:130-137`); parse failures are passed through
`sanitizeConfigYAMLError`, which keeps line numbers and unknown field names
but discards raw scalar values from untrusted input
(`internal/project/config.go:82-106`).

## Save & init: atomic writes

`SaveConfig` (`internal/project/config.go:160-185`) re-serializes with a
fixed comment header, re-validates the parent via `fsx.OpenRealDir`, and
writes through `atomicfs.WriteFileInRoot` (0o644), refusing linked parents or
targets. `Project.Init` (`internal/project/config.go:203-276`) creates
`.rwiki/{config.yaml,knowledge/,.gitignore}` idempotently only through
confined `os.OpenRoot`/`fsx.EnsureRealDir` handles so a symlinked `.rwiki`
or child cannot redirect writes; `InitOptions.Private` additionally appends
`/<rel>/.rwiki/` to git's `info/exclude` (needs a git repo,
`internal/project/config.go:208-210`, `269-273`). `checkDirs`
(`internal/project/project.go:246-262`) refuses a symlinked or non-directory
`.rwiki`/`knowledge` before anything is created below it. `hasProjectConfig`
(`internal/project/config.go:64-78`) applies the same rule during discovery.

## Trust boundary

The doc comment on `Config` states the contract
(`internal/project/config.go:26-32`): project config is repository content
and therefore **untrusted**. It can narrow what RepoWiki reads (via
`exclude`, `ignore_files`) but can never pick a model endpoint, an agent
command, an update mode that spends model quota, or re-admit secret files —
those live in user configuration and local git config only. `include`
"can never override security hard limits (secrets, internal dirs, symlinks,
path traversal)" (`internal/project/config.go:42-45`). This is pinned by
`TestProjectConfigRejectsUntrustedExecutorAndPaidFields`
(`internal/project/project_test.go:532-551`): YAML with `executor`,
`default_executor`, `executors`, `model.base_url`, `command`, or
`autoupdate` keys is rejected by `KnownFields(true)`; a
`../outside.ignore` entry in `ignore_files` is rejected by the
`fsx.Clean` check.

## How the config feeds the read policy

`Project.Policy()` (`internal/project/project.go:80-115`) merges
`Config.Exclude/Include/IgnoreFiles` into an `fsx.Policy`, layers Git
global/local excludes, `.gitignore`/`.ignore`/`.rgignore`/
`.rwikiignore` etc. through the Universal Ignore Policy Engine, and resolves
tracked-file semantics; `OpenRoot` (`internal/project/project.go:141-148`)
returns the resulting confined, policy-checked view. `Discover`
(`internal/project/project.go:150-215`) walks upward from a directory, and
the **nearest** ancestor with a real `.rwiki/config.yaml` inside the git
work tree wins (monorepos can hold several projects); a config above the
git top is ignored. Uninitialised projects use `DefaultConfig()` and fail
`Project.Require()` with `ErrNotInitialized`
(`internal/project/project.go:25-26`, `217-223`).
`TestWorktreeAndOptionalIgnoreFiles`
(`internal/project/project_test.go:553-594`) shows `ignore_files:
[.cursorignore]` saved via `SaveConfig` excluding a matching file with tier
`ignore_file`, while git `info/exclude` rules apply in linked worktrees.

```mermaid
flowchart LR
  D["Discover (project.go:150-215)"] -->|nearest .rwiki/config.yaml| L["LoadConfig (config.go:111-156)"]
  L -->|parent via OpenRealDir, 1 MiB, KnownFields| C["Config"]
  C --> P["Policy() (project.go:80-115)"]
  P --> R["fsx.Open → OpenRoot (project.go:146-148)"]
  S["SaveConfig / Init (config.go:160-276)"] -->|fsx.OpenRealDir parent| A["atomicfs.WriteFileInRoot"]
```

## Pitfalls

- Symlinked `.rwiki` or `config.yaml` is an error on write and treated as
  absent on load, never followed (`internal/project/config.go:111-119`,
  `internal/project/project.go:246-262`).
- A `config version N is newer` error means the committed file was written
  by a newer build; the fix is upgrading `rwiki`, not editing the file.
- `ignore_files` entries must stay project-relative; absolute or
  `..`-escaping paths are rejected at load
  (`internal/project/config.go:149-154`).

## Related Pages

- [System Architecture & Design Decisions](architecture)

<details>
<summary>Cited Source Files (24)</summary>

- [`internal/project/config.go:33-54`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L33-L54)
- [`internal/project/config.go:20-24`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L20-L24)
- [`internal/project/config.go:138-140`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L138-L140)
- [`internal/project/project.go:51-57`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L51-L57)
- [`internal/project/config.go:141-143`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L141-L143)
- [`internal/project/config.go:149-154`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L149-L154)
- [`internal/project/config.go:144-148`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L144-L148)
- [`internal/project/config.go:111-156`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L111-L156)
- [`internal/project/config.go:130-137`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L130-L137)
- [`internal/project/config.go:82-106`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L82-L106)
- [`internal/project/config.go:160-185`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L160-L185)
- [`internal/project/config.go:203-276`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L203-L276)
- [`internal/project/config.go:208-210`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L208-L210)
- [`internal/project/project.go:246-262`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L246-L262)
- [`internal/project/config.go:64-78`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L64-L78)
- [`internal/project/config.go:26-32`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L26-L32)
- [`internal/project/config.go:42-45`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L42-L45)
- [`internal/project/project_test.go:532-551`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project_test.go#L532-L551)
- [`internal/project/project.go:80-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L80-L115)
- [`internal/project/project.go:141-148`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L141-L148)
- [`internal/project/project.go:150-215`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L150-L215)
- [`internal/project/project.go:25-26`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L25-L26)
- [`internal/project/project_test.go:553-594`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project_test.go#L553-L594)
- [`internal/project/config.go:111-119`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L111-L119)

</details>
