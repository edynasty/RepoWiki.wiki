# Incremental Update Planning & Module Discovery

> How RepoWiki decides, deterministically and without a model, which knowledge entries are missing, stale or drifted and what to read first for each task. Read before changing module discovery, task generation, ordering, or how `rwiki plan` / `rwiki status` reports outstanding work.

## Responsibility

RepoWiki's knowledge base is sized and shaped by a purely deterministic planner
([`internal/plan/layout.go:1-5`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L1-L5): "decides, deterministically and without a
model, which knowledge entries a project should have"). The flow is:
discover modules from file paths and sizes, generate `create`/`refresh`/`extend`
tasks against entries that already exist, rank the files each task should read
first, and surface the result as a plan a model or agent can execute.

```mermaid
flowchart LR
  files["ProjectFiles (engine/plan.go)"] --> disc["DiscoverModules (plan/layout.go)"]
  disc --> build["Build (plan/plan.go)"]
  existing["Existing entries + freshness (engine/plan.go)"] --> build
  build --> result["Result: Modules, Tasks, Coverage"]
  result --> summary["Summary → PlanSummary (engine/plan.go)"]
  summary --> status["Status: Stale/Uncommitted/Next (engine/status.go)"]
  result --> resolver["relatedResolver.known (engine/plan.go)"]
  catalog["WorktreeStore.ReadCatalog (observe)"] --> resolver
```

## Step 1: Module discovery (`DiscoverModules`)

Classification of files is pure extension/directory matching:
- `IsCode` ([`internal/plan/layout.go:41`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L41)) — a static map of ~50 extensions
  ([`internal/plan/layout.go:22-31`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L22-L31)).
- `IsTest` ([`internal/plan/layout.go:52-62`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L52-L62)) — test-like directory segments
  (`test`, `__tests__`, `testdata`, ...) or test file name patterns
  (`_test.go`, `test_*.py`, `*.spec.ts`...); the test suite pins that
  `contestant.go` and `src/contest/main.go` are **not** tests
  ([`internal/plan/plan_test.go:428-433`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan_test.go#L428-L433)).
- `IsManifest` ([`internal/plan/layout.go:44-47`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L44-L47)) — `go.mod`, `Cargo.toml`,
  `package.json`, ... used later for entry-point ranking.
- `nonModuleDirs` ([`internal/plan/layout.go:64`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L64)) — top-level `docs/`,
  `examples/`, `benchmarks/`, `.github/`, etc. are excluded from module
  discovery entirely ([`internal/plan/layout.go:141-143`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L141-L143)).

`DiscoverModules` ([`internal/plan/layout.go:129-203`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L129-L203)) then splits the
directory tree **top-down by target size**:
1. Builds a `dirNode` tree with per-node `bytes`/`count`
   ([`internal/plan/layout.go:133-156`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L133-L156)), then sets
   `target = total/max(MaxModules,15)` clamped to ≥8 KiB and
   `minSize = max(target/8, 32 KiB)` ([`internal/plan/layout.go:163-165`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L163-L165)).
2. A directory is split when its bytes exceed `target*5/2` **and** it has ≥2
   substantial children; wrapper directories (one big child, few own files)
   are passed through; a directory's own files become a **shallow** module
   (`Shallow: true`, scope `/dir/*`) alongside its child subtree modules
   ([`internal/plan/layout.go:167-194`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L167-L194), [`internal/plan/layout.go:213-234`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L213-L234)).
3. The result is capped at `MaxModules` (default 30) by stable sort on bytes
   descending, then sorted by dir for stable output
   ([`internal/plan/layout.go:196-202`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L196-L202)).
4. `Options.Explicit` globs bypass auto-discovery entirely
   ([`internal/plan/layout.go:160-162`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L160-L162), `explicitModules` at
   [`internal/plan/layout.go:236-258`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L236-L258)).

Determinism is tested directly: reversed file order must yield identical
modules ([`internal/plan/plan_test.go:225-236`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan_test.go#L225-L236)).

### Stable kebab ids (`assignIDs`)

`assignIDs` ([`internal/plan/layout.go:262-323`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L262-L323)) derives `modules/<slug>` ids
from the directory path: the last segment when unique, else more segments.
Common wrapper segments (`src`, `internal`, `pkg`, `lib`, `app`, `java`,
`com`, `org`, ...) are dropped for readable ids, but when depth exceeds the
kept segments the **raw** path is used so `app/foo` and `lib/foo` stay
distinct — verified by `TestModuleIDsDisambiguateWrapperSuffixes`, which
expects `modules/app-foo` and `modules/lib-foo`
([`internal/plan/plan_test.go:209-223`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan_test.go#L209-L223)). Shallow modules get a `-core` suffix
([`internal/plan/layout.go:297-299`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L297-L299)). `slug` lowercases, keeps only
`a-z0-9`/dashes, and falls back to `module` ([`internal/plan/layout.go:325-342`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/layout.go#L325-L342)).

## Step 2: Task generation (`Build`)

`Build` ([`internal/plan/plan.go:79-182`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L79-L182)) turns discovered modules plus
`Inputs.Existing` (entries already in the knowledge base, with their `Stale`
sources and `Drifted` flag — [`internal/plan/plan.go:42-52`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L42-L52)) into tasks:

- **create**: one per discovered module not already covered — an entry
  exists by id, or the combined scopes of all covering entries
  (`isCoveringEntry` at [`internal/plan/plan.go:400-408`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L400-L408): any entry with
  non-empty `Scope` whose `ID` is neither `overview` nor `architecture`,
  regardless of `Kind`) match every non-test code file in the module (or,
  when the module contains no non-test code files, a `m.Dir + "/x.go"` or
  `"x.go"` probe path) ([`internal/plan/plan.go:86-126`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L86-L126)). Each carries
  `Read: rankFiles(...)` and `Phase: 1`.
- **singletons**: `architecture` (phase 2, `Read: entryPoints`,
  `Uses: moduleIDs`), `overview` (phase 3, `Uses` leads with
  `architecture`, `Read: overviewFiles`), and `testing` (phase 3, only when
  test files exist, `Read` = CI files + a sample of tests)
  ([`internal/plan/plan.go:127-147`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L127-L147)).
- **decisions**: one task per ADR found by `decisionRecords`
  ([`internal/plan/plan.go:377-398`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L377-L398) — files in `adr`/`adrs`/`decisions`
  dirs or named `adr-*`, excluding readmes/templates, capped at the last
  30), ids resolved by `decisionID` ([`internal/plan/plan.go:209-236`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L209-L236)):
  `decisions/<slugged-base>`, with the nearest parent directory prepended
  on collision and a `-2`, `-3`... numeric suffix when even that is
  exhausted, so one record can never overwrite another's entry.
- **refresh / extend** (phase 0, so maintenance runs first): an existing
  entry with `Stale` sources becomes an `ActionRefresh` task listing those
  sources; a `Drifted` entry becomes `ActionExtend` with `Read` = in-scope
  files the entry does not cite ([`internal/plan/plan.go:161-178`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L161-L178),
  `scopeFiles` at [`internal/plan/plan.go:186-203`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L186-L203)). Unmanaged ("curated")
  entries are included only when `Inputs.IncludeCurated` is set
  ([`internal/plan/plan.go:59-61`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L59-L61), tested at
  [`internal/plan/plan_test.go:364-411`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan_test.go#L364-L411)).
- Tasks are stable-sorted by `Phase` ([`internal/plan/plan.go:179`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L179)).

Coverage is measured against **existing** covering entries
(`isCoveringEntry` at [`internal/plan/plan.go:400-408`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L400-L408)), not discovered
modules: percentage of non-test code files matched by the scopes of all
entries with non-empty `Scope` whose `ID` is neither `overview` nor
`architecture`, regardless of `Kind` ([`internal/plan/plan.go:410-431`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L410-L431);
[`internal/plan/plan_test.go:288-291`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan_test.go#L288-L291) pins that coverage counts existing
entries rather than discovered modules, and
`TestBuildNonModuleAndSubdirScopeCoversModule` at
[`internal/plan/plan_test.go:601-626`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan_test.go#L601-L626) verifies that nested
`architecture`/`interface` entries cover matching modules while root
`overview`/`architecture` scopes do not).

### File selection helpers (all deterministic)

- `rankFiles` ([`internal/plan/plan.go:256-294`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L256-L294)): scores in-scope files —
  README (9), manifest (7), code files by an `entryNames` weight table
  (`main` 10, `index`/`app` 8, ...) plus size/4 KiB capped at 6, minus 0.5
  per path depth for shallow modules — then takes the top `n` with
  path-order tiebreak.
- `entryPoints` ([`internal/plan/plan.go:303-323`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L303-L323)): shallow manifests,
  depth-≤3 code files named `main`/`app`/`server`/`index`/`__main__` or
  under `cmd/`, plus architecture/design docs.
- `ciFiles`/`sample` ([`internal/plan/plan.go:351-374`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L351-L374)): CI config
  (`GitHub workflows`, `.gitlab-ci.yml`, `tox.ini`, ...) trimmed to 4 by
  `sample`, which picks evenly-spaced indices (`len/n` step — test
  [`internal/plan/plan_test.go:522-528`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan_test.go#L522-L528) pins `sample(10,4) = 0,2,5,7`).
- `overviewFiles` ([`internal/plan/plan.go:330-339`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L330-L339)): root-only
  `README*`, manifests, `Makefile`, `Dockerfile`, `contributing*`.

The complete task set for a Go layout (4 modules + architecture + overview +
testing + 1 decision, phases `1,1,1,1,2,3,3,4`) is pinned by
`TestBuildTasksAreDeterministicAndComplete`
([`internal/plan/plan_test.go:238-294`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan_test.go#L238-L294)), including re-`Build` identity.

## Step 3: Engine wiring (`internal/engine`)

- `Engine.ProjectFiles` ([`internal/engine/plan.go:12-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L12-L43)) lists
  policy-allowed files with sizes via `Root.FilesWithSize`, caching the
  result for the lifetime of the `Engine` until `Reset` is called
  ([`internal/engine/engine.go:105-117`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L105-L117)); callers receive copies of the cached
  slices. The companion `fileInventory` ([`internal/engine/plan.go:45-55`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L45-L55))
  returns cached policy-allowed paths for scope checks and is wired as the
  evidence checker's `Inventory` ([`internal/engine/engine.go:81-86`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L81-L86)).
- `Engine.Plan` ([`internal/engine/plan.go:57-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L57-L93)): the freshness-conditional
  plan. With `freshness: true` it runs `e.Freshness` per entry to fill
  `Existing.Stale`/`Drifted` (hashing every cited file); without it,
  `existing` entries carry only id/kind/scope/managed/cited — enough for
  `create` tasks, skipping the hash work since "create tasks do not depend on
  it, refresh and extend tasks do"
  ([`internal/engine/plan.go:62-63`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L62-L63)). `Modules` options come from project
  config ([`internal/engine/plan.go:90`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L90)).
- `relatedResolver` ([`internal/engine/plan.go:95-130`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L95-L130)): during a build, a
  `related:` link to an entry the plan will create is expected, not an error.
  `known(id)` first checks published ids and an `extra` hook, then lazily
  populates `r.planned` from two sources: the no-freshness plan
  (`r.e.plan(r.ctx, true, false)`), accepting any `ActionCreate` task id,
  and the catalog read via `observe.NewWorktreeStore(r.e.P.Home,
  filepath.Base(r.e.P.StateDir())).ReadCatalog()` (with `SetPortableDir` set
  to `r.e.P.StoreDir()` and `SetPortableAuthoritative` set to
  `r.e.P.Config.SyncEnabled()`), accepting any non-empty `n.ID` in
  `cat.Nodes`.
- `Summary` ([`internal/engine/plan.go:132-146`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L132-L146)) condenses a `Result` into
  `PlanSummary{Missing, Stale, Drifted}` by counting tasks per action — the
  "how much work remains" number callers surface.
- `Engine.Status` ([`internal/engine/status.go:36-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/status.go#L36-L93)) reports per-entry
  freshness (`Stale`, `Unknown`), the `Uncommitted` case (stale source whose
  file is dirty but not committed — "agent finished but did not commit"),
  and `Next` hints: an empty knowledge base suggests `rwiki generate` or
  "`rwiki plan`, then `rwiki submit`"; stale entries suggest `rwiki update`
  ([`internal/engine/status.go:83-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/status.go#L83-L91)). So a caller reads the plan summary
  counts plus the next-action hints to know exactly which tasks `rwiki
  update` will execute.

## Pitfalls

- `ProjectFiles` and `fileInventory` cache the file inventory on the `Engine`
  until `Reset` clears it ([`internal/engine/plan.go:12-55`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/plan.go#L12-L55),
  [`internal/engine/engine.go:105-117`](https://github.com/edynasty/RepoWiki/blob/main/internal/engine/engine.go#L105-L117)); a long-lived engine must call `Reset`
  after files are added or removed or planning and scope checks see the old
  inventory.
- Changing `codeExt`, `testDirs` or `nonModuleDirs` changes module ids and
  scopes — downstream entries cite `modules/<slug>` ids, so keep the
  disambiguation rules in `assignIDs` intact (wrapper-drop then raw-path
  fallback, `-core` suffix for shallow).
- `Build` must stay a pure function of `Inputs` for the determinism tests;
  do not introduce randomness or clock dependence.
- `IncludeCurated` entries are **never executed automatically**, only
  reported ([`internal/plan/plan.go:59-61`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L59-L61)) — do not wire them into the
  automatic update runner.
- `Coverage` intentionally ignores discovered-but-unwritten modules
  ([`internal/plan/plan.go:410-431`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L410-L431)), so a fresh repo reports 0% even though
  a plan exists.
- `isCoveringEntry` excludes `overview` and `architecture` by **id**, not by
  `Kind` ([`internal/plan/plan.go:400-408`](https://github.com/edynasty/RepoWiki/blob/main/internal/plan/plan.go#L400-L408)): nested `architecture` or
  `interface` entries with non-empty `Scope` count toward both module
  suppression and `Coverage`, while the root `overview`/`architecture`
  singletons do not.
