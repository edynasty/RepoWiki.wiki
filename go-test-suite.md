# Go Test Suite: E2E Contracts & Performance Benchmarks

> How /tests/ verifies RepoWiki: tests/e2e drives the real repowiki binary as separate processes against scratch git repos with an isolated home and a fake agent executor (no model, no external network), covering lifecycle, error JSON, git hooks, security boundaries, skills, workspaces and doctor; tests/bench measures size-scaling costs and records them in docs/BENCHMARKS.md. Read before changing CLI contracts, publication, hooks or performance-critical engine paths.

**Kind:** `testing` · **Entry ID:** `testing-and-benchmarks/go-test-suite` · **Tags:** `testing` `e2e` `bench` `harness` `contract`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Harness

`tests/e2e/e2e_test.go:1-64` — package docs: the binary is driven the way users and agents use it: separate processes, real git repositories and hooks, an isolated RepoWiki home, and a fake coding agent (the test binary itself) as executor; no model or network. `TestMain` builds `github.com/edynasty/RepoWiki/cmd/rwiki` to a temp binary and, if started with `RWIKI_E2E_AGENT` set, acts as the fake agent (`tests/e2e/e2e_test.go:23-44`). `fakeAgent` parses the entry id/kind from the task prompt and answers with an entry citing lines 1–3 of the prompt's first "Read first" file; modes: `ok`, `slow:<id>` (sleeps 60 s for that task), `unsafe-diagnostic` (prints `auditPayload` to stderr, exit 17) (`tests/e2e/e2e_test.go:46-74`).

One harness per test: `newH` gives a scratch `RWIKI_HOME` and scratch `HOME`/`USERPROFILE`/`XDG_CONFIG_HOME`, clears all `RWIKI_LLM_*`/`RWIKI_EXECUTOR`/`RWIKI_HOOK_*` vars, and pins git author/committer with global/system config disabled; it skips when git is missing (`tests/e2e/e2e_test.go:84-101`). `agent(mode)` writes a `config.yaml` whose `fake` agent executor runs the test binary with `{prompt}` (`tests/e2e/e2e_test.go:104-113`).

Run helpers: `run`/`runIn` capture stdout/stderr/exit code with stdin support; `ok` fails on non-zero exit; `json` adds `--json` and decodes stdout; `git` runs real git; `repo` builds a committed repo with two 260-function modules (`internal/alpha`, `internal/beta`); `entry(...)` renders a minimal valid entry; JSON shapes `status`, `runReport`, `errorOut` mirror CLI output (`tests/e2e/e2e_test.go:115-223`).

```mermaid
flowchart TD
  TM["TestMain: go build cmd/rwiki"] --> BIN["repowiki binary (separate process)"]
  TB["same test binary, RWIKI_E2E_AGENT set = fake agent"] -->|executor config| BIN
  T["lifecycle + contract tests"] -->|run / runIn / ok / json| BIN
  BIN --> GIT["scratch git repos (h.repo, real hooks)"]
  BIN --> HOME["isolated RWIKI_HOME + HOME"]
  H["httptest loopback servers"] -->|api executor| BIN
  B["tests/bench"] --> ENG["engine / knowledge / project in-process"]
```

## Lifecycle tests

