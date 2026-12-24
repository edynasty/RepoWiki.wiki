# Merge Driver and Conflict Resolution

> Implements RepoWiki's merge=rwiki Git custom merge driver, .gitattributes setup, force-regeneration queue (force-regenerate.json), and post-conflict resolver for .rwiki/ artifacts. Read this before changing how catalog.json, manifest.json, AI-managed entries (managed: true), or human-authored entries (managed: false) merge or are staged after Git conflicts.

## Overview and Flow

Package `merge` handles both merge-time invocation by Git (`merge=rwiki`) and post-conflict recovery when conflicts already exist in the Git index under `.rwiki/`. For surrounding `gitx` plumbing, hook triggers, and `sync` config, see `git-sync-and-hooks`; for `MergeCatalogThreeWay` and `Manifest` formats, see `git-sync-and-hooks/wiki-sync-and-manifest`.

```mermaid
flowchart TD
  Git["Git merge (merge=rwiki)"] -->|"rwiki merge-driver %O %A %B %P"| Driver["RunMergeDriver"]
  Driver -->|".rwiki/catalog.json"| Cat["mergeCatalogFiles -> wikisync.MergeCatalogThreeWay"]
  Driver -->|".rwiki/manifest.json"| Man["mergeManifestFiles (newer GeneratedAt)"]
  Driver -->|".rwiki/knowledge/**/*.md"| Know["mergeKnowledgeFiles"]
  Driver -->|"default / parse fallback"| GMF["runGitMergeFile (git merge-file)"]
  Cat -->|"error"| GMF
  Man -->|"error"| GMF
  Know -->|"both IsManagedMarkdown"| Queue["AddForceRegenerate (force-regenerate.json)"]
  Know -->|"either false"| GMF

  Index["Unmerged .rwiki index stages 1/2/3"] --> Resolve["ResolveConflicts"]
  Resolve -->|"catalog/manifest/both managed"| Stage["atomicfs.WriteFile + git add --"]
  Stage -->|"managed entry"| Queue
  Resolve -->|"unmanaged or failed"| Manual["ManualConflict (ManualRequired)"]
  Manual --> Apply["ApplyManualResolution (Lstat symlink check + git add --)"]
```

## Driver Installation and Status Inspection

`SetupMergeDriver` configures repository-local Git keys `merge.rwiki.name` and `merge.rwiki.driver` (`<binary> merge-driver %O %A %B %P`, POSIX single-quoted by `quoteDriverBinary` when the path contains spaces, quotes, or backslashes) and manages a `# >>> rwiki >>>` / `# <<< rwiki <<<` block in `.gitattributes` assigning `merge=rwiki` to `.rwiki/knowledge/**/*.md`, `.rwiki/catalog.json`, and `.rwiki/manifest.json` ([`internal/merge/setup.go:16-54`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L16-L54), [`internal/merge/setup.go:56-85`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L56-L85)). Passing `uninstall = true` unsets both local config keys (ignoring missing-key errors) and calls `removeGitattributesBlock`, which deletes `.gitattributes` if only whitespace remains; `upsertGitattributesBlock` replaces an existing marker block in place or appends it with `atomicfs.WriteFile` ([`internal/merge/setup.go:138-187`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L138-L187)).

`InspectStatus` returns a `Status` struct reporting `MergeDriverInstalled` (whether local `merge.rwiki.driver` contains `"merge-driver"`), `GitattributesConfigured`, `CurrentBranch`, `MergeInProgress`, `ForceRegenerate`, sorted `ConflictedMetadata`/`ConflictedManaged`/`ConflictedUnmanaged`, and `DirtyWikiFiles` ([`internal/merge/setup.go:87-136`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L87-L136)). Because `SetupMergeDriver` calls `InspectStatus(ctx, repo, "")`, its returned `Status.ForceRegenerate` is always empty.

## Custom Merge Driver Contract (`RunMergeDriver`)

`RunMergeDriver(ctx, repoRoot, stateDir, basePath, oursPath, theirsPath, relPath)` writes the merged result in place to `oursPath` and returns a process exit code (`0` for clean merge, non-zero when conflict markers remain) ([`internal/merge/driver.go:18-44`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L18-L44)). After normalizing slashes, trimming whitespace, and stripping a leading `./`, it dispatches:

