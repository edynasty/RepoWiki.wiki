# Skill Installation into Agent Homes

> How rwiki installs the embedded Agent Skill into per-agent skill directories (~/.agents/skills, ~/.claude/skills, ~/.gemini/config/skills), tracks ownership via .rwiki-skill.json with per-file hashes, and reports six installation states. Read it before changing `rwiki skills install/uninstall/status` or the manifest format.

**Kind:** `workflow` · **Entry ID:** `config-workspaces-skill/skill-installation` · **Tags:** `skill` `install` `agents` `manifest` `cli`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

`internal/skillinstall` installs the RepoWiki Agent Skill (embedded at build time from `skills/rwiki/`, e.g. `skills/rwiki/SKILL.md`) into the directories coding agents load skills from, and tracks whether an existing skill directory is RepoWiki's own, so RepoWiki can update its own files but never overwrite or delete user edits or a foreign skill of the same name without `--force` (`internal/skillinstall/skillinstall.go:1-9`).

## Target model

A `Target` is one skills directory: `Name` (`"agents"`, `"claude"`, `"antigravity"`), `Agents` (the agents that read it), `Dir` (`…/skills/rwiki`), and `Detected`, true when the agent appears installed (`internal/skillinstall/skillinstall.go:29-43`).

`GlobalTargets` (user-wide) produces three targets (`internal/skillinstall/skillinstall.go:92-115`):

- `agents` → `~/.agents/skills/rwiki`, shared by Codex, OpenCode, OMP, Cursor and Gemini CLI; always `Detected: true`.
- `claude` → `$CLAUDE_CONFIG_DIR/skills/rwiki` or `~/.claude/skills/rwiki`; detected when the directory exists or `claude` is on PATH.
- `antigravity` → `~/.gemini/config/skills/rwiki` (agent `agy`); detected when `~/.gemini` exists or `agy` is on PATH.

`DefaultEnv` resolves `Home` and `ClaudeDir` (honouring `CLAUDE_CONFIG_DIR`) and injects `LookPath` so tests can fake agent detection (`internal/skillinstall/skillinstall.go:69-90`).

`ProjectTargets` returns the in-repo equivalents `<root>/.agents/skills/rwiki` and `<root>/.claude/skills/rwiki` for teams that commit the skill with the repository (`internal/skillinstall/skillinstall.go:107-115`).

`Select` filters targets: `auto` keeps only detected ones, `all` keeps everything, otherwise it matches a comma-separated list of target or agent names and errors on any unknown name (`internal/skillinstall/skillinstall.go:117-150`).

## Ownership manifest

`write` copies the embedded files into `Dir` with `atomicfs.WriteFile` (0644, or 0755 for `scripts/*`) and writes `.rwiki-skill.json` (`ManifestName`) containing the RepoWiki `Version`, `Content` hash, and a `Files` map of per-file sha256 hashes (`internal/skillinstall/skillinstall.go:270-291`). The manifest struct is `{Version, Content, Files map[string]string}` at `internal/skillinstall/skillinstall.go:63-67`.

`ContentHash` is a 16-hex-char digest over the sorted embedded file names and per-file hashes, identifying the skill content shipped in the binary (`internal/skillinstall/skillinstall.go:152-160`). The embedded content itself is read from `skills.FS()` via `embedded()` (`internal/skillinstall/skillinstall.go:405-424`).

## Six installation states

`inspect` classifies each target into one of the six `State` constants (`internal/skillinstall/skillinstall.go:45-53`):

| State | Detection in `inspect` (`internal/skillinstall/skillinstall.go:172-198`) |
|---|---|
| `missing` | `Lstat(Dir)` fails |
| `linked` | `Dir` is a symlink (e.g. to a development checkout) — checked before the manifest |
| `foreign` | no readable `.rwiki-skill.json` (`readManifest` fails or `Files` is nil, `internal/skillinstall/skillinstall.go:393-403`) |
| `modified` | manifest present but `modifiedFile` finds a listed file that is absent or whose hash differs (`Status.Changed` names the first offender); a manifest name that is not a clean owned path also counts as modified, `internal/skillinstall/skillinstall.go:376-391` |
| `current` | `Content` hash equals the running `ContentHash()` |
| `outdated` | installed by RepoWiki, `Content` hash differs (older content) |

```mermaid
stateDiagram-v2
    [*] --> missing: Lstat fails
    [*] --> linked: Dir is a symlink
    [*] --> foreign: no .rwiki-skill.json
    linked --> linked
    [*] --> modified: manifest file hash differs
    [*] --> current: m.Content == ContentHash()
    [*] --> outdated: m.Content != ContentHash()
    current --> current: install: no-op
    outdated --> current: install: removeOwned + atomic copy
    modified --> modified: install: left alone unless --force
    foreign --> foreign: install: left alone unless --force
    linked --> linked: install: never touched; uninstall --force removes the link only
```

