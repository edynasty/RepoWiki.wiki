# Citation Anchoring & Staleness Benchmark

> Read-only git-history replay that measures RepoWiki's citation freshness policies. It samples line-range citations at a base commit, stamps them with the same code `rwiki submit` uses (internal/evidence), re-checks them at the k-th later commit that modified the file, and compares file, lines and anchor policies against git's own line diff. Read it before changing citation freshness/staleness behavior or before running the benchmark on a new repository.

**Kind:** `testing` · **Entry ID:** `testing-and-benchmarks/anchoring-staleness-benchmark` · **Tags:** `benchmark` `freshness` `staleness` `anchor` `citation` `git-history` `evidence`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

`benchmarks/anchoring/main.go` answers one question (docs/BENCHMARKS.md:184-230): does checking the cited block by an anchor hash that can be found again at other lines keep correct knowledge fresh as code evolves, and is it ever wrong. It replays a real repository's git history **read-only** (`GIT_OPTIONAL_LOCKS=0` on every git call, `benchmarks/anchoring/main.go:107-116,118-140`), stamps sampled citations through `internal/evidence` exactly as `repowiki submit` does, and compares three freshness policies against git's own diff:

- **file** — stale when the file's content hash changed (what whole-file citations and hash-per-file tools do);
- **lines** — stale unless the same line numbers still hold the same text;
- **anchor** — RepoWiki's policy: `SourceOK`, `SourceInPlace` and `SourceMoved` all count as fresh, i.e. the cited block may have moved (`benchmarks/anchoring/main.go:1-15,371-388`).

## Replay mechanism

Ordered steps, each citing the code that performs it:

