# Run Lifecycle: Scheduler, Repair & Cost Accounting

> End-to-end lifecycle of a RepoWiki generate/update run: run.lock exclusive entry, phase-ordered affinity scheduling with work-stealing and cold-prefix staggering, the per-task draft → validate → repair loop (full-entry or targeted section patch), Unix/Windows agent process supervision, and per-model cost accounting. Read before changing task dispatch, repair feedback, process lifecycle, or run records.

**Kind:** `workflow` · **Entry ID:** `generation-and-llm/run-scheduler-repair` · **Tags:** `generation` `scheduler` `repair` `cost` `process-supervision` `run-records`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Flow overview

`Run(ctx, eng, o)` (`internal/generate/run.go:176-210`) is the single entry for generate and update. It normalizes options (concurrency defaults to 2, repairs to 1, strategy to prefix-affinity), then, unless dry-run, takes the project's `run.lock` via `flock.TryLockInRoot`; a held lock returns `ErrRunActive` (`internal/generate/run.go:172-173`). The holder line is rewritten on entry and truncated on exit (`internal/generate/run.go:1377-1381`). A `ProgressSnapshot` is written (stage `initializing`), then `eng.Plan` produces the task list; a plan error marks the snapshot `failed` on disk before returning (`internal/generate/run.go:232-260`).

Optional progressive catalog planning streams catalog levels into progress records and persists `catalog.json`; existing entries become refresh tasks so publication hits the current revision instead of a create-conflict (`internal/generate/run.go:383-425`). `selectTasks` filters by `Only`/`Actions`/`MaxTasks` (`internal/generate/run.go:735-754`); an empty task list ends the run as completed.

The run record is opened with `obsStore.InitRun` and an evidence recorder (`internal/generate/run.go:447-476`). Tasks are grouped by phase and executed in ascending phase order — later entries build on earlier ones — with each phase handed to `runPhaseAffinity`; tasks left undone are recorded as `skipped` (`internal/generate/run.go:537-588`).

## Scheduling

`runPhaseAffinity` starts `min(Concurrency, len(tasks))` workers (`internal/generate/scheduler.go:137-156`). `buildAffinityQueues` groups tasks by `taskAffinityGroup` — the task ID's first two path segments, cut at `-`/`_` — and bin-packs whole groups across worker queues largest-first (`internal/generate/scheduler.go:30-93`). Each worker pops from its own queue first and otherwise steals from the *tail* of the longest sibling queue, preserving that worker's front-of-queue prefix locality (`internal/generate/scheduler.go:153-192`).

Cold-prefix staggering applies only to the embedded `ModelExecutor` with the prefix-affinity strategy and >1 worker: siblings wait on `coldPrefixGate` until W1's first HTTP attempt settles or the bounded timeout (default 15 s) expires, so one shared static prefix is not N cold misses (`internal/generate/scheduler.go:95-132`, `internal/generate/scheduler.go:188-210`).

Both strategies stop dispatch when `Meter().Exhausted()` (reason `budget exhausted`) or `ctx` cancels (`interrupted`); remaining tasks are recorded as `skipped` rather than failed (`internal/generate/scheduler.go:212-235`, `internal/generate/scheduler.go:241-288`). The `independent` strategy is a flat FIFO channel (`internal/generate/scheduler.go:241-288`).

## Per-task loop and repair

`runTask` builds the request under the engine lock (`prepare` captures the entry revision for `IfMatch`, carries verified unchanged citations for refresh/extend, and hashes up to 2000 scope files into a change snapshot; create tasks use an empty revision so they never clobber a concurrently created entry), begins a session, and calls `Draft` (`internal/generate/run.go:1060-1134`, `internal/generate/run.go:907-944`).

Each attempt runs `submitAttempt`: an entry is parsed from the reply markers, identity (`ID`, `Kind`, `Scope`) is forced to the task, and for embedded executors every cited source must be confirmed visible in this task's `ReadLog` — a missing read log fails closed (`internal/generate/run.go:1246-1317`, `internal/generate/run.go:1152-1170`). Publication goes through `eng.Submit` under both `engMu` and the `RunWrites` lock, which tracks expected physical bytes so the work-tree fingerprint sees publications atomically (`internal/generate/run.go:1319-1335`).

