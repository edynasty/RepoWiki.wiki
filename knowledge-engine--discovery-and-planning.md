# Module Discovery and Phased Task Planning

> Deterministically discovers repository modules from file paths and sizes, schedules phased knowledge-base create/refresh/extend tasks with coverage accounting, and wires them into engine planning, status summaries, and related-link validation. Read it before changing module splitting, task ordering, file-selection heuristics, or planned-ID resolution.

## Responsibility

Package `plan` (`internal/plan/`) decides without a model which knowledge entries a project should have, orders the work into phases, ranks the files each task should read first, and measures code coverage. `internal/engine/plan.go` bridges the policy-filtered file inventory, entry freshness state, and catalog metadata into `plan.Build`, `Summary`, and `relatedResolver`.

```mermaid
flowchart LR
  root["fsx.Root"] --> pf["Engine.ProjectFiles"]
  pf --> ep["Engine.plan"]
  fresh["Engine.Freshness"] -. "when freshness=true" .-> ep
  cfg["Config.Modules"] --> ep
  ep --> build["plan.Build"]
  build --> disc["DiscoverModules"]
  build --> tasks["Phased Tasks (0..4)"]
  build --> cov["coverage"]
  tasks --> sum["engine.Summary"]
  ep -. "freshness=false" .-> rr["relatedResolver.known"]
  cat["observe.WorktreeStore.ReadCatalog"] --> rr
```

## File classification and module discovery

`layout.go` classifies every `File{Path, Size}` deterministically ([`internal/plan/layout.go:16-78`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L16-L78)):

- `IsCode` checks lowercased `path.Ext(p)` against `codeExt` (50+ source, script, schema, and IaC extensions).
- `IsManifest` matches exact base names in `manifests` (`go.mod`, `package.json`, `Cargo.toml`, `pyproject.toml`, etc.) or `.csproj`/`.gemspec` suffixes.
- `IsTest` matches lowercased directory segments in `testDirs` (`test`, `tests`, `__tests__`, `spec`, `specs`, `testdata`, `e2e`, `fixtures`, `__mocks__`) or base-name patterns (`_test.go`, `test_` prefix, `_test.py`, `.test.`, `.spec.`, `test.java`, `tests.cs`, `_spec.rb`).
- `nonModuleDirs` (`docs`, `doc`, `documentation`, `examples`, `example`, `samples`, `benchmarks`, `bench`, `scripts`, `.github`, `assets`, `static`, `public`, `migrations`) excludes non-root subtrees from module discovery.

`DiscoverModules` builds a `dirNode` tree accumulating non-test code bytes and counts (returning `nil` if total code bytes are 0), using `Options.MaxModules` defaulted to 30 ([`internal/plan/layout.go:80-120`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L80-L120), [`internal/plan/layout.go:129-203`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L129-L203)):

- When `Options.Explicit` is non-empty, `explicitModules` walks sorted children, stops descending at the first directory matching any glob via `globMatchDir` (trailing `/` stripped, compiled with `fsx.CompileGlob`), emits a non-shallow `Module`, and calls `assignIDs` ([`internal/plan/layout.go:205-259`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L205-L259), [`internal/plan/layout.go:325-348`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L325-L348)).
- Otherwise, it computes `target = max(total / min(MaxModules, 15), 8<<10)` and `minSize = max(target/8, 2<<10)`. A node splits when `n.bytes > target*5/2` and at least two sorted children have `bytes >= minSize`. Single-child wrapper directories (`own(n) < minSize`, `len(big) == 1`, `big[0].bytes > target*5/2`) pass through to that child without emitting a module.
- A split directory with `own(n) >= minSize` emits a `Shallow: true` module covering only its direct files (`/*` at root, `/<dir>/*` otherwise); non-split nodes emit recursive scopes (`**` at root, `/<dir>/` otherwise) unless at the root below `minSize`. If discovery exceeds `MaxModules`, the largest modules by `Bytes` are kept (`sort.SliceStable`), then `assignIDs` runs and results sort ascending by `Dir`.

