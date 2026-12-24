# Multi-Repository Workspaces

> Manages .rwiki/workspace.yaml for grouping separate repositories under one root directory: ancestor discovery across git work trees, symlink and untrusted-YAML defenses, membership editing, repository scanning, and atomic saves. Read before changing multi-repo discovery, membership rules, or workspace confinement.

## Responsibility and Schema

Package `workspace` groups multiple projects—typically separate git repositories under a common directory—so RepoWiki can inspect and search them together ([`internal/workspace/workspace.go:1-56`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L1-L56)). Each member keeps its own knowledge base; cross-member knowledge lives in an optional project at the workspace root.

The manifest path is `FileName = ".rwiki/workspace.yaml"` relative to the workspace root, with `rwikiDirName = ".rwiki"`, `workspaceBaseName = "workspace.yaml"`, and `maxWorkspaceBytes = 1 << 20` (1 MiB). When no enclosing manifest exists, `Find` returns `ErrNoWorkspace` (`"no RepoWiki workspace here (create one with: rwiki workspace init)"`).

| Type / Field | Tags | Meaning |
|---|---|---|
| `Workspace.Version` | `yaml:"version"` | Schema version; `Save` defaults `0` to `1` |
| `Workspace.Name` | `yaml:"name,omitempty"` | Optional workspace display name |
| `Workspace.Members` | `yaml:"members"` | Ordered list of `Member` entries |
| `Workspace.Root` | `yaml:"-"` | Absolute workspace root directory (runtime only) |
| `Member.Name` | `yaml:"name,omitempty" json:"name"` | Optional short display name; defaults to directory basename |
| `Member.Path` | `yaml:"path" json:"path"` | Relative, slash-separated path inside the workspace root |

## Architecture and Data Flow

`internal/workspace` delegates real-directory confinement, path cleaning, and bounded regular-file reads to `internal/fsx` (`storage-and-policy/ignore-policy-and-secrets`) and atomic writes to `internal/atomicfs` (`storage-and-policy/atomic-io-and-file-locking`).

```mermaid
flowchart LR
  Caller["Caller (dir / root)"] --> Find["Find / Load / Exists"]
  Find --> Open["openRwikiDir (fsx.OpenRealDir)"]
  Open --> RwikiRoot["os.Root on .rwiki"]
  RwikiRoot --> Loader["loadFromRwikiRoot (ReadRegularInRoot <= 1 MiB)"]
  Loader --> Sanitize["yaml.Decoder KnownFields + sanitizeWorkspaceYAMLError"]
  Sanitize --> Clean["cleanMember (fsx.Clean, rejects root)"]
  Clean --> Ws["Workspace struct"]
  Ws --> Ops["Member / Add / Remove / Resolve"]
  Ws --> Save["Save -> openRwikiDir(create=true) -> atomicfs.WriteFileInRoot"]
  RootDir["Root directory"] --> Scan["Scan (depth-limited .git walk)"]
```

## Confinement and Untrusted-Input Defenses

Because a workspace file can originate from a cloned repository, every read and write avoids following symlinks or exposing arbitrary file contents ([`internal/workspace/workspace.go:58-97`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L58-L97), [`internal/workspace/workspace.go:162-206`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L162-L206)):

- **`openRwikiDir(root, create)`** ([`internal/workspace/workspace.go:58-75`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L58-L75)): When `create` is `false`, calls `fsx.OpenRealDir` on `<root>/.rwiki` (returning `(nil, false, nil)` if absent). When `create` is `true`, opens `root` via `os.OpenRoot` and calls `fsx.EnsureRealDir` with mode `0o755`, refusing symlinked or non-directory `.rwiki` paths.
- **`Exists(root)`** ([`internal/workspace/workspace.go:80-97`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L80-L97)): Opens `.rwiki` via `openRwikiDir(root, false)` and checks `rwikiRoot.Lstat("workspace.yaml")`. Returns `(false, nil)` for `fs.ErrNotExist`, errors if `!info.Mode().IsRegular()` (refusing symlinks and special files), and returns `(true, nil)` otherwise.
- **`Load(root)` and `loadFromRwikiRoot(root, rwikiRoot)`** ([`internal/workspace/workspace.go:162-206`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L162-L206)): Reads `workspace.yaml` with `fsx.ReadRegularInRoot` capped at `1 << 20` bytes so symlinks cannot leak outside files and special files cannot block. Decodes with `yaml.NewDecoder` and `dec.KnownFields(true)`, then calls `dec.Decode(new(any))` and requires `io.EOF` so multi-document YAML streams are rejected. Normalizes every member path via `cleanMember` and rejects duplicate `MemberName` values (`duplicate member name %q (set 'name' to tell them apart)`).
- **`sanitizeWorkspaceYAMLError(err)`** ([`internal/workspace/workspace.go:134-160`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L134-L160)): Preserves only numeric `line <N>` locations from `*yaml.TypeError` entries and unknown field names matching letters, digits, `_`, or `-`. Other type/duplicate errors become `incompatible value or duplicate field`, and syntax or non-`TypeError` failures collapse to `invalid YAML configuration`, discarding raw scalar values.
- **`cleanMember(p)`** ([`internal/workspace/workspace.go:208-220`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L208-L220)): Validates member paths with `fsx.Clean` and rejects `"."` and `""` (`"the workspace root itself cannot be a member"`).
- **`Resolve(m)`** ([`internal/workspace/workspace.go:371-388`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L371-L388)): Evaluates symlinks on both `w.Abs(m)` and `w.Root` via `filepath.EvalSymlinks`, computes `filepath.Rel(root, abs)`, and rejects errors, `"."`, `".."`, or `".."+sep` prefixes so a member cannot resolve to or escape the workspace root.