- `TestQuickStartLifecycle` (`tests/e2e/e2e_test.go:297-373`) — the README flow: `init` (creates `.rwiki/config.yaml`), `plan` yields `overview`, `architecture`, `modules/alpha`, `modules/beta`; `generate` publishes every task with one request each; then the four progressive-loading commands: `overview --budget`, `search --path` (path citation ranked first, fresh), `read modules/alpha#purpose` (content holds the anchor), `sources`.
- Uncommitted edit of cited lines: no hook needed — `status` reports the entry stale and uncommitted, `search` shows `stale`, `verify --strict` exits 5; `update` refreshes only that entry, a second `update` does zero work; `export` writes `modules/alpha.md` but refuses export into `.rwiki` (`tests/e2e/e2e_test.go:375-420`).
- `TestErrorContract` (`tests/e2e/e2e_test.go:422-460`) — exit codes: 3 `not_initialized`, 2 `usage`, 4 `not_found`, 7 `no_executor` for `generate` without executor, 2 for unknown commands; commands work from subdirectories (root discovery).
- `TestPlainDirectory` (`tests/e2e/e2e_test.go:462-492`) — without git: init, stdin `submit`, search; moving a cited block stays fresh, changing it goes stale.
- `TestGitLifecycle` (`tests/e2e/e2e_test.go:525-560, 564-619`) — hooks install next to a user `post-commit` (both run; commit under 5 s; journal gets `post-commit`); a branch that changes the cited function is stale on that branch and fresh back on main (`post-checkout` journaled); `--amend` triggers `post-rewrite`; a rename leaves the source `missing`/stale; a linked worktree gets its own state directory (≥ 2 under `worktrees/`); uninstall restores the user hook byte-for-byte and removes `post-merge`.
- `TestHooksPathPolicy` (`tests/e2e/e2e_test.go:621-653`) — `core.hooksPath` outside the work tree is used as-is; inside (versioned) it requires `--force`, never allows auto mode, and a refused install leaves no files.
- `TestInterruptedGenerateResumes` (`tests/e2e/e2e_test.go:655-697`) — `slow:architecture` agent, SIGKILL during `generate`; concurrent `generate` is refused with exit 6 (run lock held); rerun reuses what was published (requests = total − already published) and releases the lock.
- `TestConcurrentReadersSeeWholeEntries` (`tests/e2e/e2e_test.go:699-765`) — one writer swaps two entry versions while 4 reader goroutines run 15 `--json read` commands each; every read returns exactly one whole version, then `verify --strict` passes.
- `TestSecurityBoundaries` (`tests/e2e/e2e_test.go:767-847`) — planning never asks agents to read `.env`, keys, `private/`, or symlinks; submitted entries citing those are refused with a reason ("excluded by policy (secret)", "excluded by policy", "outside the project", "excluded by policy (symlink)"); body citations go through the same policy; a secret pasted into a body is `secret_detected`; entry ids cannot traverse out of the knowledge directory.
- `TestSkillsLifecycle` (`tests/e2e/e2e_test.go:849-891`) — refuses to overwrite a foreign skill; installs to `$HOME/.agents/skills/rwiki` (codex) with ≥ 4 reference files; reinstall is a no-op; an edited copy blocks `uninstall` without `--force`; `--project` installs into `.claude/skills`.
- `TestWorkspace` (`tests/e2e/e2e_test.go:893-934`) — member discovery, per-member `initialized` in `workspace status`, cross-member search (finds `core` from `desktop`), and a member path escaping the root is refused.
- `TestDoctor` (`tests/e2e/e2e_test.go:936-950`) — no check has status `fail` on a healthy project.

## Per-area contract files

All in `tests/e2e/`, same package, sharing the `h` harness; they pin specific CLI/cache/security contracts:

