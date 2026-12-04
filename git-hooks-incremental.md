# Git Hooks & Incremental Maintenance Workflow

> End-to-end flow of `rwiki hooks install`: shell blocks in git's post-* hooks, the per-work-tree event journal, the cross-platform detached auto updater, and how journal events plus content-hash evidence drive `rwiki status`/`update` for staleness-driven incremental refresh. Read before changing hook installation, the journal format, or incremental update behavior.

**Kind:** `workflow` · **Entry ID:** `git-hooks-incremental` · **Tags:** `git-hooks` `incremental-update` `journal` `staleness` `auto-update` `rebase`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Install: the marked block in every hook

`rwiki hooks install` adds a marked shell block to one file per event in `hooks.Events` = `post-commit`, `post-merge`, `post-checkout`, `post-rewrite` (`internal/hooks/hooks.go:27-42`), all of which git runs after the operation completed, so a hook can never abort a commit. `Install` (`internal/hooks/hooks.go:224-301`) resolves the hooks directory via `git rev-parse --git-path hooks` (`gitx.HooksDir`), so `core.hooksPath` and linked worktrees are honoured. For each event file it merges the project roots (relative to the work-tree top, sorted) and writes the block with `atomicfs.WriteFile` + `chmod 0755`.

Preservation rules: missing or whitespace-only files get `#!/bin/sh` plus the block; an existing shell script gets the block inserted right after the interpreter line so a later `exit`/`exec` cannot skip it; comment-only content is kept byte-for-byte with `#!/bin/sh` prepended; an existing block is replaced in place via `replaceBlock` (`internal/hooks/hooks.go:375-438`). `Uninstall` removes only the marker-delimited block and deletes a file only when nothing but shell interpreter lines remains (`hasUserText`, `internal/hooks/hooks.go:306-338`).

Re-install on drift: the block itself is inert data; the authority for auto mode is the repository-local git config key `rwiki.autoupdate` (`AutoUpdateKey`, `internal/hooks/hooks.go:56-61`), maintained by `SetAutoUpdate` at install/uninstall. `Inspect` downgrades a committed `--mode auto` block to lazy when that local config is missing (`internal/hooks/hooks.go:139-145`), so a reset config or a committed hook file can never turn auto on by itself. When a hook file loses executability or a work tree's block does not list its project, `Summary.Line` tells the maintainer exactly what to run: "incomplete: run 'rwiki hooks install' again" or "not recording this project: run 'rwiki hooks install' here" (`internal/hooks/journal.go:314-341`).

## Record-only design: lazy vs auto

The rendered block (`internal/hooks/hooks.go:340-357`) checks `RWIKI_HOOK_ACTIVE`, resolves the binary recorded at install (`hooks.Binary`, `internal/hooks/hooks.go:440-458` — the `rwiki` on PATH when it is this executable, else the running one, with a `command -v rwiki` fallback), and runs `rwiki hook <event> --mode lazy --project … -- "$@" < /dev/null > /dev/null 2>&1 || :` — silent, stdin-free, exit-ignoring, so it works under `set -e` and can never break a commit. In lazy mode nothing calls a model: the command only journals that something happened. Auto mode additionally spawns a bounded, detached `rwiki update` (debounce default 5 s, override `RWIKI_AUTO_DELAY`); recursion is prevented because the spawned updater inherits `RWIKI_HOOK_ACTIVE=1`, and `RWIKI_HOOK_DISABLE=1` disables recording for a single command. No-op invocations (file checkouts, `post-commit` inside an in-progress rebase — the rebase is reported once by `post-rewrite`) are dropped by `describeEvent` in `internal/cli/commands_hooks.go` before journalling; the recording path has a 10 s budget and anything it cannot record is simply lost (`docs/GIT_HOOKS.md:13-31`).

## Event journal

Per work tree, kept in the state directory, never in the repository (`docs/GIT_HOOKS.md:136-148`):

| File | Content |
|---|---|
| `events.jsonl` | one JSON `Event` per line: `seq`, `time`, `event`, `head`, `prev`, `branch`, `detail` (`amend`/`rebase` for `post-rewrite`, `squash` for `post-merge`), `internal/hooks/journal.go:19-30` |
| `updated.json` | last `Mark` covered by a complete update: `seq`, `head`, `time`, `by` (`update`, `generate`, `auto`), `internal/hooks/journal.go:32-39` |
| `auto.json`, `auto.lock`, `auto.log` | last auto outcome, lock of the running auto updater, its output, `internal/hooks/journal.go:41-50` |

`Record` appends under a 3 s `flock` on `events.lock`, dedupes an event identical to the last (same event, head, prev, detail — several hooks can fire for one operation), and compacts the file past 2.56 MB keeping 500 lines but never dropping an event no update has covered (`internal/hooks/journal.go:76-138`). Reads skip torn or foreign JSON lines, so a crash mid-append cannot poison the journal (`internal/hooks/journal.go:141-159`). `MarkUpdated` moves the mark only forward, so a slow update finishing after a newer one cannot hide events (`internal/hooks/journal.go:206-222`). `Pending` returns events newer than the mark — the gap between "something happened" and "an update covered it" (`internal/hooks/journal.go:170-188`).

## Cross-platform detach

