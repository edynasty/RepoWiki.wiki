# Testing Strategy & Benchmarks

> The layered test plan (per-package unit/contract tests, tests/e2e binary contracts, tests/bench engine benchmarks) plus the offline measurement suites in benchmarks/ (agent A/B, retrieval, anchoring, sqlite) and how to run and interpret them; real-model results live in docs/EVALUATION.md. Read before adding tests, changing the e2e harness, or citing performance numbers.

**Kind:** `testing` · **Entry ID:** `testing-and-benchmarks` · **Tags:** `testing` `benchmarks` `e2e` `fuzz` `retrieval` `agent-ab` `evaluation`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Layout

The plan is documented in `docs/TEST_STRATEGY.md`: tests only assert observable
behaviour (CLI output, exit codes, files on disk, freshness states, what a
model or agent receives); no test reaches the network or a real model — model
calls are replayed by a local `httptest` server speaking both OpenAI
`/chat/completions` and `/responses` wire formats, and coding agents are played
by script fakes. Every test builds its own temp project, home, and git config
via `internal/testenv`, so no test reads the developer's `~/.gitconfig`,
installed skills, or hooks.

Layers:

- **Unit / contract** — one `*_test.go` per package under `internal/`
  (e.g. `internal/store/store_boundary_test.go`, `auditor_contract_test.go`,
  `internal/fsx/ignore_test.go`, `internal/llm/client_test.go`). Concurrency
  (`internal/store/multiproc_test.go`) and crash recovery
  (`internal/store/store_test.go`, `internal/atomicfs`, `internal/flock`) are
  package-level too; run under `-race` in CI.
- **E2E contracts** — `tests/e2e/`: `e2e_test.go`, `cli_contract_test.go`,
  `sse_publication_test.go`, `hooks_contract_test.go`, `export_contract_test.go`,
  `skills_contract_test.go`, `workspace_contract_test.go`, `cache_contract_test.go`,
  `observability_test.go`, `rc_rwiki_symlink_test.go`, `rc_config_auto_test.go`.
- **Benchmarks** — `tests/bench/bench_test.go` plus the offline suites under
  `benchmarks/` (agent-ab, retrieval, anchoring, sqlite).

## E2E contracts

`tests/e2e` drives the real `rwiki` binary as separate processes with real git
repositories and an isolated RepoWiki home; `TestMain` builds the binary once
(`tests/e2e/e2e_test.go:23-44`), and the test binary itself doubles as a fake
agent executor: `fakeAgent` answers a task prompt with an entry citing lines
1–3 of the first "Read first" file, with `slow:<id>` and
`unsafe-diagnostic` modes (`tests/e2e/e2e_test.go:51-74`). Isolation is done
by rewriting the environment — `RWIKI_HOME`, `HOME`/`XDG_CONFIG_HOME`,
`GIT_CONFIG_GLOBAL=dev/null`, and blanked `RWIKI_LLM_*` vars
(`tests/e2e/e2e_test.go:84-101`).

Contracts covered: quick-start lifecycle (init → plan → generate →
overview/search/read/sources/verify → status, asserting JSON shapes and
published counts in `TestQuickStartLifecycle`,
`tests/e2e/e2e_test.go:297-343`), the error contract (JSON errors, exit
codes, root discovery), plain non-git directories, git lifecycle (branch
switches, amend/rebase via `post-rewrite`, renames, linked worktrees),
hooks path policy, interrupted-generate resume, concurrent readers seeing
whole entries, security boundaries (symlinks out of the project, `..` and
absolute paths, secret/excluded files as sources or citations), skills
lifecycle, workspaces, and doctor. Symlink and config-auto RC behaviour is
in the `rc_*` files; SSE streaming publication in `sse_publication_test.go`.

## Benchmarks

```mermaid
flowchart TD
  U["internal/*/*_test.go unit & contract tests"] --> G["go test ./... / CI (3 OSes + -race)"]
  E["tests/e2e: real rwiki binary, real git, fake agent"] --> G
  B["tests/bench engine micro-benchmarks"] -->|go test -bench| D["docs/BENCHMARKS.md numbers & decisions"]
  AB["benchmarks/agent-ab (needs real model quota)"] --> EV["docs/EVALUATION.md runs & costs"]
  R["benchmarks/retrieval, anchoring, sqlite (offline)"] --> D
```

- **Engine micro-benchmarks** (`tests/bench/bench_test.go`): build a synthetic
  project — plain directories with 60-line Go files in 50 packages, entries
  of ~3.2 KB citing three files — at 1,000 files/100 entries and 5,000
  files/1,000 entries (`tests/bench/bench_test.go:31-95`), then measure
  `LoadIndex`, `Search`, `ColdSearch`, `Status`, `Plan`, `KnowledgeSize`, and
  `BenchmarkIgnoreWalk` (`tests/bench/bench_test.go:105-153`). Run with
  `go test -run '^$' -bench . -benchmem -benchtime 3x ./tests/bench/`.
- **Agent A/B** (`benchmarks/agent-ab/`): per task, whether a coding agent
  does better with RepoWiki knowledge. Two conditions differ only in setup:
  A removes `.rwiki/` before the fixture's initial commit, shadows `rwiki`
  off `PATH`, installs no skill; B keeps `.rwiki/`, puts the CLI on `PATH`
  and installs the skill. Prompts are byte-identical and never mention
  RepoWiki — discovery is part of B (`benchmarks/agent-ab/README.md:1-30`).
  Isolation replaces `HOME`, `RWIKI_HOME`, `PATH` etc. per run; 10 YAML task
  files under `benchmarks/agent-ab/tasks/` grade deterministically
  (regex mentions, forbidden mentions, cited files, clean work tree for
  questions, check command for changes)
  (`benchmarks/agent-ab/README.md:94-139`). The harness itself is tested
  offline: `go test -race ./benchmarks/agent-ab/...` drives the pipeline
  with stand-in agents; a real run refuses to start without `--yes-spend`
  plus a `--max-runs` that covers the matrix, so it spends model quota only
  when explicitly authorised.
