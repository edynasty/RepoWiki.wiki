# Evidence Stamping & Freshness Detection

> Pins each knowledge entry's evidence to the working tree via content hashes and block anchors; re-cite it before changing how entries are stamped, checked for staleness, or edited and resubmitted.

**Kind:** `module` · **Entry ID:** `knowledge-engine/freshness-and-evidence` · **Tags:** `evidence` `freshness` `anchor` `hash` `scope` `drift` `verify` `citation`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

The `evidence` package computes and checks the source versions that knowledge entries rest on. Because freshness is decided per source by content hashes (not git state), it works without git hooks, across branches, and for uncommitted edits, as the package doc states (`internal/evidence/anchor.go:1-3`). The module pins evidence when an entry is submitted (`Checker.Stamp`), evaluates it against the current tree (`Checker.Check`), validates integrity for verify (`Checker.Resolve`), and produces the author-facing editable form (`Editable`).

## Anchors: finding cited blocks after they move

`internal/evidence/anchor.go` turns a cited line range into an identity that survives relocation. Each line is normalised with `normLine` (trailing spaces, tabs and CR dropped, so whitespace-only edits don't count, `internal/evidence/anchor.go:19-21`), hashed with FNV-1a (`lineHash`, `internal/evidence/anchor.go:23-30`), and a block's lines are combined by a polynomial rolling hash `h = h*rollBase + x` with `rollBase = 1000003` (`blockHash`, `internal/evidence/anchor.go:53-59`). `fileLines.anchor` computes the anchor for 1-based inclusive lines `[from, to]` (`internal/evidence/anchor.go:63-69`); `formatAnchor` renders it as 16 hex digits (`internal/evidence/anchor.go:61-61`).

`fileLines.locate` recovers a moved block in a single pass: it precomputes `rollBase^(n-1)`, slides the rolling hash across the file, matches against the recorded anchor plus the recorded length, and keeps the occurrence nearest the recorded start line (`internal/evidence/anchor.go:71-99`). This is what makes a block that was moved or had lines added elsewhere report *moved* (fresh) rather than *changed* (stale).

## Checker: per-source states

`Checker` (`internal/evidence/freshness.go:82-90`) holds an `fsx.Root`, an optional `Inventory` function for scope checks, and caches file reads for its lifetime — one per command (`internal/evidence/freshness.go:80-81`). `file` reads via `Root.ReadFile`, records the whole-file SHA via `fsx.HashBytes`, and only keeps normalised text for files under `maxLineBytes` (8 MiB) that pass `fsx.IsText` (`internal/evidence/freshness.go:99-122`).

`Checker.Check` (`internal/evidence/freshness.go:139-164`) walks the entry's sources, classifying each through `checkSource` (`internal/evidence/freshness.go:166-209`):

- **ok** — recorded hash equals current hash;
- **in_place** — hash differs but the recorded anchor still matches the recorded lines (the file changed elsewhere);
- **moved** — anchor differs at the recorded lines but `locate` finds the same block of the same length elsewhere; `Current` carries the new lines (`internal/evidence/freshness.go:191-206`);
- **changed / missing** — unrelocatable content change, or the file is gone/unreadable;
- **excluded** — the file now fails with `fsx.ErrExcluded`/`fsx.ErrOutside` (ignore or security policy), so a newly ignored citation is *stale*, not unknown (`internal/evidence/freshness.go:169-179`);
- **unhashed** — no recorded hash to compare, which counts as "unknown" for the overall state (`internal/evidence/freshness.go:182-184`).

Overall `Freshness.State` is `Fresh`, `Stale`, or `Unknown` (`internal/evidence/freshness.go:17-30`): `moved` and `in_place` keep the entry `Fresh`; `changed`/`missing`/`excluded` force `Stale`; and if no file source was actually checkable (no sources, or some unhashed), the state degrades to `Unknown` (`internal/evidence/freshness.go:157-159`). `Freshness.StaleSources` lists the refs in changed/missing/excluded state — exactly the rule that ties ignore-rule changes to staleness: when an ignore rule newly excludes a cited file, `SourceExcluded` makes the entry `Stale` and `StaleSources` returns that ref (`internal/evidence/freshness.go:68-78`; covered by the excluded-with-hash and unhashed cases in `internal/evidence/evidence_test.go:144-182`).

The test ladder `TestFreshnessStates` (`internal/evidence/evidence_test.go:58-103`) verifies the whole transition chain in an uncommitted tree: append a line → `in_place`, prepend lines → `moved`, change a cited line → `changed`/`Stale`, delete the file → `missing`, and finally that `StaleSources` returns exactly one ref for the missing source, formatted as its path with the recorded line range (`internal/evidence/evidence_test.go:99-102`).

## Scope drift without staleness

`ScopeState` snapshots the files matching the entry's scope globs as a count plus a truncated SHA-256 over the sorted member list (`ScopeMembers`, `internal/evidence/freshness.go:219-243`). `drift` compares the recorded snapshot with the current one; when the set changed it fills `Freshness.Drift` with `FilesBefore`/`FilesNow` (`internal/evidence/freshness.go:245-254`). `Drift` deliberately does **not** mark the entry stale — cited evidence decides staleness; drift only signals the entry may no longer cover its area (`internal/evidence/freshness.go:53-59`).

## Stamp: pinning at submit time

`Checker.Stamp` (`internal/evidence/freshness.go:256-310`) first calls `mergeCitations` to fold resolvable body citations into `e.Sources` (deduped by path+lines; explicit citations that don't resolve are errors, bare spans that don't resolve are prose; a bare mention of a file that also has a ranged citation is skipped, `internal/evidence/freshness.go:404-467`). It then writes `Hash` for every path source and an `Anchor` for ranged text sources, reporting `knowledge.Issue`s for excluded files, missing files, non-text files cited with lines, and out-of-range lines — leaving those sources unpinned rather than guessing. Finally it records `e.ScopeState` and warns when a scope matches no files (`internal/evidence/freshness.go:290-308`).

## Resolve: integrity-only verify

`Checker.Resolve` (`internal/evidence/freshness.go:312-397`) validates without rewriting, for the verify path. It reports only integrity problems: a source now excluded by policy; a never-resolved source (no recorded hash) whose line range can't be used; and a body citation that resolves to a file but was never recorded (warning, "resubmit the entry to track it"). Evidence that resolved once (has a hash) and later changed, moved, or disappeared is *staleness*, not an error — `Check` reports it and `--strict` decides whether that fails (`internal/evidence/freshness.go:312-325`).

## Editable: the form that flows back through submit

`Editable` (`internal/evidence/freshness.go:469-511`) returns the entry as its author writes it: it clears `Origin` and `ScopeState`, strips `Hash`/`Anchor` from every source, and drops header sources that merely repeat a body citation (ranged sources, explicit links, and unambiguous bare spans are the "cited" set, `internal/evidence/freshness.go:478-501`). Since `Stamp` folds body citations back in, editing the body is editing the evidence: a citation removed or re-ranged in the body cannot survive as a stale header source (`internal/evidence/freshness.go:469-474`).

## Data flow

```mermaid
flowchart LR
  A[knowledge.Entry] -->|Stamp: mergeCitations| B[Checker file cache: fsx.HashBytes + anchor.go]
  B --> C[Sources with Hash/Anchor + ScopeState]
  C -->|Check| D{ok / in_place / moved / changed / missing / excluded / unhashed}
  D --> E[Freshness: State + StaleSources + Drift]
  A -->|Resolve| F[issues: policy + unresolved only]
  E -->|Editable| G[author form, resubmit -> Stamp]
```

## Pitfalls

- Whitespace-only changes are *in_place*, not changes, because of `normLine`; a test locks this in (`internal/evidence/evidence_test.go:105-122`).
- A source recorded by an older version without an anchor cannot be relocated after a change, so it counts as `changed`/`Stale` (`internal/evidence/evidence_test.go:184-204`).
- Files over `maxLineBytes` or binary files are still hashed but have no text: ranged citations on them fail to anchor and are reported, not silently accepted (`internal/evidence/freshness.go:99-122`, `internal/evidence/freshness.go:290-301`).
- The Checker's cache is per-instance; reusing one across commands or mutating the tree mid-run gives stale reads (`internal/evidence/freshness.go:80-81`).

## Related Pages

- [Knowledge Engine: Entries, Search & Freshness](knowledge-engine)
- [File Storage, Ignore Policies & Filesystem Safety](storage-and-safety)

<details>
<summary>Cited Source Files (35)</summary>

- [`internal/evidence/anchor.go:1-3`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/anchor.go#L1-L3)
- [`internal/evidence/anchor.go:19-21`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/anchor.go#L19-L21)
- [`internal/evidence/anchor.go:23-30`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/anchor.go#L23-L30)
- [`internal/evidence/anchor.go:53-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/anchor.go#L53-L59)
- [`internal/evidence/anchor.go:63-69`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/anchor.go#L63-L69)
- [`internal/evidence/anchor.go:61`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/anchor.go#L61)
- [`internal/evidence/anchor.go:71-99`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/anchor.go#L71-L99)
- [`internal/evidence/freshness.go:82-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L82-L90)
- [`internal/evidence/freshness.go:80-81`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L80-L81)
- [`internal/evidence/freshness.go:99-122`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L99-L122)
- [`internal/evidence/freshness.go:139-164`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L139-L164)
- [`internal/evidence/freshness.go:166-209`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L166-L209)
- [`internal/evidence/freshness.go:191-206`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L191-L206)
- [`internal/evidence/freshness.go:169-179`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L169-L179)
- [`internal/evidence/freshness.go:182-184`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L182-L184)
- [`internal/evidence/freshness.go:17-30`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L17-L30)
- [`internal/evidence/freshness.go:157-159`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L157-L159)
- [`internal/evidence/freshness.go:68-78`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L68-L78)
- [`internal/evidence/evidence_test.go:144-182`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/evidence_test.go#L144-L182)
- [`internal/evidence/evidence_test.go:58-103`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/evidence_test.go#L58-L103)
- [`internal/evidence/evidence_test.go:99-102`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/evidence_test.go#L99-L102)
- [`internal/evidence/freshness.go:219-243`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L219-L243)
- [`internal/evidence/freshness.go:245-254`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L245-L254)
- [`internal/evidence/freshness.go:53-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L53-L59)
- [`internal/evidence/freshness.go:256-310`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L256-L310)
- [`internal/evidence/freshness.go:404-467`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L404-L467)
- [`internal/evidence/freshness.go:290-308`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L290-L308)
- [`internal/evidence/freshness.go:312-397`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L312-L397)
- [`internal/evidence/freshness.go:312-325`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L312-L325)
- [`internal/evidence/freshness.go:469-511`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L469-L511)
- [`internal/evidence/freshness.go:478-501`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L478-L501)
- [`internal/evidence/freshness.go:469-474`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L469-L474)
- [`internal/evidence/evidence_test.go:105-122`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/evidence_test.go#L105-L122)
- [`internal/evidence/evidence_test.go:184-204`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/evidence_test.go#L184-L204)
- [`internal/evidence/freshness.go:290-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/evidence/freshness.go#L290-L301)

</details>
