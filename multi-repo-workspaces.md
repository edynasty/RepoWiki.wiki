# Multi-Repo Workspaces

> Groups several git repositories under one directory so their knowledge bases are searched and reported together. Covers the .rwiki/workspace.yaml file format, symlink-safe confined I/O, member enumeration, and the rwiki workspace init / search CLI flows. Read it before changing workspace files or cross-member discovery.

**Kind:** `module` · **Entry ID:** `config-workspaces-skill/multi-repo-workspaces` · **Tags:** `workspace` `multi-repo` `knowledge-base` `cli`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

Package `workspace` (internal/workspace) makes several projects — usually separate git repositories under one directory — inspectable and searchable together. A workspace is *only* a list of member directories stored in `<root>/.rwiki/workspace.yaml`; each member keeps its own knowledge base. Knowledge that spans members lives in an optional RepoWiki project at the workspace root, whose entries may cite files of any member (`internal/workspace/workspace.go:1-9`).

## File format

The file is `FileName = ".rwiki/workspace.yaml"` (`internal/workspace/workspace.go:29-36`):

```yaml
version: 1
name: my-workspace        # optional
members:
  - path: repo-a
    name: a               # optional display name, defaults to directory name
```

`Workspace{Version, Name, Members []Member, Root}`; `Root` is the absolute workspace directory and is never serialized (`yaml:"-"`) (`internal/workspace/workspace.go:49-56`). `Member.Path` is relative to the workspace root and slash-separated (`internal/workspace/workspace.go:41-47`).

Parsing in `loadFromRwikiRoot` (`internal/workspace/workspace.go:175-206`): the file is read through `fsx.ReadRegularInRoot` capped at `maxWorkspaceBytes = 1 << 20` (1 MiB); YAML decoding uses `KnownFields(true)` and accepts exactly one document. Member paths are normalized by `cleanMember` (`internal/workspace/workspace.go:208-220`): they must be relative, inside the workspace, and not `.` — a workspace file that arrives via a cloned repository cannot point RepoWiki at arbitrary directories. Duplicate member names (after default-name resolution) are rejected with a hint to set `name`. YAML parse failures pass through `sanitizeWorkspaceYAMLError` (`internal/workspace/workspace.go:134-160`), which keeps line numbers and unknown field names but discards raw scalar values so untrusted YAML cannot leak its contents into error text.

## Confinement and atomic create

All access to `.rwiki` goes through `openRwikiDir` (`internal/workspace/workspace.go:58-75`). In create mode it calls `os.OpenRoot(root)` plus `fsx.EnsureRealDir(base, ".rwiki", 0o755)`; read-only mode uses `fsx.OpenRealDir`. Both refuse a symlinked `.rwiki` and a non-directory `.rwiki`. `Save` writes the file atomically as a regular file inside that confined root via `atomicfs.WriteFileInRoot(..., 0o644)`, prepending a comment line and using 2-space YAML indent (`internal/workspace/workspace.go:224-248`); it refuses to write through a linked `.rwiki` or a linked `workspace.yaml`. `Resolve` (`internal/workspace/workspace.go:371-388`) follows symlinks on the member path and fails if the result escapes the workspace.

Tests pin this down: a sentinel YAML file outside the tree proves Find/Load/Save neither follow nor modify through a symlinked `.rwiki` or symlinked `workspace.yaml` (unix only), a regular-file `.rwiki` is refused on all three, and parse errors contain no raw scalar values (`internal/workspace/workspace_test.go:13-50`, `internal/workspace/workspace_test.go:99-123`).

## Member operations

- `Add(cwd, dirs...)` (`internal/workspace/workspace.go:273-312`): directories must exist, be real directories, and resolve inside `w.Root`; duplicates are skipped; a new member whose default display name clashes gets `name` set to its path with `/` replaced by `-`; members are kept sorted by path.
- `Remove(names...)` matches by display name or path (`internal/workspace/workspace.go:314-326`).
- `Member` / `MemberName` / `Abs` enumerate and resolve members (`internal/workspace/workspace.go:250-271`).
- `Scan(root, depth)` (`internal/workspace/workspace.go:328-369`) finds candidate members: directories containing a `.git` entry, up to `depth` levels (CLI default 2). It never descends into a repository it found, into hidden or symlinked directories, or into `node_modules`, `vendor`, `target`, `build`, `dist`, `out`.

## Discovery: Find and ErrNoWorkspace

`Find(dir)` (`internal/workspace/workspace.go:99-132`) resolves symlinks on the starting directory, then walks up ancestor directories checking for `.rwiki/workspace.yaml` — deliberately crossing git work-tree boundaries, since members are usually separate repositories. A linked or non-directory `.rwiki` on the path is an error, not something to follow. When the filesystem root is reached with no workspace, it returns `ErrNoWorkspace` (`internal/workspace/workspace.go:38-39`), whose text is `no RepoWiki workspace here (create one with: rwiki workspace init)` — the `rwiki` command name is asserted by test. The CLI maps this error to `engine.CodeNotFound` in `findWorkspace` (`internal/cli/commands_workspace.go:225-231`).

