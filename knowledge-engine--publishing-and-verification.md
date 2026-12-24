# Publish Path: Validation, Stamping & Atomic Submit

> End-to-end lifecycle of a knowledge submission: SubmitOptions gates, Checker.Stamp evidence stamping, structural validation, atomic store.Publish, and post-publish engine Reset; plus the read-only Checker.Resolve verify pass, --strict staleness failure, stable engine.Error codes, did-you-mean id suggestions, and ignore-engine citation invalidation.

## Responsibility

One workflow owns how an `Editable`-form entry becomes a canonical `.rwiki/knowledge/<id>.md` file, and how published entries are re-checked. The engine is the single funnel every front end (CLI, hooks, generators) publishes through; a submission is all-or-nothing — nothing is written unless every entry is accepted ([`internal/engine/submit.go:56-62`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L56-L62)).

## Submit lifecycle (`Engine.Submit`)

1. **Normalize.** `normalize` trims fields, lowercases `kind`/`basis` (default `inferred`), dedupes `tags`/`related`/`scope`, and clears submitter-supplied `Hash`, `Anchor`, `ScopeState` and `Origin` on every source — provenance is engine-computed, never trusted from the submitter ([`internal/engine/submit.go:326-346`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L326-L346)). Missing ids derive from kind+title via `DefaultID` ([`internal/engine/submit.go:140-155`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L140-L155)).
2. **Stamp.** `Checker.Stamp` runs *before* structural validation because it folds body citations into the header sources, which rules like "basis source needs a file source" must see. It records each source's content hash and an anchor for line ranges, and the current scope membership; unstampable sources produce issues and are left unchanged. Excluded or out-of-project paths are hard errors (`source_excluded`) ([`internal/evidence/freshness.go:263-317`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L263-L317)).
3. **Validate.** Stamped issues plus `knowledge.ValidateStructure` (id, kind, title/summary limits, body size/fences, basis rules, source shape) are collected into `knowledge.Issues`; any error rejects the item ([`internal/knowledge/validate.go:95-141`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L95-L141), issue codes at [`internal/knowledge/validate.go:21-48`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L21-L48)). Engine-level gates follow: `ReadHashes` mismatch → `source_changed` ("read it again"), duplicate id in one submission, `basis: confirmed` without `AllowConfirmed`, and replacing a curated (`managed: false`) entry without `Force` → `conflict` ([`internal/engine/submit.go:196-242`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L196-L242)).
4. **Render and gate.** `knowledge.Render` produces canonical bytes; a rendered entry over `store.MaxEntryBytes` is rejected as `entry_too_large` ([`internal/engine/submit.go:262-277`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L262-L277)). Unchanged resubmissions keep the previous `Origin` and produce no change ([`internal/engine/submit.go:250-261`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L250-L261)).
5. **Publish.** Each `IfMatch` revision becomes `store.Change.Check`. `Store.Publish` is a crash-safe multi-file transaction: exclusive lock in the txn dir, recovery of any interrupted publication, IfMatch revision check ([`internal/store/store.go:630-637`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L630-L637)), then content writes, manifest commit and per-file atomic renames inside a pinned `*os.Root` — a crash never leaves a half-written entry ([`internal/store/store.go:586-643`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L586-L643)). A rejected entry or `DryRun` returns `validation_failed` with nothing written ([`internal/engine/submit.go:287-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L287-L301)).
6. **Reset.** On success `Submit` and `Delete` call `e.Reset()`, which drops loaded items, the id map, the search index, and rebuilds a fresh `evidence.Checker` over the current file inventory, so the next call sees the just-published state rather than the pre-publish cache ([`internal/engine/engine.go:99-106`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L99-L106)).

```mermaid
flowchart LR
  A["entries + SubmitOptions"] --> B["normalize + DefaultID"]
  B --> C["Checker.Stamp (hash, anchor, scope state, citation fold)"]
  C --> D["knowledge.ValidateStructure + engine gates"]
  D -->|any error| E["validation_failed, nothing written"]
  D --> F["knowledge.Render + MaxEntryBytes"]
  F --> G["Store.Publish (lock, IfMatch, manifest, atomic renames)"]
  G --> H["Engine.Reset()"]
  H --> I["SubmitResult{Published, Publication}"]
```

## Verify: read-only resolution and `--strict`

`Engine.Verify` never rewrites entries: it runs `Checker.Resolve`, which reports integrity problems only — a source now off-limits by policy (`source_excluded`), a never-resolved source whose recorded line range is unusable, and body citations that resolve but were never recorded ([`internal/evidence/freshness.go:319-365`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L319-L365)). Evidence that resolved once (has a hash) and since changed or vanished is *staleness*, listed in `VerifyResult.Stale`/`Unknown`, not an error ([`internal/engine/verify.go:89-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/verify.go#L89-L108), [`internal/engine/verify.go:37-41`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/verify.go#L37-L41)). The CLI `verify` command exits 1 on errors; with `--strict`, any stale entry also fails with exit code 5 (`ExitStale`) ([`internal/cli/commands_core.go:458-490`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L458-L490), [`internal/cli/cli.go:32`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L32)).

## Stable error codes

`engine.Error` carries a `Code`, `Msg` and `Hint`; the codes (`not_initialized`, `not_found`, `invalid_entry`, `invalid_input`, `validation_failed`, `conflict`, `busy`, `no_executor`, `budget_exhausted`, `executor_failed`, `internal`, `source_changed`) are part of the CLI contract, and `CodeOf` maps arbitrary errors — including `project.ErrNotInitialized` and `store.ErrNotFound`/`ErrBusy`/`ErrConflict` — onto them ([`internal/engine/engine.go:291-336`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L291-L336)).

## Unknown-id suggestions

`Item(id)` for a missing id returns `not_found` plus a "did you mean" hint from `closestIDs`: every entry id within edit distance `len(id)/2+2` (or sharing the same base path segment) is ranked by Levenshtein distance then lexicographically, top 3 shown ([`internal/engine/engine.go:197-210`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L197-L210), [`internal/engine/engine.go:236-268`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L236-L268), distance implementation at [`internal/engine/engine.go:270-289`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L270-L289)).

## Ignore-engine invalidation

Requirement: once a previously valid cited file becomes excluded by `.rwikiignore`/`.repowikiignore` (or gitignore), citations to it are invalidated. The test drives the full loop: after writing the ignore rule and reopening the engine, `ExplainPath` reports the file excluded via the `rwikiignore` tier; `Status` flips the entry to stale; `Verify` raises `source_excluded` errors; `Plan` schedules a refresh task; and resubmitting the entry citing the excluded file is refused by `Submit` ([`internal/engine/ignore_invalidation_test.go:16-114`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/ignore_invalidation_test.go#L16-L114)). The mechanism is shared: `Checker.file` surfaces `fsx.ErrExcluded`/`fsx.ErrOutside` from the policy-checked root, and both `Stamp` and `Resolve` map it to `source_excluded` ([`internal/evidence/freshness.go:285-294`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L285-L294), [`internal/evidence/freshness.go:345-351`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L345-L351)).

## Submission parsing, authorization, and related resolution

- `ParseSubmission` accepts a Markdown entry file or exactly one complete JSON value (single object, array, or `{"entries":[...]}` wrapper), using `decodeJSON` (`DisallowUnknownFields`) to reject unknown fields and `requireEntries` to reject `null` elements ([`internal/engine/submit.go:64-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L64-L138)).
- `SubmitOptions` adds `AuthorizeSources` (invoked after structural validation passes on stamped entries) to validate executor source authorization, alongside `By`, `Run`, `Curated`, `Force`, `AllowConfirmed`, `DryRun`, `IfMatch`, and `ReadHashes` ([`internal/engine/submit.go:16-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L16-L43)). New entries submitted with `By: "human"` are stored as curated (`managed: false`) just like `Curated: true`, while updates keep the existing entry's `Managed` flag ([`internal/engine/submit.go:196-242`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L196-L242)).
- Both `Submit` and `Verify` resolve `related` warnings through `relatedResolver.known`, which suppresses warnings for existing entries, entries in the same submission, `plan.ActionCreate` tasks computed without freshness hashing, and node ids read from the progressive catalog (`observe.WorktreeStore.ReadCatalog`) ([`internal/engine/plan.go:67-102`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L67-L102)).

## Loading boundary and feature-branch preview overlay

`Engine.load` reads every canonical entry through `e.Store.Files()` and `e.Store.Read(f.ID)` rather than direct filesystem reads. When `DisablePreviewOverlay` is false and `e.P.Git` is non-nil, it also overlays branch-local preview entries from `project.PreviewDir(e.P.StateDir(), branch)` onto `e.items`/`e.byID`, marks them `Preview: true`, and re-sorts `e.items` by id ([`internal/engine/engine.go:108-171`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L108-L171)).

## Status, planning, and freshness caching

- `Engine.Status` returns `Next: ["rwiki init"]` if uninitialized; otherwise it tallies counts, collects dirty non-`.rwiki/` paths from `Git.Status` (stripped of `e.P.RelRoot()`), reports invalid file names (`id_invalid`) and parse failures (`parse_failed`), flags stale entries whose stale source file is dirty in `Uncommitted`, lists `Unknown` entries, and suggests `rwiki generate`, `rwiki update`, or `rwiki verify` ([`internal/engine/status.go:35-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/status.go#L35-L93)).
- `Engine.ProjectFiles` lists policy-allowed paths and sizes from `e.Root`, `Engine.Plan` builds `plan.Result` with freshness checking enabled (internal `plan` skips hashing when `freshness` is false), and `Summary` aggregates `ActionCreate`, `ActionRefresh`, and `ActionExtend` counts into `PlanSummary` ([`internal/engine/plan.go:12-65`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L12-L65), [`internal/engine/plan.go:104-118`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L104-L118)).
- `Engine.Freshness` caches the full `checker.Check` result (including scope drift), while `Engine.FreshnessSources` calls `checker.CheckSources` without scanning the full repository inventory for drift ([`internal/engine/engine.go:212-234`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L212-L234)).

## Retrieval, editable round-trip, and safe diffs

- `Engine.Overview` always emits `overview` and `architecture` entries with summaries in `Intro`, then adds remaining entries as id/title `CatalogGroup` items ordered by `knowledge.Kinds` within the token budget, counting skipped items in `Omitted` ([`internal/engine/retrieve.go:119-166`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L119-L166)).
- `Engine.Search` requires a query or path, validates `fsx.Clean(o.Path)` and `o.Kinds`, queries the lazy BM25F index (or ranks by `coverage`: `3` direct citation, `2` scope match, `1` descendant citation or static scope prefix), attaches matching section snippets and `StaleSources`, and always returns at least the first hit while clearing its snippets and setting `Truncated: true` if over budget ([`internal/engine/retrieve.go:198-281`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L198-L281), [`internal/engine/retrieve.go:300-319`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L300-L319)).
- `Engine.Editable` renders the entry stripped of engine stamps (`evidence.Editable`) for round-trip edits; `Engine.Read` supports `NoDrift` (uses `FreshnessSources`), optional `Section` scoping with subsections, and budget truncation returning the `Next` anchor ([`internal/engine/retrieve.go:386-452`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L386-L452)).
- `Engine.Sources` returns source statuses with optional line-numbered excerpts (omitted for `SourceMissing`/`SourceExcluded`) and git diffs attached at most once per changed/missing file, recording budget-dropped refs in `Omitted` ([`internal/engine/retrieve.go:539-579`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L539-L579)). `sourceDiff` verifies that `en.Origin.Commit` exists, `e.Root.Check(p)` passes, the work-tree path (if present) is a regular file, and the origin commit entry is `"blob"` (or absent if the file exists locally) so directories cannot pull excluded files into `Git.Diff` ([`internal/engine/retrieve.go:608-647`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L608-L647)).

## Engine test coverage

- `TestParseSubmission` verifies Markdown, single-object, array, spaced/wrapped `{"entries":[...]}` decoding, trailing-text rejection, unknown-field rejection, and `null`-element rejection ([`internal/engine/engine_test.go:463-508`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine_test.go#L463-L508)).
- `TestContractAEngineLoadUsesStoreReadBoundary` verifies that `Engine.load` rejects oversized (`>4MiB`) files via `Store.Read` and classifies symlinked entries pointing outside `e.Store.Dir` as invalid without leaking sentinel content ([`internal/engine/knowledge_boundary_test.go:13-83`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/knowledge_boundary_test.go#L13-L83)).
- `TestFeatureBranchPreviewOverlayComposesOverMainWiki` verifies that feature-branch preview entries override matching ids and add new entries with `Preview: true` while `main` remains isolated ([`internal/engine/preview_overlay_test.go:15-88`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/preview_overlay_test.go#L15-L88)).
- `TestBodyCitationIssuesNameTheLine` verifies unstampable inline citations report `field: "body"` with the body line number rather than a synthetic source index ([`internal/engine/search_read_test.go:411-435`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/search_read_test.go#L411-L435)).
- `TestResetClearsFreshnessCache` verifies cached `Item` freshness stays stable until `Reset` rebuilds the checker ([`internal/engine/status_plan_test.go:17-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/status_plan_test.go#L17-L43)).

## Related Pages

- [Engine Lifecycle and Progressive Retrieval](knowledge-engine--engine-and-retrieval)
- [Transactional Knowledge Store](storage-and-policy--transactional-knowledge-store)
- [Evidence Anchoring, Freshness, and Drift](knowledge-engine--evidence-and-freshness)
- [Knowledge Entry Contract and Validation](knowledge-engine--knowledge-entry-contract)
- [Ignore Policy, Globbing, and Secrets](storage-and-policy--ignore-policy-and-secrets)
- [Module Discovery and Phased Task Planning](knowledge-engine--discovery-and-planning)
- [In-Memory BM25F Index and Tokenization](knowledge-engine--bm25f-search-index)
