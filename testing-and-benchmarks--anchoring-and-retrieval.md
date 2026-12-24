# Anchoring and Retrieval Benchmarks

> Documents the two offline quality harnesses under benchmarks/anchoring/ and benchmarks/retrieval/ that measure citation freshness across git history and BM25F retrieval against local embedding models. Read before modifying either harness, interpreting docs/BENCHMARKS.md sections 4-5, or revisiting ADR-0003 or anchor-based line citations.

## Overview

Two standalone offline harnesses back RepoWiki's freshness and search policies
in `docs/BENCHMARKS.md` (see `testing-and-benchmarks` for the rest of the test
and benchmark suite):

- `benchmarks/anchoring/main.go` replays real git history read-only and checks
  sampled line-range citations via `internal/evidence.Checker` against `file`,
  `lines`, and `anchor` staleness policies.
- `benchmarks/retrieval/eval.py` evaluates the real `rwiki search --json`
  command (`bm25` and `bm25:translated`) against three CPU
  `sentence-transformers` embedding models and Reciprocal Rank Fusion hybrids.

```mermaid
flowchart LR
  Repo["Target git repo (read-only)"] --> Anchor["benchmarks/anchoring/main.go"]
  Anchor -->|"internal/evidence.Checker"| AOut["benchmarks/anchoring/results/*.json"]
  KB[".rwiki/knowledge/*.md + queries.json"] --> Eval["benchmarks/retrieval/eval.py"]
  Bin["rwiki search --json"] --> Eval
  Emb["CPU sentence-transformers + RRF_K=60"] --> Eval
  Eval --> ROut["benchmarks/retrieval/results.json"]
  AOut --> Docs["docs/BENCHMARKS.md §5 (anchor policy)"]
  ROut --> Docs4["docs/BENCHMARKS.md §4 (ADR-0003 BM25F)"]
```

## Anchoring harness (`benchmarks/anchoring/`)

### CLI flags and read-only git replay

`main` exposes seven flags: `-repo` (default `.`), `-depth` (default `2000`,
capped to `len(list)/2`), `-n` (default `200` files sampled per horizon),
`-sizes` (default `"10,30,80"`), `-horizons` (default `"1,5,20"`), `-seed`
(default `1`), and `-json` (default `""`), parsing positive integer lists with
`ints` ([`benchmarks/anchoring/main.go:79-105`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L79-L105)).

All git calls pass `-C <repo>` with `GIT_OPTIONAL_LOCKS=0` so the target
repository is never mutated ([`benchmarks/anchoring/main.go:107-116`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L107-L116)). To avoid
spawning a process per file version, `newBlobs` keeps one persistent
`git cat-file --batch` pipe; `(*blobs).get` requests `<rev>:<path>`, validates
the `blob` header, and reads `size+1` bytes including the trailing newline
([`benchmarks/anchoring/main.go:119-165`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L119-L165)).

`run` builds the replay window with:

1. `git rev-list --first-parent HEAD` to pick `base = list[depth]` and
   `head = list[0]` ([`benchmarks/anchoring/main.go:203-216`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L203-L216)).
2. `git log --first-parent --reverse --no-renames --format=>%H --name-status base..HEAD`
   to record `M` (modify) and `D` (delete) events per path; events after a
   file's first `D` are ignored so re-adds do not overwrite deletions, and
   renames appear as deletions ([`benchmarks/anchoring/main.go:218-246`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L218-L246)).
3. `git ls-tree -r --name-only base` filtered by the 20 extensions in
   `sourceExt` (`.go`, `.py`, `.java`, `.kt`, `.scala`, `.c`, `.cc`, `.cpp`,
   `.h`, `.hpp`, `.ts`, `.tsx`, `.js`, `.jsx`, `.vue`, `.rs`, `.cs`, `.rb`,
   `.php`, `.swift`) ([`benchmarks/anchoring/main.go:40-45`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L40-L45),
   [`benchmarks/anchoring/main.go:248-259`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L248-L259)).

### Sampling, stamping, and policy comparison