`assignIDs` drops common wrapper segments (`src`, `internal`, `pkg`, `lib`, `app`, `source`, `main`, `packages`, `crates`, `modules`, `apps`, `libs`, `services`, `java`, `com`, `org`) for readable IDs unless none remain. Starting at `depth = 1`, it joins the trailing `depth` segments with `-`, runs `slug`, appends `-core` for shallow modules, and prefixes `modules/`. When `depth > len(segs)`, it switches back to raw path segments so collisions like `app/foo` and `lib/foo` disambiguate; iteration stops when IDs are unique or `depth > 8`. Root directories map to ID segment `root` and title `project root`; shallow titles append ` (top-level files)` ([`internal/plan/layout.go:260-324`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L260-L324), [`internal/plan/layout.go:325-348`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L325-L348)).

## Phased task planning

`Build` converts `Inputs{Files, Existing, Modules, IncludeCurated}` into `Result{Modules, Tasks, Coverage}` using three actions: `ActionCreate` (`"create"`), `ActionRefresh` (`"refresh"`), and `ActionExtend` (`"extend"`) ([`internal/plan/plan.go:13-40`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L13-L40), [`internal/plan/plan.go:43-76`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L43-L76)). Tasks are stable-sorted by ascending `Phase` ([`internal/plan/plan.go:161-182`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L161-L182)):

| Phase | Action | Selection rule |
|---|---|---|
| 0 | `refresh` / `extend` | Existing entries where `Managed \|\| IncludeCurated`. `len(Stale) > 0` creates `refresh` (taking precedence over `Drifted`); else `Drifted` creates `extend` with `scopeFiles` count and up to 12 uncited in-scope files ([`internal/plan/plan.go:161-182`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L161-L182), [`internal/plan/plan.go:186-203`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L186-L203)). |
| 1 | `create` | Discovered modules unless `have(m.ID)` or `coveredByModuleEntry(m)` holds ([`internal/plan/plan.go:79-126`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L79-L126)). `coveredByModuleEntry` checks that every non-test code file in the module matches `existingScopes` from `isCoveringEntry`; for code-empty modules it probes `<dir>/x.go` (or `x.go` at root). |
| 2 | `create` | `architecture` if absent, with `Uses: moduleIDs` and `Read: entryPoints(files, 12)` ([`internal/plan/plan.go:127-160`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L127-L160)). |
| 3 | `create` | `overview` if absent (`Uses: ["architecture", ...moduleIDs]`, `Read: overviewFiles(files)`), plus `testing` if absent and `testFiles` is non-empty (`Read: ciFiles` + `sample(tests, 6)`, `Files: len(tests)`) ([`internal/plan/plan.go:127-160`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L127-L160)). |
| 4 | `create` | Up to 30 ADR `decision` tasks from `decisionRecords` if absent, reading only the ADR file ([`internal/plan/plan.go:127-160`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L127-L160), [`internal/plan/plan.go:377-398`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L377-L398)). |

`decisionRecords` matches `.md` files inside `adr`, `adrs`, or `decisions` directories (or ending in `/adr`, `/adrs`, `/decisions`) or with base names prefixed `adr-`/`adr_`, skipping `readme.md`, `index.md`, and anything containing `template`; when more than 30 match, it keeps the last 30 ([`internal/plan/plan.go:377-398`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L377-L398)). `decisionID` formats `decisions/<slug(stem)>`, prepends slugified parent directory segments from nearest to farthest on collision or empty stem, and falls back to `-2`, `-3`, ... if paths still collide ([`internal/plan/plan.go:209-236`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L209-L236)).

## File ranking and coverage

