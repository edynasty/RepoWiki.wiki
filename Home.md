# RepoWiki Overview & Quick Start

> RepoWiki is a local-first, agent-native repository knowledge engine: one static Go binary (rwiki, module github.com/edynasty/RepoWiki) that stores typed, evidence-linked Markdown knowledge entries in .rwiki/knowledge/, serves them to coding agents via a CLI and one Agent Skill with progressive loading and content-hash freshness. Read this first to install it, run the quick start, and understand the repository layout.

## What RepoWiki is

RepoWiki solves a specific agent problem: coding agents start every session from zero, re-read the same files, and cannot share or reuse what an earlier session or a different agent (Codex, Claude Code, OMP, Cursor, CI) learned ([`docs/PRODUCT_VISION.md:8-28`](https://github.com/edynasty/RepoWiki/blob/main/docs/PRODUCT_VISION.md#L8-L28)). Its answer is a small local tool that keeps **typed, evidence-linked knowledge next to the code** and serves it in small, verified pieces.

Implementation-wise it is a single static Go binary `rwiki` with no runtime dependencies: no database server, no vector store, no daemon, no MCP server ([`README.md:15-31`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L15-L31)). The module is `github.com/edynasty/RepoWiki`, Go 1.25.0, with only three external requirements: `go.yaml.in/yaml/v3`, `golang.org/x/sys`, and `github.com/bmatcuk/doublestar/v4` (pure-Go glob matching for the ignore engine; [`go.mod:1-10`](https://github.com/edynasty/RepoWiki/blob/main/go.mod#L1-L10)). No telemetry or network access except to a model endpoint or agent CLI the user explicitly configures ([`README.md:190-219`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L190-L219)). Apache-2.0 licensed; first public release v0.1.0 ([`CHANGELOG.md:53-71`](https://github.com/edynasty/RepoWiki/blob/main/CHANGELOG.md#L53-L71)), current release v0.3.0 in README ([`README.md:222-245`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L222-L245)), with v0.3.1 fixes recorded in the changelog ([`CHANGELOG.md:10-34`](https://github.com/edynasty/RepoWiki/blob/main/CHANGELOG.md#L10-L34)).

## The core loop

Three mechanisms make the knowledge reusable and trustworthy:

- **Typed, evidence-linked entries.** Knowledge lives as Markdown files with a YAML header under `.rwiki/knowledge/<id>.md`. Kinds: `overview`, `architecture`, `module`, `interface`, `workflow`, `invariant`, `decision`, `testing`, `troubleshooting`, `lesson`; each entry declares a **basis** (`source`, `documented`, `confirmed`, `inferred`) and citations of the files it rests on ([`README.md:33-47`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L33-L47), `docs/KNOWLEDGE_MODEL.md`).
- **Freshness via content hashes.** Every cited file/line block is hashed at publication; each query compares hashes against the working tree (uncommitted edits included) and reports the entry `fresh`, `stale`, or `unknown` — with no hook, daemon, or index needing to be current. Moved citation blocks are relocated, not flagged stale ([`README.md:42-47`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L42-L47), [`CHANGELOG.md:62-68`](https://github.com/edynasty/RepoWiki/blob/main/CHANGELOG.md#L62-L68)).
- **Progressive loading.** Agents load in budgeted steps: `overview` (L1 catalog) → `search` (ranked, with `--path`) → `read <id>#<section>` (L3) → `sources <id>` (L4 cited evidence), using an in-memory BM25F index built per process — no embeddings, SQLite, or background service ([`README.md:48-51`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L48-L51), [`CHANGELOG.md:69-71`](https://github.com/edynasty/RepoWiki/blob/main/CHANGELOG.md#L69-L71)).

Generation is decoupled from the engine: a deterministic planner (`internal/plan`) discovers modules and emits tasks for missing/stale knowledge, then an executor produces entries and `rwiki submit` publishes them atomically. All three executor modes share the same contract: an interactive Skill (zero model config), Agent CLI profiles (`codex`, `omp`, `claude`, custom), or Direct API profiles (`openai-chat` / `openai-responses`, vendor-decoupled; [`README.md:52-60`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L52-L60), [`IMPLEMENTATION_PLAN.md:39-51`](https://github.com/edynasty/RepoWiki/blob/main/IMPLEMENTATION_PLAN.md#L39-L51)).

```mermaid
flowchart LR
  agent["Coding agent (any vendor)"] -->|skill: rwiki plan / submit| cli["rwiki CLI"]
  hooks["git hooks (lazy journal)"] -->|record changes only| cli
  cli --> engine["knowledge engine: plan, validate, stamp evidence, BM25F search, freshness, atomic publish"]
  engine <--> kb[".rwiki/knowledge/*.md (Markdown + YAML, committed with code)"]
```

## Install

From source (Go 1.25+, no C toolchain): `git clone https://github.com/edynasty/RepoWiki && cd RepoWiki && go install ./cmd/rwiki`; or a tagged release without cloning: `go install github.com/edynasty/RepoWiki/cmd/rwiki@v0.3.0`. Prebuilt amd64/arm64 binaries for Linux, macOS, Windows exist on GitHub Releases. Then install the skill once per machine and sanity-check: `rwiki skills install` (writes to `~/.agents/skills`, `~/.claude/skills`, …) and `rwiki doctor` ([`README.md:77-99`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L77-L99)).

## Repository layout

- `cmd/rwiki/` — the CLI entry point; commands live in `internal/cli` ([`README.md:77-99`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L77-L99), [`CHANGELOG.md:59-77`](https://github.com/edynasty/RepoWiki/blob/main/CHANGELOG.md#L59-L77)).
- `internal/` — all engine modules: `knowledge` (entry parse/validate/render), `evidence` (hash stamping, freshness), `store`/`atomicfs`/`flock` (atomic multi-entry publication, crash recovery, locking), `plan` (deterministic planner), `generate`/`llm` (executor loop), `fsx` (Universal Ignore Policy Engine), `hooks`, `workspace`, `skillinstall`, `export`, `observe` ([`IMPLEMENTATION_PLAN.md:39-51`](https://github.com/edynasty/RepoWiki/blob/main/IMPLEMENTATION_PLAN.md#L39-L51)).
- `docs/` — `PRODUCT_VISION.md` (the why: principles, users, non-goals), `KNOWLEDGE_MODEL.md`, `ARCHITECTURE.md`, `CLI.md`, `SECURITY_MODEL.md`, ADRs 0001–0010 in `docs/adr/` ([`README.md:252-270`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L252-L270)).
- `skills/rwiki/` — the one Agent Skill (`SKILL.md` plus references), embedded into the binary via `skills/embed.go` and installed by `rwiki skills install` ([`IMPLEMENTATION_PLAN.md:52-57`](https://github.com/edynasty/RepoWiki/blob/main/IMPLEMENTATION_PLAN.md#L52-L57)).
- `benchmarks/` — storage experiments comparing SQLite/FTS5 drivers in `benchmarks/sqlite/` and retrieval quality (BM25F vs. embeddings) in `benchmarks/retrieval/` ([`docs/BENCHMARKS.md:88-135`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L88-L135)), git-history citation anchoring replay in `benchmarks/anchoring/` ([`docs/BENCHMARKS.md:184-210`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L184-L210)), and the isolated agent A/B harness in `benchmarks/agent-ab/` ([`benchmarks/agent-ab/README.md:1-46`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L1-L46)).
- `tests/e2e/` + `tests/bench/` — offline CLI contract, git lifecycle, crash-recovery, and performance tests ([`IMPLEMENTATION_PLAN.md:52-76`](https://github.com/edynasty/RepoWiki/blob/main/IMPLEMENTATION_PLAN.md#L52-L76)).

## Quick start

```bash
cd your-project
rwiki init                # creates .rwiki/ (config + knowledge/)
rwiki plan                # what knowledge this project needs
rwiki generate --executor <profile>   # or have your agent run it via the skill (Mode A)
rwiki overview            # L1: summary + catalog
rwiki search "how does publishing survive a crash"
rwiki read modules/store#publication
rwiki sources modules/store --show
rwiki status              # fresh / stale / drifted, incl. uncommitted edits
```

Then **commit `.rwiki/config.yaml` and `.rwiki/knowledge/` with the code**: they are reviewable plain Markdown, shared by every teammate and agent, and since indexes are rebuilt in memory on every call there is no cache to commit or corrupt. Machine-local state (hook journal, run logs) lives under `$RWIKI_HOME` or `$XDG_STATE_HOME/rwiki`; `rwiki init --private` keeps `.rwiki/` out of git instead. Maintenance commands: `rwiki hooks install` (optional lazy journaling), `rwiki update` (refresh only stale entries; `--dry-run` needs no executor), `rwiki verify --strict` as a CI gate ([`README.md:101-185`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L101-L185), [`README.md:190-198`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L190-L198)).

## Agent A/B benchmark

`benchmarks/agent-ab/` is a Go harness that measures, per task, whether coding agents perform better with RepoWiki knowledge available ([`benchmarks/agent-ab/README.md:1-46`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L1-L46)). It evaluates 10 YAML tasks across 9 categories in `question` (read-only) and `change` modes ([`benchmarks/agent-ab/README.md:94-114`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L94-L114)), pairing two conditions under byte-identical prompts:

- **Condition A (control)** — `executeRun` removes `.rwiki/` before `commitFixture` creates a fresh one-commit git repo, shadows `rwiki` from `PATH` via `withoutRwiki`, and clears skill directories ([`benchmarks/agent-ab/execute.go:46-116`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/execute.go#L46-L116), [`benchmarks/agent-ab/run.go:358-422`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L358-L422)).
- **Condition B (treatment)** — retains `.rwiki/`, copies a `rwiki` binary (from `--rwiki-bin` or built from `git archive` via `ensureRwikiBinary` and `extractTar`) onto the run's `PATH`, and runs `rwiki skills install --agent <name>` inside an isolated `HOME`/`XDG_*_HOME` constructed by `buildRunEnv` ([`benchmarks/agent-ab/main.go:213-252`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/main.go#L213-L252), [`benchmarks/agent-ab/run.go:98-138`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L98-L138), [`benchmarks/agent-ab/run.go:424-462`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L424-L462), [`benchmarks/agent-ab/tar.go:24-97`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/tar.go#L24-L97)).

`main()` requires `--yes-spend` and a positive `--max-runs` cap covering the planned matrix before invoking agents, and offers `--dry-run` (`printPlannedRuns`) to inspect `argv` and isolated paths without executing anything ([`benchmarks/agent-ab/main.go:109-167`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/main.go#L109-L167), [`benchmarks/agent-ab/dryrun.go:11-87`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/dryrun.go#L11-L87)). `newAdapter` supports `omp` and `codex`, while `claude` and `opencode` use `stubAdapter` to fail explicitly until their CLI/JSON output schemas are verified ([`benchmarks/agent-ab/adapters.go:84-133`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/adapters.go#L84-L133)). After each cell runs (`runMatrix`), `gradeAnswer` enforces exit code `0`, clean `git status` for questions, regex/citation checks, and optional `check` commands; `writeRecord` and `writeSummary` write per-run JSON records (with `nil` preserved for unreported `usageRecord` metrics) and `summary.md` under git-ignored `benchmarks/agent-ab/results/` ([`benchmarks/agent-ab/execute.go:189-228`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/execute.go#L189-L228), [`benchmarks/agent-ab/execute.go:237-289`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/execute.go#L237-L289), [`benchmarks/agent-ab/grade.go:28-89`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/grade.go#L28-L89), [`benchmarks/agent-ab/run.go:640-698`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L640-L698), [`benchmarks/agent-ab/report.go:107-150`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/report.go#L107-L150), [benchmarks/agent-ab/.gitignore](benchmarks/agent-ab/.gitignore)). Offline verification runs without agent quota via `gofmt -l benchmarks/agent-ab`, `go vet ./benchmarks/agent-ab/...`, `go test -race ./benchmarks/agent-ab/...`, and `--dry-run` ([`benchmarks/agent-ab/README.md:116-139`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L116-L139), [`benchmarks/agent-ab/main_test.go:15-90`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/main_test.go#L15-L90), [`benchmarks/agent-ab/tar_test.go:48-80`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/tar_test.go#L48-L80)).

Task loading and validation live in [`benchmarks/agent-ab/tasks.go:14-160`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/tasks.go#L14-L160): `loadTasks` decodes `.yaml`/`.yml` files with `KnownFields(true)`, rejects duplicate IDs or empty directories, and calls `(*Task).validate`, which enforces path-safe IDs, membership in the 9 `Categories`, `mode` in `{question, change}` (default `question`), neutral prompts (rejecting `"RepoWiki"`, `".repowiki"`, and `"repowiki skill"` — note it does not check `".rwiki"`), valid regexes, `check` iff `mode == "change"`, and repo-relative `must_cite_files`.

## Citation anchoring replay

`benchmarks/anchoring/main.go` replays a git repository's history read-only (`-repo`, `-depth` default `2000` capped at half of first-parent history, `-n` default `200`, `-sizes` default `10,30,80`, `-horizons` default `1,5,20`, `-seed` default `1`, optional `-json`), filtering to 20 source extensions in `sourceExt` and accumulating `change`, `cell`, and `report` stats ([`benchmarks/anchoring/main.go:1-92`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L1-L92)). For each sampled citation range and k-th modifying commit, `gitTouched` runs `git diff -U0 --no-color --ignore-space-at-eol` to mark ranges with overlapping edits or strictly interior insertions ([`benchmarks/anchoring/main.go:172-201`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L172-L201)). `run` stamps the base slice via `evidence.Checker.Stamp`, records deleted files in `Missing`, times `evidence.Checker.Check` on the later version, and compares three policies (`file` via `fsx.HashBytes`, `lines`, and `anchor` via `SourceOK`/`SourceInPlace`/`SourceMoved`) to report `moved`, `relocated`, `anchorFalseStale`, `deleted`, and `checkNsPerCitation` ([`benchmarks/anchoring/main.go:322-400`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L322-L400)).

## Benchmark artifacts

The benchmark directories keep their harnesses, query sets and raw outputs beside the summary tables in docs/BENCHMARKS.md:

- **Retrieval evaluation.** [`benchmarks/retrieval/eval.py:1-37`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L1-L37) runs every query in queries.json against the binary's `search --json`, a translated BM25 variant for non-English queries, three sentence-transformers models (BAAI/bge-small-en-v1.5, sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2 and intfloat/multilingual-e5-small), and reciprocal-rank fusion (`RRF_K = 60`), reporting hit@1, recall@3, recall@5 and MRR per category and writing results.json. The checked-in query file stores records with `id`, `category`, `query` and `relevant` entry IDs ([`benchmarks/retrieval/queries.json:1-93`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/queries.json#L1-L93)), and the recorded 28-entry / 48-query run reports overall BM25 hit@1 `0.583` / MRR `0.689` versus translated BM25 hit@1 `0.729` / MRR `0.832` across the `ident`, `task` and `zh` categories ([`benchmarks/retrieval/results.json:1-56`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/results.json#L1-L56)).
- **Anchoring results.** Per-repository JSON outputs live under `benchmarks/anchoring/results/`; for example [`benchmarks/anchoring/results/DB-GPT.json:1-26`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/results/DB-GPT.json#L1-L26) records the repo, base/head commits and dates, `windowCommits`, `sourceFilesAtBase`/`sourceFilesModified`, `filesSampledPerHorizon` and per-cell counters (`n`, `gitTouched`, `fileStale`, `linesStale`, `anchorStale`, `anchorMoved`, `relocated`, `anchorFalseStale`, `deleted`). Four additional outputs — [`benchmarks/anchoring/results/ant-design-pro.json:1-117`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/results/ant-design-pro.json#L1-L117), [`benchmarks/anchoring/results/llama.cpp.json:1-117`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/results/llama.cpp.json#L1-L117), [`benchmarks/anchoring/results/nifi.json:1-117`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/results/nifi.json#L1-L117) and [`benchmarks/anchoring/results/sub2api.json:1-117`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/results/sub2api.json#L1-L117) — share the schema, spanning 882–2,000 commits and 90–8,282 source files at base; in every cell of all four `anchorFalseStale` is `0` and `anchorStale` ≤ `gitTouched`, while `checkNsPerCitation` spans 52,772.8 ns (ant-design-pro) to 203,573.6 ns (llama.cpp).
- **SQLite driver experiment.** [`benchmarks/sqlite/README.md:1-15`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/README.md#L1-L15) documents three independent Go modules (mattn, modernc, ncruces) so RepoWiki itself carries no SQLite dependency; it lists build/run commands for default, `-tags sqlite_fts5`, `CGO_ENABLED=0`, modernc and ncruces builds and states that the shared common.go creates an FTS5 table, inserts 5,000 documents of 400 words and runs 200 two-term BM25 queries. The duplicated `common.go` ([`benchmarks/sqlite/mattn/common.go:11-57`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/common.go#L11-L57)) creates both `unicode61` `docs` and `trigram` `tri` FTS5 tables, inserts 5,000 documents in one transaction, then runs 200 `bm25(docs, 10.0, 5.0, 1.0)` queries with `snippet(docs, 2, '[', ']', '…', 8)` and `LIMIT 10`. Each module's `main.go` wires a different driver/DSN: `github.com/mattn/go-sqlite3` with `?_journal_mode=WAL&_busy_timeout=5000` ([`benchmarks/sqlite/mattn/main.go:1-6`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/main.go#L1-L6)), `modernc.org/sqlite` with `_pragma=journal_mode(WAL)` / `_pragma=busy_timeout(5000)` ([`benchmarks/sqlite/modernc/main.go:1-8`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/modernc/main.go#L1-L8)), and `github.com/ncruces/go-sqlite3/driver` plus `embed` with the same pragma DSN ([`benchmarks/sqlite/ncruces/main.go:1-11`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/ncruces/main.go#L1-L11)).

## Where to go next

For the problem statement, principles ("source code is the final authority", "evidence over eloquence", "local-first"), users, and non-goals, read `docs/PRODUCT_VISION.md`; for component boundaries and dependency rules, `docs/ARCHITECTURE.md`; for the full command contract, JSON shapes, and error/exit codes, `docs/CLI.md` ([`README.md:252-270`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L252-L270)).

## Related Pages

- [System Architecture & Design Decisions](architecture)
- [CLI Command Surface and Contracts](cli-interface)
- [Knowledge Engine: Entries, Search & Freshness](knowledge-engine)
- [Storage, Security, and Ignore Policy](storage-and-policy)
- [Generation, LLM Client, and Observability](generation-and-runtime)
- [Git Plumbing, Hooks, Sync, and Merge](git-sync-and-hooks)
- [Skills, Workspaces, and Publishing](skills-workspace-export)
- [Testing Strategy & Benchmarks](testing-and-benchmarks)

---

## Wiki Catalog

- [System Architecture & Design Decisions](architecture)
- [Configuration, Workspaces & the Agent Skill](config-workspaces-skill)
  - [The rwiki Agent Skill Contract](config-workspaces-skill--agent-skill-contract)
  - [Multi-Repo Workspaces](config-workspaces-skill--multi-repo-workspaces)
  - [Per-Repo Project Config (.rwiki/config.yaml)](config-workspaces-skill--project-config)
  - [Skill Installation into Agent Homes](config-workspaces-skill--skill-installation)
  - [User Config, Executor Profiles & Budgets](config-workspaces-skill--user-executor-config)
- [Generation Pipeline, LLM Executors & Observability](generation-and-llm)
  - [Tool-Calling Agent Loop & Prompt Construction](generation-and-llm--agent-loop-and-prompts)
  - [Catalog Planning & Admission](generation-and-llm--catalog-planning-admission)
  - [LLM Loop, SSE Parsing & Usage Ledger](generation-and-llm--llm-loop-sse-usage)
  - [Run Lifecycle: Scheduler, Repair & Cost Accounting](generation-and-llm--run-scheduler-repair)
  - [Runtime Observability: Events, Progress & Redaction](generation-and-llm--runtime-observability)
  - [Unified Executor Profiles: Skills, Agent CLIs & API Executors](generation-and-llm--unified-executor-profiles)
- [Knowledge Engine: Entries, Search & Freshness](knowledge-engine)
  - [In-Memory BM25F Index and Tokenization](knowledge-engine--bm25f-search-index)
  - [Module Discovery and Phased Task Planning](knowledge-engine--discovery-and-planning)
  - [Engine Lifecycle and Progressive Retrieval](knowledge-engine--engine-and-retrieval)
  - [Entry Schema, Sections & Validation](knowledge-engine--entry-model-validation)
  - [Evidence Anchoring, Freshness, and Drift](knowledge-engine--evidence-and-freshness)
  - [Evidence Stamping & Freshness Detection](knowledge-engine--freshness-and-evidence)
  - [Knowledge Entry Contract and Validation](knowledge-engine--knowledge-entry-contract)
  - [Publish Path: Validation, Stamping & Atomic Submit](knowledge-engine--publishing-and-verification)
  - [Search Index & Progressive-Loading Retrieval](knowledge-engine--search-and-retrieval)
  - [Incremental Update Planning & Module Discovery](knowledge-engine--update-planning)
- [Storage, Security, and Ignore Policy](storage-and-policy)
  - [Atomic I/O and File Locking](storage-and-policy--atomic-io-and-file-locking)
  - [Ignore Policy, Globbing, and Secrets](storage-and-policy--ignore-policy-and-secrets)
  - [Project Discovery and Configuration](storage-and-policy--project-discovery-and-config)
  - [Transactional Knowledge Store](storage-and-policy--transactional-knowledge-store)
- [File Storage, Ignore Policies & Filesystem Safety](storage-and-safety)
  - [Crash-Safe Atomic Writes](storage-and-safety--atomic-file-writes)
  - [Export Pipeline and Secret Redaction](storage-and-safety--export-and-secret-redaction)
  - [File-Backed Store and Multi-Process Locking](storage-and-safety--file-store-and-locking)
  - [Git Plumbing for Excludes and Diffs](storage-and-safety--git-excludes-and-diffs)
  - [Universal Ignore-Policy Engine](storage-and-safety--ignore-policy-engine)
- [CLI Reference & Command Surface](cli-commands)
  - [CLI Contracts: Flags, Output & Exit Codes](cli-commands--cli-contracts)
  - [Core Knowledge & Status Commands](cli-commands--cli-core-commands)
  - [Generation & Plan Command Flows](cli-commands--cli-generation-commands)
  - [Hooks, Workspace, Skills & Doctor Commands](cli-commands--cli-hooks-workspace-diagnose)
  - [Run History & Observation Commands](cli-commands--cli-runs-observation)
- [CLI Command Surface and Contracts](cli-interface)
  - [Dispatcher, Flags, Exit Codes, and Help](cli-interface--dispatch-flags-and-help)
  - [Workspace, Skills, Export, and Diagnostics](cli-interface--ecosystem-and-diagnostics)
  - [Generation, Update, and Config Commands](cli-interface--generation-and-config-cli)
  - [Git Hooks, Sync, and Merge Commands](cli-interface--git-hooks-sync-and-merge)
  - [Core Knowledge Lifecycle Commands](cli-interface--knowledge-lifecycle-commands)
  - [Run History, Progress, and Log Commands](cli-interface--runs-progress-and-logs)
- [Skills, Workspaces, and Publishing](skills-workspace-export)
  - [Snapshot Export and GitHub Pages Publishing](skills-workspace-export--export-and-pages-publishing)
  - [Multi-Repository Workspaces](skills-workspace-export--multi-repo-workspaces)
  - [Embedded Agent Skill and Installation](skills-workspace-export--rwiki-skill-and-install)
- [Generation, LLM Client, and Observability](generation-and-runtime)
  - [Executor Configuration and Budgets](generation-and-runtime--executor-config-and-budgets)
  - [Task Orchestration and Executors](generation-and-runtime--generation-orchestration)
  - [Direct API Client, Caching, and Metering](generation-and-runtime--llm-client-and-metering)
  - [Observability Bus, Events, and Logs](generation-and-runtime--observability-and-run-logs)
- [Git Hooks & Incremental Maintenance Workflow](git-hooks-incremental)
- [Git Plumbing, Hooks, Sync, and Merge](git-sync-and-hooks)
  - [Managed Git Hooks and Event Journal](git-sync-and-hooks--git-hooks-and-event-journal)
  - [Git Plumbing and Detached Worktrees](git-sync-and-hooks--git-plumbing-and-worktrees)
  - [Merge Driver and Conflict Resolution](git-sync-and-hooks--merge-driver-and-conflicts)
  - [Wiki Sync, Config, and Manifests](git-sync-and-hooks--wiki-sync-and-manifest)
- [Testing Strategy & Benchmarks](testing-and-benchmarks)
  - [Agent A/B Evaluation Harness](testing-and-benchmarks--agent-ab-benchmark)
  - [Agent A/B Knowledge-Usage Benchmark](testing-and-benchmarks--agent-ab-knowledge-usage)
  - [Anchoring and Retrieval Benchmarks](testing-and-benchmarks--anchoring-and-retrieval)
  - [Citation Anchoring & Staleness Benchmark](testing-and-benchmarks--anchoring-staleness-benchmark)
  - [Go Test Suite: E2E Contracts & Performance Benchmarks](testing-and-benchmarks--go-test-suite)
  - [Retrieval Quality Evaluation (BM25F vs Embeddings)](testing-and-benchmarks--retrieval-quality-eval)
  - [SQLite FTS5 Driver Benchmarks](testing-and-benchmarks--sqlite-driver-benchmarks)
  - [SQLite Driver Comparison (Design Evidence)](testing-and-benchmarks--sqlite-driver-experiment)
  - [Test Environment and CI Pipeline](testing-and-benchmarks--test-env-and-ci)
- **modules**
  - [internal/merge](modules--merge)
  - [internal/sync](modules--sync)
