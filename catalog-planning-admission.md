# Catalog Planning & Admission

> How a target repository becomes a generation plan: progressive LLM catalog planning in internal/generate/catalog.go, hint/outline assembly in outline.go, and the admission gates (ignore policy, read-file byte caps, context-token budget, revision/TOCTOU evidence) that decide which files and requests may enter the knowledge store, with outcomes recorded for later incremental diffing.

**Kind:** `workflow` · **Entry ID:** `generation-and-llm/catalog-planning-admission` · **Tags:** `catalog` `planning` `admission` `hints` `freshness` `llm` `incremental`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Catalog discovery & structuring

`PlanProgressiveCatalog` (`internal/generate/catalog.go:55-131`) builds a Qoder-style multi-level wiki catalog from a target repo in one Level-0 call plus iterative expansions, driven by `CatalogPlanOptions` (`internal/generate/catalog.go:25-50`): depth is capped at 4, concurrency at 4, and entries at `defaultCatalogMaxEntries`.

1. **Digests, not source dumps.** `buildRepoDigest` buckets non-test files by top-2-level directory, sorts by total bytes, shows the top 65 buckets plus up to 3 root README/manifest excerpts capped by `trimLines` (`internal/generate/catalog.go:461-543`). Child expansions get a narrower `buildScopeDigest` over the parent's scope globs (`internal/generate/catalog.go:545-598`).
2. **Level 0.** `buildLevel0Prompt` asks for 4–9 top-level chapters and seeds it with up to 30 modules from the baseline `plan.Result` (`internal/generate/catalog.go:401-439`). The system prompt enforces strict-JSON output, kebab-case slugs, fixed kind vocabulary, and real file paths only (`internal/generate/catalog.go:401-418`). If the model omits `overview`, a synthetic root node is prepended with a localized brief (`internal/generate/catalog.go:132-150`).
3. **Progressive expansion.** For each level 1..maxDepth, expandable parents are gated by `shouldExpandNode` scope thresholds: level 1 needs ≥6 code files or ≥2 subdirs, level 2 needs ≥18 files and ≥2 subdirs, deeper levels ≥45 (`internal/generate/catalog.go:366-399`). Parents expand concurrently; each child prompt carries the parent's scope digest, the existing ID list, and a per-parent child cap of `min(6, remaining)` (`internal/generate/catalog.go:157-276`). Expansion stops early when no node is added at a level.
4. **Sanitization.** `sanitizeCatalogNode` slugifies (falling back to `section-N`), prefixes the ID with the parent's, deduplicates with `-2`…`-49` suffixes, validates against `knowledge.ValidID`, normalizes the kind (overview/architecture forced for those IDs, else default `module`), forces `Expandable` false when the scope is empty, and validates reads via `validateReadFiles` (`internal/generate/catalog.go:647-718`). `sanitizeScopes` turns raw prefixes into globs (`/`-suffixed), deduplicates, and drops anything `fsx.CompileGlob` rejects — this is the handoff point to the ignore-policy/compilation layer (`internal/generate/catalog.go:734-757`). `parseCatalogNodes` tolerates markdown fences, a `{"nodes": [...]}` envelope, or a bare array (`internal/generate/catalog.go:611-645`).
5. **Read-file fallback.** When a node gets fewer than two valid read files, `fallbackReadFiles` scores scope-matching files — README 100, manifest 80, code 40 minus 3 per path depth, SQL 5 — skips tests and files over `maxCatalogReadBytes`, and returns up to 8 (`internal/generate/catalog.go:787-829`). `validateReadFiles` keeps only paths present in the project file index, caps at 10 (`internal/generate/catalog.go:759-785`).

## From catalog entry to generation unit

