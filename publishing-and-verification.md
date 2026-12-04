# Publish Path: Validation, Stamping & Atomic Submit

> End-to-end lifecycle of a knowledge submission: SubmitOptions gates, Checker.Stamp evidence stamping, structural validation, atomic store.Publish, and post-publish engine Reset; plus the read-only Checker.Resolve verify pass, --strict staleness failure, stable engine.Error codes, did-you-mean id suggestions, and ignore-engine citation invalidation.

**Kind:** `workflow` · **Entry ID:** `knowledge-engine/publishing-and-verification` · **Tags:** `publish` `verify` `stamp` `atomic` `error-codes` `invalidation`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

One workflow owns how an `Editable`-form entry becomes a canonical `.rwiki/knowledge/<id>.md` file, and how published entries are re-checked. The engine is the single funnel every front end (CLI, hooks, generators) publishes through; a submission is all-or-nothing — nothing is written unless every entry is accepted (`internal/engine/submit.go:56-62`).

## Submit lifecycle (`Engine.Submit`)

1. **Normalize.** `normalize` trims fields, lowercases `kind`/`basis` (default `inferred`), dedupes `tags`/`related`/`scope`, and clears submitter-supplied `Hash`, `Anchor`, `ScopeState` and `Origin` on every source — provenance is engine-computed, never trusted from the submitter (`internal/engine/submit.go:326-346`). Missing ids derive from kind+title via `DefaultID` (`internal/engine/submit.go:140-155`).
2. **Stamp.** `Checker.Stamp` runs *before* structural validation because it folds body citations into the header sources, which rules like "basis source needs a file source" must see. It records each source's content hash and an anchor for line ranges, and the current scope membership; unstampable sources produce issues and are left unchanged. Excluded or out-of-project paths are hard errors (`source_excluded`) (`internal/evidence/freshness.go:256-310`).
3. **Validate.** Stamped issues plus `knowledge.ValidateStructure` (id, kind, title/summary limits, body size/fences, basis rules, source shape) are collected into `knowledge.Issues`; any error rejects the item (`internal/knowledge/validate.go:95-141`, issue codes at `internal/knowledge/validate.go:21-48`). Engine-level gates follow: `ReadHashes` mismatch → `source_changed` ("read it again"), duplicate id in one submission, `basis: confirmed` without `AllowConfirmed`, and replacing a curated (`managed: false`) entry without `Force` → `conflict` (`internal/engine/submit.go:196-242`).
4. **Render and gate.** `knowledge.Render` produces canonical bytes; a rendered entry over `store.MaxEntryBytes` is rejected as `entry_too_large` (`internal/engine/submit.go:262-277`). Unchanged resubmissions keep the previous `Origin` and produce no change (`internal/engine/submit.go:250-261`).
5. **Publish.** Each `IfMatch` revision becomes `store.Change.Check`. `Store.Publish` is a crash-safe multi-file transaction: exclusive lock in the txn dir, recovery of any interrupted publication, IfMatch revision check (`internal/store/store.go:630-637`), then content writes, manifest commit and per-file atomic renames inside a pinned `*os.Root` — a crash never leaves a half-written entry (`internal/store/store.go:586-643`). A rejected entry or `DryRun` returns `validation_failed` with nothing written (`internal/engine/submit.go:287-301`).
6. **Reset.** On success `Submit` and `Delete` call `e.Reset()`, which drops loaded items, the id map, the search index, and rebuilds a fresh `evidence.Checker` over the current file inventory, so the next call sees the just-published state rather than the pre-publish cache (`internal/engine/engine.go:91-98`).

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

`Engine.Verify` never rewrites entries: it runs `Checker.Resolve`, which reports integrity problems only — a source now off-limits by policy (`source_excluded`), a never-resolved source whose recorded line range is unusable, and body citations that resolve but were never recorded (`internal/evidence/freshness.go:312-358`). Evidence that resolved once (has a hash) and since changed or vanished is *staleness*, listed in `VerifyResult.Stale`/`Unknown`, not an error (`internal/engine/verify.go:89-108`, `internal/engine/verify.go:37-41`). The CLI `verify` command exits 1 on errors; with `--strict`, any stale entry also fails with exit code 5 (`ExitStale`) (`internal/cli/commands_core.go:457-489`, `internal/cli/cli.go:32`).

