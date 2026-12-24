# In-Memory BM25F Index and Tokenization

> Documents RepoWiki's immutable per-invocation BM25F search index, section-level snippet matcher, identifier/CJK tokenizer, and token estimator in internal/index, plus how internal/engine/retrieve.go uses EstimateTokens to enforce progressive output budgets. Read this before changing ranking weights, query splitting, snippet extraction, or budget calculations.

## Responsibility and Lifecycle

Package `index` ranks knowledge entries for a query and estimates output sizes for progressive loading. It intentionally rebuilds an immutable in-memory BM25F index from entry files on each invocation instead of maintaining a persistent index on disk: knowledge directories are small (tens to a few thousand entries), the package comment notes builds take milliseconds (pointing to the repository benchmark doc, not re-verified here), and having no on-disk index removes corruption, schema migration, and cross-agent locking ([`internal/index/tokenize.go:1-6`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L1-L6)).

```mermaid
flowchart LR
  D[index.Doc] -->|Build + field weights| T[eachToken / emitWord / emitCJK]
  T -->|tf, length, df, avgLen| IX[immutable index.Index]
  Q[query string] --> QT[QueryTerms]
  QT --> S[Index.Search + keep + IDF + coverage]
  IX --> S
  S --> H[index.Hit list]
  H --> MS[MatchSections + ownText + clip]
  ET[EstimateTokens] --> B[retrieve.go: Overview / Search / Read / Sources]
```

