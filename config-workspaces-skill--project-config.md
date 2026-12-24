# Per-Repo Project Config (.rwiki/config.yaml)

> The Config schema (version, name, language, exclude/include globs, ignore_files, modules, sync) and the confined load/save lifecycle of .rwiki/config.yaml. Read before touching internal/project, project discovery, or the trust boundary between repo content and user config.

## Schema

`Config` ([`internal/project/config.go:33-58`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L33-L58)) is a flat YAML document, format
`ConfigVersion = 1` with a 1 MiB bound `maxConfigBytes = 1 << 20`
([`internal/project/config.go:20-24`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L20-L24)):

- `version` — must not exceed the build's `ConfigVersion`; newer files error
  with "upgrade rwiki" ([`internal/project/config.go:169-171`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L169-L171)).
- `name` — display override; `Project.Name()` falls back to the root's base
  dir name when empty ([`internal/project/project.go:94-100`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L94-L100)).
- `language` — BCP 47 tag for generated knowledge, defaulting to `"en"`
  ([`internal/project/config.go:172-174`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L172-L174), [`internal/project/config.go:87-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L87-L90)).
- `exclude` — path globs RepoWiki must never read or cite.
- `include` — re-admits paths under default generated directories or ignore
  files.
- `ignore_files` — extra ecosystem/custom ignore files (`.cursorignore`,
  `.dockerignore`, …) or a confined project-relative path; each entry passes
  `fsx.Clean` and `.` is rejected ([`internal/project/config.go:180-185`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L180-L185)).
- `modules` — explicit path globs that override automatic module discovery.
- `sync` — optional `*SyncConfig` holding team-shared Git Wiki storage
  topology: `mode` (`"local"`, `"in-repo"`, or `"git-branch"`), `target_type`
  (`"same-repo-branch"` or `"external-repo"` for `git-branch` mode), `remote`
  (for `same-repo-branch`; comment default `"origin"`), `remote_url` (for
  `external-repo` mode), `branch` (comment default `"rwiki-docs"`),
  `source_branch` (comment default `"main"`), and `hook_branches` (recommended
  branch patterns for auto-updates) ([`internal/project/config.go:54-77`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L54-L77)).
  `(*Config).SyncEnabled()` returns `true` only when `c != nil`,
  `c.Sync != nil`, and `c.Sync.Mode` is `"in-repo"` or `"git-branch"`
  ([`internal/project/config.go:79-85`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L79-L85)).

All `exclude`/`include`/`modules` globs are compiled with `fsx.CompileGlob`
during load and a bad glob fails the whole load
([`internal/project/config.go:175-179`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L175-L179)).

## Load: a confined, untrusted read

`LoadConfig` ([`internal/project/config.go:142-187`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L142-L187)) opens the parent
directory through `fsx.OpenRealDir`, so a **symlinked `.rwiki` directory or
symlinked `config.yaml` is refused before any read** — missing directory or
file silently yields `DefaultConfig()` instead of an error. The decoder runs
with `KnownFields(true)` and accepts exactly one YAML document
([`internal/project/config.go:161-168`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L161-L168)); parse failures are passed through
`sanitizeConfigYAMLError`, which keeps line numbers and unknown field names
but discards raw scalar values from untrusted input
([`internal/project/config.go:113-137`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L113-L137)).

## Save & init: atomic writes

`SaveConfig` ([`internal/project/config.go:191-216`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L191-L216)) re-serializes with a
fixed comment header, re-validates the parent via `fsx.OpenRealDir`, and
writes through `atomicfs.WriteFileInRoot` (0o644), refusing linked parents or
targets. `Project.Init` ([`internal/project/config.go:234-307`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L234-L307)) creates
`.rwiki/{config.yaml,knowledge/,.gitignore}` idempotently only through
confined `os.OpenRoot`/`fsx.EnsureRealDir` handles so a symlinked `.rwiki`
or child cannot redirect writes; `InitOptions.Private` additionally appends
`/<rel>/.rwiki/` to git's `info/exclude` (needs a git repo,
[`internal/project/config.go:239-241`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L239-L241), [`internal/project/config.go:300-304`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L300-L304)).
`checkDirs` ([`internal/project/project.go:316-332`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L316-L332)) refuses a symlinked or
non-directory `.rwiki`/`knowledge` before anything is created below it.
`hasProjectConfig` ([`internal/project/config.go:95-109`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L95-L109)) applies the same
rule during discovery.

## Trust boundary

The doc comment on `Config` states the contract
([`internal/project/config.go:26-32`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L26-L32)): project config is repository content
and therefore **untrusted**. It can narrow what RepoWiki reads (via
`exclude`, `ignore_files`) but can never pick a model endpoint, an agent
command, an update mode that spends model quota, or re-admit secret files —
those live in user configuration and local git config only. Similarly, `sync`
holds only shared storage topology; per-machine authorization (role,
auto-push, auto-update) stays strictly in local state/git config, never in
`.rwiki/config.yaml` ([`internal/project/config.go:54-77`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L54-L77)). `include`
"can never override security hard limits (secrets, internal dirs, symlinks,
path traversal)" ([`internal/project/config.go:42-45`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L42-L45)). This is pinned by
`TestProjectConfigRejectsUntrustedExecutorAndPaidFields`
([`internal/project/project_test.go:532-551`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project_test.go#L532-L551)): YAML with `executor`,
`default_executor`, `executors`, `model.base_url`, `command`, or
`autoupdate` keys is rejected by `KnownFields(true)`; a
`../outside.ignore` entry in `ignore_files` is rejected by the
`fsx.Clean` check.

## How the config feeds the read policy

`Project.Policy()` ([`internal/project/project.go:151-186`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L151-L186)) merges
`Config.Exclude/Include/IgnoreFiles` into an `fsx.Policy`, layers Git
global/local excludes, `.gitignore`/`.ignore`/`.rgignore`/
`.rwikiignore` etc. through the Universal Ignore Policy Engine, and resolves
tracked-file semantics; `OpenRoot` ([`internal/project/project.go:212-220`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L212-L220))
returns the resulting confined, policy-checked view. `Discover`
([`internal/project/project.go:222-287`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L222-L287)) walks upward from a directory, and
the **nearest** ancestor with a real `.rwiki/config.yaml` inside the git
work tree wins (monorepos can hold several projects); a config above the
git top is ignored. Uninitialised projects use `DefaultConfig()` and fail
`Project.Require()` with `ErrNotInitialized`
([`internal/project/project.go:25-26`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L25-L26), [`internal/project/project.go:289-295`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L289-L295)).
`TestWorktreeAndOptionalIgnoreFiles`
([`internal/project/project_test.go:553-594`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project_test.go#L553-L594)) shows `ignore_files:
[.cursorignore]` saved via `SaveConfig` excluding a matching file with tier
`ignore_file`, while git `info/exclude` rules apply in linked worktrees.

```mermaid
flowchart LR
  D["Discover (project.go:222-287)"] -->|nearest .rwiki/config.yaml| L["LoadConfig (config.go:142-187)"]
  L -->|parent via OpenRealDir, 1 MiB, KnownFields| C["Config"]
  C --> P["Policy() (project.go:151-186)"]
  P --> R["fsx.Open → OpenRoot (project.go:212-220)"]
  S["SaveConfig / Init (config.go:191-307)"] -->|OpenRealDir / EnsureRealDir| A["atomicfs.WriteFileInRoot"]
```

## Pitfalls

- Symlinked `.rwiki` or `config.yaml` is refused with an error on both load
  and write, never followed; only a missing directory or file yields
  `DefaultConfig()` ([`internal/project/config.go:142-159`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L142-L159),
  [`internal/project/config.go:204-215`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L204-L215), [`internal/project/project.go:316-332`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L316-L332)).
- A `config version N is newer` error means the committed file was written
  by a newer build; the fix is upgrading `rwiki`, not editing the file.
- `ignore_files` entries must stay project-relative; absolute or
  `..`-escaping paths are rejected at load
  ([`internal/project/config.go:180-185`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L180-L185)).
- `LoadConfig` does not populate `SyncConfig`'s comment defaults (`"origin"`,
  `"rwiki-docs"`, `"main"`) or validate `sync` field values beyond YAML
  decoding and `KnownFields(true)` ([`internal/project/config.go:54-77`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L54-L77),
  [`internal/project/config.go:142-187`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/config.go#L142-L187)).

## Related Pages

- [System Architecture & Design Decisions](architecture)
