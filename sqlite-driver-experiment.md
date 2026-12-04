# SQLite Driver Comparison (Design Evidence)

> The three-module Go experiment in benchmarks/sqlite/ that measured which SQLite driver can ship FTS5; the evidence behind ADR-0002 (files as the knowledge store) and docs/BENCHMARKS.md section 3's rejection of a persistent SQLite index.

**Kind:** `decision` · **Entry ID:** `testing-and-benchmarks/sqlite-driver-experiment` · **Tags:** `sqlite` `fts5` `driver` `benchmark` `adr-0002` `storage`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Decision

The experiment records *why* RepoWiki chose **not** to build a persistent
SQLite knowledge index. ADR-0002 ("Markdown entry files in the work tree
as the knowledge store", accepted 2026-12-01,
`docs/adr/0002-files-as-the-knowledge-store.md:1-3`) rests on these
measurements, and section 3 of `docs/BENCHMARKS.md` (lines 88-113)
re-states the same driver table plus the per-query cost argument.

## Experiment design

Each of `benchmarks/sqlite/mattn/`, `modernc/` and `ncruces/` is its own
Go module — `benchmarks/sqlite/mattn/go.mod:1-5` declares `module
exp/mattn` requiring `github.com/mattn/go-sqlite3 v1.14.53`. That
separation is deliberate: the main RepoWiki module depends on no SQLite
driver, as `benchmarks/sqlite/README.md:3-6` states.

All three modules contain an identical `common.go`. `run(driver string)`
(`benchmarks/sqlite/mattn/common.go:11-57`) does four things:

1. creates `docs USING fts5(title, summary, body, tokenize='unicode61')`
   and prints whether it failed (lines 23-27; on failure the benchmark
   early-returns, which is how a missing FTS5 module shows up in the
   output);
2. probes the `trigram` tokenizer (lines 28-29);
3. inserts 5,000 documents of 400 words in one transaction (lines 31-43);
4. runs 200 two-term `docs MATCH ?` queries ranked by
   `bm25(docs, 10.0, 5.0, 1.0)` with a snippet, LIMIT 10 (lines 45-56).

The three `main.go` files differ only in driver import and DSN:
`benchmarks/sqlite/mattn/main.go:1-6` (mattn, driver name `sqlite3`, WAL
via `?_journal_mode=WAL&_busy_timeout=5000`),
`benchmarks/sqlite/modernc/main.go:1-8` (pure-Go `modernc.org/sqlite`,
driver `sqlite`), `benchmarks/sqlite/ncruces/main.go:1-11` (Wasm
`github.com/ncruces/go-sqlite3` plus its `embed` package, driver `sqlite3`).

## Build matrix and findings

`benchmarks/sqlite/README.md:9-15` documents the matrix; the results in
`docs/BENCHMARKS.md:96-102` (Apple M1 Pro) are:

- **mattn, default tags**: 7.0 MB, CGO required, FTS5 **missing**
  (`no such module: fts5`), so the query phase is skipped.
- **mattn with `-tags sqlite_fts5`**: FTS5 works, 7.6 MB, 0.90 s for the
  200 queries — the fastest working configuration.
- **mattn with `CGO_ENABLED=0`**: 3.2 MB but a **runtime stub**; the
  build succeeds and the failure only appears at `sql.Open`.
- **modernc default**: pure Go, FTS5 works, 1.57 s for 200 queries, but
  9.8 MB and 26 transitive modules.
- **ncruces default**: Wasm build, 13.0 MB, FTS5 **missing** in the
  default build — same early-return path as mattn-default.

No configuration is clean: getting FTS5 means either CGO or a ~10 MB
pure-Go driver stack, and the two no-CGO options drop FTS5 entirely or
add the module bloat.

## Reproduction

Run the commands in `benchmarks/sqlite/README.md:9-15`, e.g.:

```bash
cd benchmarks/sqlite/mattn   && go build -tags sqlite_fts5 -o bin-fts5 . && ./bin-fts5
cd benchmarks/sqlite/modernc && go build -o bin-default . && ./bin-default
```

Each binary prints the SQLite version, the FTS5 create result, the
trigram result, the 5,000-document insert time and the 200-query time
(`benchmarks/sqlite/mattn/common.go:24-29`). The database is written to
the OS temp dir (`benchmarks/sqlite/mattn/common.go:12-15`,
`rwexp-<driver>.db`); binary sizes are read from the `go build` output.

## Tie-back to the decision

`docs/BENCHMARKS.md:104-113` turns the numbers into the argument: a
persistent FTS5 index answers queries in 4.5-7.9 ms each, versus ~4 ms
for RepoWiki's per-process in-memory index (`modules/index`, ADR-0003)
once built (~0.13 s for 1,000 entries). The only saving is that build
time, at the cost of a CGO or ~10 MB pure-Go dependency, index
maintenance on every publish, branch switch and merge, and a second copy
of the knowledge that can drift from the files. ADR-0002's decision
(`docs/adr/0002-files-as-the-knowledge-store.md:34-41`) is therefore:
store each entry as `<project>/.repowiki/knowledge/<id>.md`, write only
through atomic multi-file publications in `modules/store`, keep no
database, and recompute derived data per process. The documented crossover
where a persistent index would start to pay is above ~10,000 entries —
an estimate from linear `LoadIndex` growth, not a measurement
(`docs/BENCHMARKS.md:111-112`).

```mermaid
flowchart LR
  A["benchmarks/sqlite/mattn"] --> W["common.go run(driver): FTS5 table + 5,000 docs + 200 BM25 queries"]
  B["benchmarks/sqlite/modernc"] --> W
  C["benchmarks/sqlite/ncruces"] --> W
  W --> T["BENCHMARKS.md section 3 driver table"]
  T --> ADR["ADR-0002: Markdown files as the knowledge store"]
  ADR --> S["modules/store: atomic multi-file publications"]
  ADR --> I["modules/index: per-process in-memory index"]
```

## Related Pages

- [System Architecture & Design Decisions](architecture)

<details>
<summary>Cited Source Files (16)</summary>

- [`docs/adr/0002-files-as-the-knowledge-store.md:15-39`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0002-files-as-the-knowledge-store.md#L15-L39)
- [`docs/BENCHMARKS.md:88-113`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L88-L113)
- [`docs/adr/0002-files-as-the-knowledge-store.md:1-3`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0002-files-as-the-knowledge-store.md#L1-L3)
- [`benchmarks/sqlite/mattn/go.mod:1-5`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/go.mod#L1-L5)
- [`benchmarks/sqlite/README.md:3-6`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/README.md#L3-L6)
- [`benchmarks/sqlite/mattn/common.go:11-57`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/common.go#L11-L57)
- [`benchmarks/sqlite/mattn/main.go:1-6`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/main.go#L1-L6)
- [`benchmarks/sqlite/modernc/main.go:1-8`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/modernc/main.go#L1-L8)
- [`benchmarks/sqlite/ncruces/main.go:1-11`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/ncruces/main.go#L1-L11)
- [`benchmarks/sqlite/README.md:9-15`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/README.md#L9-L15)
- [`docs/BENCHMARKS.md:96-102`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L96-L102)
- [`benchmarks/sqlite/mattn/common.go:24-29`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/common.go#L24-L29)
- [`benchmarks/sqlite/mattn/common.go:12-15`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/common.go#L12-L15)
- [`docs/BENCHMARKS.md:104-113`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L104-L113)
- [`docs/adr/0002-files-as-the-knowledge-store.md:34-41`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0002-files-as-the-knowledge-store.md#L34-L41)
- [`docs/BENCHMARKS.md:111-112`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L111-L112)

</details>
