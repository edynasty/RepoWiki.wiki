# Wiki Sync, Config, and Manifests

> Documents RepoWiki's three sync modes (local, in-repo, git-branch), target types, machine-local roles, config layering across .rwiki/config.yaml and sync-local.json, target safety validation, migration checks, sync operations (status, pull, push, test, config, migrate-check, history, preview), manifest provenance, and three-way catalog.json merging. Read before changing sync configuration, remote transport, or Wiki reconciliation rules.

## Architecture and State Flow

`internal/sync` separates team-shared topology from machine-local authorization, validates remote targets before mutating or cloning, tracks code provenance in `manifest.json`, and reconciles `knowledge/**/*.md` and `catalog.json` against a per-target `SyncBaseline`.

```mermaid
flowchart LR
  Shared[".rwiki/config.yaml"] --> Load["LoadEffectiveConfig"]
  Local["StateDir()/sync-local.json"] --> Load
  HookCfg["rwiki.hooks.branches"] --> Load
  Load --> Norm["normalizeEffectiveConfig / ValidateConfig"]
  Norm --> Save["SaveEffectiveConfig"]
  Save --> Shared
  Save --> Local
  Save --> HookCfg
  Save --> Excl["CommonDir/info/exclude"]
  Norm --> Ops["Push / Pull / InspectStatus / TestConnection / History"]
  Ops --> Target["in-repo branch or git-branch target"]
  Ops --> Manifest["RefreshManifest (manifest.json)"]
  Ops --> Merge["MergeCatalogThreeWay (catalog.json)"]
  Ops --> Base["SyncBaseline (sync-baseline.json)"]
```

## Modes, Targets, Roles, and Configuration

Three storage modes, two `git-branch` target types, and three per-machine roles are defined as constants ([`internal/sync/config.go:24-105`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L24-L105)):

- **Modes**: `local` (`ModeLocal`), `in-repo` (`ModeInRepo`), and `git-branch` (`ModeGitBranch`).
- **Target types** (for `git-branch`): `same-repo-branch` (`TargetSameRepoBranch`, default branch `rwiki-docs`, default remote `origin`) and `external-repo` (`TargetExternalRepo`).
- **Roles**: `reader` (`RoleReader`), `maintainer` (`RoleMaintainer`), and `publisher` (`RolePublisher`).

`LoadEffectiveConfig` merges defaults, `.rwiki/config.yaml` (`Sync`), machine-local `StateDir()/sync-local.json` (`LocalConfig`), and local `rwiki.hooks.branches` via `hooks.ConfiguredBranches` ([`internal/sync/config.go:132-218`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L132-L218)):

- `ModeOverride` applies when resolved `Mode` is still `local`; `TargetTypeOverride`, `RemoteOverride`, `RemoteURLOverride`, `BranchOverride`, and `SourceBranchOverride` apply only when `p.Config == nil || p.Config.Sync == nil` (for example, on a fresh clone before the first pull).
- Hook branches prefer `hooks.ConfiguredBranches`, fall back to `HookBranchesOverride` when `.rwiki/config.yaml` sets none, and finally default to `[SourceBranch]`.
- `EffectiveConfig` initializes `AutoEvolve: true`, then assigns `cfg.AutoEvolve = lc.AutoEvolve` unconditionally, so a missing `sync-local.json` yields `AutoEvolve: false`.

`SaveEffectiveConfig` normalizes and validates the configuration before persisting to four locations ([`internal/sync/config.go:223-295`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L223-L295)):

1. `.rwiki/config.yaml` (when `p.Initialized` is true): stores only `Mode`, `SourceBranch`, and `HookBranches` for `local` mode, or full topology fields for `in-repo` and `git-branch`.
2. `StateDir()/sync-local.json`: written atomically (`0o600` in a `0o700` dir) with role, auto flags, `ExcludeLocally`, and topology overrides.
3. Local Git config `rwiki.hooks.branches`: updated via `hooks.SetBranches`.
4. `<CommonDir>/info/exclude`: `upsertExcludeBlock` writes the `# >>> rwiki-exclude >>>` / `# <<< rwiki-exclude <<<` marker block when `ModeGitBranch && ExcludeLocally`; otherwise `removeExcludeBlock` strips it ([`internal/sync/config.go:492-559`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L492-L559)).

