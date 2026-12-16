# RepoWiki Overview & Quick Start

> RepoWiki is a local-first, agent-native repository knowledge engine: one static Go binary (rwiki, module github.com/edynasty/RepoWiki) that stores typed, evidence-linked Markdown knowledge entries in .rwiki/knowledge/, serves them to coding agents via a CLI and one Agent Skill with progressive loading and content-hash freshness. Read this first to install it, run the quick start, and understand the repository layout.

## What RepoWiki is

RepoWiki solves a specific agent problem: coding agents start every session from zero, re-read the same files, and cannot share or reuse what an earlier session or a different agent (Codex, Claude Code, OMP, Cursor, CI) learned ([`docs/PRODUCT_VISION.md:8-28`](https://github.com/edynasty/RepoWiki/blob/main/docs/PRODUCT_VISION.md#L8-L28)). Its answer is a small local tool that keeps **typed, evidence-linked knowledge next to the code** and serves it in small, verified pieces.

Implementation-wise it is a single static Go binary `rwiki` with no runtime dependencies: no database server, no vector store, no daemon, no MCP server ([`README.md:15-31`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L15-L31)). The module is `github.com/edynasty/RepoWiki`, Go 1.25.0, with only three external requirements: `go.yaml.in/yaml/v3`, `golang.org/x/sys`, and `github.com/bmatcuk/doublestar/v4` (pure-Go glob matching for the ignore engine; [`go.mod:1-10`](https://github.com/edynasty/RepoWiki/blob/main/go.mod#L1-L10)). No telemetry or network access except to a model endpoint or agent CLI the user explicitly configures ([`README.md:190-219`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L190-L219)). Apache-2.0 licensed; first public release v0.1.0 ([`CHANGELOG.md:28-46`](https://github.com/edynasty/RepoWiki/blob/main/CHANGELOG.md#L28-L46)).

## The core loop

Three mechanisms make the knowledge reusable and trustworthy:

- **Typed, evidence-linked entries.** Knowledge lives as Markdown files with a YAML header under `.rwiki/knowledge/<id>.md`. Kinds: `overview`, `architecture`, `module`, `interface`, `workflow`, `invariant`, `decision`, `testing`, `troubleshooting`, `lesson`; each entry declares a **basis** (`source`, `documented`, `confirmed`, `inferred`) and citations of the files it rests on ([`README.md:33-47`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L33-L47), `docs/KNOWLEDGE_MODEL.md`).
- **Freshness via content hashes.** Every cited file/line block is hashed at publication; each query compares hashes against the working tree (uncommitted edits included) and reports the entry `fresh`, `stale`, or `unknown` — with no hook, daemon, or index needing to be current. Moved citation blocks are relocated, not flagged stale ([`README.md:42-47`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L42-L47), [`CHANGELOG.md:37-43`](https://github.com/edynasty/RepoWiki/blob/main/CHANGELOG.md#L37-L43)).
- **Progressive loading.** Agents load in budgeted steps: `overview` (L1 catalog) → `search` (ranked, with `--path`) → `read <id>#<section>` (L3) → `sources <id>` (L4 cited evidence), using an in-memory BM25F index built per process — no embeddings, SQLite, or background service ([`README.md:48-51`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L48-L51), [`CHANGELOG.md:44-46`](https://github.com/edynasty/RepoWiki/blob/main/CHANGELOG.md#L44-L46)).

Generation is decoupled from the engine: a deterministic planner (`internal/plan`) discovers modules and emits tasks for missing/stale knowledge, then an executor produces entries and `rwiki submit` publishes them atomically. All three executor modes share the same contract: an interactive Skill (zero model config), Agent CLI profiles (`codex`, `omp`, `claude`, custom), or Direct API profiles (`openai-chat` / `openai-responses`, vendor-decoupled; [`README.md:52-60`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L52-L60), [`IMPLEMENTATION_PLAN.md:39-51`](https://github.com/edynasty/RepoWiki/blob/main/IMPLEMENTATION_PLAN.md#L39-L51)).

```mermaid
flowchart LR
  agent["Coding agent (any vendor)"] -->|skill: rwiki plan / submit| cli["rwiki CLI"]
  hooks["git hooks (lazy journal)"] -->|record changes only| cli
  cli --> engine["knowledge engine: plan, validate, stamp evidence, BM25F search, freshness, atomic publish"]
  engine <--> kb[".rwiki/knowledge/*.md (Markdown + YAML, committed with code)"]
```

## Install

From source (Go 1.25+, no C toolchain): `git clone https://github.com/edynasty/RepoWiki && cd RepoWiki && go install ./cmd/rwiki`; or a tagged release without cloning: `go install github.com/edynasty/RepoWiki/cmd/rwiki@v0.1.0`. Prebuilt amd64/arm64 binaries for Linux, macOS, Windows exist on GitHub Releases. Then install the skill once per machine and sanity-check: `rwiki skills install` (writes to `~/.agents/skills`, `~/.claude/skills`, …) and `rwiki doctor` ([`README.md:77-99`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L77-L99)).

## Repository layout

- `cmd/rwiki/` — the CLI entry point; commands live in `internal/cli` ([`README.md:77-99`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L77-L99), [`CHANGELOG.md:51-52`](https://github.com/edynasty/RepoWiki/blob/main/CHANGELOG.md#L51-L52)).
- `internal/` — all engine modules: `knowledge` (entry parse/validate/render), `evidence` (hash stamping, freshness), `store`/`atomicfs`/`flock` (atomic multi-entry publication, crash recovery, locking), `plan` (deterministic planner), `generate`/`llm` (executor loop), `fsx` (Universal Ignore Policy Engine), `hooks`, `workspace`, `skillinstall`, `export`, `observe` ([`IMPLEMENTATION_PLAN.md:39-51`](https://github.com/edynasty/RepoWiki/blob/main/IMPLEMENTATION_PLAN.md#L39-L51)).
- `docs/` — `PRODUCT_VISION.md` (the why: principles, users, non-goals), `KNOWLEDGE_MODEL.md`, `ARCHITECTURE.md`, `CLI.md`, `SECURITY_MODEL.md`, ADRs 0001–0010 in `docs/adr/` ([`README.md:247-270`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L247-L270)).
- `skills/rwiki/` — the one Agent Skill (`SKILL.md` plus references), embedded into the binary via `skills/embed.go` and installed by `rwiki skills install` ([`IMPLEMENTATION_PLAN.md:52-57`](https://github.com/edynasty/RepoWiki/blob/main/IMPLEMENTATION_PLAN.md#L52-L57)).
- `benchmarks/` — storage (SQLite vs. files), retrieval (BM25F vs. embeddings), anchoring, and agent A/B experiments that motivated ADRs 0002–0004.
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

## Where to go next

For the problem statement, principles ("source code is the final authority", "evidence over eloquence", "local-first"), users, and non-goals, read `docs/PRODUCT_VISION.md`; for component boundaries and dependency rules, `docs/ARCHITECTURE.md`; for the full command contract, JSON shapes, and error/exit codes, `docs/CLI.md` ([`README.md:247-270`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L247-L270)).

## Related Pages

- [System Architecture & Design Decisions](architecture)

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
  - [Entry Schema, Sections & Validation](knowledge-engine--entry-model-validation)
  - [Evidence Stamping & Freshness Detection](knowledge-engine--freshness-and-evidence)
  - [Publish Path: Validation, Stamping & Atomic Submit](knowledge-engine--publishing-and-verification)
  - [Search Index & Progressive-Loading Retrieval](knowledge-engine--search-and-retrieval)
  - [Incremental Update Planning & Module Discovery](knowledge-engine--update-planning)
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
- [Git Hooks & Incremental Maintenance Workflow](git-hooks-incremental)
- [Testing Strategy & Benchmarks](testing-and-benchmarks)
  - [Agent A/B Knowledge-Usage Benchmark](testing-and-benchmarks--agent-ab-knowledge-usage)
  - [Citation Anchoring & Staleness Benchmark](testing-and-benchmarks--anchoring-staleness-benchmark)
  - [Go Test Suite: E2E Contracts & Performance Benchmarks](testing-and-benchmarks--go-test-suite)
  - [Retrieval Quality Evaluation (BM25F vs Embeddings)](testing-and-benchmarks--retrieval-quality-eval)
  - [SQLite Driver Comparison (Design Evidence)](testing-and-benchmarks--sqlite-driver-experiment)