`CatalogToTasks` (`internal/generate/catalog.go:302-343`) converts persisted `observe.CatalogNode`s into `plan.Task` items: IDs already present in the knowledge store (an `existing` set built from `eng.Items()` in `internal/generate/run.go:262-270`) are skipped so incremental runs only create new entries; phases order overview=0, L0=1, L1=2, L2+=3. The complete `CatalogPlan` is persisted to the observe store and reloaded on the next run instead of being re-planned, unless `ReplanCatalog` or a language change applies (`internal/generate/run.go:283-305`). This file-per-entry persistence is exactly the "files as the store" decision of [ADR-0002](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0002-files-as-the-knowledge-store.md), which rejects the SQLite baseline in favor of `.repowiki/knowledge/<id>.md` entries published atomically.

## Outline assembly for each task

`runner.prepare` (`internal/generate/run.go:1055-1134`) builds the per-task request:

- `ReadHints: buildReadHints(e.Root, t.Read)` — hints summarize each recommended file's line count and (for large Go files ≥ `minOutlineGoLines`) top-level symbol spans (`SymbolSpan`, `FileHint`, `internal/generate/outline.go:30-43`).
- `IgnoreSummary: e.Root.Policy.PromptSummary()` — the repository ignore policy is handed to the model as a prompt summary so it knows which paths are excluded; hint paths additionally pass `root.Check` (confinement + ignore) and unreadable/excluded files are simply omitted (`internal/generate/outline.go:116-187`).
- Hint rendering is bounded by `maxReadHintsBytes` total and by `outlineFileLimit`, which aligns outline reading with `read_file`'s byte cap so hints never advertise files `read_file` refuses (`internal/generate/outline.go:45-56`, `internal/generate/outline.go:116-187`). `sanitizeHintPath` escapes control characters in untrusted filenames before they enter the prompt (`internal/generate/outline.go:58-109`).
- For refresh/extend tasks, `prepare` captures the entry revision, builds `carriedEvidence` from the previous verified entry, and when `t.Stale` is non-empty fetches source diffs and calls `buildUpdateHints`, which maps unified-diff hunks to minimal enclosing Go symbol ranges or line spans so the update reads only the affected code (`internal/generate/run.go:1098-1108`, `internal/generate/outline.go:420-471`).
- A hash snapshot of every file in `t.Read` plus the task's scope (up to 2000 paths, via `e.Root.HashFile`) is taken at prepare time; `authorizeEvidence` later re-checks it at submit time so a source changing mid-generation cannot be published (`internal/generate/run.go:1116-1134`, `internal/generate/run.go:1162-1168`). This is the content-hash freshness mechanism of [ADR-0004](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0004-content-hash-freshness.md): each source records a file hash and, for ranges, an anchor hash, and freshness is evaluated on every read (`ok` / `in_place` / `moved` / `changed` / `missing`) rather than against a git baseline.

## Admission outcomes and the evidence carried forward

`carriedEvidence` (`internal/generate/outline.go:775-861`) decides which citations from a prior entry survive into a refresh: `Allows` authorizes a source only when its stamped hash and anchor match the prepare-time snapshot **and** every occurrence sits in a body block that is unchanged with clean sibling dependencies; `moved` sources are deliberately never auto-inherited, only surfaced as re-read hints, and `Hashes()` lets `engine.Submit` enforce TOCTOU consistency on all carried paths, even those outside `t.Scope`/`t.Read`.

The LLM request admission gate is separate from file admission: every `Client.Complete` passes a context-token estimate (`EstimateRequestTokens` vs `effectiveContextTokens`) and a cumulative Meter reservation **before any HTTP dispatch**; over-budget requests fail with `ErrContextBudget` and the meter is not charged. `admission_test.go` verifies the end-to-end contract: with a 280-token `ContextTokens` profile the task ends `StatusFailed` with zero HTTP calls, no meter charge, and no entry published; a legal budget publishes cleanly (`internal/generate/admission_test.go:24-90`).