1. **`.rwiki/catalog.json`** (exact match or `/.rwiki/catalog.json` suffix) -> `mergeCatalogFiles`: parses `oursPath` and `theirsPath` as `*observe.CatalogPlan` via `parseCatalogFile` (whitespace-only files return `os.ErrNotExist`), loads `basePath` best-effort (`nil` on error), calls `wikisync.MergeCatalogThreeWay`, and writes indented JSON with a trailing newline via `atomicfs.WriteFile` (`0o644`). Parse or merge errors fall back to `runGitMergeFile` ([`internal/merge/driver.go:114-149`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L114-L149), [`internal/merge/driver.go:151-177`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L151-L177)).
2. **`.rwiki/manifest.json`** (exact match or `/.rwiki/manifest.json` suffix) -> `mergeManifestFiles`: reads both manifests with `wikisync.ReadManifest`, selects `theirsM` only if `theirsM.GeneratedAt.After(oursM.GeneratedAt)` (ties keep `oursM`), and writes with `wikisync.WriteManifest`. Any read error or `nil` manifest falls back to `runGitMergeFile` ([`internal/merge/driver.go:114-149`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L114-L149)).
3. **`.rwiki/knowledge/**/*.md`** (`isKnowledgeMarkdown`: `.md` suffix plus prefix `.rwiki/knowledge/` or substring `/.rwiki/knowledge/`) -> `mergeKnowledgeFiles`: reads both files; when both pass `IsManagedMarkdown`, leaves `oursPath` intact with zero conflict markers, queues `AddForceRegenerate(stateDir, id, "merge_conflict")` when `EntryIDFromRelPath` and `stateDir` are non-empty (ignoring queue write errors), and returns `0`. Otherwise it delegates to `runGitMergeFile` ([`internal/merge/driver.go:93-112`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L93-L112)).
4. **All other paths** -> `runGitMergeFile`: executes `git merge-file <ours> <base> <theirs>`, returning `*exec.ExitError.ExitCode()` with a `nil` error when conflicts remain, or `(1, err)` for other execution failures ([`internal/merge/driver.go:151-177`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L151-L177)).

Note that `repoRoot` is accepted in `RunMergeDriver`'s signature for contract symmetry but unused in the body ([`internal/merge/driver.go:18-44`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L18-L44)).

## Frontmatter Detection and Entry ID Extraction

- `EntryIDFromRelPath` normalizes `relPath`, finds the first `.rwiki/knowledge/` marker, requires a `.md` suffix, and returns the stripped relative ID (preserving nested `/` segments), or `""` otherwise ([`internal/merge/driver.go:46-59`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L46-L59)).
- `IsManagedMarkdown` normalizes `\r\n` to `\n`, requires a leading `---\n`, and slices up to `\n---`. If no closing delimiter exists, it inspects up to 16,384 bytes after `---\n`. `parseManagedFromHeader` scans trimmed lines for prefix `managed:`, strips surrounding `'` or `"`, and compares case-insensitively to `"true"` ([`internal/merge/driver.go:61-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L61-L91)). Missing or unparseable frontmatter returns `false`, protecting human-authored entries from silent overwrite.

## Force-Regeneration Queue (`force-regenerate.json`)

When two AI-managed entries conflict, the driver avoids conflict markers by keeping `ours` and recording the entry ID in `StateDir()/force-regenerate.json` so subsequent regeneration rebuilds the entry against the merged code tree ([`internal/merge/force_queue.go:16-48`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L16-L48)):

- `ForceQueue` persists `Entries []ForceEntry`, each carrying `ID`, optional `Reason`, and UTC `RecordedAt`.
- `LoadForceQueue` returns an empty `&ForceQueue{}, nil` when `stateDir` is blank, the file is missing (`fs.ErrNotExist`), or JSON unmarshaling fails; other read errors propagate ([`internal/merge/force_queue.go:16-48`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L16-L48)).
- `ForceRegenerateIDs` returns sorted, deduplicated, non-empty entry IDs (or `nil` if empty/errored) ([`internal/merge/force_queue.go:50-68`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L50-L68)).
- `AddForceRegenerate` upserts by exact `ID` (updating `Reason` and `RecordedAt` when present, otherwise appending) and writes via `saveForceQueue` (`0o700` directory, `0o600` file, `atomicfs.WriteFile`). Blank `stateDir` or `id` is a no-op ([`internal/merge/force_queue.go:70-95`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L70-L95), [`internal/merge/force_queue.go:97-126`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L97-L126)).
- `RemoveForceRegenerate` drops matching trimmed IDs and saves the remaining slice ([`internal/merge/force_queue.go:97-126`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/force_queue.go#L97-L126)).

Both mutators ignore errors from `LoadForceQueue` and perform read-modify-write without file locking.

## Post-Conflict Resolution (`ResolveConflicts` and `ApplyManualResolution`)

When conflicts are already recorded in the index (for example, when the merge driver was not installed), `ResolveConflicts(ctx, repo, stateDir)` inspects `repo.UnmergedPaths(ctx, ".rwiki")` using index stages `1` (base), `2` (ours), and `3` (theirs), returning `ResolveResult{Resolved, ForceRegenerate, ManualRequired, NeedsUpdate}` ([`internal/merge/resolve.go:17-35`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L17-L35), [`internal/merge/resolve.go:44-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L44-L113)):

