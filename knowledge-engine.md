# Knowledge Engine: Entries, Search & Freshness

> The engine is RepoWiki's single gateway: it loads entries, evaluates their freshness against the working tree, ranks them with an in-memory BM25F index under token budgets, and publishes submissions only after validation and evidence stamping. Read it before changing entry schema, retrieval output, staleness semantics, or the update plan.

**Kind:** `module` · **Entry ID:** `knowledge-engine` · **Tags:** `engine` `knowledge` `search` `bm25` `freshness` `publish` `evidence` `plan`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

Every front end (CLI, skills, hooks, generators) goes through `engine.Engine`
(`internal/engine/engine.go:1-5`). An engine is one open project: it wraps
`project.Project`, a policy-checked file root (`fsx.Root`), the atomic
knowledge store (`modules/store`), and one `evidence.Checker` bound to the
root's file inventory (`internal/engine/engine.go:62-79`). Entries load lazily
once per engine into `Item`s (id, file, parsed `Entry`, sections, cached
freshness); the BM25F index builds on first `Search` only, so `read`,
`sources`, `status` skip ranking cost (`internal/engine/engine.go:100-145`).
After publishing, `Reset` drops the cache so the next call sees the new
files (`internal/engine/engine.go:93-98`).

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
errors, and `basis` never upgrades silently (`internal/knowledge/entry.go:23-37`,
`66-83`). Header fields include `Scope` (path globs the entry owns, driving
coverage and drift detection), `Sources` (exactly one of `Path`/`URL`/`Note`;
`Hash` and `Anchor` are written by RepoWiki, never trusted from a submitter),
`Managed` (rewritable when stale vs curated-only-flag), `Origin` and
`ScopeState` stamps (`internal/knowledge/entry.go:207-228`). IDs are
lowercase `a-z0-9` segments joined by `-_.`, file name is `id.md`
(`internal/knowledge/entry.go:324-344`). `Parse` splits the `---` header
strictly (YAML `KnownFields`), normalizes CRLF, and renumbers YAML error
lines to file lines; `Render` fixes field order so a rewrite of an unchanged
entry is byte-identical (`internal/knowledge/entry.go:233-321`). Structural
rules live in `knowledge.ValidateStructure` with limits: title ≤120, summary
≤600, 16 tags, body warns at 24 KB / hard limit 128 KB, 64 sources —
entries are read piecemeal by agents, so size defeats progressive loading
(`internal/knowledge/validate.go:65-100`).

## BM25F indexing and tokenization

The index is in-memory and rebuilt per invocation: knowledge directories are
small, and a persistent index would mean corruption, migration and locking
(`internal/index/tokenize.go:1-6`). `index.Build` applies field weights —
title 4.0, id/tags 3.0, summary/headings 2.0, cited paths 1.5, body 1.0,
with k1=1.2, b=0.75 (`internal/index/index.go:11-24`). `Search` scores
standard BM25F and multiplies by `0.5 + 0.5*matched/query-terms` to prefer
entries covering more of the query (`internal/index/index.go:116-159`).
`Tokenize` lower-cases runs of letters/digits, splits identifiers at
camelCase/snake/digit boundaries (`parseHTTPRequest` → `parse`, `http`,
`request`), and turns CJK runs into overlapping character bigrams — no
dictionary needed, matches any 2+ char substring
(`internal/index/tokenize.go:26-108`). `MatchSections` returns up to N best
sections with a ≤160-char snippet from the best-matching line, using
`ownText` so a parent section never double-reports its subsections
(`internal/index/index.go:161-226`).

## Bounded retrieval and progressive loading