`rankFiles` selects up to 12 non-test files inside `inModule(m, p)` and stable-sorts by descending score, then ascending path ([`internal/plan/plan.go:238-252`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L238-L252), [`internal/plan/plan.go:256-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L256-L301)):

- `readme.md` scores `9`; `IsManifest` scores `7`; other non-code files are skipped.
- `IsCode` scores `entryNames[stem] + min(Size/4096, 6) - depthPenalty`, where `entryNames` weights `main` (10), `index`/`app` (8), `server`/`cli` (7), and lower tiers down to `3`, and `depthPenalty` subtracts `0.5` per `/` in `strings.TrimPrefix(p, m.Dir)`.

Other task readers are similarly deterministic: `entryPoints` collects non-test manifests at depth `<= 1`, code files at depth `<= 3` matching `main`/`app`/`server`/`index`/`__main__` or under `cmd/`, and markdown files matching `architecture`/`design` (`isArchDoc`), stable-sorted by path depth; `overviewFiles` returns root-level `readme*`, manifests, `makefile`, `justfile`, `dockerfile`, and `contributing*`; `ciFiles` matches CI/build configs and calls `sample(out, 4)`; `sample` picks `n` evenly spaced items using `int(float64(i)*float64(len)/float64(n))` ([`internal/plan/plan.go:303-349`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L303-L349), [`internal/plan/plan.go:351-374`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L351-L374)).

`isCoveringEntry` returns true for any existing entry with a non-empty `Scope` whose `ID` is neither `"overview"` nor `"architecture"`. `coverage` counts all non-test code files in `in.Files` (including those in `nonModuleDirs`), counts how many match `fsx.MatchAny` over covering scopes, and sets integer `Percent = CoveredCode * 100 / CodeFiles` when `CodeFiles > 0` ([`internal/plan/plan.go:400-431`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L400-L431)).

## Engine integration

- `Engine.ProjectFiles` enumerates `e.Root.Files(ctx)` and stats each path, skipping stat failures ([`internal/engine/plan.go:12-27`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L12-L27)).
- `Engine.Plan(ctx, includeCurated)` calls `e.plan(ctx, includeCurated, true)`. `e.plan` loads entries, skips items with `it.Err != nil`, builds `plan.Existing` with `it.Entry.SourcePaths()`, and runs `e.Freshness(ctx, it)` only when `freshness` is true (setting `Drifted: f.Drift != nil` and `Stale: f.StaleSources()` when `f.State == evidence.Stale`). It passes `e.P.Config.Modules` as `Options.Explicit` ([`internal/engine/plan.go:29-65`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L29-L65)).
- `relatedResolver.known` accepts existing entry IDs (`e.byID`), optional `extra` IDs, and lazily caches a `planned` set built from `e.plan(r.ctx, true, false)` (skipping freshness hashing because only `ActionCreate` IDs matter) plus non-empty `Node.ID` entries from `observe.NewWorktreeStore(...).ReadCatalog()` configured with the project's portable store directory and `SyncEnabled()` flag ([`internal/engine/plan.go:67-103`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L67-L103)).
- `Summary` aggregates task counts into `PlanSummary`: `ActionCreate` → `Missing`, `ActionRefresh` → `Stale`, `ActionExtend` → `Drifted` ([`internal/engine/plan.go:105-118`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L105-L118)).

## Pitfalls

- When `DiscoverModules` splits a directory, children below `minSize` are neither recursed into nor counted in a shallow parent's `Files`/`Bytes`, though `coverage` still counts every non-test code file in `in.Files` ([`internal/plan/layout.go:129-203`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L129-L203), [`internal/plan/plan.go:400-431`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L400-L431)).
- `explicitModules` does not enforce `Options.MaxModules`, preserves tree-walk order instead of re-sorting by `Dir`, and silently ignores invalid globs in `globMatchDir` ([`internal/plan/layout.go:205-259`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L205-L259), [`internal/plan/layout.go:325-348`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L325-L348)).
- `isCoveringEntry` checks `ID`, not `Kind`, so nested entries with `kind: architecture` and a non-empty `Scope` satisfy module coverage ([`internal/plan/plan.go:400-431`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L400-L431)).
- For non-root modules, `strings.TrimPrefix(f.Path, m.Dir)` in `rankFiles` retains a leading `/`, giving code files a uniform `-0.5` offset relative to `readme.md` and manifests ([`internal/plan/plan.go:256-301`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L256-L301)).
- `decisionRecords` retains the last 30 matches rather than the first 30, and `relatedResolver.known` ignores errors from `e.plan` and `ReadCatalog` ([`internal/plan/plan.go:377-398`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L377-L398), [`internal/engine/plan.go:67-103`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L67-L103)).

## Related Pages

- [Knowledge Engine: Entries, Search & Freshness](knowledge-engine)
- [Engine Lifecycle and Progressive Retrieval](knowledge-engine--engine-and-retrieval)
- [Evidence Anchoring, Freshness, and Drift](knowledge-engine--evidence-and-freshness)
- [Ignore Policy, Globbing, and Secrets](storage-and-policy--ignore-policy-and-secrets)
- [Observability Bus, Events, and Logs](generation-and-runtime--observability-and-run-logs)
