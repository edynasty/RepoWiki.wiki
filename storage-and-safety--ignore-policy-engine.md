# Universal Ignore-Policy Engine

> Layered gitignore/ripgrep-style ignore engine in internal/fsx: merges .gitignore (root + nested + monorepo ancestors), git global/local excludes, .ignore/ .rgignore/.repowikiignore/.rwikiignore and opt-in ignore_files into a precedence-ordered rule list, evaluated under non-overridable security hard limits. Read it before changing ignore sources, precedence, explain-path diagnostics, or the hard-limit boundary.

## Responsibility

`internal/fsx` decides which repository paths RepoWiki may read. `Policy` ([`internal/fsx/policy.go:53-70`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L53-L70)) holds project-level `Exclude`, `Include` and `IgnoreFiles` patterns plus a compiled `ignoreEngine`; `Policy.LoadIgnore(IgnoreOptions)` ([`internal/fsx/policy.go:75-87`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L75-L87)) attaches the engine for a project directory. Decisions are enforced in code on every read, listing and citation — never by prompt compliance ([`internal/fsx/policy.go:53-54`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L53-L54), [`internal/fsx/ignore.go:1030-1052`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L1030-L1052)).

Reason codes returned by `Policy.Excluded` ([`internal/fsx/policy.go:10-17`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L10-L17)): `secret`, `internal`, `generated`, `ignored`, `configured`, `symlink`.

## Sources, tiers, and precedence

