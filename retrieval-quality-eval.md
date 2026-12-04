# Retrieval Quality Evaluation (BM25F vs Embeddings)

> Benchmarks/retrieval harness: runs the 48 hand-labelled queries in queries.json four ways — real `repowiki search --json` (bm25), the same with the translated query an agent following the skill would issue (bm25:translated), cosine similarity over section chunks for three sentence-transformers models, and reciprocal-rank fusion (k=60) of bm25 with each model — and reports hit@1, recall@3, recall@5, MRR per method and query category into results.json. Read before changing the retrieval stack, adding an embedding runtime, or quoting the lexical-first decision of ADR-0003.

**Kind:** `testing` · **Entry ID:** `testing-and-benchmarks/retrieval-quality-eval` · **Tags:** `retrieval` `bm25f` `embeddings` `benchmark` `evaluation` `ranking`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

`benchmarks/retrieval/` answers one question, documented in `docs/BENCHMARKS.md:114-153`: does RepoWiki need embeddings (and a model runtime) to find the right knowledge, or is its in-memory BM25F index enough? It measures the shipped search of a real `repowiki` binary against local embedding models, on RepoWiki's own knowledge base (28 entries, 48 queries), and writes everything to `benchmarks/retrieval/results.json`.

## The four methods

All methods rank the same entries, which `load_entries` collects by walking `.rwiki/knowledge` for `.md` files and parsing each file's first two `---`-delimited header blocks with `yaml.safe_load` (id, title, summary, tags, body) (`benchmarks/retrieval/eval.py:40-52`):

- **bm25** — the real binary, spawned per query: `repowiki -C <project> search --json --limit <n> --budget -1 <query>`, with `RWIKI_HOME` defaulted to `/tmp/rwh/eval-home` (`benchmarks/retrieval/eval.py:69-73`).
- **bm25:translated** — the same CLI call, but queries that carry a `"translation"` field are re-issued with that English text; this models the agent that follows the skill and translates a non-English question before searching. Only the `zh` queries have one (`benchmarks/retrieval/eval.py:116-117`).
- **embed** — for each of three `sentence-transformers` models (`BAAI/bge-small-en-v1.5`, `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`, `intfloat/multilingual-e5-small`, with per-model query/passage prefixes, `benchmarks/retrieval/eval.py:31-37`): entries are chunked into a head chunk (title + summary + tags) plus one chunk per `## ` section (`benchmarks/retrieval/eval.py:55-66`); chunks are L2-normalized, an entry scores as the max cosine of its chunks via `np.maximum.at`, and entries are argsorted (`benchmarks/retrieval/eval.py:125-138`).
- **hybrid** — reciprocal rank fusion of the bm25 and each model's ranking with RRF_K = 60: `score[d] += 1/(60 + rank + 1)` (`benchmarks/retrieval/eval.py:76-81`, `benchmarks/retrieval/eval.py:141`).

Metrics per method and per query category are hit@1, recall@3, recall@5 and MRR against the `relevant` entry ids (`benchmarks/retrieval/eval.py:84-92`), aggregated into `metrics`, per-method `cost` (indexing time, per-query ms, `max_seq_length`), and `misses@5` (queries with nothing relevant in the top five, `benchmarks/retrieval/eval.py:154-157`).

## Query set

`benchmarks/retrieval/queries.json` holds 48 queries across three categories, each with `category`, `query`, `relevant` (entry ids), and optionally `translation` (`benchmarks/retrieval/queries.json:1-15`): `ident` (20 — identifiers, error codes, file-level terms copied from code, e.g. `ExtractEntry BEGIN marker`), `task` (21 — natural-language questions written to avoid shared vocabulary), `zh` (7 — Chinese questions against the English knowledge base, each with its English `translation`). `main` hard-fails if a query names an entry that no longer exists in the knowledge base (`benchmarks/retrieval/eval.py:108-110`).

## Prerequisites and run command

- Python with `sentence-transformers`, `PyYAML` and `numpy`; the three models (136–476 MB of weights) are downloaded on first use, on CPU.
- A built `repowiki` binary and a project whose `.rwiki/knowledge` is populated (the eval reads and parses every entry file, so a stale or malformed knowledge base aborts it).

```bash
python benchmarks/retrieval/eval.py --repowiki /path/to/repowiki --project .
```

Flags: `--rwiki`/`--repowiki` (required), `--project` (default `.`), `--queries`, `--out` (default `results.json` next to the script) (`benchmarks/retrieval/eval.py:95-101`). It prints a `hit@1 / R@5 / MRR` table per category plus the cost block, and writes the JSON.

