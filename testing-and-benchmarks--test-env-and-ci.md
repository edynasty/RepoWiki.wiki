# Test Environment and CI Pipeline

> Documents the internal/testenv isolation helpers, the GitHub Actions CI and release workflows under .github/workflows/, and the offline test-layer architecture and known gaps from docs/TEST_STRATEGY.md. Read before writing tests that touch git or RepoWiki state, editing CI jobs, or interpreting platform verification coverage.

## Package internal/testenv

`internal/testenv` builds throwaway git or plain directories, redirects
RepoWiki user state to a temporary home, and opens an `engine.Engine` for tests
([`internal/testenv/testenv.go:1-29`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L1-L29)). It has six exported helpers, all taking
`testing.TB` and calling `t.Helper()`:

| Helper | Behavior | Source |
|---|---|---|
| `Isolate(t)` | Allocates `t.TempDir()`, sets `RWIKI_HOME` to it, sets `RWIKI_CONFIG` to `<home>/config.yaml`, sets `GIT_CONFIG_GLOBAL` to `os.DevNull`, clears `RWIKI_LLM_BASE_URL`, `RWIKI_LLM_MODEL`, `RWIKI_LLM_API_KEY`, `RWIKI_LLM_PROTOCOL`, `RWIKI_LLM_REASONING_EFFORT`, and `RWIKI_EXECUTOR` to `""`, and returns `home`. | [`internal/testenv/testenv.go:17-29`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L17-L29) |
| `Write(t, dir, files)` | Converts slash-separated keys with `filepath.FromSlash`, creates parent directories with mode `0o755`, and writes file contents with mode `0o644`. | [`internal/testenv/testenv.go:31-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L31-L43) |
| `Git(t, dir, args...)` | Runs `git` in `dir` with `GIT_CONFIG_GLOBAL` and `GIT_CONFIG_SYSTEM` set to `os.DevNull` and author/committer identity fixed to `test <test@example.com>`; fails via `t.Fatalf` with combined output on error and returns trimmed stdout. | [`internal/testenv/testenv.go:45-57`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L45-L57) |
| `GitProject(t, files)` | Skips via `t.Skip("git not available")` if `git` is missing from `PATH`, resolves symlinks on `t.TempDir()` via `filepath.EvalSymlinks` when successful, runs `git init -q -b main`, writes `files`, stages with `git add -A`, and commits `"initial"`. | [`internal/testenv/testenv.go:59-74`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L59-L74) |
| `PlainProject(t, files)` | Creates a symlink-resolved `t.TempDir()` and calls `Write`, with no version control. | [`internal/testenv/testenv.go:76-85`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L76-L85) |
| `Open(t, dir)` | Calls `project.Discover(context.Background(), dir)`, initializes via `p.Init(project.InitOptions{})` if `!p.Initialized`, opens with `engine.OpenProject(p)`, and registers `t.Cleanup(func() { e.Close() })`. | [`internal/testenv/testenv.go:87-106`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L87-L106) |

## Isolation Boundaries and Pitfalls

- `Isolate` does not clear `HOME`, `XDG_CONFIG_HOME`, or `GIT_CONFIG_SYSTEM`,
  and does not export `GIT_AUTHOR_*` or `GIT_COMMITTER_*` into the test process
  ([`internal/testenv/testenv.go:17-29`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L17-L29)). Those git variables are appended only
  by `Git` on each subprocess invocation ([`internal/testenv/testenv.go:45-57`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L45-L57)).
  Tests that spawn `git` or the `rwiki` binary directly must set any extra
  isolation themselves (see `testing-and-benchmarks` for the E2E harness).
- `Open` does not call `Isolate`, so tests that need an isolated `RWIKI_HOME`
  and `RWIKI_CONFIG` must call `Isolate(t)` beforehand
  ([`internal/testenv/testenv.go:87-106`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L87-L106)).
- `GitProject` skips when `git` is absent rather than failing
  ([`internal/testenv/testenv.go:59-74`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L59-L74)).
- `GitProject` and `PlainProject` resolve symlinks on `t.TempDir()` so path
  confinement checks compare canonical paths
  ([`internal/testenv/testenv.go:59-85`](https://github.com/edynasty/RepoWiki/blob/main/internal/testenv/testenv.go#L59-L85)).

## CI and Release Workflows

```mermaid
flowchart LR
  Push["push / pull_request"] --> Test["test (ubuntu, macos, windows)"]
  Push --> Cross["cross-compile (ubuntu-latest)"]
  Test --> Core["gofmt, go vet, go build, go test"]
  Core --> Race["go test -race (non-Windows)"]
  Core --> Smoke["benchtime 1x ./tests/bench/ (Linux)"]
  Cross --> Bins["dist-cross/rwiki_<os>_<arch>[.exe] (6 targets)"]
  Tag["push tags v*"] --> Rel["release.yml: goreleaser v2"]
```

`.github/workflows/ci.yml` runs on every `push` and `pull_request` with
`permissions: contents: read` ([`.github/workflows/ci.yml:1-20`](https://github.com/edynasty/RepoWiki/blob/main/.github/workflows/ci.yml#L1-L20)). It defines two
independent jobs:

- **`test` matrix** (`fail-fast: false`, `defaults.run.shell: bash`) across
  `ubuntu-latest`, `macos-latest`, and `windows-latest`
  ([`.github/workflows/ci.yml:1-20`](https://github.com/edynasty/RepoWiki/blob/main/.github/workflows/ci.yml#L1-L20)). Each runner checks out with
  `actions/checkout@v4`, installs Go via `actions/setup-go@v5` with
  `go-version-file: go.mod` and `cache: true`, and runs:
  1. `gofmt -l .` (exits 1 and prints offending files if non-empty).
  2. `go vet ./...`.
  3. `go build ./...`.
  4. `go test ./...`.
  5. `go test -race ./...` when `runner.os != 'Windows'`.
  6. `go test -run '^$' -bench . -benchtime 1x ./tests/bench/` when
     `runner.os == 'Linux'` ([`.github/workflows/ci.yml:22-53`](https://github.com/edynasty/RepoWiki/blob/main/.github/workflows/ci.yml#L22-L53)).
- **`cross-compile`** on `ubuntu-latest` uses the same checkout and Go setup
  actions, then builds `./cmd/rwiki` with `CGO_ENABLED=0` and
  `-trimpath -buildvcs=false` for six targets (`linux/amd64`, `linux/arm64`,
  `darwin/amd64`, `darwin/arm64`, `windows/amd64`, `windows/arm64`), writing
  `dist-cross/rwiki_<goos>_<goarch>` (plus `.exe` on Windows) without
  uploading artifacts ([`.github/workflows/ci.yml:55-78`](https://github.com/edynasty/RepoWiki/blob/main/.github/workflows/ci.yml#L55-L78)).

The sibling workflow `.github/workflows/release.yml` triggers only on pushed
`v*` tags with `permissions: contents: write`. Its `goreleaser` job on
`ubuntu-latest` checks out full history (`fetch-depth: 0`), sets up Go from
`go.mod`, and runs `goreleaser/goreleaser-action@v6` (`version: '~> v2'`,
`args: release --clean`) with `GITHUB_TOKEN`; a commented placeholder notes
optional `HOMEBREW_TAP_GITHUB_TOKEN` support ([`.github/workflows/release.yml:1-34`](https://github.com/edynasty/RepoWiki/blob/main/.github/workflows/release.yml#L1-L34)).

## Offline Test-Layer Architecture

`docs/TEST_STRATEGY.md` defines three core principles: assert only observable
behavior (CLI output, exit codes, files, freshness states, model/agent inputs),
never hit the network or a real model, and keep offline, fake-model, and
real-model results separate ([`docs/TEST_STRATEGY.md:7-22`](https://github.com/edynasty/RepoWiki/blob/main/docs/TEST_STRATEGY.md#L7-L22)). All layers below
run under `go test ./...` (280 top-level `Test`, `Fuzz`, and `Benchmark`
functions at the time `docs/TEST_STRATEGY.md` was written)
([`docs/TEST_STRATEGY.md:24-40`](https://github.com/edynasty/RepoWiki/blob/main/docs/TEST_STRATEGY.md#L24-L40)):

- **Unit**: per-package `*_test.go` contracts covering path confinement and
  ignore-policy precedence, executor profiles and budget layering, immediate
  ignore-rule invalidation, entry parsing/validation, evidence anchoring and
  drift, BM25F indexing, atomic store/locking, planning, git plumbing, hooks,
  skills, export, secrets, project discovery, and engine operations.
- **Model client (`httptest` wire tests)**: local HTTP fakes for both
  `openai-chat` (`/chat/completions`) and `openai-responses` (`/responses`)
  multi-turn tool loops, reasoning preservation, truncation rejection, retries,
  metering modes, compaction, and budget checks.
- **Generation (fake agent CLIs)**: end-to-end runs against scripted stand-ins
  for Codex/OMP command construction, JSONL usage parsing, subprocess env
  stripping (`RWIKI_LLM_*` and `api_key_env`), single-round repair, concurrent
  source-edit rejection, resume, and process-group kill on timeout/cancel.
- **CLI end to end**: drives the built `rwiki` binary over lifecycle, error
  contracts, `explain-path`, named executor profiles, plain and git repos,
  hooks authority, resume, security boundaries, skills, workspaces, and doctor.
- **Concurrency**: multi-process store publishing, whole-entry concurrent
  readers, single active generation run, and human-edit-wins checks under
  `-race` in CI.
- **Crash recovery**: committed vs. uncommitted vs. corrupt transaction records,
  atomic single-file writes, and stale lock release.
- **Property / fuzz**: `FuzzClean`, `FuzzCompileGlob`, `FuzzParseRender`, and
  `FuzzAnchorSurvivesInsertions`. Seed corpora run in every `go test`; fuzzing
  found a `\r\r\n` round-trip defect fixed in `knowledge.Parse` and retained
  under `internal/knowledge/testdata/fuzz/` ([`docs/TEST_STRATEGY.md:42-66`](https://github.com/edynasty/RepoWiki/blob/main/docs/TEST_STRATEGY.md#L42-L66)).
- **Security regressions**: rejects symlink escapes, `..`/absolute paths,
  excluded/secret files, hard-limit negation attempts, pasted secrets, and
  traversing entry IDs with stable reason codes.
- **Benchmarks**: engine micro-benchmarks (`tests/bench/`), ignore-engine
  explain benchmark, and offline suites under `benchmarks/`.

`docs/TEST_STRATEGY.md` also documents offline validation of the
`benchmarks/agent-ab` harness with stand-in agent CLIs; real-model runs live in
`docs/EVALUATION.md` and require owner authorization
([`docs/TEST_STRATEGY.md:68-78`](https://github.com/edynasty/RepoWiki/blob/main/docs/TEST_STRATEGY.md#L68-L78)). See `testing-and-benchmarks` for E2E harness
mechanics, benchmark suite details, and local `go test` / `-fuzz` commands.

## Known Gaps

Explicitly listed as unverified or partial in [`docs/TEST_STRATEGY.md:80-98`](https://github.com/edynasty/RepoWiki/blob/main/docs/TEST_STRATEGY.md#L80-L98):

- **`internal/workspace`** has no package-level unit tests; coverage comes only
  from CLI E2E tests (`TestWorkspace`, `TestWorkspaceMembershipSyncsRootPolicy`)
  (see `skills-workspace-export/multi-repo-workspaces`).
- **Windows runtime**: `flock_windows.go`, `proc_windows.go`, and
  `detach_windows.go` are compiled by `cross-compile`, but the Windows CI job
  had not run yet because the repository had not been pushed; marked
  **UNVERIFIED** until the first CI run.
- **External executors**: the RC described in `docs/TEST_STRATEGY.md` uses
  scripted stand-ins; historical OMP and Codex observations apply only to
  their recorded commits (Codex initial creation was rejected, and other
  presets were not run live).
- **Direct API providers**: both protocols have local HTTP wire tests and
  historical live runs, but that RC was not re-run against a live provider.
- **Large-repo hook timing**: the "hooks exit in milliseconds" property is
  measured only on small test repositories.

## Related Pages

- [Testing Strategy & Benchmarks](testing-and-benchmarks)
- [Multi-Repository Workspaces](skills-workspace-export--multi-repo-workspaces)