```mermaid
flowchart LR
  subgraph catalog[Catalog planning catalog.go]
    D1[buildRepoDigest / buildScopeDigest] --> L0[Level-0 prompt + parseCatalogNodes]
    L0 --> S1[sanitizeCatalogNode + validateReadFiles]
    S1 --> EXP{shouldExpandNode?}
    EXP -- expandable --> L1[buildChildLevelPrompt workers]
    L1 --> S1
    EXP -- leaf|cap --> CT[CatalogToTasks skip existing]
  end
  subgraph prepare[Task prepare run.go / outline.go]
    CT --> PR[runner.prepare]
    PR --> RH[buildReadHints ignore Check + byte caps]
    PR --> ST[diff buildUpdateHints if t.Stale]
    PR --> CE[buildCarriedEvidence hash+anchor]
    PR --> SNAP[scope hash snapshot]
  end
  subgraph admit[Admission]
    PR --> EST[EstimateRequestTokens vs ContextTokens]
    EST -- exceed --> REJ[ErrContextBudget no HTTP no meter no publish]
    EST -- pass --> SUB[engine.Submit TOCTOU re-check + publish]
  end
```

## Pitfalls

- L0 catalog failure is fatal (`level 0 catalog returned no valid nodes`); child-level expansion failures are silently dropped and the level terminates when nothing is added (`internal/generate/catalog.go:157-276`).
- `CatalogToTasks` skips existing IDs — a replan only takes effect if entries were deleted or `ReplanCatalog` forces a fresh plan.
- Hint byte budgets degrade in order symbols → line counts → bare path before a file is dropped entirely, so `ReadHints` can be nil even when `t.Read` is non-empty when no file passes (`internal/generate/outline.go:167-185`).

## Related Pages

- [System Architecture & Design Decisions](architecture)

<details>
<summary>Cited Source Files (33)</summary>

- [`internal/generate/catalog.go:25-50`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L25-L50)
- [`docs/adr/0002-files-as-the-knowledge-store.md:34-55`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0002-files-as-the-knowledge-store.md#L34-L55)
- [`docs/adr/0004-content-hash-freshness.md:14-39`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0004-content-hash-freshness.md#L14-L39)
- [`internal/generate/catalog.go:55-131`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L55-L131)
- [`internal/generate/catalog.go:461-543`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L461-L543)
- [`internal/generate/catalog.go:545-598`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L545-L598)
- [`internal/generate/catalog.go:401-439`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L401-L439)
- [`internal/generate/catalog.go:401-418`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L401-L418)
- [`internal/generate/catalog.go:132-150`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L132-L150)
- [`internal/generate/catalog.go:366-399`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L366-L399)
- [`internal/generate/catalog.go:157-276`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L157-L276)
- [`internal/generate/catalog.go:647-718`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L647-L718)
- [`internal/generate/catalog.go:734-757`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L734-L757)
- [`internal/generate/catalog.go:611-645`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L611-L645)
- [`internal/generate/catalog.go:787-829`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L787-L829)
- [`internal/generate/catalog.go:759-785`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L759-L785)
- [`docs/adr/0002-files-as-the-knowledge-store.md`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0002-files-as-the-knowledge-store.md)
- [`internal/generate/catalog.go:302-343`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/catalog.go#L302-L343)
- [`internal/generate/run.go:262-270`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L262-L270)
- [`internal/generate/run.go:283-305`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L283-L305)
- [`internal/generate/run.go:1055-1134`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1055-L1134)
- [`internal/generate/outline.go:30-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/outline.go#L30-L43)
- [`internal/generate/outline.go:116-187`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/outline.go#L116-L187)
- [`internal/generate/outline.go:45-56`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/outline.go#L45-L56)
- [`internal/generate/outline.go:58-109`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/outline.go#L58-L109)
- [`internal/generate/run.go:1098-1108`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1098-L1108)
- [`internal/generate/outline.go:420-471`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/outline.go#L420-L471)
- [`docs/adr/0004-content-hash-freshness.md`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0004-content-hash-freshness.md)
- [`internal/generate/run.go:1116-1134`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1116-L1134)
- [`internal/generate/run.go:1162-1168`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/run.go#L1162-L1168)
- [`internal/generate/outline.go:775-861`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/outline.go#L775-L861)
- [`internal/generate/admission_test.go:24-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/admission_test.go#L24-L90)
- [`internal/generate/outline.go:167-185`](https://github.com/edynasty/RepoWiki/blob/main/internal/generate/outline.go#L167-L185)

</details>