## Recorded results and what they support

The recorded run (`benchmarks/retrieval/results.json:1-12`): 28 entries, 48 queries. BM25F: hit@1 0.583, recall@5 0.764, MRR 0.689 overall; 0.95 recall@5 on `ident` but ~0 on `zh` (`benchmarks/retrieval/results.json:5-30`). Adding the skill's translation rule lifts overall to hit@1 0.729, recall@5 0.889, MRR 0.832, with `zh` at hit@1 1.0, recall@5 0.857 (`benchmarks/retrieval/results.json:31-56`). The best embedding/hybrid reaches only 0.86 recall@5 on `task` versus BM25F's 0.84 — less than one query out of 21 — while multilingual models lose up to 0.35 on identifiers; e5-small is the only model that recovers `zh` (recall@5 0.714) but stays far behind translation. Costs: `rwiki search` 67.9 ms per query including process start; embedding index 3.8–10.2 s per model, query 3.4–3.7 ms after load (`benchmarks/retrieval/results.json:214-237`).

That is the evidence for the recorded decision, `docs/BENCHMARKS.md:155-182`: keep BM25F without embeddings (ADR-0003); same-language queries do not justify a model runtime, and the one cross-language gap is closed by the agent translating its query rather than by shipping weights — `overview`/`status` now print the knowledge's language and the skill tells agents to search in that language and rephrase once.

## Which results.json values would overturn it

The numbers are small (48 queries; one query ≈ 0.02 hit@1, ≈0.05 recall@5 within a category), so per `docs/BENCHMARKS.md:177-182` differences of one or two queries are noise. The lexical-first decision would be overturned by a rerun in which:

- any embedding or hybrid method beats `bm25:translated`'s overall row (0.729 / 0.889 / 0.832) by more than a couple of queries, particularly on `task` recall@5, where the recorded margin is 0.86 vs 0.84;
- a multilingual model beats `bm25:translated` on `zh` (recorded 0.857 recall@5) *and* keeps up on `ident` (recorded BM25F best at 0.95; MiniLM falls to 0.60);
- `bm25:translated`'s `zh` row collapses (i.e. translation no longer recovers the cross-language gap), while a single model sustains zh recall@5 ≥ 0.8.

## Pitfalls

- The eval hard-depends on the binary's `search --json` hit ids matching knowledge entry ids; a binary that changes its JSON shape breaks `bm25` first (`benchmarks/retrieval/eval.py:71-73`).
- The `zh`/translation row is only as good as the `translation` fields in `queries.json` — re-running on another project requires supplying a new `--queries` file; the recorded numbers describe RepoWiki's own 28-entry knowledge base, written and labelled by its authors.

<details>
<summary>Cited Source Files (21)</summary>

- [`docs/BENCHMARKS.md:114-153`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L114-L153)
- [`benchmarks/retrieval/eval.py:40-52`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L40-L52)
- [`benchmarks/retrieval/eval.py:69-73`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L69-L73)
- [`benchmarks/retrieval/eval.py:116-117`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L116-L117)
- [`benchmarks/retrieval/eval.py:31-37`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L31-L37)
- [`benchmarks/retrieval/eval.py:55-66`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L55-L66)
- [`benchmarks/retrieval/eval.py:125-138`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L125-L138)
- [`benchmarks/retrieval/eval.py:76-81`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L76-L81)
- [`benchmarks/retrieval/eval.py:141`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L141)
- [`benchmarks/retrieval/eval.py:84-92`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L84-L92)
- [`benchmarks/retrieval/eval.py:154-157`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L154-L157)
- [`benchmarks/retrieval/queries.json:1-15`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/queries.json#L1-L15)
- [`benchmarks/retrieval/eval.py:108-110`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L108-L110)
- [`benchmarks/retrieval/eval.py:95-101`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L95-L101)
- [`benchmarks/retrieval/results.json:1-12`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/results.json#L1-L12)
- [`benchmarks/retrieval/results.json:5-30`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/results.json#L5-L30)
- [`benchmarks/retrieval/results.json:31-56`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/results.json#L31-L56)
- [`benchmarks/retrieval/results.json:214-237`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/results.json#L214-L237)
- [`docs/BENCHMARKS.md:155-182`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L155-L182)
- [`docs/BENCHMARKS.md:177-182`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L177-L182)
- [`benchmarks/retrieval/eval.py:71-73`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/retrieval/eval.py#L71-L73)

</details>