All output is token-budgeted with `index.EstimateTokens`. Defaults:
search budget 3000 / limit 8 / 2 sections; read 4000; sources 3000
(`internal/engine/retrieve.go:24-27`, `197-213`, `396-442`). `Search`
accumulates cost per hit (`SearchHit.Cost`), always returns at least the
first hit even when it cannot fit (snippets dropped, `truncated` set), and
stops at the limit
(`internal/engine/retrieve.go:249-288`). `Overview` prints
overview/architecture summaries first, then an id+title catalog by kind until
the budget is spent, counting `Omitted` (`internal/engine/retrieve.go:115-165`).
`Read` returns the whole entry or one section anchor: when content does not
fit the budget, whole sections are returned in order and `Next` names the
first section left out; if even the first section does not fit it is cut at
line granularity with a truncation marker
(`internal/engine/retrieve.go:393-494`). `Sources` shows excerpts/diffs of
cited sources, attaching a file's git diff once to its first changed source,
and lists `Omitted` refs that did not fit the budget
(`internal/engine/retrieve.go:496-569`). `Editable` returns the entry in
author form: stamps removed, header sources that only repeat a body citation
dropped, so editing the body edits the evidence
(`internal/engine/retrieve.go:369-391`, `internal/evidence/freshness.go:469-511`).

## Publish path: validation, stamping, atomic submit

`Engine.Submit` processes entries as one all-or-nothing publication
(`internal/engine/submit.go:157-301`). Per entry: `Checker.Stamp` runs first
and folds body citations into `Sources` (deduped by path+lines; a bare
mention is not folded when the file already has ranged evidence), records the
current hash, an anchor for ranged citations, and `ScopeState`; unresolvable
explicit citations or files excluded by policy are errors
(`internal/evidence/freshness.go:260-310`, `409-467`). Then structural
validation, optional `AuthorizeSources`, a read-hash guard (a cited file that
changed after the author read it is rejected as `source_changed`), duplicate
id, `basis: confirmed` without `--confirmed`, and the curated guard:
replacing an unmanaged entry needs `--force` unless identical
(`internal/engine/submit.go:187-247`). New entries are managed by default,
except human-authored/`--curated` ones; refreshes keep the previous
management decision (`internal/engine/submit.go:217-230`). Anything over
`store.MaxEntryBytes` rejects the whole submission; accepted changes publish
atomically via `Store.Publish` (each carrying an optional `IfMatch` revision
check), then the engine resets. `DryRun` validates and stamps without
publishing (`internal/engine/submit.go:248-300`). Submissions parse as
Markdown or strict JSON — unknown fields and trailing text are errors
(`internal/engine/submit.go:64-138`). `Verify` is stateless: parse +
structure + reference resolution only; evidence that resolved once and since
changed is reported as staleness, not an integrity error
(`internal/engine/verify.go:37-111`).

## Stale/drift detection

Freshness needs no git: each file source carries a content hash and a block
anchor, so uncommitted edits and other branches are judged correctly
(`internal/evidence/anchor.go:1-17`). Anchors combine FNV-1a line hashes with
a polynomial rolling hash, and `locate` finds a moved block's new position in
one pass, preferring the occurrence nearest the recorded start
(`internal/evidence/anchor.go:32-99`). `Checker.Check` per source: same
hash → `ok`; block text unchanged but file changed elsewhere → `in_place`
(fresh); block relocated → `moved` (fresh, `Current` lines reported);
content changed → `changed`; file gone/unreadable → `missing`; file now
excluded by ignore/security policy → `excluded` (ignore-rule changes thus
invalidate citations and make entries stale); no recorded hash → `unhashed`.
An entry is `stale` on changed/missing/excluded, `unknown` when no file
source is checkable, and drift (scope membership count + 16-hex hash of
matched files) is reported separately — it signals possible coverage loss
but never staleness by itself
(`internal/evidence/freshness.go:139-254`, `22-59`).

## Incremental update planning