`normalizeEffectiveConfig` defaults empty `Branch` to `main` for `external-repo` or `rwiki-docs` otherwise, falls back invalid `Role` to `maintainer`, normalizes `HookBranches` via `hooks.ParseBranches`, and enforces `reader` guardrails by forcing `AutoUpdate`, `AutoPush`, `AutoCheckRemote`, and `AutoCommitInRepo` to `false` ([`internal/sync/config.go:297-339`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L297-L339)). `RoleMaintainer` and `RolePublisher` are not differentiated inside `internal/sync`.

## Target Safety Validation and Migration Checks

`ValidateConfig` checks mode and role and delegates `git-branch` validation to `ValidateTarget` ([`internal/sync/config.go:342-389`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L342-L389)):

- Rejects invalid branch names via `validateBranchName` (empty, leading `-` or `/`, trailing `/` or `.lock`, `..`, `@{`, whitespace, control, or glob characters).
- In `same-repo-branch` mode (or empty `TargetType`), checks `validateRemoteName` (`^[A-Za-z0-9._-]+$`, no leading `-`) and refuses code branches: `main`, `master`, `dev`, `develop`, `head`, `release/*` (case-insensitive), the currently checked-out branch (`p.Git.Branch`), and the repository default branch (`p.Git.DefaultBranch`).
- In `external-repo` mode, calls `ValidateRemoteURL`, which rejects empty strings, leading `-`, `\r`, `\n`, `\x00`, `ext::`, and `file://`, allowing only SCP-style `user@host:path` (`scpURLRe`) or `https`, `http`, and `ssh` URLs with a non-empty host ([`internal/sync/config.go:391-443`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L391-L443)).

`resolveRemoteURL` re-validates `RemoteURL` for `external-repo` or reads `repo.RemoteURLByName` for `same-repo-branch` ([`internal/sync/config.go:492-559`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L492-L559)). `CheckMigration` (`migrate-check`) performs read-only pre-switch diagnostics: it marks non-Git directories safe only for `local`, collects tracked `.rwiki/` paths and dirty Wiki changes, warns on tracked files when switching to `git-branch`, and returns `SuggestedCommands` (`rwiki sync push` and `git rm -r --cached .rwiki`) without ever deleting or untracking files ([`internal/sync/config.go:447-490`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L447-L490)).

## Workflow Operations