`index.Doc` pairs a `*knowledge.Entry` with parsed `[]knowledge.Section` ([`internal/index/index.go:26-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L26-L43)). `Index` stores per-document weighted term frequencies (`docStats.tf`) and total weighted length (`docStats.length`), corpus document frequencies (`df`), and average document length (`avgLen`); `Len` returns `len(ix.docs)` ([`internal/index/index.go:45-84`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L45-L84)). See `knowledge-engine` and `knowledge-engine/engine-and-retrieval` for how `engine.Engine` caches and lazily constructs the index once per open engine.

## BM25F Index Construction and Weights

`Build(docs []*Doc) *Index` computes a single weighted term-frequency map and weighted document length per entry via `eachToken`, rather than normalizing lengths separately per field ([`internal/index/index.go:45-84`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L45-L84)). Field weights and BM25F constants are defined at package level ([`internal/index/index.go:11-24`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L11-L24)):

| Field / Constant | Value | Input passed to `eachToken` |
|---|---|---|
| `wTitle` | `4.0` | `e.Title` |
| `wID` | `3.0` | `strings.ReplaceAll(e.ID, "/", " ")` |
| `wTags` | `3.0` | `strings.Join(e.Tags, " ")` |
| `wSummary` | `2.0` | `e.Summary` |
| `wHeadings` | `2.0` | non-empty `s.Heading` across `d.Sections`, joined by `" "` |
| `wPaths` | `1.5` | `append(e.SourcePaths(), e.Scope...)`, joined by `" "` |
| `wBody` | `1.0` | `e.Body` |
| `k1` / `b` | `1.2` / `0.75` | BM25 saturation and length-normalization parameters |

After all fields of a document are accumulated, `ix.df[t]` increments once per distinct term in `st.tf` (so a term occurring in multiple fields counts once toward document frequency). When `len(docs) > 0`, `ix.avgLen` is set to the mean weighted length; empty or `nil` input yields an empty index with `avgLen == 0` ([`internal/index/index.go:45-84`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L45-L84)).

## Search Scoring, Filtering, and Tie-Breaking

`QueryTerms(q)` calls `Tokenize(q)` and deduplicates terms while preserving first-seen order; stop-word-only or blank queries return `nil` ([`internal/index/index.go:86-114`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L86-L114)).

`(*Index).Search(query string, keep func(*Doc) bool) []Hit` returns `nil` when `QueryTerms(query)` is empty ([`internal/index/index.go:116-159`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L116-L159)). For non-empty terms:

1. Computes non-negative IDF once per term over all `n = float64(len(ix.docs))` entries: `math.Log(1 + (n-df+0.5)/(df+0.5))`. Because IDF runs before `keep`, filtering never shifts term weights.
2. Skips any document rejected by `keep` (`nil` keeps all).
3. Computes length normalization `norm = k1 * (1 - b + b*st.length/math.Max(ix.avgLen, 1))` and sums `idf[j] * tf * (k1 + 1) / (tf + norm)` over matching terms (`tf > 0`). Documents with `matched == 0` are omitted.
4. Multiplies the raw score by the query-term coverage factor `0.5 + 0.5*float64(matched)/float64(len(terms))`, favoring entries matching more query terms.
5. Sorts hits with `sort.SliceStable` by descending `Score`, breaking ties by ascending `Doc.Entry.ID` so results do not depend on input order.

`Search` leaves `Hit.Sections` unset; callers request section snippets separately with `MatchSections`. In [`internal/engine/retrieve.go:198-281`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L198-L281), `Engine.Search` passes a `keep` predicate enforcing `Kinds` and `coverage(d.Entry, p) > 0`, and bypasses the index completely for path-only queries (`o.Query == ""`).

## Section Matching and Snippet Clipping

`MatchSections(d *Doc, query string, max int) []SectionHit` returns up to `max` matching sections ordered by descending score, returning `nil` if `QueryTerms(query)` is empty or `max <= 0` ([`internal/index/index.go:161-212`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L161-L212)).

- **No double-counting**: Each section is scanned over `ownText(d.Sections, i)`, which trims `s.Text` at `secs[i+1].StartLine - s.StartLine` lines whenever the next section starts within `s.EndLine` ([`internal/index/index.go:214-237`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L214-L237)). Without `ownText`, a match inside a subsection would also match its ancestor sections.
- **Line and heading scoring**: Each line is tokenized with `Tokenize(l)` and counted against the deduplicated `want` set. Line `0` of a section with a non-empty `s.Heading` contributes `2 * float64(c)` to `total`; all other lines contribute `float64(c)`. The final section score is `total / math.Sqrt(float64(len(lines))+1)`.
- **Snippet selection and UTF-8 clipping**: `bestLine` is chosen by the highest raw (unweighted) count `c > best` (ties keep the earliest line). `Line` is `s.StartLine + bestLine`, `Snippet` trims surrounding whitespace and leading `#>-*| ` characters, and `clip(snippet, 160)` truncates at 160 bytes without splitting a multi-byte UTF-8 rune by backing up past continuation bytes (`(s[cut]&0xC0) == 0x80`) before appending `"…"` ([`internal/index/index.go:161-237`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L161-L237)). Ties between sections keep document order via `sort.SliceStable`.

## Tokenization and Token Estimation

`Tokenize(text)` wraps `eachToken(text, emit)` ([`internal/index/tokenize.go:27-39`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L27-L39)), using a 30-word lowercase English `stopWords` map and `isCJK` covering `unicode.Han`, `Hiragana`, `Katakana`, and `Hangul` ([`internal/index/tokenize.go:14-24`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L14-L24)).

- **ASCII fast path (`eachToken`)**: For bytes `< utf8.RuneSelf`, runs of `a-z`, `A-Z`, `0-9`, and `_` form word slices without consulting Unicode tables; all other ASCII bytes flush active word and CJK runs. Non-ASCII runes route CJK characters into `cs`, `unicode.IsLetter`/`IsDigit` into `ws`, and anything else acts as a delimiter ([`internal/index/tokenize.go:40-89`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L40-L89)).
- **Stop-word filtering and `needsSplit`-gated identifier splitting (`emitWord`, `needsSplit`, `splitIdent`)**: `emitWord` lowercases the word and emits it unless it is in `stopWords`. Plain lowercase ASCII words return early because `needsSplit` only returns `true` on non-ASCII bytes, `'_'`, uppercase ASCII letters, or mixed letters and digits ([`internal/index/tokenize.go:91-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L91-L108), [`internal/index/tokenize.go:133-150`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L133-L150)). When splitting runs, `splitIdent` breaks runes at `'_'` (dropping the underscore), lower-to-upper transitions, acronym ends (`HTTPServer` → `HTTP`, `Server`), and letter/digit boundaries ([`internal/index/tokenize.go:152-196`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L152-L196)). When more than one part is produced, `emitWord` lowercases each part and emits it if `len(p) > 1 && !stopWords[p] && p != lw`. Thus `"parseHTTPRequest"` yields `parsehttprequest`, `parse`, `http`, `request`, while `"v2"` keeps only `v2` because `"v"` and `"2"` have length 1.
- **Dictionary-free CJK bigrams (`emitCJK`)**: Consecutive CJK runes emit overlapping two-character slices using byte-offset sliding pointers; a single CJK rune stays a unigram (`"仓库知识"` → `"仓库"`, `"库知"`, `"知识"`; `"中"` → `"中"`) ([`internal/index/tokenize.go:110-131`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L110-L131)).
- **Budget estimation (`EstimateTokens`)**: Counts `1` token per CJK rune and accumulates UTF-8 byte lengths for non-CJK runes, returning `cjk + (other+3)/4` ([`internal/index/tokenize.go:198-210`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L198-L210)).

## Progressive Output Budgets in Retrieval

`internal/engine/retrieve.go` uses `index.EstimateTokens` across every retrieval step, with default caps of `1500` (overview), `2000` (search, limit `8`, `2` sections), `4000` (read), and `3000` (sources); `0` selects the default and negative values disable capping ([`internal/engine/retrieve.go:21-27`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L21-L27)).

- **`Overview`**: Seeds `used := 120`, charges intro entries (`Title+Summary` + 12) and catalog rows (`ID+Title` + 6), and increments `Omitted` for entries past the budget ([`internal/engine/retrieve.go:119-166`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L119-L166)).
- **`Search` and `SearchHit.Cost`**: Charges `ID+Title+Summary` + 16, each section's `Heading+Snippet` + 8, and `4*len(StaleSources)`. At least one hit is always returned even if over budget, with its `Sections` cleared and `Truncated` set ([`internal/engine/retrieve.go:198-290`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L198-L290)).
- **`Read`, `fit`, and `cutToBudget`**: Reports each TOC entry's `Tokens` via `EstimateTokens(s.Text)`, packs non-overlapping section slices until the budget fills (setting `Next` to the first omitted anchor), and falls back to line-by-line truncation when even the first slice exceeds the budget ([`internal/engine/retrieve.go:401-452`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L401-L452), [`internal/engine/retrieve.go:454-504`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L454-L504)).
- **`Sources`**: Charges `EstimateTokens(si.Excerpt+si.Diff) + 10` per source; entries exceeding the budget drop `Excerpt` and `Diff`, set `Truncated`, and append `st.Ref` to `Omitted` ([`internal/engine/retrieve.go:539-579`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/retrieve.go#L539-L579)).

## Verification and Pitfalls

Unit tests in `internal/index/index_test.go` cover field-weight ranking, `keep` filtering, empty/blank/unknown queries, deterministic ID tie-breaking, and `QueryTerms` deduplication ([`internal/index/index_test.go:27-102`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index_test.go#L27-L102)); identifier splitting, path splitting, CJK bigrams/unigrams, and `EstimateTokens` ([`internal/index/index_test.go:104-143`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index_test.go#L104-L143)); and `MatchSections` densest-line selection, heading weighting, `max` capping, and UTF-8-safe 160-byte `clip` ([`internal/index/index_test.go:145-218`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index_test.go#L145-L218)).

Pitfalls to keep in mind when changing this package:
- `stopWords` is English-only and `emitCJK` applies no stop-word filtering ([`internal/index/tokenize.go:14-19`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L14-L19), [`internal/index/tokenize.go:110-131`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L110-L131)).
- `emitWord` discards single-character split parts (`len(p) > 1`), so short suffixes like `v2` only match the unsplit token ([`internal/index/tokenize.go:91-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/tokenize.go#L91-L108)).
- `ownText` assumes `d.Sections` are ordered by `StartLine`; out-of-order sections would mis-slice parent text ([`internal/index/index.go:214-226`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L214-L226)).
- `MatchSections` weights line `0` by `2×` for section ranking, but selects `bestLine` using raw term count `c`, so a body line with more hits can replace the heading as the snippet ([`internal/index/index.go:176-195`](https://github.com/edynasty/RepoWiki/blob/main/internal/index/index.go#L176-L195)).

## Related Pages

- [Knowledge Engine: Entries, Search & Freshness](knowledge-engine)
- [Engine Lifecycle and Progressive Retrieval](knowledge-engine--engine-and-retrieval)
- [Knowledge Entry Contract and Validation](knowledge-engine--knowledge-entry-contract)
- [Anchoring and Retrieval Benchmarks](testing-and-benchmarks--anchoring-and-retrieval)
