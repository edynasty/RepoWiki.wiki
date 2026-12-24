# Core Knowledge Lifecycle Commands

> Walks through the core rwiki commands for repository setup, health checks, L1-L4 progressive retrieval, task planning with catalog drift detection, atomic submission, deletion, and verification. Covers per-command flags, JSON vs. human rendering helpers, and exit-code behavior; read before modifying core handlers or scripting the knowledge lifecycle.

## Lifecycle Flow

This entry documents the core command handlers implemented in `internal/cli/commands_core.go` and `internal/cli/commands_plan.go`. For global flag parsing, the `flags` parser, `Exit*` constants, `report` error formatting, and the full 29-command registry, see `cli-interface`.

```mermaid
flowchart LR
  Init["cmdInit (project.Discover -> p.Init)"] --> Plan["cmdPlan (eng.Plan + DetectCatalogDrift)"]
  Plan --> Submit["cmdSubmit (4 MiB stdin / -C file -> eng.Submit)"]
  Submit --> Verify["cmdVerify (--strict -> ExitStale)"]
  Submit --> Delete["cmdDelete (--force)"]
  Submit --> L1["L1: cmdOverview"]
  L1 --> L2["L2: cmdSearch"]
  L2 --> L3["L3: cmdRead (--toc / #section / --editable)"]
  L3 --> L4["L4: cmdSources (--show / --diff)"]
  Submit --> Status["cmdStatus + addStatusExtras + statusHooks"]
```

All core handlers except `cmdInit` and `cmdVersion` open the repository through `openEngine(ctx, env)` and defer `eng.Close()`. Each command writes its result via `output(env, v, human)` ([`internal/cli/cli.go:292-306`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L292-L306)), returning structured JSON when `env.JSON` is set or running the inline human renderer otherwise.

## Setup and Health: `init`, `status`, and `version`