For each horizon `h`, `run` shuffles candidate files with at least `h` changes
using a deterministic PCG generator (`rand.NewPCG(seed, seed^0x9e3779b97f4a7c15)`),
reads the base blob, skips non-text blobs via `fsx.IsText`, counts normalized
lines (`fsx.Normalize` trimming a final `\n`), and samples one random contiguous
range per `s` in `sizes` where `lines >= s`
([`benchmarks/anchoring/main.go:260-322`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L260-L322)). It writes the blob to a temp file
opened through `fsx.Open(tmp, nil, nil)` and calls
`(&evidence.Checker{Root: root}).Stamp(ctx, e)`
([`benchmarks/anchoring/main.go:268-276`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L268-L276), [`benchmarks/anchoring/main.go:323-330`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L323-L330)).

If the `h`-th change deleted the file, each sampled range increments
`c.N` and `c.Missing` (`deleted`) and skips diffing and timing
([`benchmarks/anchoring/main.go:335-343`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L335-L343)). Otherwise `gitTouched` runs
`git diff -U0 --no-color --ignore-space-at-eol <old>:<path> <new>:<path>` and
matches `hunkRe`: pure insertions (`b == 0`) mark a range touched only when
`r.From <= a && a < r.To` (between two lines of the block), while edits or
deletions (`b > 0`) mark it touched when `a <= r.To && a+b-1 >= r.From`
([`benchmarks/anchoring/main.go:167-201`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L167-L201)).

`run` then writes the new blob, times
`(&evidence.Checker{Root: root}).Check(ctx, e)`, and classifies every citation
in `cell` ([`benchmarks/anchoring/main.go:53-63`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L53-L63),
[`benchmarks/anchoring/main.go:344-400`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L344-L400)):

- `fileStale`: `fsx.HashBytes(old) != fsx.HashBytes(now)`.
- `SourceOK` / `SourceInPlace`: fresh for both `lines` and `anchor`.
- `SourceMoved`: increments `anchorMoved` and `linesStale`; stays fresh for
  `anchor`.
- Any other state: increments `anchorStale` and `linesStale`; sets
  `fresh = false`.
- `relocated`: `touched[i] && fresh` (git diff touched the range, yet anchor
  still found identical text elsewhere).
- `anchorFalseStale`: `!touched[i] && !fresh` (git diff left the range
  untouched, yet anchor reported it changed).
- `checkNsPerCitation`: total `Check` duration divided by non-deleted citation
  checks.

`printReport` prints a Markdown table where `stale: file`, `stale: lines`, and
`stale: anchor` percentages add `c.Missing` to each policy's counter, while the
raw JSON written via `-json` keeps `deleted` separate
([`benchmarks/anchoring/main.go:409-436`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L409-L436)).

### Recorded results layout