`Spawn` (`internal/hooks/journal.go:247-284`) redirects the detached updater's output to `auto.log` (truncated when over 1 MB) and `Release`s the process so git returns immediately. The platform-specific `detach` call is the whole difference: Unix sets `Setsid: true` — new session, no controlling terminal, so closing the terminal cannot kill the updater (`internal/hooks/detach_unix.go:1-14`); Windows sets `CREATE_NEW_PROCESS_GROUP | 0x00000008` — own process group and detached from the console (`internal/hooks/detach_windows.go:1-15`). No stale-lock cleanup is needed: flock on `auto.lock` is released when the process dies.

## How events feed `status` / `update`

Hooks are a trigger, not the source of truth. Freshness is computed from file contents on every query: each source's `hash`/`anchor` is checked, yielding `changed`, `missing`, `in_place`, `moved` states, and any `changed`/`missing` source makes the entry `stale` (`docs/INCREMENTAL_UPDATE.md:33-57`). `Summarize` combines hook state (`Mode`, `Complete`, `Covers`) with the journal's last event, last mark, and last auto result for `rwiki status` (`internal/hooks/journal.go:286-312`). The journal narrows the work — pending events tell you *when* something happened — but the staleness decision itself comes from the evidence check, which is why a hook that never ran, or a non-git clone, still produces correct freshness; `update` then executes `refresh`/`extend` tasks for stale managed entries and stamps a new `MarkUpdated` covering the events pending at start.

## Failure behavior

- Hook block failure: silent (`|| :`); a missed event only delays an update, never corrupts knowledge.
- `Install` refusals, checked up front so no partial installation occurs: non-shell foreign hooks (`ErrForeignHook`, with the exact manual line to add), a work-tree-internal hooks directory without `--force` (`ErrSharedHooksDir`), and auto mode outside the repository's own common-dir hooks directory, even with `--force` (`ErrAutoSharedHooksDir`), `internal/hooks/hooks.go:44-54, 232-249`.
- Journal contention: flock timeout after 3 s; the event is lost, freshness unaffected.
- Auto updater crash: state is in `auto.json` (`ok: false`, error) surfaced on the status line; no cleanup code needed.

## After a rebase: keeping citations fresh

1. A `git rebase` fires `post-rewrite` once (interim `post-commit` events are dropped); the event lands in `events.jsonl` with `detail: rebase` and the new HEAD (`internal/hooks/journal.go:27-29`).
2. Run `rwiki status`: journal shows last event vs last mark; stale entries are listed because their anchors no longer match or their hashes differ — a rebase that rewrote cited lines is exactly what the evidence check detects.
3. Run `rwiki update` (or let auto mode do it: the detached updater covers the pending events and writes the new mark). `in_place`/`moved` sources stay fresh, so only genuinely rewritten citations are regenerated; `verify` confirms no `stale`/`unknown` remain.
4. If the rebase happened with `RWIKI_HOOK_DISABLE=1` or hooks are uninstalled, steps 2–3 are identical: the journal is advisory, and content-hash evidence alone drives the refresh.

<details>
<summary>Cited Source Files (25)</summary>

- [`docs/GIT_HOOKS.md:13-31`](https://github.com/edynasty/RepoWiki/blob/main/docs/GIT_HOOKS.md#L13-L31)
- [`docs/INCREMENTAL_UPDATE.md:33-57`](https://github.com/edynasty/RepoWiki/blob/main/docs/INCREMENTAL_UPDATE.md#L33-L57)
- [`internal/hooks/hooks.go:27-42`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L27-L42)
- [`internal/hooks/hooks.go:224-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L224-L301)
- [`internal/hooks/hooks.go:375-438`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L375-L438)
- [`internal/hooks/hooks.go:306-338`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L306-L338)
- [`internal/hooks/hooks.go:56-61`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L56-L61)
- [`internal/hooks/hooks.go:139-145`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L139-L145)
- [`internal/hooks/journal.go:314-341`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L314-L341)
- [`internal/hooks/hooks.go:340-357`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L340-L357)
- [`internal/hooks/hooks.go:440-458`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/hooks.go#L440-L458)
- [`internal/cli/commands_hooks.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go)
- [`docs/GIT_HOOKS.md:136-148`](https://github.com/edynasty/RepoWiki/blob/main/docs/GIT_HOOKS.md#L136-L148)
- [`internal/hooks/journal.go:19-30`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L19-L30)
- [`internal/hooks/journal.go:32-39`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L32-L39)
- [`internal/hooks/journal.go:41-50`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L41-L50)
- [`internal/hooks/journal.go:76-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L76-L138)
- [`internal/hooks/journal.go:141-159`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L141-L159)
- [`internal/hooks/journal.go:206-222`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L206-L222)
- [`internal/hooks/journal.go:170-188`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L170-L188)
- [`internal/hooks/journal.go:247-284`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L247-L284)
- [`internal/hooks/detach_unix.go:1-14`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/detach_unix.go#L1-L14)
- [`internal/hooks/detach_windows.go:1-15`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/detach_windows.go#L1-L15)
- [`internal/hooks/journal.go:286-312`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L286-L312)
- [`internal/hooks/journal.go:27-29`](https://github.com/edynasty/RepoWiki/blob/main/internal/hooks/journal.go#L27-L29)

</details>
