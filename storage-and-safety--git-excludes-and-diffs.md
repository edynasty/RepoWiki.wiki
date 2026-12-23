# Git Plumbing for Excludes and Diffs

> gitx shells out to the user's git (locks disabled, literal pathspecs) to find the work tree, read exclude config (core.excludesFile, ls-files --exclude-standard), and produce name-status/porcelain diffs and unified diffs for the incremental pipeline. Read it before changing how ignores are sourced or how commit-to-commit changes are computed.

## Responsibility

`internal/gitx` is the single git-plumbing layer: every git invocation in the
codebase goes through `Repo` methods that exec `git` with sanitized
environment, and its results feed the fsx ignore engine and the incremental
diff pipeline. It reads exclude configuration (`core.excludesFile`,
`ls-files --exclude-standard`), computes repository identity (top-level,
worktree, root commit), and produces `Change` lists plus unified diffs.

## Invoked git commands

- **Repo discovery.** `Find` runs `git rev-parse --show-toplevel
  --absolute-git-dir --git-common-dir` in the target directory and requires
  exactly three lines; it returns `ErrNotRepository` both for non-repos and
  for missing git (`Available()` is false), so callers must check
  `Available()` first to distinguish the cases
  ([`internal/gitx/gitx.go:72-105`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L72-L105)). Result is `Repo{Top, GitDir,
  CommonDir}`; `LinkedWorktree` compares resolved `GitDir` vs `CommonDir`
  ([`internal/gitx/gitx.go:55-64`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L55-L64), [`internal/gitx/gitx.go:107-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L107-L112)).
- **State.** `Head` = `rev-parse --verify -q HEAD`; `Branch` = `symbolic-ref
  --short -q HEAD`; `RootCommit` = last (oldest) entry of `rev-list
  --max-parents=0 HEAD`, used to identify a project across clones
  ([`internal/gitx/gitx.go:153-183`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L153-L183)).
- **File listings.** `ListFiles` = `ls-files -z --cached --others
  --exclude-standard --deduplicate` (tracked + untracked-but-not-ignored);
  `TrackedFiles` = `ls-files -z --cached` only, which the ignore policy uses
  to apply Git's "tracked stays tracked despite .gitignore" semantics
  ([`internal/gitx/gitx.go:336-358`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L336-L358)).
- **Excludes config.** `GlobalExcludesFile` reads `core.excludesFile` via
  `configGetPath` — `git config --path --null --get` with NUL termination so
  trailing spaces and Unix trailing-CR pathnames survive; exit code 1 means
  unset (`configured == false`), and the returned path is deliberately not
  lexically cleaned before opening ([`internal/gitx/gitx.go:245-258`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L245-L258),
  [`internal/gitx/gitx.go:360-368`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L360-L368)).
- **Diffs.** `DiffNames` = `diff --name-status -z -M --no-ext-diff from to
  --`; `CommitChanges` = `diff-tree -z -M --name-status`, comparing against
  `sha^1` when a first parent exists and `--root` for root commits
  ([`internal/gitx/gitx.go:379-406`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L379-L406)). `Status` = `status --porcelain=v1 -z
  --untracked-files=all --no-renames` ([`internal/gitx/gitx.go:436-444`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L436-L444)).
  `Diff` = `diff --no-color --no-ext-diff -U3 commit -- paths...`, truncated
  to `maxBytes` with a `[diff truncated]` marker ([`internal/gitx/gitx.go:481-494`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L481-L494)).
- **Detached worktrees.** `AddDetachedWorktree` creates a temporary empty hooks
  directory and runs `git -c core.hooksPath=<dir> worktree add --detach
  --quiet <dir> <commit>` so `post-checkout` hooks never fire for an internal
  snapshot, resolves the new `Repo` via `Find` (evaluating symlinks on `Top`),
  and removes the checkout if `Find` fails
  ([`internal/gitx/worktree.go:11-40`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/worktree.go#L11-L40)). `RemoveWorktree` runs `worktree remove
  --force` under a 30-second `context.WithoutCancel` timeout and falls back to
  `os.RemoveAll` plus `worktree prune`; `PruneDetachedWorktrees` cleans up
  leftover `<baseDir>/*/tree` (or slot) directories and prunes git metadata
  under a 15-second non-canceled timeout ([`internal/gitx/worktree.go:42-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/worktree.go#L42-L79)).

## Output shapes and parsing

- All list/diff output is NUL-terminated and split by `splitZ`
  ([`internal/gitx/gitx.go:510-516`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L510-L516)); rename/copy records (`R`, `C`) carry two
  paths, handled in `parseNameStatus` which stops at a truncated record
  ([`internal/gitx/gitx.go:408-434`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L408-L434)). `Change.Status` is one of A/M/D/R/C/T/U/?
  with `OldPath` set for R/C ([`internal/gitx/gitx.go:370-377`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L370-L377)).
- `parsePorcelainStatus` maps v1 codes: `??`→`?`, conflict patterns→`U`,
  either slot `D`→`D`, else `A` or `M` ([`internal/gitx/gitx.go:446-470`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L446-L470)).
- `TypeAt` parses one `ls-tree -z` record (`<mode> <type> <obj>\t<path>`)
  and returns "blob"/"tree"/"commit" ([`internal/gitx/gitx.go:209-231`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L209-L231)).
- Path-line trimming is platform-aware: `trimGitPathLine` strips `\n`
  always and `\r` only on Windows, because a trailing CR is a legal filename
  byte on Unix ([`internal/gitx/gitx.go:233-243`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L233-L243)).

## Environment, errors, and safety

`run` execs `git` with a 2-minute timeout when the context has no deadline,
and wraps failures in `gitError` (`"git <args>: <stderr>"`) that unwraps the
original error; stdout is still returned on failure
([`internal/gitx/gitx.go:114-151`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L114-L151)). The environment is built by `gitEnv`:
`GIT_OPTIONAL_LOCKS=0` (never contend with a concurrent git index lock),
`LC_ALL=C`, `GIT_TERMINAL_PROMPT=0`, and `GIT_LITERAL_PATHSPECS=1` so paths
from untrusted entry files are never read as wildcards or `:(magic)`
pathspecs ([`internal/gitx/gitx.go:45-50`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L45-L50)). `StripLocation` removes git's
location variables (`GIT_DIR`, `GIT_WORK_TREE`, `GIT_PREFIX`, …) so child
processes spawned from a hook locate the repo from their own directory; a
hook-inherited `GIT_DIR` would otherwise make git treat a subdirectory as the
work tree top and stop applying the top-level `.gitignore`
([`internal/gitx/gitx.go:20-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L20-L43)). Commit SHAs that arrive from entry files
are validated by `isObjectName` (4–64 lowercase hex chars) before use in
`CommitExists` and `TypeAt` ([`internal/gitx/gitx.go:185-207`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L185-L207)).

Error policy is split: identity queries (`Head`, `Branch`, `RootCommit`,
`CommitExists`, `TypeAt`, `ConfigGet`, `RemoteURL`, `CommitSubject`) degrade
to `""`/`false` on any error, while listing/diff methods (`ListFiles`,
`TrackedFiles`, `DiffNames`, `CommitChanges`, `Status`, `Diff`) propagate
errors ([`internal/gitx/gitx.go:153-231`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L153-L231), [`internal/gitx/gitx.go:327-494`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L327-L494)).

`HooksDir` resolves `core.hooksPath` through the NUL-safe `configGetPath`
and falls back to `git rev-parse --git-path hooks`; `resolveHooksParent`
evaluates symlinks on `..` traversals but leaves the final component
unresolved so a hook-file fingerprint can refuse a symlink
([`internal/gitx/gitx.go:273-318`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L273-L318)).

## Callers

- **project** assembles the ignore engine: `TrackedFiles` fills
  `fsx.IgnoreOptions.TrackedFiles` ([`internal/project/project.go:169-170`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L169-L170);
  [`internal/fsx/ignore.go:208-222`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore.go#L208-L222)), and `GlobalExcludesFile` feeds the
  global-exclude config ([`internal/project/project.go:176-196`](https://github.com/edynasty/RepoWiki/blob/main/internal/project/project.go#L176-L196)).
- **engine** uses `Git.Status` for uncommitted-change detection
  ([`internal/engine/status.go:46-52`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/status.go#L46-L52)), and the retrieve path guards against
  an unknown origin commit with `CommitExists` before calling `Diff` with a
  12000-byte cap ([`internal/engine/retrieve.go:613-647`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L613-L647)).
- **generate** calls `Head` and `Status` in `WorkTreeFingerprint` to verify
  read-only tasks do not modify the work tree
  ([`internal/generate/run.go:1677-1703`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1677-L1703)).
- **hooks/cli** use `Find`, `StripLocation`, and `HooksDir` to install and
  describe hooks safely ([`internal/cli/commands_hooks.go:263-345`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L263-L345),
  [`internal/cli/commands_hooks.go:411-439`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L411-L439),
  [`internal/hooks/hooks.go:132-198`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L132-L198)); `cmdHookEvent` also filters events by
  the local branch allowlist (`hooks.ConfiguredBranches`/`hooks.MatchBranch`),
  skips wiki-only `post-commit` commits via `CommitOnlyTouchesWiki`, and
  records `SourceTreeHash`, while `Inspect`, `ConfiguredBranches`, and
  `SetBranches` expose and maintain the local branch filter
  ([`internal/hooks/hooks.go:217-236`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L217-L236)). Background auto-updates prune stale
  worktrees with `PruneDetachedWorktrees`
  ([`internal/cli/commands_hooks.go:526-545`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L526-L545)), skip when `manifest.json`
  already tracks a descendant commit (unless `forceIDs` is non-empty) using
  `CommitExists` and `IsAncestor` in `runAutoAttempt`
  ([`internal/cli/commands_hooks.go:670-694`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L670-L694)), and pin detached worktrees to
  the trigger commit in `openAutoEngineForCommit` via `CommitExists`,
  `AddDetachedWorktree`, and `RemoveWorktree`
  ([`internal/cli/commands_hooks.go:768-828`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L768-L828)).
- Tests: `internal/gitx/gitx_test.go` (ListFiles/DiffNames/CommitChanges
  behavior), `internal/gitx/hooks_path_test.go` (HooksDir and
  GlobalExcludesFile contracts), and [`internal/gitx/worktree_test.go:13-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/worktree_test.go#L13-L90)
  (`TestDetachedWorktreeSkipsHooksAndCleansUp` for hook suppression and
  worktree pruning).

```mermaid
flowchart LR
  subgraph gitx[internal/gitx]
    Find[Find - rev-parse top-level] --> Repo[Repo Top GitDir CommonDir]
    Repo --> EX[GlobalExcludesFile / ListFiles / TrackedFiles]
    Repo --> DF[DiffNames / CommitChanges / Status / Diff]
    Repo --> HD[HooksDir / DefaultHooksDir]
    Repo --> WT[AddDetachedWorktree / RemoveWorktree / PruneDetachedWorktrees]
  end
  EX --> FSX[internal/fsx ignore engine via internal/project]
  DF --> ENG[internal/engine status + retrieve / internal/generate WorkTreeFingerprint]
  HD --> HK[internal/hooks installer / internal/cli commands_hooks]
  WT --> HK
```

## Pitfalls

- `Find` conflates "no git installed" and "not a repository" into
  `ErrNotRepository`; callers wanting to distinguish use `Available()`.
- Renaming files or changing `parseNameStatus`/`splitZ` affects every
  incremental diff; keep `--no-ext-diff` (external diff drivers are not
  invoked) and NUL termination.
- `ConfigGet` trims whitespace; use `configGetPath` (via `GlobalExcludesFile`
  / `HooksDir`) for path-typed keys where trailing spaces are significant.
