# Ignore Policy, Globbing, and Secrets

> Implements internal/fsx's os.Root confinement, two-phase Universal Ignore Policy Engine (non-overridable Phase 1 hard limits and 10-tier Phase 2 rules), non-blocking open wrappers, compiled glob matching, and internal/secrets credential scanning. Read it before changing file-access boundaries, ignore discovery or precedence, rule-file safety checks, glob syntax, or secret redaction.

## Responsibility and Evaluation Flow

`internal/fsx` gates repository access behind `os.Root` confinement and a two-phase Universal Ignore Policy Engine, while `internal/secrets` scans text for credential patterns before content enters knowledge entries or prompts (`storage-and-policy`).

```mermaid
flowchart TD
    CALL["Caller (Root.Explain / Policy.Excluded / Files)"]
    CLEAN["Phase 1a: Clean (outside)"]
    SYM["Phase 1b: Lstat walk + os.Root (symlink)"]
    HARD["Phase 1c: normalizeSecurityPath + hardLimit (internal, secret)"]
    BUILD["buildIgnoreEngine (readConfinedIgnoreFile / readTrustedGitIgnoreFile)"]
    EVAL["Phase 2: ignoreEngine.evaluate (Tier 1-10, dirCache, nonGitRules)"]
    GLOB["glob.go (CompileGlob, globToRegexp, MatchAny)"]
    SEC["internal/secrets (Scan, looksRandom, redact)"]

    CALL --> CLEAN --> SYM --> HARD
    HARD -->|pass| EVAL
    HARD -->|deny, non-overridable| DENY["Allowed=false, HardLimit=true"]
    BUILD -->|sorted rules| EVAL
    HARD -.->|reused by| BUILD
    GLOB -.->|secretAllow, DefaultSecretPatterns, Include| HARD
    GLOB -.->|Include & Exclude fallback| EVAL
    SEC -.->|text scan| CALL
```

## Phase 1: Confinement and Non-Overridable Hard Limits

Phase 1 runs before every soft rule and cannot be bypassed by Git tracking, ignore negations, or `.rwiki/config.yaml` `include` entries ([`internal/fsx/policy.go:10-52`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L10-L52), [`internal/fsx/policy.go:345-388`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L345-L388)):