Per-repository JSON files live under `benchmarks/anchoring/results/`. Each
report records `repo`, `base`, `head`, `baseDate`, `headDate`, `windowCommits`,
`sourceFilesAtBase`, `sourceFilesModified`, `filesSampledPerHorizon`, `cells`
(keyed `"<size> lines @ +<horizon>"`), and `checkNsPerCitation` — for example
`sub2api` covers 1,348 commits (`2026-06-30` to `2026-12-01`), 2,155 base files,
1,234 modified files, and `183903.1` ns (~183.9 µs) per citation
([`benchmarks/anchoring/results/sub2api.json:1-27`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/results/sub2api.json#L1-L27),
[`benchmarks/anchoring/results/sub2api.json:115-117`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/results/sub2api.json#L115-L117)).

Pooled across five repositories (`sub2api`, `llama.cpp`, `DB-GPT`, `nifi`,
`ant-design-pro`; 4,038 citation checks in [`docs/BENCHMARKS.md:191-265`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L191-L265)):

- `file` marks 100% stale across all sizes and horizons.
- `lines` drifts to 70–79% stale after the 1st change and 94–98% after the 5th.
- `anchor` tracks git closely (44–60% after 1st, 47–81% after 5th, 41–75%
  after 20th), with 0 false-stale alarms and 14 relocated verbatim blocks (0.3%).
- Smaller ranges survive longer: after 1 change, 19% of 10-line blocks vs. 44%
  of 80-line blocks were touched (excluding renames/deletions, which account
  for up to 51% in `DB-GPT`).
- Check latency spans 53–204 µs per citation on Apple M1 Pro.

These findings directly justify RepoWiki's anchor-based line-range citations
and guidance to prefer compact line ranges (`knowledge-engine/evidence-and-freshness`).

## Retrieval harness (`benchmarks/retrieval/`)

### Entry chunking, CLI invocation, and models

`eval.py` takes `--rwiki` (alias `--repowiki`), `--project` (default `.`),
`--queries` (default `queries.json`), and `--out` (default `results.json`)
([`benchmarks/retrieval/eval.py:96-101`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L96-L101)). `load_entries` walks
`.rwiki/knowledge`, splits each `.md` file on `"---\n"` into header and body,
and parses YAML `id`, `title`, `summary`, and `tags`
([`benchmarks/retrieval/eval.py:40-52`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L40-L52)). `chunks` emits one metadata chunk
(`"{title}. {summary} {tags}"`) followed by one chunk per `'## '` section
prefixed with `"{title}: "` (any preamble before the first `'## '` also forms
a chunk) ([`benchmarks/retrieval/eval.py:55-66`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L55-L66)).

For `bm25`, `bm25` executes:

```text
<binary> -C <project> search --json --limit <len(ids)> --budget -1 <query>
```

with `RWIKI_HOME` defaulting to `/tmp/rwh/eval-home` so every entry is ranked
([`benchmarks/retrieval/eval.py:69-73`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L69-L73), [`benchmarks/retrieval/eval.py:113-114`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L113-L114)).
`bm25:translated` re-runs `bm25` using `q["translation"]` when present and
reuses the `bm25` ranking otherwise ([`benchmarks/retrieval/eval.py:116-117`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L116-L117)).

For dense retrieval, `MODELS` defines three CPU `SentenceTransformer` models
(`device="cpu"`, `normalize_embeddings=True`, `batch_size=32` for chunks) with
their model-specific prefixes ([`benchmarks/retrieval/eval.py:30-37`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L30-L37),
[`benchmarks/retrieval/eval.py:119-143`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L119-L143)):

| Model | Query prefix | Passage prefix |
|---|---|---|
| `BAAI/bge-small-en-v1.5` | `"Represent this sentence for searching relevant passages: "` | `""` |
| `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | `""` | `""` |
| `intfloat/multilingual-e5-small` | `"query: "` | `"passage: "` |

Each entry scores as its highest-similarity chunk via dot product `cv @ v` and
`np.maximum.at(best, owner, sim)`. Hybrid runs (`hybrid:<short>`) fuse `bm25`
and each model's ranking with `rrf` using `RRF_K = 60`, adding
`1.0 / (RRF_K + i + 1)` per 0-indexed rank `i`
([`benchmarks/retrieval/eval.py:76-81`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L76-L81), [`benchmarks/retrieval/eval.py:139-140`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L139-L140)).

### Queries, metrics, and ADR-0003 justification

`queries.json` holds 48 labelled queries across three categories: 20 `ident`
(code symbols, error codes, config keys), 21 `task` (agent-worded questions),
and 7 `zh` (Chinese questions carrying a literal English `translation` field)
([`benchmarks/retrieval/queries.json:1-30`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/queries.json#L1-L30),
[`benchmarks/retrieval/queries.json:348-413`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/queries.json#L348-L413)). `eval.py` verifies every
`relevant` entry ID exists, computes `hit@1`, `recall@3`, `recall@5`, and
`mrr` per category plus `all`, records `cost` and `misses@5` (queries with no
relevant entry in the top five), writes JSON, and prints a summary table
([`benchmarks/retrieval/eval.py:84-93`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L84-L93), [`benchmarks/retrieval/eval.py:106-166`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L106-L166)).

Recorded results on RepoWiki's 28-entry, 239-chunk knowledge base
([`benchmarks/retrieval/results.json:1-60`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/results.json#L1-L60),
[`benchmarks/retrieval/results.json:210-306`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/results.json#L210-L306),
[`docs/BENCHMARKS.md:116-189`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L116-L189)):

| Method | `all` (h@1 / R@5 / MRR) | `ident` | `task` | `zh` |
|---|---|---|---|---|
| `bm25` | 0.58 / 0.76 / 0.69 | 0.80 / 0.95 / 0.88 | 0.57 / 0.84 / 0.73 | 0.00 / 0.00 / 0.02 |
| `bm25:translated` | 0.73 / 0.89 / 0.83 | 0.80 / 0.95 / 0.88 | 0.57 / 0.84 / 0.73 | 1.00 / 0.86 / 1.00 |
| `bge-small-en-v1.5` | 0.62 / 0.78 / 0.73 | 0.85 / 0.85 / 0.89 | 0.62 / 0.86 / 0.77 | 0.00 / 0.36 / 0.16 |
| `multilingual-e5-small` | 0.62 / 0.82 / 0.74 | 0.65 / 0.88 / 0.76 | 0.62 / 0.79 / 0.75 | 0.57 / 0.71 / 0.69 |
| `hybrid:multilingual-e5-small` | 0.62 / 0.87 / 0.77 | 0.70 / 0.93 / 0.82 | 0.57 / 0.86 / 0.74 | 0.57 / 0.71 / 0.69 |

Latency and footprint: `bm25` averaged `67.9` ms per CLI invocation including
process start-up; the embedding models indexed 239 chunks in `3.84`–`10.21` s
and queried in `3.4`–`3.7` ms post-load (`max_seq_length` 512 for `bge`/`e5`,
128 for `MiniLM`), requiring 136–476 MB of weights plus a Python/ONNX runtime
([`benchmarks/retrieval/results.json:210-235`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/results.json#L210-L235), [`docs/BENCHMARKS.md:149-156`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L149-L156)).

In `misses@5`, `bm25` misses 9 queries (all 7 `zh`, one `task`, and
`decision_needs_record`); `bm25:translated` cuts that to 2:
`decision_needs_record` (missed by every method, a coverage gap) and
`"what stops two agents from overwriting each other's knowledge at the same time"`
(a vocabulary gap resolved by rephrasing) ([`benchmarks/retrieval/results.json:236-254`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/results.json#L236-L254),
[`docs/BENCHMARKS.md:166-172`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L166-L172)).

Because same-language `task` recall@5 differs by less than one query (`0.84`
vs. `0.86`), BM25F leads on `ident` (`0.95`), and agent-side translation closes
the cross-language gap (`0.86` recall@5), these results underpin ADR-0003: keep
in-memory BM25F with no embeddings or persistent index
([`docs/adr/0003-in-memory-bm25f-no-embeddings.md:17-55`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0003-in-memory-bm25f-no-embeddings.md#L17-L55),
`knowledge-engine/bm25f-search-index`).

## Running and caveats

```bash
go run ./benchmarks/anchoring -repo /path/to/any/git/repo -json out.json
python benchmarks/retrieval/eval.py --rwiki /path/to/rwiki --project .
```

([`docs/BENCHMARKS.md:186-188`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L186-L188), [`docs/BENCHMARKS.md:277-279`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L277-L279)).

Caveats:

- **Anchoring**: random line windows are not agent-chosen function blocks;
  `git diff` detects changed text, not semantic breakage from edits elsewhere
  ([`docs/BENCHMARKS.md:260-264`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L260-L264)). Also note that the raw JSON `fileStale`,
  `linesStale`, and `anchorStale` counts exclude `deleted`, whereas
  `printReport` adds `deleted` into each policy's stale percentage
  ([`benchmarks/anchoring/main.go:335-343`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L335-L343),
  [`benchmarks/anchoring/main.go:431-433`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L431-L433)).
- **Retrieval**: `eval.py` requires `sentence-transformers`, `numpy`, and
  `PyYAML` and downloads weights on first run; `load_entries` assumes every
  `.md` file under `.rwiki/knowledge` has YAML frontmatter delimited by
  `"---\n"` ([`benchmarks/retrieval/eval.py:40-52`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L40-L52)). The recorded dataset is
  one 28-entry, 48-query author-labelled corpus, so 1–2 query differences fall
  within noise ([`docs/BENCHMARKS.md:179-185`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L179-L185)).

## Related Pages

- [Testing Strategy & Benchmarks](testing-and-benchmarks)
- [Evidence Anchoring, Freshness, and Drift](knowledge-engine--evidence-and-freshness)
- [In-Memory BM25F Index and Tokenization](knowledge-engine--bm25f-search-index)
- [System Architecture & Design Decisions](architecture)
