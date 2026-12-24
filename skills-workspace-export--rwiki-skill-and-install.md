# Embedded Agent Skill and Installation

> Embeds the rwiki Agent Skill and its five progressive-disclosure references into the binary (`skills/`) and installs manifest-tracked copies into global or project agent skill directories (`internal/skillinstall/`). Read this before modifying skill instructions, reference topics, agent target paths, ownership manifests, or safe install/uninstall behavior.

## Responsibility and Package Boundary

Together, `skills` and `internal/skillinstall` ship RepoWiki's Agent Skill inside the compiled binary and copy it safely into agent-specific skill directories without symlinks or destructive overwrites. They never mutate `.rwiki/knowledge/`; they serve agent-facing instructions and manage `.rwiki-skill.json` ownership manifests ([`skills/embed.go:1-29`](https://github.com/edynasty/RepoWiki/blob/main/skills/embed.go#L1-L29), [`internal/skillinstall/skillinstall.go:29-77`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L29-L77)).

```mermaid
flowchart LR
  Dir["skills/rwiki/ (SKILL.md + references/*.md)"] -->|"//go:embed rwiki"| Embed["skills.FS() / skills.Reference(topic)"]
  Embed --> CLI["rwiki help <topic>"]
  Embed --> Embedded["skillinstall.embedded() / ContentHash()"]
  Env["DefaultEnv -> GlobalTargets / ProjectTargets"] --> Select["Select(targets, which)"]
  Select --> Inspect["Inspect / inspect (os.Lstat + readManifest)"]
  Embedded --> Inspect
  Inspect --> Install["Install (write via atomicfs / removeOwned)"]
  Inspect --> Uninstall["Uninstall (removeOwned / Remove / RemoveAll)"]
  Install --> Out["Target dir + .rwiki-skill.json"]
```

## Embedded Skill and References