All remote-writing operations operate under `StateDir()/sync.lock` (15 s timeout via `acquireSyncLock`) and track reconciled state per `remoteURL::branch` in `StateDir()/sync-baseline.json` (`SyncBaseline`) ([`internal/sync/transport.go:26-44`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/transport.go#L26-L44), [`internal/sync/transport.go:120-149`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/transport.go#L120-L149)).

| Operation | Entry Point | Behavior |
|---|---|---|
| `config` | `LoadEffectiveConfig`, `SaveEffectiveConfig` | Resolves, validates, and persists shared/local config, hook branches, and exclude block ([`internal/sync/config.go:132-218`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L132-L218), [`internal/sync/config.go:223-295`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L223-L295)). |
| `migrate-check` | `CheckMigration` | Reports tracked/dirty `.rwiki/` files and safe migration commands ([`internal/sync/config.go:447-490`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L447-L490)). |
| `status` | `InspectStatus` | Populates `StatusReport` with branch/remote metadata, local `merge.rwiki.driver` check, tracked `.rwiki/` count, unmerged conflicts, `force-regenerate.json` IDs, and preview entries ([`internal/sync/status.go:27-82`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L27-L82), [`internal/sync/status.go:113-168`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L113-L168)). Compares manifest commit/tree hash, `SyncBaseline` (in `git-branch`) or `p.Git.Status`, branch divergence, and `SourceTreeHash`-gated `BehindCommits` ([`internal/sync/status.go:170-247`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L170-L247)). Unless `StatusOptions.Fast` is set, runs the full-repository plan and catalog-drift scan (described below); optionally runs `ls-remote` when `CheckRemote` is true; assigns status in precedence: `conflict` > `updating` > `local` (`outdated`/`local_only`) > `remote_ahead` > `branch_diverged` > `outdated` > `local_modified` > `synced` ([`internal/sync/status.go:293-325`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L293-L325)). |
| `test` | `TestConnection` | Validates config and verifies remote reachability via `ls-remote --heads` for `in-repo` and `git-branch`, reporting `BranchExists` ([`internal/sync/status.go:330-373`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L330-L373)). |
| `history` | `History` | Returns up to 100 commits (invalid limits default to 20) from a shallow bare clone in `git-branch` mode or `git log -- <wikiPath>` otherwise ([`internal/sync/status.go:376-447`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L376-L447)). |
| `preview` | `ListPreviewEntries`, `CleanPreview` | Lists or removes the per-branch local preview overlay ([`internal/sync/status.go:376-447`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L376-L447)). |
| `push` | `Push` | `in-repo` (`pushInRepo`) aborts on merge/rebase in progress or staged non-Wiki paths (only `.rwiki/` and `.gitattributes` allowed), refreshes `manifest.json`, stages `existingWikiPaths`, commits, and pushes with `-u <remote> <branch>` fallback ([`internal/sync/transport.go:151-262`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/transport.go#L151-L262)). `git-branch` (`pushGitBranch`) validates target, sets `eng.DisablePreviewOverlay = true`, refreshes manifest, shallow-clones `cfg.Branch` (or initializes an orphan branch after verifying `ls-remote`), reconciles, retries once on non-fast-forward via `fetch` + `reset --hard FETCH_HEAD`, never force-pushes, and mirrors back remote-only files and `SyncBaseline` ([`internal/sync/transport.go:264-335`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/transport.go#L264-L335), [`internal/sync/transport.go:336-435`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/transport.go#L336-L435)). |
| `pull` | `Pull`, `PullIntoProject` | `in-repo` (`pullInRepo`) runs `git pull --ff-only` and refreshes the catalog ([`internal/sync/transport.go:671-707`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/transport.go#L671-L707)). `git-branch` shallow-clones `cfg.Branch`, invalidates baseline if `TargetKey` differs, detects conflicts on unmanaged dual-side edits or unmanaged edits to remotely deleted files unless `opts.Force` ([`internal/sync/transport.go:438-515`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/transport.go#L438-L515), [`internal/sync/transport.go:516-595`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/transport.go#L516-L595)), materializes missing `.rwiki/config.yaml` and `.rwiki/.gitignore` on fresh clones, writes knowledge atomically, merges `catalog.json` when baseline exists and `!opts.Force`, writes `manifest.json`, ensures the exclude block, and saves `SyncBaseline` ([`internal/sync/transport.go:596-670`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/transport.go#L596-L670)). |

`StatusOptions` also carries `Fast`, which skips the full-repository `eng.Plan` and module-drift scan for fast UI status checks ([`internal/sync/status.go:41-46`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L41-L46)). Without `Fast`, `InspectStatus` computes `NewModules` from `generate.DetectCatalogDrift` when a complete catalog exists (otherwise counting `plan.ActionCreate` tasks) and, on the source branch when `AffectedPages == 0`, derives stale `AffectedEntries` from `plan.ActionRefresh`/`plan.ActionExtend` tasks. With `Fast`, that plan and drift work is omitted; when on the source branch and `AffectedPages == 0`, it instead iterates `eng.Items()` and records managed entries whose `eng.FreshnessSources` state is `evidence.Stale` ([`internal/sync/status.go:249-291`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/status.go#L249-L291)).

During `git-branch` pushes, `reconcileForPush` resolves dual-side edits cleanly (local wins) only when both files pass `isManagedMarkdownBytes`—checking YAML frontmatter up to `\n---` or 16,384 bytes for `managed: true` ([`internal/sync/config.go:573-592`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/config.go#L573-L592)). Otherwise it aborts with `Conflicts`. Remote-only additions or edits are placed in `mirrorBack`, `catalog.json` is three-way merged, `config.yaml`, `manifest.json`, and `GenerateWikiREADME` output are written to the temp clone, and `mirrorBackAndSaveBaseline` persists the reconciled state locally ([`internal/sync/transport.go:728-878`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/transport.go#L728-L878)). Note that `scanKnowledgeDir` skips symlinks, hidden files/directories, and non-`.md` files.

## Manifest Provenance Tracking

`manifest.json` (`ManifestSchemaVersion = 1`) stores `ManifestSource{Branch, Commit, Tree}`, `Language`, `GeneratedAt`, `Pages`, and `CatalogVersion`. `ReadManifest` returns `(nil, nil)` on `fs.ErrNotExist`; `WriteManifest` fills default schema version and UTC timestamp and writes atomically (`0o644`) ([`internal/sync/manifest.go:18-77`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/manifest.go#L18-L77)).

`RefreshManifest` returns `(nil, nil)` when the project is uninitialized; otherwise it resets the engine, counts valid entries (`it.Err == nil && it.Entry != nil`), captures `EffectiveBranch`, `Head`, and `SourceTreeHash` (deterministic hash excluding `.rwiki/` and `.gitattributes` so Wiki-only commits never trigger redundant updates), reads `CatalogVersion` from `observe.WorktreeStore` (treating `0` with non-empty `Nodes` as `1`), and writes `manifest.json` ([`internal/sync/manifest.go:81-129`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/manifest.go#L81-L129)).

## Three-Way Catalog Merging

`MergeCatalogThreeWay(base, ours, theirs)` merges `observe.CatalogPlan` snapshots without conflict markers ([`internal/sync/catalog_merge.go:27-105`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/catalog_merge.go#L27-L105), [`internal/sync/catalog_merge.go:106-190`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/catalog_merge.go#L106-L190)):

- **Nil handling**: two nils return an error; one nil clones and normalizes the other.
- **Edit-beats-delete & deduplication**: candidate IDs are collected deterministically (`ours` order, then new IDs from `theirs`). Nodes deleted by one side stay deleted if untouched on the other, but are kept if the surviving side differs from `base`. Newly added nodes on either side are included.
- **Concurrent edits**: `catalogNodeEqual` compares scalar fields plus sorted `Scope`, `Read`, and `Uses` (excluding `Order`). When both sides diverge (or `base` lacks the node), `mergeNodePair` picks scalars from `theirs` only if `theirs.Updated.After(ours.Updated)` (ties go to `ours`), backfills empty `Title`/`Kind`/`Brief` from the other side, ORs `Expandable`, and unions trimmed non-empty `Scope`, `Read`, and `Uses` values.
- **Plan metadata**: `SchemaVersion`, `MaxDepth`, and `BuiltDepth` take `max`; `Complete` is ORed; `CatalogVersion` increments to `max(ours, theirs) + 1`; `Language`, `Commit`, and `Updated` follow the newer plan with fallback to non-empty values or `time.Now().UTC()`.

`normalizeCatalogNodes` deduplicates trimmed non-empty IDs (first wins), clears `ParentID` and sets `Level = 0` for self-references, missing parents, or cycles (`hasParentCycle`), recomputes `Level` from the parent chain (capped at 10 steps), stably sorts by `Order` (non-positive treated as `1_000_000 + i`, tie-broken by `ID`), and renormalizes `Order` monotonically `1..N` ([`internal/sync/catalog_merge.go:192-265`](https://github.com/edynasty/RepoWiki/blob/main/internal/sync/catalog_merge.go#L192-L265)).

See `git-sync-and-hooks/merge-driver-and-conflicts` for how `merge=rwiki` invokes `MergeCatalogThreeWay` and `ReadManifest`/`WriteManifest` during Git merges, and `cli-interface` for CLI flags.
