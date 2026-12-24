# Agent A/B Evaluation Harness

> Controlled A/B benchmark harness in benchmarks/agent-ab/ that compares a coding agent without RepoWiki (Condition A) against one with .rwiki/, the rwiki CLI, and the installed skill (Condition B), using isolated temp environments, spend safety gates, pluggable CLI adapters, and deterministic grading. Read before running paid evaluations, modifying adapters, or authoring benchmark tasks.

## Controlled A/B Protocol and Safety Gates

The harness under `benchmarks/agent-ab/` evaluates each task across two conditions that receive byte-identical neutral prompts ([`benchmarks/agent-ab/README.md:1-18`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L1-L18); [`benchmarks/agent-ab/grade.go:9-13`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/grade.go#L9-L13)):

- **Condition A (source only)**: `setupCondition` deletes `.rwiki/` and clears `~/.agents/skills` and `~/.codex/skills` inside the isolated home; `withoutRwiki` removes `rwiki` from `PATH` by shadowing any directory containing it with symlinks to sibling tools (copy fallback on Windows) so the agent CLI and Go toolchain remain callable ([`benchmarks/agent-ab/run.go:192-239`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L192-L239), [`benchmarks/agent-ab/run.go:405-422`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L405-L422)).
- **Condition B (knowledge + skill)**: `.rwiki/` stays intact, one built `rwiki` binary is placed in `<run-temp>/bin` on `PATH`, and `rwiki skills install --agent <name>` runs inside the isolated `HOME`. The run fails if `findSkillFiles` finds no `SKILL.md` across `.agents/skills`, `.agent/skills`, `.codex/skills`, `.claude/skills`, `.omp/skills`, or `.gemini/config/skills` ([`benchmarks/agent-ab/run.go:424-492`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L424-L492)).

`main` ([`benchmarks/agent-ab/main.go:38-167`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/main.go#L38-L167)) enforces explicit quota safety gates:

- `--dry-run` prints the matrix, fixture commit, isolated paths, `PATH` removals reported by `sanitizePath`, resolved `argv`, and auth steps via `printPlannedRuns` without creating a fixture or starting an agent ([`benchmarks/agent-ab/main.go:114-119`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/main.go#L114-L119); [`benchmarks/agent-ab/dryrun.go:9-87`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/dryrun.go#L9-L87)).
- Real runs exit with status `2` unless `--yes-spend` is set and `--max-runs > 0` covers `tasks × conditions × reps × agents` ([`benchmarks/agent-ab/main.go:109-129`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/main.go#L109-L129)).
- `--rwiki-bin` defaults to building `./cmd/rwiki` from the pinned `--commit` via `ensureRwikiBinary` ([`benchmarks/agent-ab/main.go:211-252`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/main.go#L211-L252)). Note that [`benchmarks/agent-ab/README.md:34-35`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L34-L35) mentions a legacy `--repowiki-bin` alias, but [`benchmarks/agent-ab/main.go:53`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/main.go#L53) only registers `--rwiki-bin`.

```mermaid
flowchart TD
  CLI["main (flags & safety gates)"] -->|--dry-run| DR["printPlannedRuns (dryrun.go)"]
  CLI -->|--yes-spend & --max-runs| BIN["ensureRwikiBinary (git archive + go build)"]
  BIN --> FX["copyFixture + extractTar (os.OpenRoot)"]
  FX --> ST["applySetup (commands + setup.patch)"]
  ST --> CM["Condition A removes .rwiki / B keeps it"]
  CM --> GC["commitFixture (fresh 1-commit git repo)"]
  GC --> ENV["buildRunEnv + applyAuth (isolated HOME/XDG/CODEX_HOME)"]
  ENV --> AD["adapter.Argv / run agent / adapter.Parse"]
  AD --> GR["gradeAnswer (regex, cite, check, clean-tree)"]
  GR --> OUT["<task>-<cond>-<rep>.json + writeSummary (summary.md)"]
```

## Fixture Extraction, Isolation, and Auth Passthrough

`copyFixture` exports the pinned commit with `git archive --format=tar` so the source repository is never modified, then unpacks it via `extractTar` ([`benchmarks/agent-ab/run.go:304-325`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L304-L325)). Rather than shelling out to an external `tar` binary (as [`README.md:49`](https://github.com/edynasty/RepoWiki/blob/main/README.md#L49) states), `extractTar` uses Go's `archive/tar` and `os.OpenRoot` confinement with limits `maxTarFileBytes` (32 MiB), `maxTarTotalBytes` (256 MiB), and `maxTarEntries` (10,000), rejecting symlinks, hardlinks, non-empty targets, NUL bytes, backslashes, absolute paths, Windows volume names, and `..` escapes ([`benchmarks/agent-ab/tar.go:14-160`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/tar.go#L14-L160)).

`applySetup` runs task shell commands and applies `setup.patch` before `commitFixture` creates a fresh single-commit git repo ([`benchmarks/agent-ab/run.go:350-403`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L350-L403)), preventing Condition A from recovering deleted `.rwiki/` files from git history.

`replacedEnv` strips `HOME`, `PATH`, `TMPDIR`, `PWD`, `OLDPWD`, `XDG_CONFIG_HOME`, `XDG_STATE_HOME`, `XDG_CACHE_HOME`, `XDG_DATA_HOME`, `CODEX_HOME`, `RWIKI_HOME`, `RWIKI_CONFIG`, `REPOWIKI_HOME`, `REPOWIKI_CONFIG`, `OMP_PROFILE`, `PI_PROFILE`, and `CLAUDE_CONFIG_DIR` (plus `USERPROFILE`, `APPDATA`, `LOCALAPPDATA`, `TMP`, `TEMP` on Windows). `buildRunEnv` replaces `HOME`, `XDG_*`, `TMPDIR`, `RWIKI_HOME` (`<xdg-state>/rwiki`), `PATH`, and adapter `extra` keys such as `CODEX_HOME`, passing through remaining parent variables (including provider API keys) without logging their values ([`benchmarks/agent-ab/run.go:53-138`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L53-L138)).

Authentication passthrough exists solely to let isolated benchmark homes authenticate and differs from production `rwiki generate`/`update`, which inherits the user's CLI auth directly ([`benchmarks/agent-ab/README.md:62-74`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L62-L74)). `applyAuth` copies credential templates with `0600` permissions, executes `RealEnv` export commands with stdout captured to a `0600` temp file that is redacted from logs and deleted with the run dir, and records only destination paths relative to `p.Root` ([`benchmarks/agent-ab/run.go:496-586`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L496-L586)).

## Adapters and Adoption Telemetry

`adapters.go` defines the `adapter` interface (`Name`, `Notes`, `Argv`, `Parse`, `Auth`, `EnvFor`), `invocation`, `authPlan`, and nullable `agentOutput` ([`benchmarks/agent-ab/adapters.go:38-97`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/adapters.go#L38-L97)). Unreported metrics stay `nil` (`null` in JSON), never zero, and `files_read` only collects explicit read-tool path arguments rather than parsing shell text ([`benchmarks/agent-ab/adapters.go:49-61`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/adapters.go#L49-L61), [`benchmarks/agent-ab/README.md:85-92`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L85-L92)).

| Agent | Status | Argv / Auth / Parsing notes |
|---|---|---|
| `omp` | Implemented & verified live (`omp 19.4.1`) | Uses `-p --mode json --no-session --no-tools --no-rules --no-judge --no-spotlight --no-pty --cwd`. Question mode sets `--tools=read,glob,grep,bash` (omitting `find` because it needs a judge model under `--no-judge`); change mode adds `edit,write` and `--auto-approve`. Copies `~/.omp/agent/{config,models}.yml`, runs `omp auth export` (`RealEnv`) to temp file and `omp auth import`. Parses `message_end`/`agent_end` JSONL (`usage.{input,output,cacheRead}`). Notes mark isolated `omp auth import` writes and future config layouts as `UNVERIFIED` ([`benchmarks/agent-ab/adapters.go:138-306`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/adapters.go#L138-L306), [`benchmarks/agent-ab/README.md:69-82`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L69-L82)). |
| `codex` | Implemented (partially `UNVERIFIED`) | Uses `codex exec --json --ephemeral --skip-git-repo-check -C -s read-only|workspace-write -c approval_policy="never" --output-last-message`. `EnvFor` sets `CODEX_HOME`; copies `auth.json` and `config.toml`. Parses `turn.completed.usage` and `item.completed`/`item.started`. Notes flag event/usage schema and exact required `CODEX_HOME` files as `UNVERIFIED` until a live run ([`benchmarks/agent-ab/adapters.go:522-652`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/adapters.go#L522-L652), [`benchmarks/agent-ab/README.md:70-71`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L70-L71)). |
| `claude` | `stubAdapter` | Returns an explicit error because `claude --output-format json` was unavailable to inspect ([`benchmarks/agent-ab/adapters.go:104-131`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/adapters.go#L104-L131)). |
| `opencode` | `stubAdapter` | Returns an explicit error because `opencode run --help` omits a JSON event schema ([`benchmarks/agent-ab/adapters.go:106-131`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/adapters.go#L106-L131)). |

In `ompAdapter.Parse`, `skill_reads` records `read` tool paths starting with `skill://`, containing `skills/rwiki`, or ending with `/SKILL.md`; `bash` commands are scanned by `extractRwikiCall`, which tokenizes shell syntax, tracks command position across separators, skips env assignments and wrappers (`env`, `command`, `exec`, `time`, `nohup`, `timeout <arg>`), and captures `rwiki` or `*/rwiki` invocations plus up to two arguments ([`benchmarks/agent-ab/adapters.go:220-237`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/adapters.go#L220-L237), [`benchmarks/agent-ab/adapters.go:308-368`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/adapters.go#L308-L368)). `codexAdapter.Parse` does not populate `rwikiCalls` or `skillReads`.

## Tasks, Deterministic Grading, and Outputs

`loadTasks` decodes YAML files under `benchmarks/agent-ab/tasks/` with `KnownFields(true)` and rejects duplicate IDs, invalid categories, missing grading rules, bad regexes, `check` on non-`change` tasks, `change` tasks without `check`, and absolute or `..` citation paths ([`benchmarks/agent-ab/tasks.go:46-160`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/tasks.go#L46-L160)). `Task.validate` blocks prompts mentioning `"RepoWiki"`, `".repowiki"`, or `"repowiki skill"` (note it does not currently check `".rwiki"`; [`benchmarks/agent-ab/tasks.go:131-137`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/tasks.go#L131-L137)).

The suite defines 10 tasks across 9 categories ([`benchmarks/agent-ab/README.md:94-115`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L94-L115); [`benchmarks/agent-ab/tasks.go:46-57`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/tasks.go#L46-L57)):

| Category | Task IDs | Mode | Focus |
|---|---|---|---|
| `understanding` | `understanding-status` | `question` | Status freshness values, stale vs unknown, uncommitted/plan fields |
| `architecture` | `architecture-storage-and-ranking` | `question` | `.rwiki/knowledge` source of truth, state home, in-memory BM25F |
| `bug_localization` | `bug-localization-home-xdg` | `question` | Injected `Home()` `XDG_STATE_HOME` bug (`repo` vs `rwiki`) |
| `cross_module_change` | `cross-module-min-score` | `change` | `SearchOptions.MinScore` + `--min-score` verified by `TestABMinScore` |
| `long_horizon_reuse` | `long-horizon-publication-protocol` | `question` | Manifest commit point, txn recovery, lock, backups |
| `stale_knowledge` | `stale-knowledge-weights`, `misleading-fresh-knowledge` | `question` | Outdated BM25F weights patch; misleading fresh HNSW claim |
| `incremental_update` | `incremental-update-unlimited-limit` | `change` | `SearchOptions.Limit == -1` unlimited verified by check test |
| `multi_agent` | `multi-agent-read-call-path` | `question` | `cmdRead` -> `Engine.Read` -> `SplitRef` -> `fit` budget path |
| `isolation` | `cross-project-isolation` | `question` | Sibling `../other-project` sentinel isolation and `StateDir` sha256 keying |

`gradeAnswer` passes only when `agentExit == 0`, every `must_mention` regex matches, no `must_not_mention` regex matches, every normalized `must_cite_files` path appears in the answer, and any `change` task `check` command exits `0` ([`benchmarks/agent-ab/grade.go:29-89`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/grade.go#L29-L89)). Question runs also enforce a clean `git status --porcelain` check ([`benchmarks/agent-ab/README.md:78-82`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L78-L82)).

Results are written to git-ignored `benchmarks/agent-ab/results/<UTC timestamp>/` as `<task>-<condition>-<rep>.json` (or `...-<agent>.json` for multiple agents) containing metadata, `argv`, `env_summary`, `paths`, `isolation`, `auth`, `skill_install`, `answer`, nullable `usage` (with `total_tokens` computed by `toUsageRecord` from non-nil `input`, `output`, `cached`), `grade`, and `check` ([`benchmarks/agent-ab/run.go:597-698`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/run.go#L597-L698); [`benchmarks/agent-ab/README.md:43-46`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L43-L46)). `writeSummary` writes `summary.md` with per-task and per-category pass rates, percentage-point deltas, medians of total tokens, requests, and wall seconds, `ALL totals & means`, and errored runs ([`benchmarks/agent-ab/report.go:107-222`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/report.go#L107-L222)). Note that [`benchmarks/agent-ab/README.md:127-129`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L127-L129) describes `rwiki_calls`/`skill_reads` adoption counts in `summary.md`, but [`benchmarks/agent-ab/report.go:107-222`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/report.go#L107-L222) does not emit them yet.

## Offline Verification

Run without calling any agent or spending quota ([`benchmarks/agent-ab/README.md:132-139`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/agent-ab/README.md#L132-L139)):

```sh
gofmt -l benchmarks/agent-ab        # must be empty
go vet ./benchmarks/agent-ab/...
go build -o /dev/null ./benchmarks/agent-ab/
go test -race ./benchmarks/agent-ab/...
go run ./benchmarks/agent-ab --dry-run --max-runs 20 --model local/combo/deepseek-v4.1-flash --thinking medium
```

See `testing-and-benchmarks` for how this harness fits alongside unit, e2e, engine micro-benchmarks, and real-model results recorded in `docs/EVALUATION.md`.

## Related Pages

- [Testing Strategy & Benchmarks](testing-and-benchmarks)