Ten `IgnoreTier`s order layered sources lowest-to-highest ([`internal/fsx/ignore.go:22-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L22-L35)): 1 `generated` (built-in `DefaultGeneratedDirs`, [`internal/fsx/policy.go:42-51`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L42-L51)), 2 `git_global` (`core.excludesFile`), 3 `git_local` (`<common-git-dir>/info/exclude`), 4 `gitignore`, 5 `ignore_file` (config `ignore_files`, e.g. `.cursorignore`), 6 `dot_ignore` (`.ignore`), 7 `rgignore`, 8 `repowikiignore`, 9 `rwikiignore`, 10 `configured` (`.rwiki/config.yaml` exclude/include). Auto-discovered filenames are fixed in `defaultAutoIgnoreFiles` ([`internal/fsx/ignore.go:182-188`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L182-L188)); opt-in names are listed in `DefaultOptionalIgnoreNames` (`:193-201`).

```mermaid
flowchart TD
  A[".gitignore / .rgignore / .rwikiignore\n(root, nested, monorepo ancestors)"] --> B
  G["git core.excludesFile\ninfo/exclude"] --> B
  C[".rwiki/config.yaml\nignore_files, exclude, include"] --> B
  B["buildIgnoreEngine\n(sort: tier, depth, order, line)"] --> E["evaluate / shouldPruneDir\n(last match wins)"]
  H["hardLimit (Phase 1)\ninternal segments + DefaultSecretPatterns"] --> E
  E --> X["PathExplanation\n(rwiki explain-path)"]
```

`buildIgnoreEngine` ([`internal/fsx/ignore.go:206-481`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L206-L481)) loads sources deterministically:

- **Git global/local**: `core.excludesFile` (tier 2, `:269-282`) and `info/exclude` (tier 3, `:284-295`) are read through `readTrustedGitIgnoreFile`; failures become sanitized `RefusedIgnoreSource` records (`:86-89`), and a failed git config lookup is recorded as `git_config_path_error` (`:271-272`) without exposing the path value.
- **Monorepo ancestors**: when `ProjectRoot` nests inside `GitTop` (linked worktrees honored via `GitCommonDir`), each ancestor dir from `GitTop` down to the root of `ProjectRoot` contributes its auto- and optional-ignore files, read through an `os.OpenRoot` at `GitTop` with a `matchPrefix` of the remaining relative path so patterns apply only inside the project subtree (`:325-360`, `:110-121`).
- **Nested discovery**: `filepath.WalkDir` from `ProjectRoot` collects root + nested rule files; symlinked dirs are skipped, and dirs named `isInternalSegment` (`:1054-1056`), `.aws`, `.ssh`, `.gnupg` or a `DefaultGeneratedDirs` entry (unless a config `include` targets beneath it) are pruned during discovery itself (`:362-424`).
- **Configured tier 10**: `Exclude` entries parse as normal rules; `Include` entries are forced to negations with order ≥ 10000 so they are the last word (`:426-452`).

All rules are then stable-sorted by tier, depth (shallowest first, ancestors negative), explicit order, source, line — evaluation is "last match wins" (`:454-471`, [`internal/fsx/ignore.go:152-175`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L152-L175)); `buildIgnoreEngine` also extracts `nonGitRules` (rules where `!tier.isGitOnlyTier()`) and initializes `dirCache` (`:473-478`).

## Rule parsing and glob matching

`parseSingleRule` implements gitignore(5) line semantics: trailing unescaped spaces stripped, `#` comments, `!` negation (with `\!`, `\#` escapes), trailing-`/` dir-only flag, anchoring on leading `/` or an interior `/` ([`internal/fsx/ignore.go:674-743`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L674-L743)). Globs are `github.com/bmatcuk/doublestar/v4` patterns; `ignoreRule.matches` anchors to `baseDir` for nested files, matches the basename at any depth for unanchored patterns, and honors `matchPrefix` for monorepo ancestors (`:774-798`).

Separately, `fsx.Glob` ([`internal/fsx/glob.go:24-74`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/glob.go#L24-L74)) compiles slash-separated path patterns (used by `MatchAny` for config includes/excludes): `*`/`?` stop at `/`, `**` matches whole segments (leading `**/` or trailing `/**` collapse per `:98-124`), `[abc]`/`{a,b}` (no nesting) supported; compiled regexps are cached in a `sync.Map`. Trailing `/` means "the directory and everything below it".

## Tracked files and pruning

In a git repo, `TrackedFiles` are recorded with their ancestor dirs ([`internal/fsx/ignore.go:208-222`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L208-L222)). Git-only tiers (2–4) are excluded from `nonGitRules` (`:473-477`), which `evalSingle` selects when `tracked` is true ([`internal/fsx/ignore.go:890-938`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L890-L938)) — git ignore semantics apply only to untracked files, while knowledge tiers (5–10) and tier 1 still exclude tracked files; when `evaluate` runs with `wantNote=true`, a tracked file matching a `.gitignore` rule gets an informative note suggesting `.rwikiignore`/config exclude instead ([`internal/fsx/ignore.go:828-870`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L828-L870)). `shouldPruneDir` ([`internal/fsx/ignore.go:1001-1028`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L1001-L1028)) prunes a walk only when no tracked file, tier-1 config include, or strictly-higher-tier negation can live beneath the dir; otherwise it conservatively descends.

## Security hard limits (non-overridable)

`hardLimit` ([`internal/fsx/policy.go:340-364`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L340-L364)) is Phase 1 and runs before any soft rule, on every untrusted read including rule-file discovery ([`internal/fsx/ignore.go:498-515`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L498-L515)):

- any path segment in `{.git, .hg, .svn, .jj, .rwiki, .repowiki}` → `ReasonInternal`;
- any match of `DefaultSecretPatterns` (env files, key/cert formats, credential dotfiles, `tfstate`/`tfvars`, agent auth files, `.aws/`, `.ssh/`, `.gnupg/`, kube configs — [`internal/fsx/policy.go:24-36`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L24-L36)) → `ReasonSecret`.

Matching runs on `normalizeSecurityPath` (`:302-331`): lowercased, backslash→slash, Windows drive/UNC roots and trailing dots/spaces stripped, so `.ENV` matches `.env` on case-insensitive filesystems. A small allowlist (`.env.example` etc., `:38-40`) admits conventional templates. No negation, `include`, or git-tracked status can re-admit a hard-limited path ([`internal/fsx/policy.go:111-128`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L111-L128), [`internal/fsx/policy.go:132-178`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L132-L178), `:333-339`); `PathExplanation.HardLimit` flags such decisions.

## Reading rule files safely

- Project-controlled files (explicit `ignore_files` paths, nested discoveries, monorepo ancestors) go through `readConfinedIgnoreFile` ([`internal/fsx/ignore.go:505-547`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L505-L547)): confined `os.Root` path, hard-limit check, no symlink on any component, Lstat-regular-file pre-check, 2 MiB bound enforced on the opened handle (`:483-496`), and `os.SameFile` re-verification against TOCTOU replacement.
- Git-designated files go through `readTrustedGitIgnoreFile` (`:564-632`): symlinks allowed (Git allows them) but both raw and resolved targets are classified — `core.excludesFile` needs full `hardLimit` on both, `info/exclude` is exempt from the internal-metadata check only at its canonical location; non-regular files (FIFO) and unresolvable targets are refused with a sanitized reason.
- Platform opens: `openRootNoBlock`/`openRootDirNoBlock`/`openFileNoBlock` ([`internal/fsx/open_unix.go:1-28`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/open_unix.go#L1-L28), `!unix` fallback [`internal/fsx/open_other.go:1-17`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/open_other.go#L1-L17)). Unix uses `O_NONBLOCK` (plus `O_DIRECTORY` for dirs) so a FIFO or device swapped between Lstat and open cannot hang the caller; non-unix uses plain `os.Open`.

## Explain-path diagnostics

`PathExplanation` ([`internal/fsx/ignore.go:91-105`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L91-L105)) is the structured output of `Root.Explain` and `rwiki explain-path <path>`: `allowed`, `reason`, `hardLimit`, `gitTracked`, `parentExcluded` (the excluded ancestor), `matchedRule` (tier/source/line/pattern, [`internal/fsx/ignore.go:71-80`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L71-L80)), `activeSources`, `refusedSources`, and a `note`. `evaluate` ([`internal/fsx/ignore.go:828-870`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L828-L870)) first walks ancestors shallowest→deepest through `evalDirCached` ([`internal/fsx/ignore.go:872-888`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L872-L888), memoized in `dirCache` keyed by `(dir, tracked)` under `dirCacheMu`); an excluded ancestor excludes all descendants unless a strictly higher-tier negation re-includes the exact descendant path (`higherTierInclude`, [`internal/fsx/ignore.go:940-956`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L940-L956)) or a config include targets inside a tier-1 generated dir (`:839-857`). `Policy.Excluded` ([`internal/fsx/policy.go:111-128`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L111-L128)) fast-paths engine evaluation with `wantNote=false` and `matchAnyFold` fallback, whereas `Policy.ExplainPath` ([`internal/fsx/policy.go:132-178`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L132-L178), standalone fallback `:180-225`) passes `wantNote=true` and populates full attribution. `Policy.PromptSummary` ([`internal/fsx/ignore.go:1030-1052`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L1030-L1052)) renders active sources and up to 12 excludes for agent prompts, guidance only.

## Pitfalls

- Depth is relative: monorepo ancestor rules use negative depth and a `matchPrefix`; editing `IgnoreOptions` plumbing without updating `matchPrefix` silently breaks ancestor scoping.
- Adding a new auto-discovered filename requires both `defaultAutoIgnoreFiles` and a new `IgnoreTier` constant plus `String()`/`tierFromString` cases ([`internal/fsx/ignore.go:37-62`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L37-L62), [`internal/fsx/ignore.go:971-996`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L971-L996)), which are string-keyed in JSON output.
- `ignore_files` classification (`:297-323`): bare names are discovered recursively at every level; slash-paths load one confined file at root. `case-insensitive` config folds only via `CaseInsensitive`/`matchAnyFold`, not rule matching.

## Related Pages

- [File-Backed Store and Multi-Process Locking](storage-and-safety--file-store-and-locking)
- [Per-Repo Project Config (.rwiki/config.yaml)](config-workspaces-skill--project-config)