- `tests/e2e/cli_contract_test.go:1-53` — JSON dispatch errors in `--json` mode (exit 2, `usage`), config path/init JSON (repeat `init` → exit 1 `conflict`), `-C`-relative submit inputs.
- `tests/e2e/sse_publication_test.go:16-83` — a loopback OpenAI-chat SSE executor: an entry is published only with `finish_reason` stop and `[DONE]`; an incomplete update leaves the published entry byte-identical and exits non-zero.
- `tests/e2e/cache_contract_test.go:31-88` — across HTTP 400 / chat / responses / malformed / agent diagnostics, the external payload (`AUDIT_PRIVATE_PAYLOAD_71`, ANSI escape) never reaches stdout, stderr, or the persisted `summary.json`/`events.jsonl`/`run.json`; later tests cover observation isolation and the auto-update lifecycle under a gated server (`tests/e2e/cache_contract_test.go:237-293`).
- `tests/e2e/hooks_contract_test.go:14-42` — auto mode is per repository: a `core.hooksPath` directory shared by two repos refuses auto install, and a hook file's auto argument never starts updates in a repo whose local git config doesn't enable them.
- `tests/e2e/observability_test.go:17-52` — output modes, run persistence, API-key redaction and the read-only CLI, against a loopback API executor reporting usage/cache tokens.
- `tests/e2e/rc_config_auto_test.go:20-53` — the `RC` auto-update path with both executor kinds: agent (fake binary) and api (loopback profile with `reasoning_effort`).
- `tests/e2e/rc_rwiki_symlink_test.go:14-40` — a symlinked (or non-directory) `.rwiki` is refused across CLI, workspace discovery and store access without reading external sentinel files.
- `tests/e2e/skills_contract_test.go:12-31` — uninstall removes only RepoWiki-installed files, keeping user-added files and ignoring traversing manifest names.
- `tests/e2e/workspace_contract_test.go:10-45` — `workspace add/remove` syncs the root project's modules/exclude policy.
- `tests/e2e/export_contract_test.go:9-31` — `export` prunes only its own previous output, even with `--force` into a foreign directory.

## Benchmarks

`tests/bench/bench_test.go:1-28, 31-95` — synthetic plain-directory project: N Go files (60 lines, 50 packages) and M ~3.2 KB entries whose bodies cite three files each, built through `project.Discover`, `p.Init` and `engine.OpenProject` plus `e.Submit`; sizes are 1,000 files/100 entries and 5,000/1,000 (`tests/bench/bench_test.go:105`). Benchmarks:

- `BenchmarkLoadIndex` — cold parse of every entry file + BM25 index build, per process (`tests/bench/bench_test.go:107-123`);
- `BenchmarkSearch` — one ranked query on a loaded index including hit freshness; `BenchmarkColdSearch` — open + load + index + rank + freshness (`tests/bench/bench_test.go:125-165`);
- `BenchmarkStatus` — freshness of every entry from a cold engine; `BenchmarkPlan` — module discovery and task planning over the file tree (`tests/bench/bench_test.go:167-203`);
- `BenchmarkIgnoreWalk` — tree walk through the universal ignore policy (root + nested `.gitignore`, `.rwikiignore`, negations); `BenchmarkKnowledgeSize` — on-disk KiB of `.rwiki/knowledge/` (`tests/bench/bench_test.go:205-255`).

Run with the command in the file header: `go test -run '^$' -bench . -benchmem ./tests/bench/` (`tests/bench/bench_test.go:5`).

## Running the suite and reading the numbers

- E2E: `go test ./tests/e2e/` — `TestMain` builds the binary once; tests needing git skip without it; hook-script, SIGKILL and symlink tests skip on Windows (`tests/e2e/e2e_test.go:528`, `tests/e2e/e2e_test.go:658`, `tests/e2e/e2e_test.go:676-681`). The only network in the suite is `httptest` loopback servers in the cache/SSE/observability/rc-config tests.
- Numbers are recorded in `docs/BENCHMARKS.md`: the environment for every figure is stated up front (M1 Pro, Go, `CGO_ENABLED=0`, date — Linux/Windows unverified) (`docs/BENCHMARKS.md:1-10`); the engine table with per-benchmark meanings and both sizes is `docs/BENCHMARKS.md:14-28`, plus allocation notes for `ColdSearch` and the explicit warning that file-heavy benchmarks vary up to ~2x between runs (`Status`: 305–673 ms at 1,000 entries) — compare orders of magnitude, not digits (`docs/BENCHMARKS.md:40-45`); CLI end-to-end times on the same project follow (`docs/BENCHMARKS.md:65-86`). Reproduction commands, including `-benchtime` and pprof variants, are in "Reproducing" (`docs/BENCHMARKS.md:256-275`).

## Related Pages

- [System Architecture & Design Decisions](architecture)

<details>
<summary>Cited Source Files (42)</summary>