Outcomes: publication conflict → `failed`/`publication_conflict` (someone else edited the entry mid-run); draft-format or validation errors consume one repair round by default, and exhausting `Repairs` yields `rejected`; transport/agent errors yield `failed` and may stop the whole run (`internal/generate/run.go:945-1024`). `fail` maps `llm.ErrBudget` → stop reason `budget exhausted` and `context.Canceled` → `interrupted` (`internal/generate/run.go:1026-1040`).

Targeted repair: when every blocking error localizes to a proper subset of uniquely headed body sections (source/citation errors mapped via `line N:` prefixes or body citations), `planTargetedRepair` offers the model a section-patch reply bound to the draft's 16-hex `draftDigest`; structural, front-matter, secret, size, or conflict errors always fall back to full-entry repair (`internal/generate/repair.go:108-158`, `internal/generate/repair.go:185-206`). `applySectionPatch` validates the patch strictly — digest match, planned-section whitelist, unique headings, no overlapping or heading-injecting splices, closed fences — and splices bottom-up, returning `errDraftFormat` with no silent fallback (`internal/generate/repair.go:248-312`, `internal/generate/repair.go:339-412`). Truncated or malformed patch blocks are detected by `findSectionPatchBlock`/`findSectionPatchEnd`, including fail-closed on a second sentinel before the section's end marker (`internal/generate/repair.go:484-550`).

## Process supervision (agent CLIs)

Agent invocations run in a child process with platform-specific supervision. Unix: `Setpgid` puts the agent in its own process group and `cmd.Cancel` SIGKILLs the whole group, so cancellation also kills tools the agent spawned (`internal/generate/proc_unix.go:10-20`). Windows: `setProcessGroup` is a no-op; cancellation kills only the agent process (`internal/generate/proc_windows.go:1-8`). `WaitDelay` is 10 s so a stalled stdout reader cannot hang `cmd.Wait` (`internal/generate/executor.go:809-812`). Optional per-invocation `TimeoutSeconds` replaces ctx cancellation with a deadline; after any run (timeout, cancellation, success) a work-tree fingerprint is verified under a fresh 15 s uncancelled context so a cancelled parent cannot mask a dirty tree — mismatches fail with `agent_tree_modified`; failure codes include `agent_start`, `agent_fingerprint_after`, `agent_timeout`, `agent_canceled`, `agent_exit`, and structured-stream problems (`internal/generate/executor.go:919-948`). `WorkTreeFingerprint` covers git HEAD, every uncommitted path with content, config/hooks, and RepoWiki state; an error is a task failure, never a silent pass (`internal/generate/run.go:1419-1466`).

## Cost accounting

`EstimateRunCost` prices settled request records, never assuming the last observed model covered all attempts (`internal/generate/run_cost.go:10-39`). Subscription runs are reported unmeasured; incomplete request/token coverage, a missing route rate, or inconsistent token partitions return `unknown` with a note; otherwise inputs are aggregated per model before pricing (to avoid per-attempt rounding drift), yielding a `reference` total across models, annotated "not confirmed billing" (`internal/generate/run_cost.go:40-79`). The run wires the result into `Report.Cost` and adds an honest `BudgetNote` when token metering cannot be enforced mid-task (`internal/generate/run.go:601-621`).

## Termination, failure modes, on-disk artifacts

After phases finish, statuses are tallied (`Planned == Published + Unchanged + Rejected + Failed + Skipped`), pending work is recomputed on an uncancelled 15 s context so interrupted runs still report accurate resume state, and the terminal event, evidence receipt, final progress stage, and run summary are written (`internal/generate/run.go:624-733`).

- **In-flight run:** `run.lock` holder line (`pid … run <id> … started …`), `progress.json` with `active: true` and per-task status, `runs/<run-id>/` event records.
- **Interrupted:** stop reason `interrupted`; final progress stage `paused` ("已暂停，可继续…"); a later run resumes via the recomputed pending list.
- **Failed:** stop reason `budget exhausted` or task failures; stage `failed`.
- Retrieval of the most recent outcome: `LastRun` resolves the store's `latest` record and `ReadRunReport` validates it (`internal/generate/run.go:1377-1405`).

