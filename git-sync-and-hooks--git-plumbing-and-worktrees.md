# Git Plumbing and Detached Worktrees

> Implements RepoWiki's isolated git subprocess layer, work tree discovery, NUL-terminated path config resolution, file/diff/status helpers, Wiki sync primitives, and hook-free detached snapshot worktrees. Read this before changing git execution flags, path/symlink handling, object-name checks, or temporary worktree cleanup.

## Responsibility

Package `gitx` is the sole git subprocess layer for RepoWiki, shared by hook management (`git-sync-and-hooks/git-hooks-and-event-journal`), Wiki sync (`git-sync-and-hooks/wiki-sync-and-manifest`), merge handling (`git-sync-and-hooks/merge-driver-and-conflicts`), and ignore tracking checks (`storage-and-policy/ignore-policy-and-secrets`). Every command shells out to the user's `git` binary with optional locks disabled so RepoWiki does not contend for the index lock. See `git-sync-and-hooks` for cross-package coordination.

```mermaid
flowchart LR
  Callers["hooks / sync / merge / ignore"] --> Repo["Repo (Top, GitDir, CommonDir)"]
  Callers --> RunInDir["RunInDir(ctx, dir, args...)"]
  Repo --> Run["(*Repo).Run"]
  Run --> Exec["run (2m default timeout, gitError)"]
  RunInDir --> Exec
  Exec --> Env["gitEnv -> StripLocation + GIT_OPTIONAL_LOCKS=0 / LC_ALL=C / GIT_TERMINAL_PROMPT=0 / GIT_LITERAL_PATHSPECS=1"]
  Repo --> Config["configGetPath (--path --null --get)"]
  Config --> Hooks["HooksDir -> resolveHooksParent / GlobalExcludesFile"]
  Repo --> WT["AddDetachedWorktree (empty core.hooksPath) / RemoveWorktree / PruneDetachedWorktrees"]
  WT --> Exec
```

## Safe Subprocess Execution and Discovery

`StripLocation` removes the 12 variables in `locationVars` (`GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_PREFIX`, `GIT_COMMON_DIR`, `GIT_OBJECT_DIRECTORY`, `GIT_ALTERNATE_OBJECT_DIRECTORIES`, `GIT_NAMESPACE`, `GIT_LITERAL_PATHSPECS`, `GIT_GLOB_PATHSPECS`, `GIT_NOGLOB_PATHSPECS`, `GIT_ICASE_PATHSPECS`) so processes launched from linked-worktree hooks locate the repository from their working directory instead of inheriting pinned hook variables that break top-level `.gitignore` evaluation ([`internal/gitx/gitx.go:25-51`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L25-L51)). `gitEnv` passes `os.Environ()` through `StripLocation` and appends `GIT_OPTIONAL_LOCKS=0`, `LC_ALL=C`, `GIT_TERMINAL_PROMPT=0`, and `GIT_LITERAL_PATHSPECS=1` so untrusted entry paths are never interpreted as globs or `:(magic)` pathspecs ([`internal/gitx/gitx.go:25-51`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L25-L51)).