- [`tests/e2e/e2e_test.go:1-64`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L1-L64)
- [`tests/e2e/e2e_test.go:23-44`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L23-L44)
- [`tests/e2e/e2e_test.go:46-74`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L46-L74)
- [`tests/e2e/e2e_test.go:84-101`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L84-L101)
- [`tests/e2e/e2e_test.go:104-113`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L104-L113)
- [`tests/e2e/e2e_test.go:115-223`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L115-L223)
- [`tests/e2e/e2e_test.go:297-373`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L297-L373)
- [`tests/e2e/e2e_test.go:375-420`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L375-L420)
- [`tests/e2e/e2e_test.go:422-460`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L422-L460)
- [`tests/e2e/e2e_test.go:462-492`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L462-L492)
- [`tests/e2e/e2e_test.go:621-653`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L621-L653)
- [`tests/e2e/e2e_test.go:655-697`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L655-L697)
- [`tests/e2e/e2e_test.go:699-765`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L699-L765)
- [`tests/e2e/e2e_test.go:767-847`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L767-L847)
- [`tests/e2e/e2e_test.go:849-891`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L849-L891)
- [`tests/e2e/e2e_test.go:893-934`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L893-L934)
- [`tests/e2e/e2e_test.go:936-950`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L936-L950)
- [`tests/e2e/cli_contract_test.go:1-53`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/cli_contract_test.go#L1-L53)
- [`tests/e2e/sse_publication_test.go:16-83`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/sse_publication_test.go#L16-L83)
- [`tests/e2e/cache_contract_test.go:31-88`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/cache_contract_test.go#L31-L88)
- [`tests/e2e/cache_contract_test.go:237-293`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/cache_contract_test.go#L237-L293)
- [`tests/e2e/hooks_contract_test.go:14-42`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/hooks_contract_test.go#L14-L42)
- [`tests/e2e/observability_test.go:17-52`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/observability_test.go#L17-L52)
- [`tests/e2e/rc_config_auto_test.go:20-53`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/rc_config_auto_test.go#L20-L53)
- [`tests/e2e/rc_rwiki_symlink_test.go:14-40`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/rc_rwiki_symlink_test.go#L14-L40)
- [`tests/e2e/skills_contract_test.go:12-31`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/skills_contract_test.go#L12-L31)
- [`tests/e2e/workspace_contract_test.go:10-45`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/workspace_contract_test.go#L10-L45)
- [`tests/e2e/export_contract_test.go:9-31`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/export_contract_test.go#L9-L31)
- [`tests/bench/bench_test.go:105`](https://github.com/edynasty/RepoWiki/blob/main/tests/bench/bench_test.go#L105)
- [`tests/bench/bench_test.go:107-123`](https://github.com/edynasty/RepoWiki/blob/main/tests/bench/bench_test.go#L107-L123)
- [`tests/bench/bench_test.go:125-165`](https://github.com/edynasty/RepoWiki/blob/main/tests/bench/bench_test.go#L125-L165)
- [`tests/bench/bench_test.go:167-203`](https://github.com/edynasty/RepoWiki/blob/main/tests/bench/bench_test.go#L167-L203)
- [`tests/bench/bench_test.go:205-255`](https://github.com/edynasty/RepoWiki/blob/main/tests/bench/bench_test.go#L205-L255)
- [`tests/bench/bench_test.go:5`](https://github.com/edynasty/RepoWiki/blob/main/tests/bench/bench_test.go#L5)
- [`tests/e2e/e2e_test.go:528`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L528)
- [`tests/e2e/e2e_test.go:658`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L658)
- [`tests/e2e/e2e_test.go:676-681`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L676-L681)
- [`docs/BENCHMARKS.md:1-10`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L1-L10)
- [`docs/BENCHMARKS.md:14-28`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L14-L28)
- [`docs/BENCHMARKS.md:40-45`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L40-L45)
- [`docs/BENCHMARKS.md:65-86`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L65-L86)
- [`docs/BENCHMARKS.md:256-275`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L256-L275)

</details>