## Install / uninstall semantics

`Install(targets, version, force)` (`internal/skillinstall/skillinstall.go:200-234`):

- `current` → skipped.
- `outdated` → `removeOwned` deletes only the manifest's own files, then a fresh atomic copy.
- `foreign` / `linked` / `modified` → left alone unless `force`, which does `os.RemoveAll(Dir)` first. Errors per target are joined and returned; the result is a re-`Inspect` of all targets.

`Uninstall(targets, force)` (`internal/skillinstall/skillinstall.go:236-268`): `missing` is a no-op; `current`/`outdated` go through `removeOwned` (user files added next to the skill stay); `foreign`/`linked`/`modified` are kept unless `force` — for `linked`, force removes just the symlink, not the target it points at.

`removeOwned` (`internal/skillinstall/skillinstall.go:293-327`) deletes only manifest-listed files whose current hash still matches the recorded one, then removes now-empty directories and the manifest. Manifest names pass through `ownedPath`/`validName` (`internal/skillinstall/skillinstall.go:346-374`): clean slash-separated relative names without hidden segments, traversal, or absolute paths; anything else is refused, so a malicious or hand-edited manifest cannot make RepoWiki touch paths outside the skill directory.

## CLI entry points

`rwiki skills install|uninstall|status [--agent A] [--project] [--force]` is handled by `cmdSkills` in `internal/cli/commands_skills.go:15-50`: default `--agent` selection is `auto` for install/uninstall and `all` for status; `--project` switches to `ProjectTargets` via `project.Discover`, otherwise `GlobalTargets` with `exec.LookPath` detection (`internal/cli/commands_skills.go:83-96`). Status output lists each target with state, directory, agents, detection, and the edited filename when `modified`. Errors surface as `engine.CodeConflict` in text mode; in `--json` the error is embedded in the output document. `rwiki doctor` also inspects global targets and suggests `rwiki skills install` for non-missing states (see `modules/cli`).

## Pitfalls

- `inspect` uses `Lstat`, so a broken symlink is still `linked` — never follow it.
- A `modified` directory cannot be safely updated in place: `Install` removes the whole directory only under `--force`.
- The shared `agents` target always reports `Detected: true`, so `--agent auto` installs into `~/.agents/skills` even when no listed agent is present; use `all`/explicit names otherwise.
- After installing, a new agent session is needed for agents to pick the skill up (CLI status hint, `internal/cli/commands_skills.go:69`).

<details>
<summary>Cited Source Files (24)</summary>

- [`internal/skillinstall/skillinstall.go:1-9`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L1-L9)
- [`internal/skillinstall/skillinstall.go:29-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L29-L43)
- [`internal/skillinstall/skillinstall.go:45-67`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L45-L67)
- [`internal/skillinstall/skillinstall.go:69-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L69-L90)
- [`internal/skillinstall/skillinstall.go:92-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L92-L115)
- [`internal/skillinstall/skillinstall.go:117-150`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L117-L150)
- [`internal/skillinstall/skillinstall.go:152-160`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L152-L160)
- [`internal/skillinstall/skillinstall.go:172-198`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L172-L198)
- [`internal/skillinstall/skillinstall.go:200-234`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L200-L234)
- [`internal/skillinstall/skillinstall.go:236-268`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L236-L268)
- [`internal/skillinstall/skillinstall.go:270-291`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L270-L291)
- [`internal/skillinstall/skillinstall.go:293-327`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L293-L327)
- [`internal/skillinstall/skillinstall.go:346-374`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L346-L374)
- [`internal/skillinstall/skillinstall.go:376-403`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L376-L403)
- [`internal/skillinstall/skillinstall.go:405-424`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L405-L424)
- [`skills/rwiki/SKILL.md`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/SKILL.md)
- [`internal/skillinstall/skillinstall.go:107-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L107-L115)
- [`internal/skillinstall/skillinstall.go:63-67`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L63-L67)
- [`internal/skillinstall/skillinstall.go:45-53`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L45-L53)
- [`internal/skillinstall/skillinstall.go:393-403`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L393-L403)
- [`internal/skillinstall/skillinstall.go:376-391`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L376-L391)
- [`internal/cli/commands_skills.go:15-50`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L15-L50)
- [`internal/cli/commands_skills.go:83-96`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L83-L96)
- [`internal/cli/commands_skills.go:69`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_skills.go#L69)

</details>