## Stable error codes

`engine.Error` carries a `Code`, `Msg` and `Hint`; the codes (`not_initialized`, `not_found`, `invalid_entry`, `invalid_input`, `validation_failed`, `conflict`, `busy`, `no_executor`, `budget_exhausted`, `executor_failed`, `internal`, `source_changed`) are part of the CLI contract, and `CodeOf` maps arbitrary errors — including `project.ErrNotInitialized` and `store.ErrNotFound`/`ErrBusy`/`ErrConflict` — onto them (`internal/engine/engine.go:234-279`).

## Unknown-id suggestions

`Item(id)` for a missing id returns `not_found` plus a "did you mean" hint from `closestIDs`: every entry id within edit distance `len(id)/2+2` (or sharing the same base path segment) is ranked by Levenshtein distance then lexicographically, top 3 shown (`internal/engine/engine.go:155-211`, distance implementation at `internal/engine/engine.go:213-232`).

## Ignore-engine invalidation

Requirement: once a previously valid cited file becomes excluded by `.rwikiignore`/`.repowikiignore` (or gitignore), citations to it are invalidated. The test drives the full loop: after writing the ignore rule and reopening the engine, `ExplainPath` reports the file excluded via the `rwikiignore` tier; `Status` flips the entry to stale; `Verify` raises `source_excluded` errors; `Plan` schedules a refresh task; and resubmitting the entry citing the excluded file is refused by `Submit` (`internal/engine/ignore_invalidation_test.go:16-114`). The mechanism is shared: `Checker.file` surfaces `fsx.ErrExcluded`/`fsx.ErrOutside` from the policy-checked root, and both `Stamp` and `Resolve` map it to `source_excluded` (`internal/evidence/freshness.go:278-287`, `internal/evidence/freshness.go:338-344`).

<details>
<summary>Cited Source Files (24)</summary>

- [`internal/engine/submit.go:56-62`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L56-L62)
- [`internal/engine/submit.go:326-346`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L326-L346)
- [`internal/engine/submit.go:140-155`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L140-L155)
- [`internal/evidence/freshness.go:256-310`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L256-L310)
- [`internal/knowledge/validate.go:95-141`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L95-L141)
- [`internal/knowledge/validate.go:21-48`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L21-L48)
- [`internal/engine/submit.go:196-242`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L196-L242)
- [`internal/engine/submit.go:262-277`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L262-L277)
- [`internal/engine/submit.go:250-261`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L250-L261)
- [`internal/store/store.go:630-637`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L630-L637)
- [`internal/store/store.go:586-643`](https://github.com/edynasty/RepoWiki/blob/main/internal/store/store.go#L586-L643)
- [`internal/engine/submit.go:287-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L287-L301)
- [`internal/engine/engine.go:91-98`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L91-L98)
- [`internal/evidence/freshness.go:312-358`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L312-L358)
- [`internal/engine/verify.go:89-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/verify.go#L89-L108)
- [`internal/engine/verify.go:37-41`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/verify.go#L37-L41)
- [`internal/cli/commands_core.go:457-489`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L457-L489)
- [`internal/cli/cli.go:32`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L32)
- [`internal/engine/engine.go:234-279`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L234-L279)
- [`internal/engine/engine.go:155-211`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L155-L211)
- [`internal/engine/engine.go:213-232`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L213-L232)
- [`internal/engine/ignore_invalidation_test.go:16-114`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/ignore_invalidation_test.go#L16-L114)
- [`internal/evidence/freshness.go:278-287`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L278-L287)
- [`internal/evidence/freshness.go:338-344`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L338-L344)

</details>