Behavior is pinned by `internal/generate/run_test.go` (e.g. `TestOneRunAtATime`, `TestBudgetStopsAndRerunResumes`, `TestConcurrentEditWins`, `TestRejectedEntryIsRepairedOnce`, `TestSourceChangedWhileWritingIsNotPublished`, `TestAgentFailures`) and `internal/generate/scheduler_stream_test.go` (`TestAffinityQueuePartitioningAndDeterminism`, `TestColdPrefixGateUnblocksOnSignalAndContextCancel`, agent JSONL stream and ledger tests).

```mermaid
flowchart LR
  A["Run\n(run.go:176)"] --> L{"run.lock\nflock"}
  L -- "held" --> FA["ErrRunActive"]
  L --> P["eng.Plan + catalog"]
  P --> PH["phase loop\n(run.go:576-581)"]
  PH --> SA["runPhaseAffinity\n(scheduler.go:137)"]
  SA --> W["workers W1..Wn\nsteal from queue tails"]
  W --> RT["runTask: Draft\n(run.go:907)"]
  RT --> SA2["submitAttempt + validation\n(run.go:1246)"]
  SA2 -- "issues, attempts left" --> RP["repair: full or\nsection patch (repair.go)"]
  RP --> SA2
  SA2 -- "pass" --> SUB["eng.Submit publish"]
  SA2 -- "attempts exhausted" --> REJ["rejected / failed"]
  SUB --> SUM["WriteSummary\nruns/<id> (run.go:703)"]
```

<details>
<summary>Cited Source Files (39)</summary>

- [`internal/generate/run.go:176-210`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L176-L210)
- [`internal/generate/run.go:172-173`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L172-L173)
- [`internal/generate/run.go:1377-1381`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1377-L1381)
- [`internal/generate/run.go:232-260`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L232-L260)
- [`internal/generate/run.go:383-425`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L383-L425)
- [`internal/generate/run.go:735-754`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L735-L754)
- [`internal/generate/run.go:447-476`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L447-L476)
- [`internal/generate/run.go:537-588`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L537-L588)
- [`internal/generate/scheduler.go:137-156`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/scheduler.go#L137-L156)
- [`internal/generate/scheduler.go:30-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/scheduler.go#L30-L93)
- [`internal/generate/scheduler.go:153-192`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/scheduler.go#L153-L192)
- [`internal/generate/scheduler.go:95-132`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/scheduler.go#L95-L132)
- [`internal/generate/scheduler.go:188-210`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/scheduler.go#L188-L210)
- [`internal/generate/scheduler.go:212-235`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/scheduler.go#L212-L235)
- [`internal/generate/scheduler.go:241-288`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/scheduler.go#L241-L288)
- [`internal/generate/run.go:1060-1134`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1060-L1134)
- [`internal/generate/run.go:907-944`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L907-L944)
- [`internal/generate/run.go:1246-1317`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1246-L1317)
- [`internal/generate/run.go:1152-1170`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1152-L1170)
- [`internal/generate/run.go:1319-1335`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1319-L1335)
- [`internal/generate/run.go:945-1024`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L945-L1024)
- [`internal/generate/run.go:1026-1040`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1026-L1040)
- [`internal/generate/repair.go:108-158`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/repair.go#L108-L158)
- [`internal/generate/repair.go:185-206`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/repair.go#L185-L206)
- [`internal/generate/repair.go:248-312`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/repair.go#L248-L312)
- [`internal/generate/repair.go:339-412`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/repair.go#L339-L412)
- [`internal/generate/repair.go:484-550`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/repair.go#L484-L550)
- [`internal/generate/proc_unix.go:10-20`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/proc_unix.go#L10-L20)
- [`internal/generate/proc_windows.go:1-8`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/proc_windows.go#L1-L8)
- [`internal/generate/executor.go:809-812`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L809-L812)
- [`internal/generate/executor.go:919-948`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/executor.go#L919-L948)
- [`internal/generate/run.go:1419-1466`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1419-L1466)
- [`internal/generate/run_cost.go:10-39`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run_cost.go#L10-L39)
- [`internal/generate/run_cost.go:40-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run_cost.go#L40-L79)
- [`internal/generate/run.go:601-621`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L601-L621)
- [`internal/generate/run.go:624-733`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L624-L733)
- [`internal/generate/run.go:1377-1405`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1377-L1405)
- [`internal/generate/run_test.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run_test.go)
- [`internal/generate/scheduler_stream_test.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/scheduler_stream_test.go)

</details>