- **`outside` (`Clean`):** `Open` resolves the root directory and opens it with `os.OpenRoot`, attaching `LoadIgnore` if `policy.ignore == nil` ([`internal/fsx/root.go:53-76`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L53-L76)). `Clean` rejects NUL bytes, backslashes, leading slashes, absolute or drive-prefixed paths, `..` escapes, and—when `windowsNames` is active—`aliasesOnWindows` forms (alternate data streams `:`, trailing dots or spaces, and 8.3 short names matching `~[0-9]`). Failures report `Reason: "outside"` with `HardLimit: true` in `Root.Explain` ([`internal/fsx/root.go:81-127`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L81-L127), [`internal/fsx/root.go:142-186`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L142-L186)).
- **`symlink` (`os.Root` + `Lstat`):** `os.Root` blocks links escaping the project root, but policy checks run on path names, so `Root.Explain` also `Lstat`s every existing segment and rejects `fs.ModeSymlink|fs.ModeIrregular` with `ReasonSymlink` ([`internal/fsx/root.go:142-186`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L142-L186)). `OpenRealDir` and `ReadRegularStateInRoot` verify real directories/regular files via `Lstat`, open non-blockingly, re-check `IsRegular` and `os.SameFile`, and read bounded by `maxBytes` ([`internal/fsx/root.go:548-592`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L548-L592), [`internal/fsx/root.go:650-712`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L650-L712)).
- **Non-blocking open wrappers:** On Unix, `openRootNoBlock` and `openFileNoBlock` pass `os.O_RDONLY|syscall.O_NONBLOCK`, and `openRootDirNoBlock` adds `syscall.O_DIRECTORY` so a file swapped for a FIFO or device cannot hang `openat` ([`internal/fsx/open_unix.go:1-28`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/open_unix.go#L1-L28)). Under `//go:build !unix`, [`internal/fsx/open_other.go:1-17`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/open_other.go#L1-L17) falls back to `root.Open` for `openRootNoBlock` and `openRootDirNoBlock`, and `os.Open` for `openFileNoBlock`.
- **`internal` and `secret` (`hardLimit`):** `normalizeSecurityPath` lowercases paths, converts `\`, strips `//?/`, `//?/unc/`, `//./`, leading slashes, and drive letters, runs `path.Clean`, removes `:stream` suffixes, and trims trailing dots and spaces per segment ([`internal/fsx/policy.go:290-344`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L290-L344)). `hardLimit` then rejects segments matching `isInternalSegment` (`.git`, `.hg`, `.svn`, `.jj`, `.rwiki`, `.repowiki`) with `ReasonInternal`, and matches `DefaultSecretPatterns` (`.env*`, private keys, keystores, credential/secret files, agent auth files, Terraform state/vars, `.aws/`, `.ssh/`, `.gnupg/`, kubeconfig, service-account JSON) minus `secretAllow` (`.env.example`, `.env.sample`, `.env.template`, `.env.dist`, `*.example.env`) with `ReasonSecret` ([`internal/fsx/policy.go:10-52`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L10-L52), [`internal/fsx/policy.go:345-388`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L345-L388), [`internal/fsx/ignore.go:1001-1056`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L1001-L1056)). `IsSecretPath` exposes `matchedSecretPattern`.

## Phase 2: 10-Tier Universal Ignore Policy Engine

`IgnoreTier` orders layered sources from lowest to highest precedence ([`internal/fsx/ignore.go:22-69`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L22-L69)):

| Tier | Constant | `String()` | Source | Git-only? |
|---|---|---|---|---|
| 1 | `TierGenerated` | `generated` | `DefaultGeneratedDirs` | No |
| 2 | `TierGitGlobal` | `git_global` | `core.excludesFile` | Yes |
| 3 | `TierGitLocal` | `git_local` | `<git-common-dir>/info/exclude` | Yes |
| 4 | `TierGitignore` | `gitignore` | `.gitignore` | Yes |
| 5 | `TierOptionalFile` | `ignore_file` | `.rwiki/config.yaml` `ignore_files` | No |
| 6 | `TierDotIgnore` | `dot_ignore` | `.ignore` | No |
| 7 | `TierRgIgnore` | `rgignore` | `.rgignore` | No |
| 8 | `TierRepowikiIgnore` | `repowikiignore` | `.repowikiignore` | No |
| 9 | `TierRwikiIgnore` | `rwikiignore` | `.rwikiignore` | No |
| 10 | `TierConfig` | `configured` | `.rwiki/config.yaml` `exclude` / `include` | No |

### Rule Discovery and Precedence (`buildIgnoreEngine`)

`Policy.LoadIgnore` clones the receiver and calls `buildIgnoreEngine` ([`internal/fsx/policy.go:73-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L73-L108), [`internal/fsx/ignore.go:191-265`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L191-L265)):

- **Git state and tracked files:** Sets `inGit` when `GitTop`, `GitCommonDir`, or `TrackedFiles != nil`, populating `tracked` and ancestor `trackedDirs`.
- **Git global and local rules:** Loads Tier 2 from `GitGlobalIgnore` (recording `git_config_path_error` if `GitGlobalConfigError` is set) and Tier 3 from `GitCommonDir` as `".git/info/exclude"` ([`internal/fsx/ignore.go:268-321`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L268-L321)).
- **Optional `ignore_files`:** Splits cleaned entries into `bareOptional` (no `/`, discovered recursively) and `explicitOptional` (contains `/`, loaded once at project root). `DefaultOptionalIgnoreNames` lists `.cursorignore`, `.cursorindexingignore`, `.aiderignore`, `.geminiignore`, `.codeiumignore`, `.dockerignore`, and `.npmignore` ([`internal/fsx/ignore.go:191-265`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L191-L265), [`internal/fsx/ignore.go:268-321`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L268-L321)).
- **Monorepo ancestors:** Walks from `GitTop` down to (excluding) `ProjectRoot` via a separate `os.OpenRoot(opts.GitTop)`, reading `defaultAutoIgnoreFiles` and `bareOptional` with negative `depth = -(len(segs) - i)`, `matchPrefix` set to the relative project path, and `../`-prefixed display sources ([`internal/fsx/ignore.go:322-358`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L322-L358)).
- **Project tree walk:** Reads `explicitOptional` and runs `filepath.WalkDir`, skipping symlink dirs, internal or `.aws`/`.ssh`/`.gnupg` dirs, and `DefaultGeneratedDirs` unless `hasIncludeUnder(p.Include, rel)`. Loads `.gitignore`, `.ignore`, `.rgignore`, `.repowikiignore`, `.rwikiignore`, and `bareOptional` ([`internal/fsx/ignore.go:360-423`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L360-L423)).
- **Config rules and ordering:** Appends `p.Exclude` (`order = i + 1`) and `p.Include` (prefixed with `!`, `negated = true`, `order = 10000 + i + 1`) at `TierConfig`. Sorts ascending with `sort.SliceStable` by `tier`, `depth`, `order`, `source`, and `line` (last match wins), then extracts `nonGitRules` and allocates `dirCache` ([`internal/fsx/ignore.go:426-481`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L426-L481)).

### Parsing, Tracked Semantics, and Pruning

`parseSingleRule` implements `gitignore(5)` line parsing: strips unescaped trailing spaces/tabs (retaining `\ `), skips blank lines and `#` comments, handles `\!`, `\#`, and `!` negation, detects unescaped trailing `/` for `dirOnly`, marks leading or interior `/` as `anchored`, collapses `//`, and rejects patterns failing `doublestar.ValidatePattern` ([`internal/fsx/ignore.go:674-743`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L674-L743)). `ignoreRule.matches` enforces `dirOnly`, applies `matchPrefix` or strips `baseDir`, and matches `target` (anchored) or `path.Base(target)` (unanchored) via `doublestar.Match` ([`internal/fsx/ignore.go:761-825`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L761-L825)).

In `evaluate` and `evalSingle` ([`internal/fsx/ignore.go:828-888`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L828-L888), [`internal/fsx/ignore.go:890-970`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L890-L970)):

- Ancestor directories are checked shallowest-first through `dirCache` (guarded by `dirCacheMu sync.RWMutex`, keyed by `{dir, tracked}`).
- For Git-tracked files (`e.inGit && !isDir && e.tracked[rel]`), `evalSingle` iterates `nonGitRules` rather than `rules`, so `isGitOnlyTier()` (`git_global`, `git_local`, `gitignore`) never excludes tracked files while `DefaultGeneratedDirs` and RepoWiki tiers (`ignore_file` through `configured`) still apply.
- An excluded ancestor stays transparent if `ancReason == ReasonGenerated` and `MatchAny(p.Include, rel)` matches, or if `higherTierInclude` finds a strictly higher-tier negation that is not later re-excluded.
- When `wantNote` is set and a tracked file stays allowed despite a Git-only match, `lastGitIgnoreMatch` attaches an explanatory `Note`.
- `shouldPruneDir` evaluates `dir` with `tracked = false` and stays conservative when a Git-only match has `e.trackedDirs[dir]`, a `ReasonGenerated` match has `hasIncludeUnder(p.Include, dir)`, or `e.hasNegations` and any negation exists at a strictly higher tier ([`internal/fsx/ignore.go:1001-1056`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L1001-L1056)).
- `Policy.Excluded` and `Policy.ExplainPath` also fall back to `matchAnyFold` on `p.Exclude` when Phase 2 allows with `matched == nil`, and evaluate `p.Exclude`/`DefaultGeneratedDirs` directly when `p.ignore == nil` ([`internal/fsx/policy.go:113-180`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L113-L180)). `ExcludedDir` checks `isInternalSegment` and `.aws/`, `.ssh/`, `.gnupg/` before `shouldPruneDir` ([`internal/fsx/policy.go:240-290`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L240-L290)).

### Rule-File Safety and Bounds

All rule-file reads enforce `maxIgnoreRuleFileBytes` (2 MiB) both before opening and on the opened handle via `readBoundedRegular` (`io.LimitReader(f, maxIgnoreRuleFileBytes+1)`) ([`internal/fsx/ignore.go:483-547`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L483-L547)):

- **`readConfinedIgnoreFile`** handles repository-controlled files (explicit `ignore_files`, nested discovered files, monorepo ancestor files). It runs `Clean` and `hardLimit(strings.ToLower(c))`, `Lstat`s every parent directory and the leaf inside the confining `*os.Root`, opens via `openRootNoBlock`, and confirms `IsRegular`, `os.SameFile`, and size `<= 2 MiB` ([`internal/fsx/ignore.go:483-547`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L483-L547)).
- **`readTrustedGitIgnoreFile`** handles Git-designated paths (`readGitGlobalIgnoreFile` and `readGitLocalExcludeFile`). It permits symlinks as Git does, but validates both the raw path and `filepath.EvalSymlinks` target: only canonical `<resolved-git-common-dir>/info/exclude` is exempt from the internal-metadata check (never from `matchedSecretPattern`), while `core.excludesFile` must pass full `hardLimit` on both. It then checks `os.Lstat(resolved)`, `openFileNoBlock(resolved)`, `IsRegular`, `os.SameFile`, and `readBoundedRegular`, returning sanitized refusal codes: `security_hard_limit:<reason>`, `unresolvable_ignore_source`, `unreadable_ignore_source`, `non_regular_file`, `exceeds_size_limit`, or `file_changed_during_open` ([`internal/fsx/ignore.go:564-632`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L564-L632)).

### Diagnostics

`PathExplanation`, `RuleMatch`, and `RefusedIgnoreSource` capture decision, `HardLimit`, `GitTracked`, `ParentExcluded`, matched rule metadata, `Note`, `ActiveSources`, and sanitized `RefusedSources` ([`internal/fsx/ignore.go:72-135`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L72-L135)). `ActiveIgnoreSources` and `RefusedIgnoreSources` return defensive copies ([`internal/fsx/policy.go:73-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go#L73-L108)). `PromptSummary` formats active sources plus at most 12 `p.Exclude` patterns as agent guidance only ([`internal/fsx/ignore.go:1001-1056`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L1001-L1056)).

## Glob Compilation (`internal/fsx/glob.go`)

`CompileGlob` caches compiled `*Glob` values in `globCache` (`sync.Map`, keyed by source pattern without eviction); `MustGlob` panics on error, and `MatchAny` skips invalid patterns ([`internal/fsx/glob.go:28-73`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/glob.go#L28-L73)).

`globToRegexp` trims whitespace, rejects empty strings and `\`, handles trailing `/` (`(?:/.*)?`) and leading `/` or `./`, and prepends `(?:.*/)?` when an unanchored pattern has no `/` ([`internal/fsx/glob.go:75-177`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/glob.go#L75-L177)). Supported syntax:

- `*` matches `[^/]*`.
- `**` matches `(?:[^/]+/)*` for `**/`, `.*` at start/end of a segment, `(?:/.*)?` for trailing `/**` (so `a/**` also matches `a`), and `[^/]*` mid-segment.
- `?` matches `[^/]`.
- `[abc]` matches a character class (`[!abc]` translates to `[^abc]`; rejects unterminated classes).
- `{a,b}` compiles non-nested alternatives to `(?:a|b)` (rejects nested `{`, unmatched `}`, and unterminated `{`).

## Content Credential Scanning (`internal/secrets/secrets.go`)

`Scan` splits input on `"\n"` and runs 11 compiled rules per line, returning `Finding{Rule, Line, Redacted}` ([`internal/secrets/secrets.go:13-109`](https://github.com/edynasty/RepoWiki/blob/main/internal/secrets/secrets.go#L13-L109)):

- **Unconditional rules (9):** `private-key`, `aws-access-key`, `github-token`, `gitlab-token`, `slack-token`, `openai-style-key`, `google-api-key`, `stripe-key`, and `jwt`.
- **Entropy-filtered rules (2):** `url-credentials` (group 1) and `assigned-secret` (group 1) apply `looksRandom`, which requires `len(s) >= 12`, at least one ASCII letter (`a-z`/`A-Z`) and one ASCII digit (`0-9`), and Shannon `entropy(s) >= 3.3` to suppress placeholders.
- **Redaction:** `redact` returns `"****"` when `len(s) <= 4`, otherwise the first 4 bytes followed by 8 asterisks (`s[:4] + "********"`).

## Pitfalls

- `IgnoreOptions.CaseInsensitive` is declared on the options struct, but `buildIgnoreEngine` and `ignoreRule.matches` do not read it ([`internal/fsx/ignore.go:72-135`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L72-L135), [`internal/fsx/ignore.go:761-825`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L761-L825)); case-insensitive matching only applies to Phase 1 hard limits and the `matchAnyFold` `p.Exclude` fallback.
- Git-tracked files ignore Tier 2–4 rules; add tracked files to `.rwikiignore`, `.repowikiignore`, or `.rwiki/config.yaml` `exclude` to keep them out of RepoWiki ([`internal/fsx/ignore.go:828-888`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L828-L888), [`internal/fsx/ignore.go:890-970`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L890-L970)).
- `url-credentials` matches passwords starting at 6 characters, but `looksRandom` drops anything shorter than 12 characters ([`internal/secrets/secrets.go:13-109`](https://github.com/edynasty/RepoWiki/blob/main/internal/secrets/secrets.go#L13-L109)).
- `globToRegexp` rejects backslashes, nested `{a,{b,c}}`, and uses `CompileGlob` caching without a size cap; `parseSingleRule` uses `doublestar` instead of `glob.go`, so rule-file syntax differs slightly from `Policy.Include`/`DefaultSecretPatterns` ([`internal/fsx/ignore.go:674-743`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L674-L743), [`internal/fsx/glob.go:28-73`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/glob.go#L28-L73), [`internal/fsx/glob.go:75-177`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/glob.go#L75-L177)).
- `open_other.go` falls back to blocking opens on `!unix` platforms, relying on pre-open `Lstat` and post-open `f.Stat()`/`os.SameFile` checks ([`internal/fsx/open_other.go:1-17`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/open_other.go#L1-L17), [`internal/fsx/root.go:650-712`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/root.go#L650-L712)).

## Related Pages

- [Storage, Security, and Ignore Policy](storage-and-policy)
