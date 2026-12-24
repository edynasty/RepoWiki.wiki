# Managed Git Hooks and Event Journal

> Installs, inspects, and removes `# >>> rwiki >>>` shell hook blocks across Git post-action hooks, enforces repository-local authority for auto updates and branch filters, detaches background updaters per OS, and maintains the per-work-tree event journal. Read this before changing hook safety guards, local config authority, detachment, or journal compaction and summary formats.

## Responsibility and Flow

Package `hooks` treats Git hooks as advisory triggers rather than the source of truth: freshness is computed from file contents at query time, so missed hooks or non-Git edits remain detectable ([`internal/hooks/hooks.go:1-7`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L1-L7)). It owns two responsibilities: managing marker-delimited shell snippets in Git's four post-action hooks (`post-commit`, `post-merge`, `post-checkout`, `post-rewrite`), and maintaining a local per-work-tree event journal plus detached process spawning ([`internal/hooks/hooks.go:28-68`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L28-L68), [`internal/hooks/journal.go:60-81`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L60-L81)). Git discovery and config execution come from `git-sync-and-hooks/git-plumbing-and-worktrees`; atomic writes and file locking come from `storage-and-policy/atomic-io-and-file-locking`.

```mermaid
flowchart LR
  Git["Git post-commit / merge / checkout / rewrite"] --> Block["Managed hook block (# >>> rwiki >>>)"]
  Block -->|"RWIKI_HOOK_ACTIVE=1, Binary()"| CLI["rwiki hook subprocess"]
  Config["Local git config (rwiki.autoupdate, rwiki.hooks.branches)"] --> Inspect["Inspect / AutoUpdateConfigured / ConfiguredBranches"]
  Inspect --> State["State and Hook"]
  CLI -->|"Record (events.lock)"| Journal["Journal (events.jsonl, updated.json)"]
  CLI -->|"ModeAuto + local auth"| Spawn["Spawn (auto.log > 1 MiB rotate)"]
  Spawn --> Detach["detach (Setsid on Unix / ProcessGroup on Windows)"]
  State --> Summarize["Summarize / Summary.Line"]
  Journal --> Summarize
```

## Hook Block Lifecycle and Safety

