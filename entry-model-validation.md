# Entry Schema, Sections & Validation

> The knowledge-entry contract: a Markdown file with a YAML header (SchemaVersion 1), closed Kinds and Basis values, Source exactly-one semantics, the byte-identical Render/Parse round-trip, the body's ATX section and citation model, and ValidateStructure's issue codes, size limits, secret scan and conflict-marker check. Read it before changing the entry format, header fields, or CLI validation behavior.

**Kind:** `interface` · **Entry ID:** `knowledge-engine/entry-model-validation` · **Tags:** `knowledge` `entry` `schema` `validation` `citation` `yaml`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Responsibility

An entry is a Markdown file under `.rwiki/knowledge/<id>.md` (`FileName`,
`internal/knowledge/entry.go:335-344`) with a YAML header parsed by
`Parse` and checked by `ValidateStructure`. The package owns the whole
contract; nothing here depends on a model or agent
(`internal/knowledge/entry.go:1-5`).

## Header fields and id rules

`SchemaVersion` is 1; an entry with a nonzero `schema` that differs is a
`schema_unsupported` error (`internal/knowledge/entry.go:19-21`,
`internal/knowledge/validate.go:97-99`). `Kinds` is a closed set of ten
values with one-line purposes; any other kind is `kind_invalid`
(`internal/knowledge/entry.go:26-64`).