## Discovery, Membership, Scanning, and Persistence

- **Ancestor discovery (`Find`)** ([`internal/workspace/workspace.go:99-132`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L99-L132)): Resolves `dir` with `filepath.Abs` and best-effort `filepath.EvalSymlinks`, then walks `filepath.Dir(d)` to the filesystem root. Unlike project discovery (`storage-and-policy/project-discovery-and-config`), it intentionally crosses git work tree boundaries because members are separate repositories. Any symlinked or non-directory `.rwiki` along the ancestor chain aborts immediately with an error. If `.rwiki` exists and `rwikiRoot.Lstat("workspace.yaml")` succeeds, `loadFromRwikiRoot` loads and validates the file (rejecting symlinks/non-regular files). Reaching the filesystem root returns `ErrNoWorkspace`.
- **Lookups (`MemberName`, `Abs`, `Member`)** ([`internal/workspace/workspace.go:250-271`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L250-L271)): `MemberName` returns `m.Name` if set, otherwise `filepath.Base(filepath.FromSlash(m.Path))`. `Abs` joins `w.Root` with the OS-separator form of `m.Path`. `Member` matches either `w.MemberName(m)` or `m.Path` (with trailing `/` trimmed after `filepath.ToSlash`).
- **Membership mutation (`Add`, `Remove`)** ([`internal/workspace/workspace.go:273-326`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L273-L326)): `Add(cwd, dirs...)` resolves relative inputs against `cwd`, calls best-effort `filepath.EvalSymlinks`, requires `os.Stat` to report a directory, checks containment via `filepath.Rel(w.Root, abs)`, normalizes through `cleanMember`, and skips paths already present. When a new member's default basename collides with an existing member's name or path via `w.Member(w.MemberName(m))`, `m.Name` is disambiguated by replacing `/` with `-`. After processing all arguments, `Add` sorts `w.Members` lexicographically by `Path`. `Remove(names...)` resolves each target with `w.Member`, deletes matching `Path` entries via `slices.DeleteFunc`, and errors on the first unknown name.
- **Repository discovery (`Scan`)** ([`internal/workspace/workspace.go:328-369`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L328-L369)): Walks `root` starting at `level = 1` up to `depth`, skipping non-directories, hidden names (leading `.`), symlinks (`fs.ModeSymlink`), and `skipScan` directories (`node_modules`, `vendor`, `target`, `build`, `dist`, `out`). A subdirectory passes when `os.Lstat(filepath.Join(sub, ".git"))` succeeds (matching both `.git` directories and worktree/submodule `.git` files); `Scan` records its slash-separated relative path without descending into it. Recursive `fs.ErrPermission` errors are ignored, and results are sorted.
- **Atomic persistence (`Save`)** ([`internal/workspace/workspace.go:222-248`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L222-L248)): Defaults `Version` from `0` to `1`, prepends a single comment line, encodes YAML with 2-space indentation, opens/creates `.rwiki` through `openRwikiDir(w.Root, true)`, and writes `workspace.yaml` with mode `0o644` via `atomicfs.WriteFileInRoot`.

## Pitfalls and Verification

- **Asymmetric symlink resolution in `Add`:** Unlike `Resolve`, `Add` calls `filepath.EvalSymlinks` on each candidate directory but not on `w.Root` ([`internal/workspace/workspace.go:282-295`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L282-L295), [`internal/workspace/workspace.go:375-383`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L375-L383)). If a caller constructs `Workspace.Root` with a symlink component instead of loading via `Find`, `filepath.Rel` can reject valid members as outside the workspace.
- **Partial in-memory mutation on error:** Both `Add` and `Remove` mutate `w.Members` inside their loops and return partial `added`/`removed` slices on error; in `Add`, `w.Members` is also left unsorted if a later argument fails ([`internal/workspace/workspace.go:277-325`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L277-L325)).
- **Schema checks left to callers:** `loadFromRwikiRoot` enforces unique `MemberName` values, not `Version` bounds or unique `Path` entries when two entries set distinct explicit `name` values ([`internal/workspace/workspace.go:191-205`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L191-L205)).
- **`Scan` depth boundary:** Because `walk` starts at `level = 1` and checks `level < depth` only before recursing, `depth <= 0` still scans immediate children of `root` ([`internal/workspace/workspace.go:356-365`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace.go#L356-L365)).
- **Unit test coverage:** `TestWorkspaceRefusesLinkedOrNonDirRwiki` verifies that symlinked `.rwiki` directories and symlinked `workspace.yaml` files are refused on `Find`, `Load`, and `Save` on non-Windows platforms without modifying outside sentinel files or leaking sentinel values ([`internal/workspace/workspace_test.go:13-81`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace_test.go#L13-L81)). It also verifies regular-file `.rwiki` refusal, YAML scalar redaction in `Load` errors, and that `ErrNoWorkspace` references `rwiki workspace init` ([`internal/workspace/workspace_test.go:83-124`](https://github.com/edynasty/RepoWiki/blob/main/internal/workspace/workspace_test.go#L83-L124)).

## Related Pages

- [Skills, Workspaces, and Publishing](skills-workspace-export)
- [Ignore Policy, Globbing, and Secrets](storage-and-policy--ignore-policy-and-secrets)
- [Atomic I/O and File Locking](storage-and-policy--atomic-io-and-file-locking)
- [Project Discovery and Configuration](storage-and-policy--project-discovery-and-config)