`plan.Build` is deterministic, model-free, and drives `rwiki update`.
Inputs: the file inventory plus each existing entry as `Existing` (scope,
managed, stale sources, drifted flag, cited files)
(`internal/plan/plan.go:42-76`). Task actions: `create` for undiscovered
modules (ranked "read first" files via `rankFiles`, 12 max), architecture
(phase 2, built on module entries), overview (phase 3), testing and one
`decision` per ADR (phase 4, ids disambiguated by nearest parent dir)
(`internal/plan/plan.go:79-165`, `188-219`). Existing managed entries get
`refresh` tasks (phase 0) when stale, or `extend` tasks when scope drifted
(`internal/plan/plan.go:144-161`). Curated entries are planned only when
`IncludeCurated` and are never auto-executed. Each task brief names the exact
commands to use — `rwiki read <id> --editable` plus `rwiki sources <id>
--diff` for refresh, uncited scope files for extend — and `Coverage`
reports what percent of non-test code files fall under module-entry scopes,
which `status`-style output surfaces alongside fresh/stale/unknown counts
(`internal/engine/retrieve.go:69-98`). Module discovery classifies code by
extension/manifest/test heuristics and skips non-module directories such as
docs, examples and benchmarks
(`internal/plan/layout.go:22-78`).

## Pitfalls

- `Stamp` must run before structural validation: rules like "basis source
  needs a file source" only see the folded citations afterward
  (`internal/engine/submit.go:191-195`).
- Ranged citations over files >8 MiB cannot get anchors, so relocation
  cannot be detected and they read as `changed`
  (`internal/evidence/freshness.go:99-122`).
- `Read` section matching is by anchor; a missing section is a
  `not_found` error whose hint points to `--toc`
  (`internal/engine/retrieve.go:427-429`).

<details>
<summary>Cited Source Files (40)</summary>

- [`internal/engine/engine.go:24-49`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L24-L49)
- [`internal/engine/retrieve.go:24-27`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L24-L27)
- [`internal/engine/engine.go:1-5`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L1-L5)
- [`internal/engine/engine.go:62-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L62-L79)
- [`internal/engine/engine.go:100-145`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L100-L145)
- [`internal/engine/engine.go:93-98`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L93-L98)
- [`internal/knowledge/entry.go:23-37`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L23-L37)
- [`internal/knowledge/entry.go:207-228`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L207-L228)
- [`internal/knowledge/entry.go:324-344`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L324-L344)
- [`internal/knowledge/entry.go:233-321`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L233-L321)
- [`internal/knowledge/validate.go:65-100`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L65-L100)
- [`internal/index/tokenize.go:1-6`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L1-L6)
- [`internal/index/index.go:11-24`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L11-L24)
- [`internal/index/index.go:116-159`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L116-L159)
- [`internal/index/tokenize.go:26-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L26-L108)
- [`internal/index/index.go:161-226`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L161-L226)
- [`internal/engine/retrieve.go:249-288`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L249-L288)
- [`internal/engine/retrieve.go:115-165`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L115-L165)
- [`internal/engine/retrieve.go:393-494`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L393-L494)
- [`internal/engine/retrieve.go:496-569`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L496-L569)
- [`internal/engine/retrieve.go:369-391`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L369-L391)
- [`internal/evidence/freshness.go:469-511`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L469-L511)
- [`internal/engine/submit.go:157-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L157-L301)
- [`internal/evidence/freshness.go:260-310`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L260-L310)
- [`internal/engine/submit.go:187-247`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L187-L247)
- [`internal/engine/submit.go:217-230`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L217-L230)
- [`internal/engine/submit.go:248-300`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L248-L300)
- [`internal/engine/submit.go:64-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L64-L138)
- [`internal/engine/verify.go:37-111`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/verify.go#L37-L111)
- [`internal/evidence/anchor.go:1-17`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/anchor.go#L1-L17)
- [`internal/evidence/anchor.go:32-99`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/anchor.go#L32-L99)
- [`internal/evidence/freshness.go:139-254`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L139-L254)
- [`internal/plan/plan.go:42-76`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L42-L76)
- [`internal/plan/plan.go:79-165`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L79-L165)
- [`internal/plan/plan.go:144-161`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L144-L161)
- [`internal/engine/retrieve.go:69-98`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L69-L98)
- [`internal/plan/layout.go:22-78`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L22-L78)
- [`internal/engine/submit.go:191-195`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/submit.go#L191-L195)
- [`internal/evidence/freshness.go:99-122`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L99-L122)
- [`internal/engine/retrieve.go:427-429`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L427-L429)

</details>