- **Retrieval quality** (`benchmarks/retrieval/`): 48 hand-labelled queries
  (identifiers, agent-worded tasks, Chinese) over RepoWiki's own knowledge
  base, comparing `rwiki search` (BM25F) against embedding models and hybrids
  via `eval.py`; results in `results.json`, interpretation in
  `docs/BENCHMARKS.md` §4.
- **Anchoring / staleness** (`benchmarks/anchoring/main.go:1-63`): replays a
  real repository's git history — reads only — sampling line-range citations
  at a base commit and checking them against later commits that modified the
  file, comparing three policies (`file` hash, `lines` exact, `anchor`
  RepoWiki's block-may-have-moved) against git's own line diff. Reports
  `relocated` (anchor found the block elsewhere) and `anchorFalseStale`
  (git touched the block, anchor did not). Run:
  `go run ./benchmarks/anchoring -repo /path/to/repo [-depth 500] [-n 150]`.
- **SQLite comparison** (`benchmarks/sqlite/`): a driver experiment that is
  reference point, not a product benchmark — three standalone Go modules
  (mattn, modernc, ncruces) each create 5,000 FTS5 documents and run 200
  two-term BM25 queries (`benchmarks/sqlite/README.md:1-15`). It backs the
  decision to keep knowledge as plain files with a per-process in-memory
  BM25F index (docs/adr/0002, 0003).

## Evaluation with real models

`docs/EVALUATION.md` is the only place real-model results live, kept strictly
separate from offline tests and benchmark numbers: dogfooding rounds where
agents maintained RepoWiki's own knowledge, live Direct API runs
(`openai-chat`, `openai-responses`), external agent CLI runs (omp, Codex),
and a controlled 10-task A/B with frozen grading records. It states its
ground rules up front: nothing is fabricated or extrapolated, frozen
historical records are preserved untouched, supplemental re-grading is
reported separately, and reference cost estimates (cache-split fitted,
conservative, uniform zero-cache) are kept distinct from unverified actual
billing. Historical runs cite the frozen commit they used; the current RC is
flagged where it is **not** validated.

## How a doc author runs and interprets

```bash
gofmt -l .                      # must print nothing
go vet ./...
go test ./...                   # all unit/e2e/contract layers, ~1–2 minutes
go test -race ./...             # concurrency layers; not on Windows
go test -run '^$' -bench . -benchtime 3x ./tests/bench/
go test -run '^$' -fuzz FuzzParseRender -fuzztime 60s ./internal/knowledge/   # manual fuzz
go test -race ./benchmarks/agent-ab/...        # offline harness check, no quota
go run ./benchmarks/agent-ab --dry-run --max-runs 20 --model <id>  # plan a study
```

Interpretation rules: file-heavy benchmarks vary up to ~2× between runs
(`openat`-dominated), so compare orders of magnitude, not digits; repeated
numbers in `docs/BENCHMARKS.md` record the environment (Apple M1 Pro, Go
version, date) and the decision each supports — e.g. the tokenizer fast-path
came from `LoadIndex` profiling, and the no-embeddings conclusion came from
the retrieval table where `bm25:translated` (the skill rule of translating
foreign-language queries) beat every embedding model measured. For the agent
A/B study, pick a fixture commit on which `rwiki verify --strict` reports all
entries fresh, run B-only claims cautiously (B failing a read-only task can
mean the agent edited the tree), and remember results under
`benchmarks/agent-ab/results/` are git-ignored and never committed.

## Related Pages

- [System Architecture & Design Decisions](architecture)

<details>
<summary>Cited Source Files (18)</summary>

- [`docs/TEST_STRATEGY.md`](https://github.com/edynasty/RepoWiki/blob/main/docs/TEST_STRATEGY.md)
- [`docs/BENCHMARKS.md`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md)
- [`docs/EVALUATION.md`](https://github.com/edynasty/RepoWiki/blob/main/docs/EVALUATION.md)
- [`tests/e2e/e2e_test.go:23-44`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L23-L44)
- [`internal/store/store_boundary_test.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store_boundary_test.go)
- [`internal/fsx/ignore_test.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/ignore_test.go)
- [`internal/llm/client_test.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/llm/client_test.go)
- [`internal/store/multiproc_test.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/multiproc_test.go)
- [`internal/store/store_test.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store_test.go)
- [`tests/e2e/e2e_test.go:51-74`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L51-L74)
- [`tests/e2e/e2e_test.go:84-101`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L84-L101)
- [`tests/e2e/e2e_test.go:297-343`](https://github.com/edynasty/RepoWiki/blob/main/tests/e2e/e2e_test.go#L297-L343)
- [`tests/bench/bench_test.go:31-95`](https://github.com/edynasty/RepoWiki/blob/main/tests/bench/bench_test.go#L31-L95)
- [`tests/bench/bench_test.go:105-153`](https://github.com/edynasty/RepoWiki/blob/main/tests/bench/bench_test.go#L105-L153)
- [`benchmarks/agent-ab/README.md:1-30`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L1-L30)
- [`benchmarks/agent-ab/README.md:94-139`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L94-L139)
- [`benchmarks/anchoring/main.go:1-63`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L1-L63)
- [`benchmarks/sqlite/README.md:1-15`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/README.md#L1-L15)

</details>