## CLI flows

`rwiki workspace init` (`internal/cli/commands_workspace.go:41-94`): refuses an existing workspace with `CodeConflict` ("this directory is already a workspace"); otherwise `Scan` with `-depth` (default 2) supplies the members, `Add` + `Save` write the file, and `-knowledge` additionally runs `initWorkspaceProject` (`internal/cli/commands_workspace.go:96-127`): it initialises a project at the workspace root, registers each member path as a module glob, and excludes top-level non-member directories so planning and citations stay within the members. `workspace add` / `remove` re-apply that policy via `syncRootConfig` (`internal/cli/commands_workspace.go:185-223`): every current member gets a `/path/` module glob, and top-level directories holding no member get a `/top/` exclude — keeping membership and the root project's read policy in step.

`rwiki workspace search <query>` (`internal/cli/commands_workspace.go:354-432`): `openMembers` (`internal/cli/commands_workspace.go:242-264`) opens an engine per member plus, when present, the initialised root project listed under the name `"(workspace)"`; a member directory nested inside *another* project is reported as uninitialised rather than opening that foreign project. Each opened knowledge base is searched with `engine.Search`, uninitialised members are reported as `uninitialised`, and the combined hits are stably sorted by BM25 score — the in-code comment notes cross-base scores are only roughly comparable, "good enough to order a short list". Defaults: limit 8, budget 2000 estimated tokens, +8 cost per hit for member name and read command; the human output suggests `rwiki -C <member-dir> read <id>` per hit.

```mermaid
flowchart TD
    INIT[rwiki workspace init] --> SCAN[workspace.Scan git work trees]
    SCAN --> ADD[Workspace.Add]
    ADD --> SAVE[Workspace.Save]
    SAVE --> ROOT[os.OpenRoot + EnsureRealDir .rwiki]
    ROOT --> ATOM[atomicfs.WriteFileInRoot workspace.yaml]
    SEARCH[rwiki workspace search] --> FIND[workspace.Find upward walk]
    FIND --> LOAD[loadFromRwikiRoot, 1 MiB cap]
    LOAD --> MEM[openMembers: root project + engine per member]
    MEM --> BMD[engine.Search each member, stable-sort by BM25]
```

## Pitfalls

- `.rwiki` and `workspace.yaml` must stay real directories / regular files; `Exists` reports a symlink as an error rather than "absent" (`internal/workspace/workspace.go:77-97`).
- `Load` returns a `fs.PathError` with `fs.ErrNotExist` when `.rwiki` does not exist, and the 1 MiB read cap applies to the file, not to the number of members (`internal/workspace/workspace.go:162-173`).
- Member display names default to the base directory name; two members like `a/b` and `c/b` would clash, and `Add` renames the newcomer to a `a-b` / `c-b` style slug.
- Removing a member re-excludes its top-level directory in the root project config only when no remaining member occupies that directory (`internal/cli/commands_workspace.go:215-221`).

<details>
<summary>Cited Source Files (27)</summary>

- [`internal/workspace/workspace.go:1-9`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L1-L9)
- [`internal/workspace/workspace.go:29-36`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L29-L36)
- [`internal/workspace/workspace.go:49-56`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L49-L56)
- [`internal/workspace/workspace.go:41-47`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L41-L47)
- [`internal/workspace/workspace.go:175-206`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L175-L206)
- [`internal/workspace/workspace.go:208-220`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L208-L220)
- [`internal/workspace/workspace.go:134-160`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L134-L160)
- [`internal/workspace/workspace.go:58-75`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L58-L75)
- [`internal/workspace/workspace.go:224-248`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L224-L248)
- [`internal/workspace/workspace.go:371-388`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L371-L388)
- [`internal/workspace/workspace_test.go:13-50`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace_test.go#L13-L50)
- [`internal/workspace/workspace_test.go:99-123`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace_test.go#L99-L123)
- [`internal/workspace/workspace.go:273-312`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L273-L312)
- [`internal/workspace/workspace.go:314-326`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L314-L326)
- [`internal/workspace/workspace.go:250-271`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L250-L271)
- [`internal/workspace/workspace.go:328-369`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L328-L369)
- [`internal/workspace/workspace.go:99-132`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L99-L132)
- [`internal/workspace/workspace.go:38-39`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L38-L39)
- [`internal/cli/commands_workspace.go:225-231`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L225-L231)
- [`internal/cli/commands_workspace.go:41-94`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L41-L94)
- [`internal/cli/commands_workspace.go:96-127`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L96-L127)
- [`internal/cli/commands_workspace.go:185-223`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L185-L223)
- [`internal/cli/commands_workspace.go:354-432`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L354-L432)
- [`internal/cli/commands_workspace.go:242-264`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L242-L264)
- [`internal/workspace/workspace.go:77-97`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L77-L97)
- [`internal/workspace/workspace.go:162-173`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L162-L173)
- [`internal/cli/commands_workspace.go:215-221`](https://github.com/edynasty/RepoWiki/blob/main/internal/cli/commands_workspace.go#L215-L221)

</details>