1. `git rev-list --first-parent HEAD` picks `base` = `depth` first-parent commits before HEAD, capped at half the history so the base "already has the project's shape" (`benchmarks/anchoring/main.go:203-216`).
2. `git log --first-parent --reverse --no-renames --name-status base..HEAD` records every later commit that modified or deleted each file; re-adds after a deletion are ignored (`benchmarks/anchoring/main.go:218-246`).
3. `git ls-tree -r base` is filtered to a 19-extension source-language allowlist (`benchmarks/anchoring/main.go:40-50,248-295`).
4. For each horizon `h`, up to `n` files that changed at least `h` times are sampled; the base version is fetched through one `git cat-file --batch` process (`blobs.get`), lines are counted the RepoWiki way (a final newline ends the last line), and one random citation per configured size is created with the temp path `"f"` (`benchmarks/anchoring/main.go:142-165,296-345`).
5. The entry is stamped via `(&evidence.Checker{Root: root}).Stamp` — the same call `rwiki submit` runs (`benchmarks/anchoring/main.go:329-336`).
6. The file is read at the k-th changing commit; `gitTouched` parses `git diff -U0 --no-color --ignore-space-at-eol` hunks (EOL-whitespace ignored, matching RepoWiki's normalization) to know whether git's line diff changed, deleted or inserted lines inside each cited range (`benchmarks/anchoring/main.go:167-201,346-354`).
7. `evidence.Checker.Check` re-runs on the new version; a `cell` accumulates outcomes per (citation size, horizon) pair; check cost in µs/citation is timed (`benchmarks/anchoring/main.go:53-63,357-390`).

```mermaid
flowchart LR
  A["rev-list / log / ls-tree<br/>(read-only, GIT_OPTIONAL_LOCKS=0)"] --> B["sample file, k≥h changes"]
  B --> C["blobs.get base version"]
  C --> D["evidence.Checker.Stamp (as rwiki submit)"]
  D --> E["blobs.get k-th commit version"]
  E --> F["gitTouched: git diff -U0 hunks vs ranges"]
  E --> G["evidence.Checker.Check"]
  F --> H["cell tallies (N/Touched/Stale/Moved/FalseStale)"]
  G --> H
  H --> I["printReport + -json report"]
```

## Flags

Defined in `main` (`benchmarks/anchoring/main.go:79-92`):

| Flag | Default | Meaning |
|---|---|---|
| `-repo` | `.` | git repository to replay (read only) |
| `-depth` | `2000` | base = this many first-parent commits before HEAD, capped at half the history |
| `-n` | `200` | source files to sample per horizon among those modified after the base |
| `-sizes` | `10,30,80` | citation sizes in lines |
| `-horizons` | `1,5,20` | check against the k-th later commit that modified the file |
| `-seed` | `1` | random seed (PCG, deterministic) |
| `-json` | (empty) | also write the report as JSON to this file |

## Cell metrics

`cell` fields (`benchmarks/anchoring/main.go:53-63`): `N` checks; `Touched` git's diff changed/inserted lines inside the block; `FileStale`/`LinesStale`/`AnchStale` policy staleness; `Moved` anchor found the block at other lines; `Relocated` git touched but anchor found the same text elsewhere; `FalseStale` git untouched yet anchor reports changed; `Missing` file deleted/renamed at that commit. Deleted files count as stale in all three policies' printed columns (`benchmarks/anchoring/main.go:428-436`). The `report` struct (`benchmarks/anchoring/main.go:65-77`) carries base/head SHAs and dates, window commit count, sample counts per horizon, the cell table and `CheckNsPerCitation`; it is written with `json.MarshalIndent` when `-json` is set (`benchmarks/anchoring/main.go:391-400`). Per-repo committed JSONs live in `benchmarks/anchoring/results/` (`sub2api.json`, `nifi.json`, `llama.cpp.json`, `DB-GPT.json`, `ant-design-pro.json`).

## Running on a real repo and interpreting results

Run from the RepoWiki root (docs/BENCHMARKS.md:267-279):

```
go run ./benchmarks/anchoring -repo /path/to/any/git/repo -json out.json
```

Pooled across the five committed repositories, 4,038 checks (docs/BENCHMARKS.md:204-254):

- **anchor beats file**: whole-file freshness marks *every* citation stale after any edit (100% in every cell); anchors cut that to 44–60% after the first change (19–44% when renames/deletions are excluded).
- **anchor beats lines**: after five changes, 94–98% of blocks are no longer at their recorded lines although only 47–82% changed text; relocating the block (`moved`) is what keeps the rest fresh.
- **where anchor does not help or loses**: when the block's text is genuinely edited, all three policies agree the citation is stale; on renames and deletions all report `missing` (rename following is not implemented — up to 51% of citations in DB-GPT after one change, during a package restructuring). Bigger citations die sooner: after one change 19% of 10-line blocks but 44% of 80-line blocks were touched. Documented limit (docs/BENCHMARKS.md:256-260): random ranges are not the ranges an agent would choose, and "touched" is git's line diff — freshness detects changed evidence, not changed semantics.
- Cost: 53–204 µs per check (file read, hash, block search), so a full `verify` of 1,000 citations stays under a second.

Live corroboration in docs/EVALUATION.md: the E1b runs show a comment inserted above cited ranges in `internal/gitx/gitx.go` relocating the anchors cleanly (`SourceMoved`, zero false stale) while a direct edit of a cited line made only that entry stale, refreshed in one incremental update (docs/EVALUATION.md:79-89,104-105).

## Pitfalls

- The repo is only ever read: `git rev-list`, `log`, `ls-tree`, `cat-file`, `diff`, `show -s` (`benchmarks/anchoring/main.go:13-14`).
- Determinism: same `-seed` reproduces the same sample; `-n` is a per-horizon cap, and small histories may sample fewer files than `n`.
- Results are per-repo JSONs plus one console table; there is no aggregation step — pooling is done manually as in docs/BENCHMARKS.md:214-228.

<details>
<summary>Cited Source Files (11)</summary>

- [`benchmarks/anchoring/main.go:1-15`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L1-L15)
- [`benchmarks/anchoring/main.go:203-216`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L203-L216)
- [`benchmarks/anchoring/main.go:218-246`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L218-L246)
- [`benchmarks/anchoring/main.go:329-336`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L329-L336)
- [`benchmarks/anchoring/main.go:79-92`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L79-L92)
- [`benchmarks/anchoring/main.go:53-63`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L53-L63)
- [`benchmarks/anchoring/main.go:428-436`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L428-L436)
- [`benchmarks/anchoring/main.go:65-77`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L65-L77)
- [`benchmarks/anchoring/main.go:391-400`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L391-L400)
- [`internal/gitx/gitx.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/gitx/gitx.go)
- [`benchmarks/anchoring/main.go:13-14`](https://github.com/edynasty/RepoWiki/blob/main/benchmarks/anchoring/main.go#L13-L14)

</details>
