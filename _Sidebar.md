### [RepoWiki Home](Home)

**[RepoWiki Overview & Quick Start](overview)**

**[System Architecture & Design Decisions](architecture)**

**[CLI Reference & Command Surface](cli-commands)**
- [Core Knowledge & Status Commands](cli-core-commands)
- [Generation & Plan Command Flows](cli-generation-commands)
- [Run History & Observation Commands](cli-runs-observation)
- [Hooks, Workspace, Skills & Doctor Commands](cli-hooks-workspace-diagnose)
- [CLI Contracts: Flags, Output & Exit Codes](cli-contracts)

**[Knowledge Engine: Entries, Search & Freshness](knowledge-engine)**
- [Entry Schema, Sections & Validation](entry-model-validation)
- [Search Index & Progressive-Loading Retrieval](search-and-retrieval)
- [Evidence Stamping & Freshness Detection](freshness-and-evidence)
- [Publish Path: Validation, Stamping & Atomic Submit](publishing-and-verification)
- [Incremental Update Planning & Module Discovery](update-planning)

**[File Storage, Ignore Policies & Filesystem Safety](storage-and-safety)**
- [File-Backed Store and Multi-Process Locking](file-store-and-locking)
- [Universal Ignore-Policy Engine](ignore-policy-engine)
- [Git Plumbing for Excludes and Diffs](git-excludes-and-diffs)
- [Crash-Safe Atomic Writes](atomic-file-writes)
- [Export Pipeline and Secret Redaction](export-and-secret-redaction)

**[Generation Pipeline, LLM Executors & Observability](generation-and-llm)**
- [Catalog Planning & Admission](catalog-planning-admission)
- [Tool-Calling Agent Loop & Prompt Construction](agent-loop-and-prompts)
- [Unified Executor Profiles: Skills, Agent CLIs & API Executors](unified-executor-profiles)
- [LLM Loop, SSE Parsing & Usage Ledger](llm-loop-sse-usage)
- [Run Lifecycle: Scheduler, Repair & Cost Accounting](run-scheduler-repair)
- [Runtime Observability: Events, Progress & Redaction](runtime-observability)

**[Git Hooks & Incremental Maintenance Workflow](git-hooks-incremental)**

**[Configuration, Workspaces & the Agent Skill](config-workspaces-skill)**
- [Per-Repo Project Config (.rwiki/config.yaml)](project-config)
- [User Config, Executor Profiles & Budgets](user-executor-config)
- [Multi-Repo Workspaces](multi-repo-workspaces)
- [The rwiki Agent Skill Contract](agent-skill-contract)
- [Skill Installation into Agent Homes](skill-installation)

**[Testing Strategy & Benchmarks](testing-and-benchmarks)**
- [Go Test Suite: E2E Contracts & Performance Benchmarks](go-test-suite)
- [Agent A/B Knowledge-Usage Benchmark](agent-ab-knowledge-usage)
- [Retrieval Quality Evaluation (BM25F vs Embeddings)](retrieval-quality-eval)
- [Citation Anchoring & Staleness Benchmark](anchoring-staleness-benchmark)
- [SQLite Driver Comparison (Design Evidence)](sqlite-driver-experiment)

---
- [GitHub Repository](https://github.com/edynasty/RepoWiki)
- [Paseo Plugin](https://github.com/edynasty/paseo-plugin-repowiki)
