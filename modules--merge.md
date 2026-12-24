# internal/merge

> Installs and runs RepoWiki's custom Git merge driver, resolves pre-existing .rwiki/ merge conflicts (three-way catalog merge, newer-timestamp manifest selection, ours-wins for AI-managed entries with queued regeneration), applies confirmed manual resolutions for human-authored entries, and persists force-regenerate.json. Read it before changing merge rules, .gitattributes management, or conflict status reporting.

## Responsibility

Package `merge` owns Git merge integration for `.rwiki/` artifacts across four
files: custom merge-driver execution ([`internal/merge/driver.go:18-37`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L18-L37)),
local Git config and `.gitattributes` installation plus conflict inspection
([`internal/merge/setup.go:56-136`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L56-L136)), post-conflict resolution and guarded manual
write-back ([`internal/merge/resolve.go:37-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L37-L134)), and persistence of the
`force-regenerate.json` queue ([`internal/merge/force_queue.go:16-126`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L16-L126)).
AI-managed knowledge files are kept conflict-free by retaining `ours` and
queuing the entry ID for regeneration against the merged tree, while
unmanaged files fall back to standard conflict markers or `ManualRequired`
payloads so human-authored content is never silently discarded.

## Key Files and Symbols

| File | Key Types and Functions | Citation |
|---|---|---|
| `driver.go` | `RunMergeDriver`, `isKnowledgeMarkdown`, `EntryIDFromRelPath` | [`internal/merge/driver.go:18-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L18-L59) |
| `driver.go` | `IsManagedMarkdown`, `parseManagedFromHeader` | [`internal/merge/driver.go:61-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L61-L91) |
| `driver.go` | `mergeKnowledgeFiles`, `mergeCatalogFiles`, `mergeManifestFiles` | [`internal/merge/driver.go:93-149`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L93-L149) |
| `driver.go` | `parseCatalogFile`, `runGitMergeFile` | [`internal/merge/driver.go:151-177`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L151-L177) |
| `setup.go` | `attrBeginMarker`, `attrEndMarker`, `driverNameKey`, `driverCmdKey`, `Status` | [`internal/merge/setup.go:16-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L16-L35) |
| `setup.go` | `renderGitattributesBlock`, `quoteDriverBinary`, `SetupMergeDriver` | [`internal/merge/setup.go:37-85`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L37-L85) |
| `setup.go` | `InspectStatus`, `upsertGitattributesBlock`, `removeGitattributesBlock` | [`internal/merge/setup.go:87-187`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L87-L187) |
| `resolve.go` | `ManualConflict`, `ResolveResult`, `ResolveConflicts` | [`internal/merge/resolve.go:17-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L17-L113) |
| `resolve.go` | `ApplyManualResolution`, `resolveCatalogConflict` | [`internal/merge/resolve.go:115-168`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L115-L168) |
| `resolve.go` | `resolveManifestConflict`, `buildManualConflict` | [`internal/merge/resolve.go:170-211`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L170-L211) |
| `force_queue.go` | `forceQueueFile`, `ForceEntry`, `ForceQueue` | [`internal/merge/force_queue.go:16-29`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L16-L29) |
| `force_queue.go` | `LoadForceQueue`, `ForceRegenerateIDs`, `AddForceRegenerate` | [`internal/merge/force_queue.go:31-95`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L31-L95) |
| `force_queue.go` | `RemoveForceRegenerate`, `saveForceQueue` | [`internal/merge/force_queue.go:97-126`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L97-L126) |

## Data Flow and Module Interactions

The module relies on `modules/atomicfs` for atomic writes, `modules/gitx` for
repository commands and index-stage blobs, `modules/observe` for the
`CatalogPlan` schema, and `modules/sync` (imported as `wikisync`) for
`MergeCatalogThreeWay`, `Manifest`, `ReadManifest`, and `WriteManifest`. CLI
entry points referenced in doc comments (`rwiki merge-driver`,
`rwiki merge-resolve`) live in `modules/cli`.

```mermaid
flowchart TD
  CLI["modules/cli (merge-driver / merge-resolve)"]
  Setup["SetupMergeDriver / InspectStatus"]
  Driver["RunMergeDriver"]
  Resolve["ResolveConflicts / ApplyManualResolution"]
  Queue["force-regenerate.json (Add/Load/Remove)"]
  Sync["modules/sync (MergeCatalogThreeWay / Manifest)"]
  Gitx["modules/gitx (Repo / index stages 1-3)"]
  GitFile["git merge-file"]
  Atomic["modules/atomicfs (WriteFile)"]

  CLI --> Setup
  CLI --> Driver
  CLI --> Resolve
  Setup --> Gitx
  Setup --> Atomic
  Setup --> Queue
  Driver --> Sync
  Driver --> GitFile
  Driver --> Queue
  Driver --> Atomic
  Resolve --> Gitx
  Resolve --> Sync
  Resolve --> Queue
  Resolve --> Atomic
```

### Merge Driver Dispatch

`RunMergeDriver` normalizes `relPath` (trimming whitespace and leading `./`,
converting slashes) and routes `.rwiki/catalog.json`, `.rwiki/manifest.json`,
knowledge Markdown under `.rwiki/knowledge/`, or defaults to
`runGitMergeFile` ([`internal/merge/driver.go:18-37`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L18-L37)).

- **Managed Markdown**: `IsManagedMarkdown` normalizes CRLF, checks for a
  leading `---\n`, and scans up to `\n---` (or the first 16,384 bytes if
  unclosed) for a `managed:` line whose trimmed, unquoted value matches
  `"true"` case-insensitively ([`internal/merge/driver.go:61-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L61-L91)). When both
  `ours` and `theirs` are managed, `mergeKnowledgeFiles` leaves `oursPath`
  unchanged, records `EntryIDFromRelPath` in `force-regenerate.json` with
  reason `"merge_conflict"`, and returns exit code `0`
  ([`internal/merge/driver.go:93-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L93-L112)).
- **Catalog and manifest**: `mergeCatalogFiles` parses `ours` and `theirs`
  (treating missing, blank, or invalid JSON as errors) and `base` best-effort,
  calls `wikisync.MergeCatalogThreeWay`, and writes indented JSON atomically;
  on parse or merge failure it falls back to `git merge-file`
  ([`internal/merge/driver.go:114-133`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L114-L133), [`internal/merge/driver.go:151-164`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L151-L164)).
  `mergeManifestFiles` picks `theirs` only when
  `theirsM.GeneratedAt.After(oursM.GeneratedAt)` (ties keep `ours`) and falls
  back to `git merge-file` if either read fails or returns `nil`
  ([`internal/merge/driver.go:135-149`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L135-L149)).

### Pre-Existing Conflict Resolution

`ResolveConflicts` inspects `repo.UnmergedPaths(ctx, ".rwiki")` using index
stages `1` (base), `2` (ours), and `3` (theirs)
([`internal/merge/resolve.go:37-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L37-L113)). Unlike `RunMergeDriver`, failures in
`resolveCatalogConflict` ([`internal/merge/resolve.go:136-168`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L136-L168)),
`resolveManifestConflict` ([`internal/merge/resolve.go:170-191`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L170-L191)), unmanaged
knowledge files, or any other unmerged `.rwiki/` file are returned as
`ManualConflict` entries with best-effort `Base`, `Ours`, `Theirs`, and
working-tree `Current` contents ([`internal/merge/resolve.go:193-211`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L193-L211)).
Automatically resolved files are staged via `git add -- <rel>`.