`Events` lists the four post-action hooks (`post-commit`, `post-merge`, `post-checkout`, `post-rewrite`), each running after Git finishes so a hook cannot abort an operation ([`internal/hooks/hooks.go:28-31`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L28-L31)). Modes are `ModeLazy` (`"lazy"`) and `ModeAuto` (`"auto"`), and managed blocks are bounded by `beginMarker` (`# >>> rwiki >>>`) and `endMarker` (`# <<< rwiki <<<`) ([`internal/hooks/hooks.go:33-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L33-L43)).

`Inspect` resolves the hooks directory via `repo.HooksDir(ctx)`, sets `State.InWorkTree` when `within(repo.Top, dir)` is true and `dir` lies outside both `repo.GitDir` and `repo.CommonDir`, loads `ConfiguredBranches` and `AutoUpdateConfigured`, and reads each event file ([`internal/hooks/hooks.go:131-168`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L131-L168)). Missing files are not errors; non-`ErrNotExist` read errors propagate. `State` provides three summary helpers ([`internal/hooks/hooks.go:70-129`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L70-L129)):

- `State.Mode()` returns `""` when nothing is installed, the shared mode when all installed hooks agree, or `"mixed"` when they disagree.
- `State.Complete()` returns `true` only when `len(s.Hooks) > 0` and every hook is both `Installed` and `Executable`.
- `State.Covers(rel)` reports whether any installed hook lists project root `rel` in `Hook.Projects`.

`Install` takes `InstallOptions{Mode, Project, Binary, Force, Branches, SetBranches}` and validates all targets before mutating any file so a refusal leaves no partial installation ([`internal/hooks/hooks.go:287-331`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L287-L331)):

1. Rejects any `Mode` other than `ModeLazy` or `ModeAuto`.
2. Rejects `st.InWorkTree` with `ErrSharedHooksDir` unless `Force` is true.
3. Rejects `ModeAuto` with `ErrAutoSharedHooksDir` unless `samePath(st.Dir, ownHooksDir(repo))` holds, restricting auto mode to `<CommonDir>/hooks` so a shared `core.hooksPath` cannot spend model quota in other repositories ([`internal/hooks/hooks.go:49-56`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L49-L56), [`internal/hooks/hooks.go:267-285`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L267-L285), [`internal/hooks/hooks.go:318-324`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L318-L324)).
4. Rejects any existing hook file without a RepoWiki block that has non-comment content (`hasContent`) and fails `isShellScript` with `ErrForeignHook`, printing a manual command suggestion ([`internal/hooks/hooks.go:325-331`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L325-L331), [`internal/hooks/hooks.go:484-516`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L484-L516)).

After validation, `Install` calls `os.MkdirAll(st.Dir, 0o755)`, merges `o.Project` into any existing `h.Projects` with `slices.Sort`, renders the block, and updates each file ([`internal/hooks/hooks.go:332-388`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L332-L388)):

- Existing RepoWiki block: replaced in place via `replaceBlock`.
- Existing shell script (`shellRe` matching `sh`, `bash`, `dash`, `zsh`, `ksh`, or `ash` with optional `env`): inserted immediately after the first line so a later `exit` or `exec` cannot skip it.
- Empty or whitespace-only file: prefixed with `#!/bin/sh\n`.
- Comment-only non-shell content: preserved byte for byte after prepending `#!/bin/sh\n` (adding a newline if absent) and appending the block.

Files are written with `atomicfs.WriteFile(..., 0o755)` and then `os.Chmod(..., 0o755)` so pre-existing non-executable hooks become executable. Finally, `Install` writes `rwiki.autoupdate` (`SetAutoUpdate(ctx, repo, o.Mode == ModeAuto)`), writes `rwiki.hooks.branches` only when `o.SetBranches` is true, and returns a fresh `Inspect` result ([`internal/hooks/hooks.go:376-388`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L376-L388)).

`Uninstall` removes the marker block from every installed hook ([`internal/hooks/hooks.go:390-425`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L390-L425)). It removes the file only when `hasUserText(rest)` is false (blank lines and `shellRe` interpreter lines only), preserving user comments and scripts using the file's current permission mode via `atomicfs.WriteFile`. It then calls `SetAutoUpdate(ctx, repo, false)`.

## Rendered Snippet, Recursion Guard, and Binary Resolution

`renderBlock` emits a POSIX shell snippet designed to survive `set -e`, leave stdin untouched, emit no output, and never fail ([`internal/hooks/hooks.go:427-444`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L427-L444)):

- Guards against recursion by checking `[ -z "${RWIKI_HOOK_ACTIVE:-}" ]` and invoking the command with `RWIKI_HOOK_ACTIVE=1`.
- Embeds `filepath.ToSlash(binary)` quoted via `shQuote`, falling back to `command -v rwiki 2>/dev/null` when that path is not executable.
- Runs `"$rw" hook <event> --mode <mode> --project '<p>'... -- "$@" </dev/null >/dev/null 2>&1 || :`.

`cutBlock` requires both `beginMarker` and `endMarker` in order and absorbs a single trailing newline; `parseBlock` extracts `--mode` and single-quoted `--project` arguments ([`internal/hooks/hooks.go:446-482`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L446-L482)).

`Binary` resolves the executable written into hook blocks: it locates `os.Executable()`, checks `exec.LookPath("rwiki")`, and returns `filepath.Abs(onPath)` when `os.SameFile` confirms both point to the same binary (favoring a stable `PATH` path across package-manager upgrades); otherwise it returns `self`, or `"rwiki"` if `os.Executable()` fails ([`internal/hooks/hooks.go:527-545`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L527-L545)). `isExecutable` always returns `true` on Windows (where Git runs hooks regardless of mode bits) and checks `info.Mode()&0o111 != 0` elsewhere ([`internal/hooks/hooks.go:547-555`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L547-L555)).

## Repository-Local Authority Keys

Two repository-local Git config keys read via `git config --local --get` (`localConfig`) serve as the sole runtime authority, preventing committed repository files or global user settings from enabling auto updates or overriding branch filters ([`internal/hooks/hooks.go:58-68`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L58-L68), [`internal/hooks/hooks.go:170-236`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L170-L236)):

- **`rwiki.autoupdate` (`AutoUpdateKey`)**: `AutoUpdateConfigured` returns true only when the local value equals `ModeAuto`. `SetAutoUpdate` sets `ModeAuto` or idempotently unsets the key when false. In `Inspect`, if a hook block records `ModeAuto` while `AutoUpdateConfigured` is false, `Inspect` reports `ModeLazy` instead so callers see the effective mode ([`internal/hooks/hooks.go:149-158`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L149-L158)).
- **`rwiki.hooks.branches` (`BranchesKey`)**: `ParseBranches` splits comma-separated entries, trims whitespace, and deduplicates preserving order. `ConfiguredBranches` returns `nil` for a `nil` repo or empty/unset config. `SetBranches` normalizes via `ParseBranches` and unsets the key idempotently when empty ([`internal/hooks/hooks.go:200-236`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L200-L236)).

`MatchBranch` returns true for any branch (including detached `HEAD`, represented as `""`) when `patterns` is empty. With a non-empty list, detached `HEAD` matches only if `"HEAD"` is explicitly listed; named branches match by exact equality or `path.Match` glob ([`internal/hooks/hooks.go:238-265`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L238-L265)).

## Per-Work-Tree Event Journal

`Journal{Dir}` keeps advisory state for one work tree outside the repository ([`internal/hooks/journal.go:60-81`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L60-L81)). All mutating operations use `0o700` directory permissions, `0o600` file permissions, and a 3-second `flock.Acquire` on `events.lock`. Stored files and structs ([`internal/hooks/journal.go:19-81`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L19-L81)):

- `events.jsonl`: newline-delimited `Event{Seq, Time, Event, Head, Prev, Branch, SourceTree, Detail}` records.
- `updated.json`: `Mark{Seq, Head, Time, By}` for the last complete update (`"update"`, `"generate"`, or `"auto"`).
- `auto.json` and `auto-history.jsonl`: latest and rolling `AutoResult` records (capped at `maxAutoHistory = 100`).
- `auto.log` and `auto.lock`: paths returned by `LogPath()` and `AutoLockPath()`.

Core journal behavior:

- **`Record`**: deduplicates against the immediately preceding event when `Event`, `Head`, `Prev`, and `Detail` all match; otherwise assigns `last.Seq + 1` (or `markSeq() + 1` when empty), defaults `Time` to UTC now, appends JSONL, and calls `compact` when `events.jsonl` exceeds `compactAt` (`256 << 10`, 256 KiB) ([`internal/hooks/journal.go:83-133`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L83-L133)).
- **`compact` and `read`**: `compact` keeps the last `keepLines` (500) events and extends backward while `events[start-1].Seq > mark` so uncovered events are never dropped, rewriting atomically. `read` scans with a 64 KiB initial / 1 MiB max buffer and skips torn or foreign lines lacking `Seq > 0` and non-empty `Event` ([`internal/hooks/journal.go:135-170`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L135-L170)).
- **`LastSeq`, `Pending`, `LoadMark`, `MarkUpdated`**: `LastSeq` falls back to `markSeq()` when no events exist. `Pending` returns events with `Seq > mark.Seq`. `MarkUpdated` advances `updated.json` monotonically, returning `nil` if `cur.Seq > seq` so a slower run finishing late cannot hide newer events ([`internal/hooks/journal.go:172-232`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L172-L232)).
- **`Events`, `SaveAuto`, `AutoHistory`, `LogTail`, `LoadAuto`**: `Events(limit)` returns the last `limit` events (all if `<= 0`). `SaveAuto` writes `auto.json`, then locks and appends to `auto-history.jsonl` trimmed to 100 entries. `AutoHistory` falls back to `LoadAuto()` when history is empty. `LogTail(maxLines, maxBytes)` truncates from the end, drops any partial leading line when byte-truncated, and keeps the last `maxLines` lines ([`internal/hooks/journal.go:234-362`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L234-L362)).

## Detached Execution and Status Summary

In auto mode, `Spawn(binary, args, env, dir, logPath)` deletes `logPath` when larger than 1 MiB (`1<<20`), opens it `O_WRONLY|O_CREATE|O_APPEND` (`0o600`), writes a `--- <RFC3339> <args>` header, wires `Stdout` and `Stderr` to the log file, calls `detach(cmd)`, starts the child, and releases it with `cmd.Process.Release()` so Git returns immediately and terminal closure does not kill the updater ([`internal/hooks/journal.go:364-388`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L364-L388)).

Platform detachment is isolated behind build tags:

- **Unix** (`//go:build unix`): `detach` sets `syscall.SysProcAttr{Setsid: true}` to run in a new session without a controlling terminal ([`internal/hooks/detach_unix.go:1-14`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/detach_unix.go#L1-L14)).
- **Windows** (`//go:build windows`): `detach` sets `syscall.SysProcAttr{CreationFlags: syscall.CREATE_NEW_PROCESS_GROUP | detachedProcess}` where `detachedProcess = 0x00000008`, starting without a console in its own process group ([`internal/hooks/detach_windows.go:1-15`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/detach_windows.go#L1-L15)).

`Summarize` combines `*State`, project relative path `rel`, and `Journal` into `Summary`, mapping `""` mode to `"none"`, attaching the last event, `LoadMark()`, and `LoadAuto()`. `Summary.Line()` formats status prose including incomplete or uncovered warnings and relative ages via `ago` ([`internal/hooks/journal.go:390-459`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L390-L459)).

## Pitfalls and Caveats

- `Install` refuses `st.InWorkTree` even in `ModeLazy` unless `Force` is true; `ModeAuto` is additionally rejected outside `<CommonDir>/hooks` even when `Force` is true ([`internal/hooks/hooks.go:313-324`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L313-L324)).
- `Uninstall` clears `rwiki.autoupdate` but leaves `rwiki.hooks.branches` unchanged ([`internal/hooks/hooks.go:390-425`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L390-L425)).
- The manual snippet printed by `ErrForeignHook` omits the `--` separator before `"$@"` that `renderBlock` emits ([`internal/hooks/hooks.go:327-328`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L327-L328), [`internal/hooks/hooks.go:441`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L441)).
- `Journal.Record` deduplication ignores `Branch` and `SourceTree`, comparing only `Event`, `Head`, `Prev`, and `Detail` ([`internal/hooks/journal.go:98-100`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L98-L100)).
- `Journal.compact` discards any error from `atomicfs.WriteFile`, and `Journal.SaveAuto` writes `auto.json` before acquiring `events.lock` for `auto-history.jsonl` ([`internal/hooks/journal.go:147`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L147), [`internal/hooks/journal.go:249-260`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L249-L260)).
- `Journal.MarkUpdated` skips overwriting only when `cur.Seq > seq`; equal `seq` still rewrites `updated.json` ([`internal/hooks/journal.go:228-231`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L228-L231)).
- `Spawn` does not acquire `auto.lock`; callers must coordinate concurrency using `Journal.AutoLockPath()` ([`internal/hooks/journal.go:344-345`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L344-L345), [`internal/hooks/journal.go:364-388`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L364-L388)).

## Related Pages

- [Git Plumbing, Hooks, Sync, and Merge](git-sync-and-hooks)
- [Git Plumbing and Detached Worktrees](git-sync-and-hooks--git-plumbing-and-worktrees)
- [Atomic I/O and File Locking](storage-and-policy--atomic-io-and-file-locking)