Both `(*Repo).Run` (running in `r.Top`) and `RunInDir` (running in an arbitrary directory) delegate to `run` ([`internal/gitx/gitx.go:114-151`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L114-L151), [`internal/gitx/sync_helpers.go:14-18`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/sync_helpers.go#L14-L18)). When `ctx` has no deadline, `run` applies a 2-minute timeout via `context.WithTimeout`. On failure it returns stdout alongside a wrapped `gitError` formatted as `git <args>: <stderr>` (falling back to `err.Error()` if stderr is empty) ([`internal/gitx/gitx.go:114-151`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L114-L151)).

`Available` checks `exec.LookPath("git")`. `Find` returns `ErrNotRepository` when `git` is missing or `rev-parse --show-toplevel --absolute-git-dir --git-common-dir` fails, returns anything other than 3 lines, or prints an empty top-level path ([`internal/gitx/gitx.go:53-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L53-L112)). Relative `CommonDir` output is joined against `dir`, all three `Repo` fields (`Top`, `GitDir`, `CommonDir`) are passed through `filepath.Clean`, and `CommonDir` is resolved with `filepath.EvalSymlinks` when possible. `LinkedWorktree` reports whether symlink-resolved `GitDir` and `CommonDir` differ (discarding symlink errors) ([`internal/gitx/gitx.go:53-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L53-L112)).

## Refs, Object Validation, and Inspection

`Head`, `Branch`, and `RootCommit` return `""` when absent (unborn branch, detached `HEAD`, or no commits); `RootCommit` returns the last field from `rev-list --max-parents=0 HEAD`, which is the oldest root commit reachable from `HEAD` ([`internal/gitx/gitx.go:153-183`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L153-L183)).

`isObjectName` accepts only 4–64 lowercase hexadecimal characters (`0-9`, `a-f`), guarding untrusted values from entry files before they become git arguments ([`internal/gitx/gitx.go:185-231`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L185-L231)):

- `CommitExists` checks `isObjectName` and runs `cat-file -e <sha>^{commit}` ([`internal/gitx/gitx.go:185-231`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L185-L231)).
- `TypeAt` checks `isObjectName`, runs `ls-tree -z <commit> -- <path>`, requires a single NUL-terminated record matching `path` with three metadata fields, and returns `"blob"`, `"tree"`, `"commit"`, or `""` ([`internal/gitx/gitx.go:185-231`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L185-L231)).
- `IsAncestor` checks `isObjectName` on both `ancestor` and `descendant` before running `merge-base --is-ancestor` ([`internal/gitx/sync_helpers.go:156-194`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/sync_helpers.go#L156-L194)).

Additional simple lookups: `ConfigGet` wraps `config --get` (returning trimmed stdout or `""`), `CommitSubject` returns `log -1 --format=%s`, `RemoteURL` reads `remote.origin.url`, and `splitZ` strips trailing NUL bytes before splitting on `\x00` ([`internal/gitx/gitx.go:327-368`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L327-L368), [`internal/gitx/gitx.go:496-516`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L496-L516)).

## Path Config and Hook Directory Resolution

Path-valued git config keys use `configGetPath`, which runs `config --path --null --get <key>` so trailing spaces, Unix trailing CR bytes, and native tilde/prefix expansion survive intact ([`internal/gitx/gitx.go:233-271`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L233-L271)). It distinguishes an unset key (`*exec.ExitError` with exit code `1`, returning `"", false, nil`) from an explicitly empty value (`"", true, nil`) and strips a single trailing `\x00`. `trimGitPathLine` strips a single trailing `\n` and removes `\r` only when `windows` is `true`, keeping legal trailing CR bytes on Unix and trailing spaces on both platforms. `workTreePath` joins relative paths onto `r.Top` without `filepath.Clean` so `alias/../file` reaches the filesystem before lexical cleaning ([`internal/gitx/gitx.go:233-271`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L233-L271)).

- `HooksDir` checks `core.hooksPath` via `configGetPath`; when unset it runs `rev-parse --git-path hooks`, trims with `trimGitPathLine`, errors if empty, and passes `r.workTreePath(p)` through `resolveHooksParent` ([`internal/gitx/gitx.go:273-325`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L273-L325)).
- `resolveHooksParent` calls `filepath.Clean` when the path has no `..` segment. When `..` is present it strips trailing separators, calls `filepath.EvalSymlinks` on the whole path if the leaf is `.` or `..`, and otherwise symlink-resolves only the parent directory so the final hook directory leaf stays unresolved for symlink checks ([`internal/gitx/gitx.go:273-325`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L273-L325)).
- `DefaultHooksDir` returns `filepath.Join(r.CommonDir, "hooks")`, shared across linked worktrees ([`internal/gitx/gitx.go:273-325`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L273-L325)).
- `GlobalExcludesFile` queries `core.excludesFile` via `configGetPath` and returns `r.workTreePath(p)` uncleaned, or `""` when unset or empty ([`internal/gitx/gitx.go:327-368`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L327-L368)).

## File, Diff, and Status Helpers

`ListFiles` and `TrackedFiles` accept an explicit `dir` rather than forcing `r.Top`, returning slash-separated NUL-delimited paths relative to `dir` ([`internal/gitx/gitx.go:327-368`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L327-L368)). `ListFiles` runs `ls-files -z --cached --others --exclude-standard --deduplicate` (callers must check existence for deleted tracked files), while `TrackedFiles` runs `ls-files -z --cached` so ignore policy can distinguish tracked files from RepoWiki exclusions.

`Change{Status, Path, OldPath}` represents diff and status entries ([`internal/gitx/gitx.go:370-434`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L370-L434)):

- `DiffNames` runs `diff --name-status -z -M --no-ext-diff <from> <to> --` and parses records with `parseNameStatus` (handling `R`/`C` pairs with `OldPath` and `Path`) ([`internal/gitx/gitx.go:370-434`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L370-L434)).
- `CommitChanges` probes `rev-parse --verify -q <sha>^1` so merge commits diff against their first parent via `diff-tree` instead of producing empty output; root commits fall back to `diff-tree --root` ([`internal/gitx/gitx.go:370-434`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L370-L434)).
- `Status` runs `status --porcelain=v1 -z --untracked-files=all --no-renames`; `parsePorcelainStatus` collapses status pairs into `'?'`, `'U'` (including `AA` and `DD`), `'D'`, `'A'`, or `'M'` ([`internal/gitx/gitx.go:436-470`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L436-L470)).
- `ShowFile` reads `show <commit>:<path>` as raw bytes. `Diff` runs `diff --no-color --no-ext-diff -U3 <commit> -- <paths...>`, truncating at `maxBytes` when positive and appending `"\n[diff truncated]\n"` ([`internal/gitx/gitx.go:472-494`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L472-L494)).

## Sync-Oriented Helpers

`SourceTreeHash` computes a deterministic 16-hex-character SHA-256 prefix over tracked files at `rev` (default `"HEAD"`) under optional `relRoot` using `ls-tree -r -z` ([`internal/gitx/sync_helpers.go:20-64`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/sync_helpers.go#L20-L64)). Entries matching `isWikiArtifactPath`—`.rwiki/`, the bare `.rwiki` entry, and `.gitattributes` (each prefixed with `relRoot/` when non-empty)—are excluded before sorting by path and hashing `<meta>\t<path>\n`. `CommitOnlyTouchesWiki` returns `true` only when `CommitChanges` succeeds with at least one change and every `Path` and non-empty `OldPath` satisfies `isWikiArtifactPath` ([`internal/gitx/sync_helpers.go:66-104`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/sync_helpers.go#L66-L104)).

Other sync and conflict primitives in `internal/gitx/sync_helpers.go`:

- `RemoteURLByName` (defaulting blank remote to `"origin"`, passing `-- <remote>`) and `RemoteNames` inspect configured remotes; `DefaultBranch` checks `refs/remotes/origin/HEAD`, then `main` and `master` under `refs/heads/` and `refs/remotes/origin/`, then `r.Branch(ctx)`, falling back to `"main"` ([`internal/gitx/sync_helpers.go:106-154`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/sync_helpers.go#L106-L154)).
- `ResolveRef` rejects empty or `-`-prefixed refs and resolves `<ref>^{commit}`; `RevListCount` parses `rev-list --count <revRange>` via `strconv.Atoi`; `MergeBase` runs `merge-base <a> <b>` ([`internal/gitx/sync_helpers.go:156-194`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/sync_helpers.go#L156-L194)).
- `MergeInProgress` stats `MERGE_HEAD`, `REBASE_HEAD`, `CHERRY_PICK_HEAD`, `REVERT_HEAD`, `rebase-merge`, and `rebase-apply` under `r.GitDir`; `UnmergedPaths` runs `diff --name-only --diff-filter=U -z` with optional `-- <pathspec>`; `StagedPaths` runs `diff --cached --name-only -z`; `ShowStageBlob` reads `show :<stage>:<slash-path>` for index stages `1` (base), `2` (ours), and `3` (theirs) ([`internal/gitx/sync_helpers.go:196-235`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/sync_helpers.go#L196-L235)).

## Detached Snapshot Worktrees

`AddDetachedWorktree` rejects empty `commit`, creates parent directories with mode `0o700`, creates a temporary empty directory (`rwiki-nohooks-*`, removed via `defer`), and invokes `git -c core.hooksPath=<emptyHooks> worktree add --detach --quiet <dir> <commit>` so neither RepoWiki's nor third-party `post-checkout` hooks run for internal snapshots ([`internal/gitx/worktree.go:11-40`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/worktree.go#L11-L40)). It then discovers the new checkout with `Find(ctx, dir)` (calling `RemoveWorktree` if discovery fails) and symlink-resolves `wt.Top`.

`RemoveWorktree` derives a 30-second timeout from `context.WithoutCancel(ctx)` so caller cancellation still cleans up the checkout ([`internal/gitx/worktree.go:42-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/worktree.go#L42-L79)). It runs `worktree remove --force <dir>`; if `os.Lstat(dir)` still finds the directory it runs `os.RemoveAll(dir)` followed by `worktree prune`, and also runs `worktree prune` when removal fails. `PruneDetachedWorktrees` scans `baseDir` for leftover slots (such as after a killed auto-update process), removes `<slot>/tree` if present via `os.Lstat` (otherwise `<slot>`) using `RemoveWorktree`, removes `<slot>` with `os.RemoveAll`, and executes a final `worktree prune` under a 15-second `context.WithoutCancel(ctx)` timeout ([`internal/gitx/worktree.go:42-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/worktree.go#L42-L79)).

## Pitfalls

- **Unchecked object names outside three helpers**: only `CommitExists`, `TypeAt`, and `IsAncestor` enforce `isObjectName`. `ResolveRef` additionally rejects leading `-`, while `CommitChanges`, `DiffNames`, `ShowFile`, `Diff`, `MergeBase`, `RevListCount`, and `CommitSubject` rely on callers to validate revisions ([`internal/gitx/gitx.go:185-231`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L185-L231), [`internal/gitx/sync_helpers.go:156-194`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/sync_helpers.go#L156-L194)).
- **Symlink cleaning**: do not replace `workTreePath` or `resolveHooksParent` with `filepath.Clean` on paths containing `..`, or `alias/../file` can resolve differently from the OS and bypass symlink checks ([`internal/gitx/gitx.go:233-271`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L233-L271), [`internal/gitx/gitx.go:273-325`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L273-L325)).
- **Linked-worktree state**: `MergeInProgress` stats files in `r.GitDir` (per-worktree), whereas `DefaultHooksDir` uses `r.CommonDir` (shared across worktrees) ([`internal/gitx/gitx.go:273-325`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L273-L325), [`internal/gitx/sync_helpers.go:196-235`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/sync_helpers.go#L196-L235)).
- **Silent errors on `LinkedWorktree`**: `filepath.EvalSymlinks` errors are discarded, so two failing paths compare equal and report `false` ([`internal/gitx/gitx.go:53-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go#L53-L112)).

## Related Pages

- [Git Plumbing, Hooks, Sync, and Merge](git-sync-and-hooks)
- [Managed Git Hooks and Event Journal](git-sync-and-hooks--git-hooks-and-event-journal)
- [Wiki Sync, Config, and Manifests](git-sync-and-hooks--wiki-sync-and-manifest)
- [Merge Driver and Conflict Resolution](git-sync-and-hooks--merge-driver-and-conflicts)
- [Ignore Policy, Globbing, and Secrets](storage-and-policy--ignore-policy-and-secrets)