1. **`.rwiki/catalog.json`**: `resolveCatalogConflict` reads stage `2` and `3` blobs plus optional stage `1`, runs `wikisync.MergeCatalogThreeWay`, and writes via `atomicfs.WriteFile` (`0o644`), then stages with `git add --`. Resolution errors fall back to `ManualRequired` ([`internal/merge/resolve.go:44-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L44-L113), [`internal/merge/resolve.go:136-168`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L136-L168)).
2. **`.rwiki/manifest.json`**: `resolveManifestConflict` unmarshals stages `2` and `3` as `wikisync.Manifest`, picks `theirsM` iff `theirsM.GeneratedAt.After(oursM.GeneratedAt)`, writes via `wikisync.WriteManifest`, and stages with `git add --` ([`internal/merge/resolve.go:44-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L44-L113), [`internal/merge/resolve.go:170-191`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L170-L191)).
3. **Knowledge Markdown**: if both stage `2` and `3` blobs exist and pass `IsManagedMarkdown`, writes `oursBlob` atomically, stages with `git add --`, appends to `Resolved` and `ForceRegenerate`, queues `AddForceRegenerate(stateDir, id, "merge_conflict")` (ignoring queue write errors), and sets `NeedsUpdate = true`. Otherwise (including `managed: false` or missing stage blobs such as modify/delete conflicts) it appends a `ManualConflict` ([`internal/merge/resolve.go:44-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L44-L113)).
4. **Other unmerged paths**: appended directly to `ManualRequired`.

`buildManualConflict` captures `Path`, `EntryID`, best-effort `Base`/`Ours`/`Theirs` stage blobs, and working-tree `Current` contents ([`internal/merge/resolve.go:193-211`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L193-L211)). After the loop, `ResolveConflicts` loads `ForceRegenerateIDs(stateDir)` only when `len(res.ForceRegenerate) == 0` and sets `NeedsUpdate = true` whenever `ForceRegenerate` is non-empty ([`internal/merge/resolve.go:44-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L44-L113)).

For human-authored conflicts resolved by a user or agent, `ApplyManualResolution(ctx, repo, relPath, content)` cleans and normalizes `relPath`, rejects anything outside `.rwiki/knowledge/*.md` or containing `..` traversal, calls `os.Lstat` to refuse writing through an existing symbolic link (`os.ModeSymlink`), creates parent directories (`0o755`), writes atomically with `atomicfs.WriteFile` (`0o644`), and stages with `git add --` ([`internal/merge/resolve.go:115-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L115-L134)).

## Pitfalls and Tests

- **Suffix check asymmetry**: `driver.go` requires exact `.rwiki/...` or `/.rwiki/...` boundary for `catalog.json` and `manifest.json`, whereas `resolve.go` and `setup.go` use `strings.HasSuffix(rel, ".rwiki/...")` without the leading-slash check ([`internal/merge/driver.go:18-44`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L18-L44), [`internal/merge/resolve.go:44-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L44-L113), [`internal/merge/setup.go:87-136`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/setup.go#L87-L136)).
- **Frontmatter parsing is line-based**: `parseManagedFromHeader` does not strip trailing YAML comments (`managed: true # comment` evaluates `false`) ([`internal/merge/driver.go:61-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/driver.go#L61-L91)).
- **Symlink check scope**: `ApplyManualResolution` calls `os.Lstat` on the target file itself, not ancestor directories ([`internal/merge/resolve.go:115-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L115-L134)).
- **Force-queue merging in `ResolveResult`**: resolving any new managed conflict prevents pre-existing IDs in `force-regenerate.json` from being appended to `res.ForceRegenerate` ([`internal/merge/resolve.go:44-113`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/resolve.go#L44-L113)).
- **Tests**: `TestMergeDriverManagedEnqueuesForceRegenerate` and `TestMergeDriverUnmanagedPreservesConflict` verify `RunMergeDriver` queuing vs. conflict-marker preservation ([`internal/merge/merge_test.go:25-72`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/merge_test.go#L25-L72)). `TestSetupMergeDriverAndResolveConflicts` tests `SetupMergeDriver` install/uninstall and real diverging-branch conflicts via `ResolveConflicts` ([`internal/merge/merge_test.go:74-141`](https://github.com/edynasty/RepoWiki/blob/main/internal/merge/merge_test.go#L74-L141)). `ApplyManualResolution` and the `catalog.json`/`manifest.json` merge paths are not directly covered in `merge_test.go`.

## Related Pages

- [Git Plumbing, Hooks, Sync, and Merge](git-sync-and-hooks)
- [Git Plumbing and Detached Worktrees](git-sync-and-hooks--git-plumbing-and-worktrees)
- [Wiki Sync, Config, and Manifests](git-sync-and-hooks--wiki-sync-and-manifest)
- [Atomic I/O and File Locking](storage-and-policy--atomic-io-and-file-locking)
- [CLI Command Surface and Contracts](cli-interface)