`ApplyManualResolution` writes user-confirmed content for unmanaged entries
and stages it, rejecting paths outside `.rwiki/knowledge/*.md`, paths starting
with `..` or containing `/../`, and target symlinks checked via `os.Lstat`
([`internal/merge/resolve.go:115-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L115-L134)).

## Configuration and Persistence

`SetupMergeDriver` writes or removes two local Git config keys and a marked
block in root `.gitattributes` ([`internal/merge/setup.go:16-85`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L16-L85)):

- `merge.rwiki.name`: `"RepoWiki managed knowledge merge driver"`
- `merge.rwiki.driver`: `<quotedBinary> merge-driver %O %A %B %P`
  (`quoteDriverBinary` defaults blank paths to `"rwiki"` and single-quotes
  paths containing spaces, tabs, `'`, `"`, or `\`)
  ([`internal/merge/setup.go:45-54`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L45-L54))
- `.gitattributes` block delimited by `# >>> rwiki >>>` and
  `# <<< rwiki <<<`, binding `merge=rwiki` to `.rwiki/knowledge/**/*.md`,
  `.rwiki/catalog.json`, and `.rwiki/manifest.json`
  ([`internal/merge/setup.go:37-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L37-L43))

Removing the block deletes `.gitattributes` when only whitespace remains
([`internal/merge/setup.go:161-187`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L161-L187)).

The force-regeneration queue is stored in `<stateDir>/force-regenerate.json`
with directory mode `0o700` and file mode `0o600`, holding `ForceEntry` items
(`id`, `reason`, `recordedAt` in UTC) ([`internal/merge/force_queue.go:16-29`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L16-L29),
[`internal/merge/force_queue.go:117-126`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L117-L126)). `LoadForceQueue` treats empty
`stateDir`, `fs.ErrNotExist`, and invalid JSON as an empty queue
([`internal/merge/force_queue.go:31-48`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L31-L48)).

## Error Handling and Pitfalls

- **Non-nil-safe queue updates on I/O errors**: Both `AddForceRegenerate` and
  `RemoveForceRegenerate` ignore the error from `LoadForceQueue`
  (`q, _ := LoadForceQueue(stateDir)`). On a non-`ErrNotExist` read error, `q`
  is `nil` and dereferencing `q.Entries` will panic
  ([`internal/merge/force_queue.go:70-115`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L70-L115)).
- **No locking on `force-regenerate.json`**: Read-modify-write calls do not
  acquire a file lock, so concurrent merge-driver invocations sharing
  `stateDir` can overwrite each other's queued IDs
  ([`internal/merge/force_queue.go:70-126`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L70-L126)).
- **Heuristic frontmatter parsing**: `IsManagedMarkdown` uses line prefix
  matching instead of a YAML parser. Nested `managed: true` lines match,
  inline comments like `managed: true # note` evaluate `false`, and an
  unclosed header scans 16,384 bytes of the file
  ([`internal/merge/driver.go:61-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L61-L91)).
- **Ignored queue write errors and unused parameter**: `RunMergeDriver` accepts
  `repoRoot` without using it ([`internal/merge/driver.go:18-37`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L18-L37)), and both
  `mergeKnowledgeFiles` and `ResolveConflicts` discard errors returned by
  `AddForceRegenerate` ([`internal/merge/driver.go:106-108`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L106-L108),
  [`internal/merge/resolve.go:90-93`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L90-L93)).
- **Inconsistent path matching and status omission**: `RunMergeDriver` checks
  exact `.rwiki/catalog.json` or `/.rwiki/catalog.json`
  ([`internal/merge/driver.go:28-31`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L28-L31)), whereas `ResolveConflicts` and
  `InspectStatus` use `strings.HasSuffix(..., ".rwiki/catalog.json")` (and
  similarly for `manifest.json`), which also matches suffixes such as
  `foo.rwiki/catalog.json` ([`internal/merge/resolve.go:59-77`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L59-L77),
  [`internal/merge/setup.go:108-110`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L108-L110)). `InspectStatus` omits unmerged `.rwiki/`
  files outside metadata and knowledge Markdown, while `ResolveConflicts`
  returns them in `ManualRequired` ([`internal/merge/setup.go:105-121`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L105-L121),
  [`internal/merge/resolve.go:101-103`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L101-L103)).
- **Partial `ForceRegenerate` reporting**: `ResolveConflicts` backfills
  `res.ForceRegenerate` from `ForceRegenerateIDs(stateDir)` only when no new
  managed conflicts occurred during the call, so pre-existing queued IDs are
  omitted when a new managed conflict is resolved
  ([`internal/merge/resolve.go:106-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L106-L112)). `SetupMergeDriver` passes `""` as
  `stateDir` to `InspectStatus`, so its returned `Status.ForceRegenerate` is
  always empty ([`internal/merge/setup.go:71-85`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L71-L85)).
- **Unclosed `.gitattributes` markers**: If `# >>> rwiki >>>` exists without
  `# <<< rwiki <<<`, `upsertGitattributesBlock` appends a duplicate block,
  `removeGitattributesBlock` becomes a no-op, and `InspectStatus` still
  reports `GitattributesConfigured: true` as long as `"merge=rwiki"` appears
  anywhere in `.gitattributes` ([`internal/merge/setup.go:99-103`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L99-L103),
  [`internal/merge/setup.go:138-187`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L138-L187)).
- **Root-only `.gitattributes` rules**: `renderGitattributesBlock` targets
  root `.rwiki/...` paths even though `driver.go`, `resolve.go`, and
  `InspectStatus` also match nested `/.rwiki/...` paths
  ([`internal/merge/setup.go:37-43`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L37-L43), [`internal/merge/driver.go:39-44`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L39-L44),
  [`internal/merge/setup.go:123-130`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L123-L130)).
- **Exit-code contract for `git merge-file`**: `runGitMergeFile` passes
  through `exec.ExitError.ExitCode()` (conflict count or error status) and
  returns `(1, err)` if starting `git` fails
  ([`internal/merge/driver.go:166-177`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L166-L177)).

## Related Pages

- [internal/sync](modules--sync)