`Basis` has four values — `source`, `documented`, `confirmed`,
`inferred` — and the type comment states it never upgrades by itself: only
a person (or an agent acting on a person's explicit statement) may mark an
entry confirmed (`internal/knowledge/entry.go:66-92`). A `decision` entry
must rest on `documented` or `confirmed` basis, else `decision_needs_record`
(`internal/knowledge/validate.go:135-138`).

`Lines` is an inclusive, 1-based range; the zero value means whole file.
`ParseLines` accepts `"12"`, `"12-40"`, and `L`-prefixed forms, rejects
`from < 1` and `to < from` (`internal/knowledge/entry.go:94-135`); YAML and
JSON unmarshaling accept bare numbers or strings
(`internal/knowledge/entry.go:140-161`).

`Source` sets exactly one of `Path`, `URL`, `Note` plus `Lines` on path
sources; `Hash` and `Anchor` are written by RepoWiki and never trusted from
a submitter (`internal/knowledge/entry.go:163-172`). `Origin` records
`By` (`embedded:<model>`, `agent:<name>`, `human`), `Run`, `Commit` and
RFC 3339 `At` (`internal/knowledge/entry.go:188-198`); `ScopeState`
snapshots scope file membership for drift detection
(`internal/knowledge/entry.go:200-205`).

The `Entry` struct carries `Managed` — managed entries may be rewritten by
RepoWiki when stale, unmanaged (human-curated) ones are only flagged
(`internal/knowledge/entry.go:207-228`). Entry ids match `idPattern`
(lowercase `a-z0-9` segments joined by `-`, `_` or `.`, separated by `/`),
capped at `MaxIDLength` 120 bytes; `ValidID` enforces both
(`internal/knowledge/entry.go:323-332`). `Slugify` turns titles into id
segments, truncating at 60 characters
(`internal/knowledge/entry.go:346-367`).

## Canonical round-trip and diagnostics

`Render` writes the canonical form with fixed field order so a rewrite of
an unchanged entry is byte-identical; a zero `Schema` is defaulted to
`SchemaVersion` before encoding (`internal/knowledge/entry.go:297-321`).
`Parse` strips BOM, normalizes CRLF to LF, splits at `\n---\n` (or a
trailing `\n---`), decodes with `KnownFields(true)` so unknown header keys
fail hard, and errors if the file does not start with `---`
(`internal/knowledge/entry.go:233-263`). On a YAML "mapping values are not
allowed" error, `fileLines` renumbers header-line references into whole-file
line numbers and `yamlHint` names the offending field and suggests quoting,
e.g. `title: "Decision: use Go"` (`internal/knowledge/entry.go:265-295`).

## Section and citation model

`Sections` splits a body at ATX headings found outside fenced code blocks;
a section runs until the next heading of the same or higher level. The
preamble before the first heading becomes a section with empty `Anchor`
(`internal/knowledge/body.go:11-87`). `UnclosedFence` returns the body line
of a never-closed ``` ``` ``` or `~~~` fence, or 0 — Markdown treats
everything after it as code, hiding later headings and citations
(`internal/knowledge/body.go:89-119`). `Anchor` produces GitHub-style
slugs (lowercase, spaces to `-`, other punctuation dropped), and duplicate
slugs get `-2`, `-3` suffixes within the body
(`internal/knowledge/body.go:121-134`, `internal/knowledge/body.go:73-79`).

`Citations` extracts references from code spans matching `path:12[-40]`
(`citeRe`) and from relative Markdown links with `#L12[-L40]` fragments
(`linkRe`, `linkTargetRe`); fenced code is skipped, and link syntax inside
inline code spans is treated as literal code via `splitInlineCodeSpans`
(`internal/knowledge/body.go:136-227`, `internal/knowledge/body.go:229-286`).
Skips: template placeholders containing `*?<>{}$` or printf verbs
(`%s.md`, `api.go:%s`) via `isTemplatePath`, IP and network host:port
spans (`127.0.0.1:8080`, `nacos.internal:8848`) via `isNetworkHostPort`,
and bare single-segment dotfiles without a line range (`.gitignore`) unless
cited explicitly. A `Citation` is `Explicit` when it carried a range or was
a Markdown link; explicit citations must resolve, bare code spans need not
(`internal/knowledge/body.go:142-144`, `internal/knowledge/body.go:293-357`).
`IsEntryIDLink` distinguishes cross-links to sibling entry ids
(overview/architecture/testing, or the kind prefixes `modules/`,
`workflows/`, `interfaces/`, `invariants/`, `decisions/`,
`troubleshooting/`, `lessons/`) from source-file paths
(`internal/knowledge/body.go:288-317`).

## ValidateStructure

`ValidateStructure(e, wantID)` checks everything that does not need project
files; `wantID` (implied by the file path) must equal `e.ID`
(`internal/knowledge/validate.go:93-134`). Checks and their codes
(`internal/knowledge/validate.go:12-48`,
`internal/knowledge/validate.go:139-205`):

- id vs `wantID` mismatch → `id_path_mismatch`; kind → `kind_invalid`; title
  one line of ≤120 runes; summary ≤600 runes, multi-paragraph is a warning;
  basis → `basis_invalid`.
- Body: empty → `body_invalid`; >24 KiB → `body_too_large` warning, >128 KiB
  error ("entries are meant to be read piecemeal by agents; a huge entry
  defeats progressive loading", `internal/knowledge/validate.go:65-74`).
- Merge conflicts → `merge_conflict_markers`; `UnclosedFence` > 0 →
  `body_invalid` naming the fence line.
- Sources: at most 64; exactly one of path/url/note; a path must be clean,
  repository-relative and slash-separated (`fsx.Clean`, not `.`); `lines`
  only on path sources; URLs must be http(s) → `source_invalid`. Basis
  `source` needs ≥1 path source, `documented` needs any source
  (`source_required`); `inferred` with none is a warning only.
- Scope globs must compile (`fsx.CompileGlob`); `related` entries must be
  valid ids and not the entry's own id; tags ≤16, each ≤40 characters with
  no spaces or commas.
- `secretText` joins every submitter-controlled field (id, kind, title,
  summary, body, tags, scope, related, source paths/URLs/notes, origin)
  one per line for `secrets.Scan`; RepoWiki-written fields (hashes,
  anchors, `scope_state`) are excluded because they are computed from file
  contents → `secret_detected`
  (`internal/knowledge/validate.go:200-238`).
- Conflict detection requires both a `<<<<<<< ` and a `>>>>>>> ` line; a
  lone `=======` is a valid Setext heading underline
  (`internal/knowledge/validate.go:240-249`).

Issue codes are part of the CLI contract (`internal/knowledge/validate.go:21`),
so renaming one breaks external consumers. `Issues.HasErrors` drives whether
an entry is publishable; warnings (`summary_invalid` on multi-paragraph,
inferred-without-sources, body >24 KiB) do not block.

```mermaid
flowchart LR
  F[".rwiki/knowledge/&lt;id&gt;.md"] --> P["Parse (entry.go:234-263)"]
  P --> E["Entry"]
  E --> V["ValidateStructure (validate.go:95-207)"]
  V --> I["Issues (CLI contract codes)"]
  E --> B["Sections / Citations / UnclosedFence (body.go)"]
  B --> V
  E --> R["Render byte-identical (entry.go:299-321)"]
  R --> F
```

## Pitfalls

- `Hash`/`Anchor` in `Source` and the whole `ScopeState` are
  RepoWiki-written; submit values are ignored at publish time, but
  validation of a rendered file re-reads them as data, not trust
  (`internal/knowledge/entry.go:163-172`, `internal/knowledge/validate.go:209-212`).
- CRLF and BOM must keep being normalized in `Parse` or the Render/Parse
  byte-identity promise breaks on Windows-authored files
  (`internal/knowledge/entry.go:236-240`).
- `KnownFields(true)` means adding a header field requires updating both
  `Entry` and every tool that renders headers — extra keys are parse
  errors, not ignored
  (`internal/knowledge/entry.go:255-260`).
- An unclosed fence is a `body_invalid` error, not a cosmetic one, because
  everything after it is invisible to sections and citations
  (`internal/knowledge/body.go:99-101`, `internal/knowledge/validate.go:129-131`).

<details>
<summary>Cited Source Files (40)</summary>

- [`internal/knowledge/entry.go:19-37`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L19-L37)
- [`internal/knowledge/entry.go:335-344`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L335-L344)
- [`internal/knowledge/entry.go:1-5`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L1-L5)
- [`internal/knowledge/entry.go:19-21`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L19-L21)
- [`internal/knowledge/validate.go:97-99`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L97-L99)
- [`internal/knowledge/entry.go:26-64`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L26-L64)
- [`internal/knowledge/entry.go:66-92`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L66-L92)
- [`internal/knowledge/validate.go:135-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L135-L138)
- [`internal/knowledge/entry.go:94-135`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L94-L135)
- [`internal/knowledge/entry.go:140-161`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L140-L161)
- [`internal/knowledge/entry.go:163-172`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L163-L172)
- [`internal/knowledge/entry.go:188-198`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L188-L198)
- [`internal/knowledge/entry.go:200-205`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L200-L205)
- [`internal/knowledge/entry.go:207-228`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L207-L228)
- [`internal/knowledge/entry.go:323-332`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L323-L332)
- [`internal/knowledge/entry.go:346-367`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L346-L367)
- [`internal/knowledge/entry.go:297-321`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L297-L321)
- [`internal/knowledge/entry.go:233-263`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L233-L263)
- [`internal/knowledge/entry.go:265-295`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L265-L295)
- [`internal/knowledge/body.go:11-87`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L11-L87)
- [`internal/knowledge/body.go:89-119`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L89-L119)
- [`internal/knowledge/body.go:121-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L121-L134)
- [`internal/knowledge/body.go:73-79`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L73-L79)
- [`internal/knowledge/body.go:136-227`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L136-L227)
- [`internal/knowledge/body.go:229-286`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L229-L286)
- [`internal/knowledge/body.go:142-144`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L142-L144)
- [`internal/knowledge/body.go:293-357`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L293-L357)
- [`internal/knowledge/body.go:288-317`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L288-L317)
- [`internal/knowledge/validate.go:93-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L93-L134)
- [`internal/knowledge/validate.go:12-48`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L12-L48)
- [`internal/knowledge/validate.go:139-205`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L139-L205)
- [`internal/knowledge/validate.go:65-74`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L65-L74)
- [`internal/knowledge/validate.go:200-238`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L200-L238)
- [`internal/knowledge/validate.go:240-249`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L240-L249)
- [`internal/knowledge/validate.go:21`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L21)
- [`internal/knowledge/validate.go:209-212`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L209-L212)
- [`internal/knowledge/entry.go:236-240`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L236-L240)
- [`internal/knowledge/entry.go:255-260`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L255-L260)
- [`internal/knowledge/body.go:99-101`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L99-L101)
- [`internal/knowledge/validate.go:129-131`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L129-L131)

</details>
