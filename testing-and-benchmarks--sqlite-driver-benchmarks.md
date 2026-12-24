# SQLite FTS5 Driver Benchmarks

> Documents the three standalone SQLite FTS5 experiment modules under benchmarks/sqlite/ (exp/mattn, exp/modernc, exp/ncruces), their identical run(driver) workload, driver and build-tag trade-offs, and how those measurements support ADR-0002 and docs/BENCHMARKS.md section 3. Read before re-evaluating SQLite/FTS5 as a persistent knowledge store or search index.

## Purpose and module isolation

`benchmarks/sqlite/` is a standalone driver comparison harness—not part of the product test suite—that supplies empirical evidence for ADR-0002 and `docs/BENCHMARKS.md` section 3 ([`benchmarks/sqlite/README.md:1-15`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/README.md#L1-L15)). It lives alongside the broader test and benchmark layers covered in `testing-and-benchmarks`.

Each driver directory defines its own Go module targeting `go 1.26.5` (`exp/mattn`, `exp/modernc`, `exp/ncruces`) so the core `github.com/edynasty/RepoWiki` module carries zero SQLite, CGO, or Wasm dependencies ([`benchmarks/sqlite/mattn/go.mod:1-5`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/go.mod#L1-L5), [`benchmarks/sqlite/modernc/go.mod:1-17`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/modernc/go.mod#L1-L17), [`benchmarks/sqlite/ncruces/go.mod:1-11`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/ncruces/go.mod#L1-L11)). The root module targets `go 1.25.0` and requires only `go.yaml.in/yaml/v3 v3.0.4`, `golang.org/x/sys v0.47.0`, and `github.com/bmatcuk/doublestar/v4 v4.10.7` ([`go.mod:1-10`](https://github.com/edynasty/RepoWiki/blob/main/go.mod#L1-L10)).

```mermaid
flowchart LR
  Root["RepoWiki root module (go.mod: no SQLite deps)"]
  subgraph Exp["benchmarks/sqlite/ (isolated Go 1.26.5 modules)"]
    M["exp/mattn: main.go (sqlite3)"]
    MO["exp/modernc: main.go (sqlite)"]
    N["exp/ncruces: main.go (sqlite3 + embed Wasm)"]
    C["Identical common.go: run(driver)"]
    M -->|"dsn(p) + run"| C
    MO -->|"dsn(p) + run"| C
    N -->|"dsn(p) + run"| C
  end
  C --> Evidence["docs/BENCHMARKS.md sec. 3 & ADR-0002"]
  Root -.->|"excludes"| Exp
```

## Shared workload

`common.go` is identical in all three modules ([`benchmarks/sqlite/mattn/common.go:11-29`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/common.go#L11-L29), [`benchmarks/sqlite/modernc/common.go:1-57`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/modernc/common.go#L1-L57), [`benchmarks/sqlite/ncruces/common.go:1-57`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/ncruces/common.go#L1-L57)). Its `run(driver string)` function executes four sequential phases:

1. **Setup and cleanup** ([`benchmarks/sqlite/mattn/common.go:11-22`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/common.go#L11-L22)): creates `path` at `os.TempDir() + "/rwexp-" + driver + ".db"`, removes any existing database, `-wal`, and `-shm` files, opens the connection with `sql.Open(driver, dsn(path))` (panicking on error and deferring `db.Close()`), and reads `select sqlite_version()`.
2. **FTS5 tokenizer probes** ([`benchmarks/sqlite/mattn/common.go:23-29`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/common.go#L23-L29)): runs `CREATE VIRTUAL TABLE docs USING fts5(title, summary, body, tokenize='unicode61')`, prints `driver`, `"sqlite"`, `ver`, `"fts5 err:"`, and `err`, and returns early on error so drivers lacking FTS5 stop immediately. When `docs` succeeds, it also probes `CREATE VIRTUAL TABLE tri USING fts5(body, tokenize='trigram')` and prints `"trigram err:"`, `terr` without returning early on error.
3. **Transactional insert** ([`benchmarks/sqlite/mattn/common.go:30-43`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/common.go#L30-L43)): builds a 22-word vocabulary with `strings.Fields` (`storage`, `snapshot`, `freshness`, `invalidation`, `retrieval`, `search`, `knowledge`, `entry`, `module`, `workflow`, `agent`, `skill`, `hook`, `commit`, `branch`, `worktree`, `evidence`, `source`, `citation`, `budget`, `token`, `request`). Inside a single `db.Begin()` / `tx.Commit()` transaction with prepared statement `INSERT INTO docs(title, summary, body) VALUES (?, ?, ?)`, it inserts 5,000 synthetic rows. Each row sets `title` to `Entry <i> <words[i%len(words)]>`, `summary` to `summary <words[(i+3)%len(words)]>`, and `body` to 400 space-separated words picked deterministically via `words[(i*7+j*13)%len(words)]`, then prints `"insert 5000 docs:"` with elapsed time rounded to milliseconds.
4. **BM25 and snippet queries** ([`benchmarks/sqlite/mattn/common.go:44-57`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/common.go#L44-L57)): executes 200 queries selecting `rowid`, `bm25(docs, 10.0, 5.0, 1.0)`, and `snippet(docs, 2, '[', ']', '…', 8)` where `docs MATCH ?` ordered by `bm25(docs, 10.0, 5.0, 1.0)` with `LIMIT 10`, binding `words[k%len(words)] + " " + words[(k+5)%len(words)]`. Query errors panic; rows are counted via `rows.Next()` without scanning columns, closed per iteration, and reported as `"200 queries:"`, duration rounded to milliseconds, and `"rows"`, `n`.

Observed harness caveats: errors from `db.QueryRow(...).Scan`, `db.Begin`, `tx.Prepare`, `st.Exec`, `tx.Commit`, and `rows.Err()` are unchecked; `st.Close()` is not called before `tx.Commit()`; and `insert 5000 docs` duration and trigram probe results are printed to stdout but omitted from the summary tables in `docs/BENCHMARKS.md` and ADR-0002.

## Driver matrix and build variants

Each module's `main.go` selects its blank imports, `sql.Open` driver name, and `dsn(p string)` string configuring WAL journal mode and a 5,000 ms busy timeout ([`benchmarks/sqlite/mattn/main.go:1-6`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/main.go#L1-L6), [`benchmarks/sqlite/modernc/main.go:1-8`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/modernc/main.go#L1-L8), [`benchmarks/sqlite/ncruces/main.go:1-11`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/ncruces/main.go#L1-L11)). Recorded binary sizes, FTS5 availability, and query timings come from [`docs/BENCHMARKS.md:88-112`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L88-L112) and [`docs/adr/0002-files-as-the-knowledge-store.md:5-33`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0002-files-as-the-knowledge-store.md#L5-L33).

| Module / Driver | Direct dependency | Indirects in `go.mod` | Driver name & `dsn(p)` | Build variant | CGO / runtime | Binary | FTS5 | 200 queries |
|---|---|---|---|---|---|---:|---|---:|
| `exp/mattn` | `github.com/mattn/go-sqlite3 v1.14.53` | 0 | `"sqlite3"`, `p + "?_journal_mode=WAL&_busy_timeout=5000"` | default tags | CGO required | 7.0 MB | missing (`no such module: fts5`) | - |
| `exp/mattn` | `github.com/mattn/go-sqlite3 v1.14.53` | 0 | `"sqlite3"`, `p + "?_journal_mode=WAL&_busy_timeout=5000"` | `-tags sqlite_fts5` | CGO required | 7.6 MB | yes | 0.90 s |
| `exp/mattn` | `github.com/mattn/go-sqlite3 v1.14.53` | 0 | `"sqlite3"`, `p + "?_journal_mode=WAL&_busy_timeout=5000"` | `CGO_ENABLED=0` | stub only | 3.2 MB | fails at runtime | - |
| `exp/modernc` | `modernc.org/sqlite v1.64.0` | 9 | `"sqlite"`, `"file:" + p + "?_pragma=journal_mode(WAL)&_pragma=busy_timeout(5000)"` | default | no CGO (pure Go) | 9.8 MB | yes | 1.57 s |
| `exp/ncruces` | `github.com/ncruces/go-sqlite3 v0.38.2` | 3 | `"sqlite3"`, `"file:" + p + "?_pragma=journal_mode(WAL)&_pragma=busy_timeout(5000)"` | default | no CGO (Wasm) | 13.0 MB | missing | - |

Dependency details ([`benchmarks/sqlite/mattn/go.mod:1-5`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/go.mod#L1-L5), [`benchmarks/sqlite/modernc/go.mod:1-17`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/modernc/go.mod#L1-L17), [`benchmarks/sqlite/ncruces/go.mod:1-11`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/ncruces/go.mod#L1-L11)):

- `exp/mattn` imports only `_ "github.com/mattn/go-sqlite3"` and has no indirect Go module dependencies.
- `exp/modernc` imports `_ "modernc.org/sqlite"` and pulls 9 indirect modules in `go.mod` (`dustin/go-humanize`, `google/uuid`, `mattn/go-isatty`, `ncruces/go-strftime`, `remyoudompheng/bigfft`, `golang.org/x/sys`, `modernc.org/libc`, `modernc.org/mathutil`, and `modernc.org/memory`). Note: [`docs/BENCHMARKS.md:88-112`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L88-L112) and [`docs/adr/0002-files-as-the-knowledge-store.md:5-33`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0002-files-as-the-knowledge-store.md#L5-L33) report `"26 modules"` for the recorded experiment build, whereas [`benchmarks/sqlite/modernc/go.mod:1-17`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/modernc/go.mod#L1-L17) currently lists 1 direct plus 9 indirect requires.
- `exp/ncruces` imports both `_ "github.com/ncruces/go-sqlite3/driver"` and `_ "github.com/ncruces/go-sqlite3/embed"` ([`benchmarks/sqlite/ncruces/main.go:1-11`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/ncruces/main.go#L1-L11)), pulling `github.com/ncruces/go-sqlite3-wasm/v6 v6.7.35401`, `github.com/ncruces/julianday v1.0.0`, and `golang.org/x/sys v0.50.0` as indirect dependencies.

## Running the experiment

Commands from [`benchmarks/sqlite/README.md:1-15`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/README.md#L1-L15):

```bash
cd mattn   && go build -o bin-default . && ./bin-default            # FTS5 missing
cd mattn   && go build -tags sqlite_fts5 -o bin-fts5 . && ./bin-fts5
cd mattn   && CGO_ENABLED=0 go build -o bin-nocgo . && ./bin-nocgo  # runtime stub
cd modernc && go build -o bin-default . && ./bin-default
cd ncruces && go build -o bin-default . && ./bin-default            # FTS5 missing
```

Recorded timings were measured on Apple M1 Pro (10 cores), macOS (`darwin/arm64`), APFS SSD, Go 1.26.5 on 2026-12-01; Linux and Windows timings were not measured ([`docs/BENCHMARKS.md:7-10`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L7-L10)). Because both `exp/mattn` and `exp/ncruces` pass driver name `"sqlite3"`, they share the same temporary database filename `rwexp-sqlite3.db` and delete each other's previous DB, `-wal`, and `-shm` files on startup ([`benchmarks/sqlite/mattn/main.go:1-6`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/main.go#L1-L6), [`benchmarks/sqlite/ncruces/main.go:1-11`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/ncruces/main.go#L1-L11), [`benchmarks/sqlite/mattn/common.go:11-29`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/sqlite/mattn/common.go#L11-L29)).

## Implications for storage and search

The two FTS5-enabled builds average 4.5 ms (`mattn` `-tags sqlite_fts5`, 0.90 s / 200 queries) and 7.9 ms (`modernc`, 1.57 s / 200 queries) per query on an already populated database ([`docs/BENCHMARKS.md:88-112`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L88-L112)). By comparison, RepoWiki's recorded in-memory BM25F index (see `knowledge-engine/bm25f-search-index`) answers in roughly 4 ms per query once built and takes about 0.13 s to build for 1,000 entries ([`docs/BENCHMARKS.md:88-112`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L88-L112)).

Adopting a persistent SQLite FTS5 index would save that per-command build time at the cost of CGO (or a ~10 MB pure-Go dependency), index maintenance on every publish, branch switch, and merge, and a second copy of knowledge that can diverge from the files ([`docs/BENCHMARKS.md:88-112`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L88-L112)). Combined with the baseline SQLite defects noted in ADR-0002—custom branch/locale partitioning, lease protocol, snapshot GC, schema migrations, and binary diffs unsuitable for code review—these trade-offs back ADR-0002's accepted decision to store entries as plain Markdown files and recompute derived indexes per process ([`docs/adr/0002-files-as-the-knowledge-store.md:5-33`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0002-files-as-the-knowledge-store.md#L5-L33), [`docs/adr/0002-files-as-the-knowledge-store.md:34-55`](https://github.com/edynasty/RepoWiki/blob/main/docs/adr/0002-files-as-the-knowledge-store.md#L34-L55)). ADR-0003 records the companion no-embeddings decision, and [`docs/BENCHMARKS.md:88-112`](https://github.com/edynasty/RepoWiki/blob/main/docs/BENCHMARKS.md#L88-L112) estimates (without measuring) that a persistent index would only pay off above roughly 10,000 entries.

## Related Pages

- [Testing Strategy & Benchmarks](testing-and-benchmarks)
- [System Architecture & Design Decisions](architecture)
- [In-Memory BM25F Index and Tokenization](knowledge-engine--bm25f-search-index)
