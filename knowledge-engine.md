# Knowledge Engine: Entries, Search & Freshness

> The engine is RepoWiki''s single gateway: it loads entries, evaluates their freshness against the working tree, ranks them with an in-memory BM25F index under token budgets, and publishes submissions only after validation and evidence stamping. Read it before changing entry schema, retrieval output, staleness semantics, or the update plan.

## Responsibility

Every front end (CLI, skills, hooks, generators) goes through `engine.Engine`
([`internal/engine/engine.go:1-5`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L1-L5)). An engine is one open project: it wraps
`project.Project`, a policy-checked file root (`fsx.Root`), the atomic
knowledge store (opened at `p.StoreDir()` with backups under `p.StateDir()`),
and one `evidence.Checker` whose `Inventory` is `e.fileInventory`, lazily
serving a cached list of policy-allowed root files
([`internal/engine/engine.go:24-63`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L24-L63), [`internal/engine/engine.go:76-94`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L76-L94),
[`internal/engine/plan.go:12-55`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L12-L55)). `Engine.DisablePreviewOverlay` disables
overlaying feature-branch local preview entries over the canonical store (used
by sync/push operations), and `Item.Preview` flags items loaded from that
overlay ([`internal/engine/engine.go:24-63`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L24-L63)). Entries load lazily once per
engine into `Item`s (id, file, parsed `Entry`, sections, `Preview`, and two
cached freshness states: `fresh` and `freshSources`); when
`!e.DisablePreviewOverlay && e.P.Git != nil`, `load` composes entries from
`project.PreviewDir(e.P.StateDir(), branch)` for `e.P.EffectiveBranch` on top
of canonical entries (replacing matching IDs, appending new ones, ignoring
`pStore.Files()` errors while storing per-file read/parse errors on `Item.Err`,
and re-sorting by ID). The BM25F index builds on first `Search` only, so
`read`, `sources`, `status` skip ranking cost
([`internal/engine/engine.go:119-198`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L119-L198)). `Engine.Freshness` evaluates full
freshness including scope drift and populates both caches, while
`Engine.FreshnessSources` evaluates cited sources without scanning the full
repository inventory when `Drift` is not reported
([`internal/engine/engine.go:223-245`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L223-L245)). After publishing, `Reset` drops loaded
entries, the index, and cached file state (`files`, `filePaths`) and rebinds
the checker to `e.fileInventory`, so the next call sees the new files
([`internal/engine/engine.go:105-117`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L105-L117)).

```mermaid
flowchart LR
  cli[CLI / agents] --> eng[engine.Engine]
  eng -->|parse| know[knowledge.Entry]
  eng -->|rank| idx[index.Index BM25F]
  eng -->|freshness| ev[evidence.Checker + anchor hashes]
  eng -->|publish atomically| st[store.Store]
  eng -->|planned tasks| pl[plan.Build]
  know -->|citations, limits| val[knowledge.ValidateStructure]
  ev -->|reads via policy root| fsx[fsx.Root]
```

## Entry schema and section model

`knowledge.Entry` is a YAML header plus Markdown body; one closed set of 10
`Kind`s and one closed set of 4 `Basis`es — unknown values are validation
errors, and `basis` never upgrades silently ([`internal/knowledge/entry.go:23-37`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L23-L37),
`66-83`). Header fields include `Scope` (path globs the entry owns, driving
coverage and drift detection), `Sources` (exactly one of `Path`/`URL`/`Note`;
`Hash` and `Anchor` are written by RepoWiki, never trusted from a submitter),
`Managed` (rewritable when stale vs curated-only-flag), `Origin` and
`ScopeState` stamps ([`internal/knowledge/entry.go:207-228`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L207-L228)). IDs are
lowercase `a-z0-9` segments joined by `-_.`, file name is `id.md`
([`internal/knowledge/entry.go:324-344`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L324-L344)). `Parse` splits the `---` header
strictly (YAML `KnownFields`), normalizes CRLF, and renumbers YAML error
lines to file lines; `Render` fixes field order so a rewrite of an unchanged
entry is byte-identical ([`internal/knowledge/entry.go:233-321`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L233-L321)). Structural
rules live in `knowledge.ValidateStructure` with limits: title ≤120, summary
≤600, 16 tags, body warns at 24 KB / hard limit 128 KB, 128 sources —
entries are read piecemeal by agents, so size defeats progressive loading
([`internal/knowledge/validate.go:65-100`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L65-L100)).

## BM25F indexing and tokenization