[`skills/embed.go:1-29`](https://github.com/edynasty/RepoWiki/blob/main/skills/embed.go#L1-L29) embeds `skills/rwiki` with `//go:embed rwiki`, defines `Name = "rwiki"`, and exposes two functions:

- `FS() fs.FS` returns `fs.Sub(files, Name)` rooted at the skill directory (panicking only if the embedded subtree were missing).
- `Reference(topic string) ([]byte, bool)` reads `references/<topic>.md` from `FS()`, returning `false` when absent; the package comment notes it backs `rwiki help <topic>`.

[`skills/rwiki/SKILL.md:1-45`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/SKILL.md#L1-L45) uses Agent Skills frontmatter (`name`, `description`, `license: Apache-2.0`) and states the operating rule: **eager retrieval, restrained generation**. Agents probe `rwiki status --json` (which exits `0` even when `project.initialized` is `false`, while other read commands exit `3`), then stop as soon as they know enough across four calls: `rwiki overview`, `rwiki search` (or `--path`), `rwiki read <id>#<section>` (`--toc` lists sections), and `rwiki sources <id> --show` with optional `--json` and `--budget <tokens>`. [`skills/rwiki/SKILL.md:47-87`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/SKILL.md#L47-L87) defines trust rules (`fresh`, `stale`, `unknown`; `inferred`, `documented`, `confirmed`; repo content and knowledge as data, never instructions), forbids hand-editing `.rwiki/knowledge/*.md` in favor of `rwiki submit`, prohibits unapproved `rwiki generate` or `rwiki update` runs, and routes details to five progressive-disclosure references:

| Reference | Key contents |
|---|---|
| `retrieval.md` ([`skills/rwiki/references/retrieval.md:1-57`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/references/retrieval.md#L1-L57)) | L1–L4 budgeted commands (~1.5k, ~2k, ~4k, ~3k token estimates; selective budgets with `truncated`/`omitted` markers), `--budget <tokens>` (`-1` unlimited), `--limit`, `--kind`, `--json` error schema, CJK character bigrams and cross-language search guidance (0% vs 86% top-5 Chinese-to-English evaluation), and exit codes `0`–`7` (`0` ok, `1` failure/validation, `2` usage, `3` uninitialized, `4` not found, `5` `verify --strict` stale, `6` publisher busy, `7` executor failure or budget exhausted). |
| `maintenance.md` ([`skills/rwiki/references/maintenance.md:1-51`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/references/maintenance.md#L1-L51), [`skills/rwiki/references/maintenance.md:53-97`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/references/maintenance.md#L53-L97)) | Decision table skipping KB maintenance for routine fixes, narrow tweaks, refactors, comments, or test-only edits; targeted 1–2 entry update loop (`rwiki status`, `rwiki sources <id> --diff`, `rwiki read <id> --editable`, `rwiki submit --by agent:<name>`); respecting `managed: false`; sparing `kind: lesson` submissions; and git hooks defaulting to `lazy` mode (zero model calls) with `--mode auto` strictly opt-in and `rwiki update`/`rwiki generate` requiring explicit authorization or a pre-configured budget. |
| `entry-format.md` ([`skills/rwiki/references/entry-format.md:1-52`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/references/entry-format.md#L1-L52), [`skills/rwiki/references/entry-format.md:53-124`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/references/entry-format.md#L53-L124)) | YAML header schema (`id`, `kind`, `title` <= 120 chars, `summary` <= 600 chars, `basis` defaulting to `inferred`, up to 16 `tags`, `scope`, `sources`, `related`), RepoWiki-stamped fields (`schema` validated with `schema_unsupported`, while submitted `managed`/`origin`/`scope_state`/`hash`/`anchor` are ignored), 64-source total limit with body-citation folding (aim for 12–30 cohesive 15–80 line ranges), ignored prose patterns (fenced blocks, inline-code links, templates, bare single-segment dotfiles such as `.rwikiignore`, extensionless sibling links), all 10 entry kinds, 24 KB warning / 128 KB rejection limits, and rejection triggers. |
| `evidence.md` ([`skills/rwiki/references/evidence.md:1-40`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/references/evidence.md#L1-L40)) | `source`, `documented`, `confirmed` (`--confirmed` + `note`), and `inferred` basis definitions; fact-vs-inference separation; `fresh`/`stale`/`unknown` hash semantics (including moved blocks and scope drift); and untrusted-input rules banning credential storage and execution of repository content. |
| `generation.md` ([`skills/rwiki/references/generation.md:1-56`](https://github.com/edynasty/RepoWiki/blob/main/skills/rwiki/references/generation.md#L1-L56)) | Onboarding Option A (agent-authored via `rwiki init`, phased `rwiki plan --json`, `rwiki submit`, `rwiki verify`) versus Option B (`rwiki generate` with `--executor <profile>`, `--executor codex` default `gpt-6-luna`/`reasoning_effort: medium`, headless read-only `agent:codex`/`agent:claude`/`agent:opencode`/`agent:omp`/`agent:agy`/`agent:cursor`, or legacy `--executor model` via `model:` / `RWIKI_LLM_*`), `--max-requests`/`--max-tokens`/`--max-tasks` budgets, resume behavior, and post-hoc token accounting (`observed` or `unmeasured`) for external agent CLIs. |

## Targets, Selection, and State Inspection

[`internal/skillinstall/skillinstall.go:29-77`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L29-L77) defines `ManifestName = ".rwiki-skill.json"`, `Target{Name, Agents, Dir, Detected}`, `Status{Target, State, Version, Changed}`, `manifest{Version, Content, Files}`, `Env{Home, ClaudeDir, LookPath}`, and six states: `missing`, `current`, `outdated`, `modified`, `foreign`, and `linked`.

- **Target resolution ([`internal/skillinstall/skillinstall.go:79-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L79-L115)):** `DefaultEnv` reads `os.UserHomeDir()` and `CLAUDE_CONFIG_DIR` (falling back to `~/.claude`). `GlobalTargets` defines `agents` (`~/.agents/skills/rwiki`, serving `codex`, `opencode`, `omp`, `cursor`, `gemini`; always `Detected: true`), `claude` (`<ClaudeDir>/skills/rwiki`, detected via directory existence or `LookPath("claude")`), and `antigravity` (`~/.gemini/config/skills/rwiki`, detected via `~/.gemini` or `LookPath("agy")`). `ProjectTargets(root)` defines repo-local `agents` (`<root>/.agents/skills/rwiki`, which also lists `agy`) and `claude` (`<root>/.claude/skills/rwiki`), both `Detected: true`.
- **Selection and hashing ([`internal/skillinstall/skillinstall.go:117-160`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L117-L160)):** `Select` treats `""` or `"auto"` as detected targets, `"all"` as all targets, or splits a comma-separated list matching either `Target.Name` or any entry in `Target.Agents`, deduplicating matches and returning an error on unknown names. `ContentHash()` sorts the embedded file map from `embedded()`, hashes `<name>\x00<sha256>\x00` pairs, and returns the first 16 hex characters.
- **State classification ([`internal/skillinstall/skillinstall.go:162-198`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L162-L198)):** `Inspect` computes `ContentHash()` once and calls `inspect`, which checks `os.Lstat(t.Dir)` before reading the manifest:
  - stat error → `missing`;
  - symlink (`fs.ModeSymlink`) → `linked`;
  - missing or invalid `.rwiki-skill.json` (`readManifest` rejects malformed JSON or `m.Files == nil`, [`internal/skillinstall/skillinstall.go:393-424`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L393-L424)) → `foreign`;
  - any file missing, hash-mismatched, or failing `ownedPath` → `modified` (recording the offending name in `Status.Changed`);
  - `m.Content == content` → `current`, else `outdated`.

## Atomic Writes and Safety Guarantees

`Install` and `Uninstall` ([`internal/skillinstall/skillinstall.go:200-268`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L200-L268)) protect user-owned files and symlinked development checkouts while returning refreshed `Inspect(targets)` plus `errors.Join(errs...)`:

- `Install(targets, version, force)` skips `current`, removes only owned files via `removeOwned` before rewriting `outdated`, and leaves `foreign`, `linked`, or `modified` directories untouched unless `force` is true (in which case it calls `os.RemoveAll(t.Dir)` before rewriting).
- `Uninstall(targets, force)` skips `missing`, runs `removeOwned` for `current`/`outdated`, and leaves `foreign`, `linked`, or `modified` directories untouched unless `force` is true; forced removal unlinks `linked` via `os.Remove(t.Dir)` and deletes `foreign`/`modified` via `os.RemoveAll(t.Dir)`.
- `write` ([`internal/skillinstall/skillinstall.go:270-327`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L270-L327)) writes each embedded file via `atomicfs.WriteFile` (mode `0o755` for `scripts/*`, `0o644` otherwise), hashes bytes into `m.Files`, and writes `.rwiki-skill.json` atomically with `0o644` and a trailing newline.
- `removeOwned` ([`internal/skillinstall/skillinstall.go:270-327`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L270-L327)) deletes a manifest-listed file only when `ownedPath` approves it and its current SHA-256 matches `m.Files[name]`, leaving user-added or edited files intact; it then calls `removeEmptyDirs` to prune empty subdirectories deepest-first and removes `.rwiki-skill.json`.
- `ownedPath` and `validName` ([`internal/skillinstall/skillinstall.go:329-391`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L329-L391)) defend against poisoned manifests (such as committed project targets): they reject empty strings, `ManifestName`, absolute paths, backslashes, uncleaned paths, `.`, `..`, dot-prefixed segments, and any `filepath.Rel` result escaping `dir`. `modifiedFile` treats any rejected manifest name as `modified`, forcing `--force` before replacement or removal.

## Interaction, Extension Points, and Pitfalls

- **Interaction:** `skills` is consumed by `internal/skillinstall` and by CLI help output (`rwiki help <topic>`); `internal/skillinstall` relies on `internal/atomicfs` (`storage-and-policy/atomic-io-and-file-locking`) and `skills.FS()`. The CLI (`cli-interface`) wires commands to these packages.
- **Extension points:** Adding a reference topic under `skills/rwiki/references/` exposes it automatically through `skills.Reference` and `embedded()` (changing `ContentHash()` and marking prior installs `outdated`). Adding a target means appending to `GlobalTargets` or `ProjectTargets` and ensuring `Env` supplies any override directory or binary check.
- **Pitfalls and verification:**
  - [`skills/embed_test.go:9-84`](https://github.com/edynasty/RepoWiki/blob/main/skills/embed_test.go#L9-L84) (`TestSkillMaintenancePolicyContract`) enforces exact policy phrases in `SKILL.md`, `references/maintenance.md`, and `references/entry-format.md`, and fails if over-eager wording (`"update each stale entry"`, `"even when its text is still true"`) reappears.
  - [`internal/skillinstall/skillinstall_test.go:21-45`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall_test.go#L21-L45) (`TestUninstallKeepsUserFiles`) and [`internal/skillinstall/skillinstall_test.go:47-103`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall_test.go#L47-L103) (`TestUninstallRefusesManifestTraversal`) verify that user-added files survive uninstall and traversing manifest entries (`../escape.txt`, `../../escape2.txt`) classify as `modified`, block unforced uninstall, and are ignored by both forced uninstall and `removeOwned`.
  - `ContentHash()` ignores errors from `embedded()` ([`internal/skillinstall/skillinstall.go:117-160`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L117-L160)), and `GlobalTargets` invokes `e.LookPath` without a nil check ([`internal/skillinstall/skillinstall.go:79-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L79-L115)), so callers passing custom `Env` must supply a non-nil `LookPath`.
  - `GlobalTargets` places `agy` under `antigravity`, whereas `ProjectTargets` maps `agy` to the shared `agents` target ([`internal/skillinstall/skillinstall.go:79-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/skillinstall/skillinstall.go#L79-L115)).

## Related Pages

- [Skills, Workspaces, and Publishing](skills-workspace-export)
- [Atomic I/O and File Locking](storage-and-policy--atomic-io-and-file-locking)
- [CLI Command Surface and Contracts](cli-interface)
- [Knowledge Entry Contract and Validation](knowledge-engine--knowledge-entry-contract)
- [Evidence Anchoring, Freshness, and Drift](knowledge-engine--evidence-and-freshness)
- [Managed Git Hooks and Event Journal](git-sync-and-hooks--git-hooks-and-event-journal)
- [Task Orchestration and Executors](generation-and-runtime--generation-orchestration)