1. **`init`** ([`internal/cli/commands_core.go:17-54`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L17-L54)): Accepts no positionals and two flags: `--language` (BCP 47 tag, default `""`, treated as `en` per flag help) and `--private` (adds `.rwiki` to `.git/info/exclude`). It calls `project.Discover(ctx, env.Dir)`; when `!p.Initialized && p.Git != nil && p.Root != env.Dir`, it resets `p.Root = p.Git.Top` so initialization targets the repository root rather than a subdirectory. After `p.Init`, JSON output emits `root`, `created`, `private`, and `knowledgeDir`.
2. **`status`** ([`internal/cli/commands_core.go:56-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L56-L113)): Accepts no arguments or flags, calls `eng.Status(ctx)`, then enriches the result through `addStatusExtras(ctx, eng, res)` ([`internal/cli/commands_plan.go:79-90`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_plan.go#L79-L90)). Human output prints `printProjectLine`, an uninitialized notice if applicable, plan counts when `res.Plan` has missing or drifted entries, dirty file counts outside `.rwiki/` (with `Uncommitted` entry IDs), `Stale` entries tagged `(curated)` when `!s.Managed`, `Unknown` and `Invalid` entries, hook status via `h.Line()` if `res.Hooks` implements `interface{ Line() string }`, `Pending` event count, and `Next` lines.
   - `addStatusExtras` returns immediately when `!eng.P.Initialized` and ignores errors from `eng.Plan(ctx, false)` so plan failures never fail `status`. On success it stores `engine.Summary(p)` in `res.Plan`, then calls `statusHooks` ([`internal/cli/commands_hooks.go:240-258`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_hooks.go#L240-L258)).
   - `statusHooks` populates `res.Pending` from `hooks.Journal.Pending()`, returns early if `eng.P.Git == nil` or `hooks.Inspect` fails, normalizes an empty `eng.P.RelRoot()` to `"."`, and sets `res.Hooks = hooks.Summarize(st, rel, j)`.
3. **`version`** ([`internal/cli/commands_core.go:492-500`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L492-L500)): Runs `newFlags("version", 0, 0).Parse(args)` specifically so `version --help` prints usage and stray arguments return a usage error instead of being ignored. Outputs `{"version": Version}` or `rwiki <Version>`.

## Progressive Retrieval: `overview`, `search`, `read`, and `sources`

The four read commands map directly to layers L1–L4 (see `knowledge-engine/engine-and-retrieval` and `knowledge-engine/evidence-and-freshness` for engine semantics and [`internal/cli/help.go:20-61`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/help.go#L20-L61) for embedded command help prose):

1. **`overview` (L1)** ([`internal/cli/commands_core.go:140-181`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L140-L181)): Accepts `--budget` (default `0`, meaning engine default `1500` estimated tokens; `-1` unlimited). Prints `printProjectLine`, empty-knowledge guidance when `res.Knowledge.Total == 0`, wrapped `Intro` summaries (width `100`, prefix `"  "`), kind-grouped `Catalog` tables with column-aligned IDs and `freshTag(e.Freshness)`, an omitted-entry notice when `res.Omitted > 0`, and a `next:` prompt.
2. **`search` (L2)** ([`internal/cli/commands_core.go:190-238`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L190-L238)): Accepts zero or more query words joined with spaces plus `--kind` (repeatable or comma-separated `List`, converted to `[]knowledge.Kind`), `--path`, `--limit` (default `8`), and `--budget` (default `2000`, `-1` unlimited). Rejects calls where both trimmed query and `--path` are empty (`usagef`). Human output prints numbered hits with wrapped summaries (width `100`, prefix `"   "`), section `#anchor  L<line>: <snippet>` lines, `changed since written:` stale sources, and total count when `res.Truncated`.
3. **`read` (L3)** ([`internal/cli/commands_core.go:240-313`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L240-L313)): Requires exactly one `<id>[#section]` argument. Flags: `--section` (overrides any `#section` suffix returned by `engine.SplitRef`), `--toc`, `--budget` (default `4000`, `-1` unlimited), `--no-drift` (skips full-repo scope drift scanning), and `--editable`.
   - `--editable` cannot be combined with a section anchor, `--toc`, or non-zero `--budget` (`usagef`); it calls `eng.Editable(ctx, id)` and prints raw `res.Entry` in human mode (or the result struct in JSON mode).
   - `--toc` forces `b = 1` before calling `eng.Read` and clears `res.Content`, `res.Truncated`, and `res.Next` afterward so both JSON and human outputs carry only metadata and section headings (indented by `max(s.Level-1, 0)` two-space stops with token estimates).
   - Normal reads print `[id · kind · basis ... · state]` (appending `, scope drifted` when `res.Drift != nil`), stale-source `WARNING`, drift `NOTE` (`FilesBefore -> FilesNow`), summary only when `res.Section == ""`, body content, continuation hint `[continues: rwiki read <id>#<next>]` when truncated, and `related:` IDs.
4. **`sources` (L4)** ([`internal/cli/commands_core.go:315-366`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L315-L366)): Requires one `<id>` argument (any `#section` fragment is discarded by `engine.SplitRef`). Flags: `--show`, `--diff`, and `--budget` (default `3000`, `-1` unlimited). Human output displays origin author and first 12 characters of commit hash when present, marks `evidence.SourceMoved` entries with `now at <Path>:<Current>`, and indents excerpts and diffs by six spaces. A `diffShown` map keyed by `s.Path` ensures each changed file's diff prints only once; subsequent `SourceChanged` or `SourceMissing` citations of that path print `(diff shown above, under <ref>)`. When `res.Truncated`, omitted refs are listed.

## Planning and Catalog Drift: `plan`

`cmdPlan` ([`internal/cli/commands_plan.go:17-77`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_plan.go#L17-L77)) accepts no positionals and one flag, `--all` (includes refresh tasks for curated entries). It embeds `*plan.Result` inside `planCommandOutput` alongside two `omitempty` JSON fields: `has_progressive_catalog` and `catalog_drift`.

After `eng.Plan(ctx, *all)` succeeds, `cmdPlan` opens an `observe.NewWorktreeStore` keyed by `eng.P.Home` and `filepath.Base(eng.P.StateDir())`, configures `SetPortableDir(eng.P.StoreDir())` and `SetPortableAuthoritative(eng.P.Config.SyncEnabled())`, and calls `st.ReadCatalog()`. Only when a catalog exists with `cat.Complete && len(cat.Nodes) > 0` does it set `HasProgressiveCatalog = true`, read `eng.ProjectFiles(ctx)`, and compute `CatalogDrift` via `generate.DetectCatalogDrift(cat, files, res)`. If `eng.ProjectFiles` fails, `HasProgressiveCatalog` remains `true` while `CatalogDrift` stays `nil`.

Human output prints task count, discovered module count, coverage percentage, aligned numbered tasks (showing `changed:` stale paths or `Scope` with `plural(t.Files, "file")`), a drift warning naming `rwiki update --create --progressive-catalog --evolve-catalog` when `CatalogDrift.HasChanges()` is true, and either an empty-plan message or next-step guidance. See `knowledge-engine/discovery-and-planning` and `generation-and-runtime/generation-orchestration` for planner and catalog evolution details.

## Authoring and Verification: `submit`, `delete`, and `verify`

1. **`submit`** ([`internal/cli/commands_core.go:368-434`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L368-L434)): Requires at least one `<file|->` argument. Flags: `--by`, `--curated`, `--force` (replace curated entries), `--confirmed` (sets `AllowConfirmed`), `--dry-run`, and `--run` (records generation run ID).
   - `"-"` reads stdin through `io.LimitReader(env.Stdin, 4<<20)` (4 MiB cap).
   - Relative file paths resolve against `env.Dir` (`-C`), matching `git -C` semantics.
   - Each input is parsed with `engine.ParseSubmission` (Markdown with YAML header, or JSON entry/array/`{"entries":[...]}` per [`internal/cli/help.go:43-47`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/help.go#L43-L47)); parse errors wrap the input argument name.
   - Whenever `eng.Submit` returns a non-nil `res` (even when `serr != nil`), `output` renders every item's action, source count (omitted for `"rejected"`), freshness, and `Issues`, plus `published: publication <id>` or a dry-run confirmation line.
   - **JSON rejection contract** ([`internal/cli/commands_core.go:429-432`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L429-L432)): When `serr != nil && res != nil && env.JSON`, `cmdSubmit` returns `exitError{ExitFailure}` (`1`, defined at [`internal/cli/cli.go:25-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L25-L35)). Because `res` already carries each rejected item's `Issues` on stdout, returning `exitError` prevents `report` from emitting a duplicate JSON error object or stderr message. In human mode, `serr` is returned directly.
2. **`delete`** ([`internal/cli/commands_core.go:436-456`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L436-L456)): Requires one or more entry IDs and accepts `--force` to delete curated entries. Calls `eng.Delete(ctx, pos, *force)` and prints `deleted <ids>` or `{"deleted": pos, "publication": pub}`.
3. **`verify`** ([`internal/cli/commands_core.go:458-490`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L458-L490)): Accepts zero or more entry IDs and `--strict`. Always renders `res` (issues, stale entries with changed paths, and checked/errors/warnings/stale/unknown counts). Returns `exitError{ExitFailure}` (`1`) if `res.Errors > 0`, otherwise `exitError{ExitStale}` (`5`) only when `*strict && len(res.Stale) > 0`.

See `knowledge-engine/knowledge-entry-contract` for validation rules and publication atomicity.

## JSON vs. Human Rendering Helpers

| Helper | Location | Behavior |
|---|---|---|
| `output` / `writeJSON` | [`internal/cli/cli.go:292-306`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/cli.go#L292-L306) | Dispatches to 2-space indented JSON (`SetEscapeHTML(false)`) when `env.JSON` is true, or calls the human callback; ignores `enc.Encode` errors rather than using `outputWriter`. |
| `printProjectLine` | [`internal/cli/commands_core.go:115-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L115-L138) | Prints `<Name> (<Branch> @ <Head>)  <Root>` (omitting parentheses when both are empty and `@` when branch is empty); when initialized, prints entry counts, optional `invalid` count, and the `written in <lang>` reminder. |
| `freshTag` | [`internal/cli/commands_core.go:183-188`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L183-L188) | Returns `""` for `evidence.Fresh` and `"  [<state>]"` otherwise so `overview` highlights only non-fresh entries. |
| `wrap` | [`internal/cli/commands_core.go:502-520`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L502-L520) | Splits text with `strings.Fields` and wraps lines at `width` bytes (not runes), inserting `"\n" + prefix` between lines. |
| `indent` | [`internal/cli/commands_core.go:522-528`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_core.go#L522-L528) | Trims trailing newlines, prepends `prefix` to each line, and restores a single trailing newline. |
| `plural` | [`internal/cli/commands_plan.go:79-97`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_plan.go#L79-L97) | Returns `"1 " + noun` when `n == 1`, otherwise `"<n> " + noun + "s"`. |

**Pitfalls**: `wrap` measures byte length (`len(w)`), so multi-byte UTF-8 summaries wrap narrower than their visible column count. `output` discards JSON encoding write errors via `_ = enc.Encode(v)`, unlike `writeOutput`/`outputResult` used by newer streaming commands (`cli-interface`).

## Related Pages

- [CLI Command Surface and Contracts](cli-interface)
- [Engine Lifecycle and Progressive Retrieval](knowledge-engine--engine-and-retrieval)
- [Module Discovery and Phased Task Planning](knowledge-engine--discovery-and-planning)
- [Knowledge Entry Contract and Validation](knowledge-engine--knowledge-entry-contract)
- [Evidence Anchoring, Freshness, and Drift](knowledge-engine--evidence-and-freshness)
- [Task Orchestration and Executors](generation-and-runtime--generation-orchestration)
- [Managed Git Hooks and Event Journal](git-sync-and-hooks--git-hooks-and-event-journal)