The index is in-memory and rebuilt per invocation: knowledge directories are
small, and a persistent index would mean corruption, migration and locking
([`internal/index/tokenize.go:1-6`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L1-L6)). `index.Build` applies field weights —
title 4.0, id/tags 3.0, summary/headings 2.0, cited paths 1.5, body 1.0,
with k1=1.2, b=0.75 ([`internal/index/index.go:11-24`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L11-L24)). `Search` scores
standard BM25F and multiplies by `0.5 + 0.5*matched/query-terms` to prefer
entries covering more of the query ([`internal/index/index.go:116-159`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L116-L159)).
`Tokenize` lower-cases runs of letters/digits, splits identifiers at
camelCase/snake/digit boundaries (`parseHTTPRequest` → `parse`, `http`,
`request`), and turns CJK runs into overlapping character bigrams — no
dictionary needed, matches any 2+ char substring
([`internal/index/tokenize.go:26-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L26-L108)). `MatchSections` returns up to N best
sections with a ≤160-char snippet from the best-matching line, using
`ownText` so a parent section never double-reports its subsections
([`internal/index/index.go:161-226`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L161-L226)).

## Bounded retrieval and progressive loading

All output is token-budgeted with `index.EstimateTokens`. Defaults: overview
budget 1500; search budget 2000 / limit 8 / 2 sections; read 4000; sources 3000
([`internal/engine/retrieve.go:21-27`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L21-L27), [`internal/engine/retrieve.go:198-214`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L198-L214),
[`internal/engine/retrieve.go:401-453`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L401-L453)). `Search` accumulates cost per hit
(`SearchHit.Cost`), always returns at least the first hit even when it cannot
fit (snippets dropped, `truncated` set), and stops at the limit
([`internal/engine/retrieve.go:250-289`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L250-L289)). `Overview` prints
overview/architecture summaries first, then an id+title catalog by kind until
the budget is spent, counting `Omitted` ([`internal/engine/retrieve.go:116-166`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L116-L166));
`EntryRef` carries `Preview` (`json:"preview,omitempty"`) populated from
`it.Preview`, and `ref` and `counts` use `FreshnessSources` so listing and
status summaries skip full-repo drift scans ([`internal/engine/retrieve.go:30-46`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L30-L46),
[`internal/engine/retrieve.go:79-99`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L79-L99)). `Read` returns the whole entry or one
section anchor along with per-source `ReadResult.Sources` statuses and optional
`Drift`, and `ReadOptions.NoDrift` selects `FreshnessSources` to skip the
inventory drift scan ([`internal/engine/retrieve.go:339-366`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L339-L366),
[`internal/engine/retrieve.go:401-453`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L401-L453)). When content does not fit the budget,
whole sections are returned in order and `Next` names the first section left
out; if even the first section does not fit it is cut at line granularity with
a truncation marker ([`internal/engine/retrieve.go:398-504`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L398-L504)). `Sources` shows
excerpts/diffs of cited sources, attaching a file's git diff once to its first
changed source, and lists `Omitted` refs that did not fit the budget
([`internal/engine/retrieve.go:506-579`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L506-L579)). `Editable` returns the entry in
author form: stamps removed, header sources that only repeat a body citation
dropped, so editing the body edits the evidence
([`internal/engine/retrieve.go:374-396`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L374-L396), [`internal/evidence/freshness.go:476-518`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L476-L518)).

## Publish path: validation, stamping, atomic submit

`Engine.Submit` processes entries as one all-or-nothing publication
([`internal/engine/submit.go:157-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L157-L301)). Per entry: `Checker.Stamp` runs first
and folds body citations into `Sources` (deduped by path+lines; a bare
mention is not folded when the file already has ranged evidence), records the
current hash, an anchor for ranged citations, and `ScopeState`; unresolvable
explicit citations or files excluded by policy are errors
([`internal/evidence/freshness.go:267-317`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L267-L317), [`internal/evidence/freshness.go:416-474`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L416-L474)).
Then structural validation, optional `AuthorizeSources`, a read-hash guard (a
cited file that changed after the author read it is rejected as
`source_changed`), duplicate id, `basis: confirmed` without `--confirmed`, and
the curated guard: replacing an unmanaged entry needs `--force` unless
identical ([`internal/engine/submit.go:187-247`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L187-L247)). New entries are managed by
default, except human-authored/`--curated` ones; refreshes keep the previous
management decision ([`internal/engine/submit.go:217-230`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L217-L230)). Anything over
`store.MaxEntryBytes` rejects the whole submission; accepted changes publish
atomically via `Store.Publish` (each carrying an optional `IfMatch` revision
check), then the engine resets. `DryRun` validates and stamps without
publishing ([`internal/engine/submit.go:248-300`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L248-L300)). Submissions parse as
Markdown or strict JSON — unknown fields and trailing text are errors
([`internal/engine/submit.go:64-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L64-L138)). `Verify` is stateless: parse +
structure + reference resolution only; evidence that resolved once and since
changed is reported as staleness, not an integrity error
([`internal/engine/verify.go:37-111`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/verify.go#L37-L111)).

## Stale/drift detection

Freshness needs no git: each file source carries a content hash and a block
anchor, so uncommitted edits and other branches are judged correctly
([`internal/evidence/anchor.go:1-17`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/anchor.go#L1-L17)). Anchors combine FNV-1a line hashes with
a polynomial rolling hash, and `locate` finds a moved block's new position in
one pass, preferring the occurrence nearest the recorded start
([`internal/evidence/anchor.go:32-99`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/anchor.go#L32-L99)). `Checker.CheckSources` evaluates each
source without scanning the repository inventory: same hash → `ok`; block text
unchanged but file changed elsewhere → `in_place` (fresh); block relocated →
`moved` (fresh, `Current` lines reported); content changed → `changed`; file
gone/unreadable → `missing`; file now excluded by ignore/security policy →
`excluded` (ignore-rule changes thus invalidate citations and make entries
stale); no recorded hash → `unhashed` ([`internal/evidence/freshness.go:22-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L22-L59),
[`internal/evidence/freshness.go:139-216`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L139-L216)). An entry is `stale` on
changed/missing/excluded, `unknown` when no file source is checkable, and
`Checker.Check` additionally computes drift (scope membership count + 16-hex
hash of matched files), which is reported separately — it signals possible
coverage loss but never staleness by itself
([`internal/evidence/freshness.go:22-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L22-L59), [`internal/evidence/freshness.go:139-216`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L139-L216),
[`internal/evidence/freshness.go:227-261`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L227-L261)).

## Incremental update planning

`plan.Build` is deterministic, model-free, and drives `rwiki update`.
Inputs: the file inventory plus each existing entry as `Existing` (scope,
managed, stale sources, drifted flag, cited files)
([`internal/plan/plan.go:42-76`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L42-L76)). Task actions: `create` for undiscovered
modules (ranked "read first" files via `rankFiles`, 12 max), architecture
(phase 2, built on module entries), overview (phase 3), testing and one
`decision` per ADR (phase 4, ids disambiguated by nearest parent dir)
([`internal/plan/plan.go:79-182`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L79-L182), [`internal/plan/plan.go:205-236`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L205-L236)). A module
is treated as already covered when every non-test code file inside it matches
`existingScopes` collected from entries satisfying `isCoveringEntry` (non-empty
`Scope` and ID neither `overview` nor `architecture`), falling back to probing
`m.Dir + "/x.go"` (or `"x.go"` when `m.Dir == ""`) only when the module has no
non-test code files ([`internal/plan/plan.go:79-182`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L79-L182),
[`internal/plan/plan.go:400-431`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L400-L431)). Existing managed entries get `refresh` tasks
(phase 0) when stale, or `extend` tasks when scope drifted
([`internal/plan/plan.go:161-178`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L161-L178)). Curated entries are planned only when
`IncludeCurated` and are never auto-executed. Each task brief names the exact
commands to use — `rwiki read <id> --editable` plus `rwiki sources <id>
--diff` for refresh, uncited scope files for extend — and `Coverage`
reports what percent of non-test code files fall under covering entries' scopes
(`isCoveringEntry`), which `status`-style output surfaces alongside
fresh/stale/unknown counts ([`internal/plan/plan.go:400-431`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L400-L431),
[`internal/engine/retrieve.go:70-99`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L70-L99)). Module discovery classifies code by
extension/manifest/test heuristics and skips non-module directories such as
docs, examples and benchmarks
([`internal/plan/layout.go:22-78`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L22-L78)).

## Pitfalls

- `Stamp` must run before structural validation: rules like "basis source
  needs a file source" only see the folded citations afterward
  ([`internal/engine/submit.go:191-195`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L191-L195)).
- Ranged citations over files >8 MiB cannot get anchors, so relocation
  cannot be detected and they read as `changed`
  ([`internal/evidence/freshness.go:99-122`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L99-L122)).
- `Read` section matching is by anchor; a missing section is a
  `not_found` error whose hint points to `--toc`
  ([`internal/engine/retrieve.go:437-439`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L437-L439)).
