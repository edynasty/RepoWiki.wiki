# Knowledge Entry Contract and Validation

> Defines RepoWiki's typed Markdown-plus-YAML entry format (schema version 1), strict Parse and byte-stable Render serialization, identity helpers, fence-aware body section and citation parsing, and ValidateStructure issue codes. Read it before changing entry fields, line-range syntax, citation extraction, or validation rules.

## Responsibility and Contract Flow

Package `knowledge` defines RepoWiki's model-independent entry contract: the
YAML header schema, canonical file serialization, identity helpers, Markdown
body parsing, and structural validation ([`internal/knowledge/entry.go:19-64`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L19-L64)).
Higher layers in `knowledge-engine` own project-file resolution, freshness
stamping, and atomic publishing; this package performs only checks that require
no repository file access, delegating path normalization, glob compilation, and
secret scanning to `storage-and-policy/ignore-policy-and-secrets`.

```mermaid
flowchart LR
  raw[Entry bytes] -->|Parse| entry[knowledge.Entry]
  entry -->|Sections / UnclosedFence| sec[Section list]
  entry -->|Citations| cite[Citation list]
  entry -->|ValidateStructure| val[Issues]
  sec -->|UnclosedFence| val
  val -->|fsx.Clean, fsx.CompileGlob| fsx[fsx]
  val -->|secrets.Scan over secretText| secscan[secrets]
  entry -->|Render| out[Canonical bytes]
```

## Entry Schema (`SchemaVersion = 1`)

`Entry` combines YAML frontmatter (fixed struct field order) with a Markdown
`Body` excluded from YAML (`yaml:"-" json:"body,omitempty"`)
([`internal/knowledge/entry.go:207-228`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L207-L228)). `SchemaVersion` is `1`
([`internal/knowledge/entry.go:19-64`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L19-L64)). `Managed` indicates whether RepoWiki may
rewrite an entry when stale; unmanaged (human-curated) entries are only flagged
([`internal/knowledge/entry.go:207-228`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L207-L228)).

- `Kind` is a closed set of 10 values listed in `Kinds` presentation order:
  `overview`, `architecture`, `module`, `interface`, `workflow`, `invariant`,
  `decision`, `testing`, `troubleshooting`, `lesson`; `(k Kind) Valid()` checks
  membership ([`internal/knowledge/entry.go:19-64`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L19-L64)).
- `Basis` is a closed set of 4 values: `source`, `documented`, `confirmed`, and
  `inferred` ([`internal/knowledge/entry.go:66-92`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L66-L92)). Basis never upgrades
  automatically; only a maintainer (or an agent acting on an explicit maintainer
  statement) may mark an entry `confirmed`.
- `Lines` is an inclusive 1-based `{From, To int}` range whose zero value means
  whole file ([`internal/knowledge/entry.go:94-161`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L94-L161)). `ParseLines` trims
  whitespace and optional leading `L` prefixes (on the whole string and on both
  endpoints around `-`), treats `""` as zero, and rejects non-integers,
  `from < 1`, or `to < from`. `String`, `MarshalYAML`, and `MarshalJSON` emit
  `""`, `"12"`, or `"12-40"`. `UnmarshalYAML` passes `n.Value` to `ParseLines`
  (accepting `12`, `"12"`, or `"12-40"`); `UnmarshalJSON` trims surrounding `"`
  quotes before `ParseLines` (accepting `"12"`, `"12-40"`, or `12`).
- `Source` carries `Path`, `Lines` (`json:"lines,omitzero"`), `Hash`, `Anchor`,
  `URL`, and `Note` ([`internal/knowledge/entry.go:163-205`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L163-L205)). Submitters set
  exactly one of `Path`, `URL`, or `Note`; RepoWiki computes `Hash` and
  `Anchor` and never trusts submitted values (see
  `knowledge-engine/evidence-and-freshness`). `Ref()` renders `path:lines`,
  `path`, `url`, or `note`.
- `Origin` records `By` (`"embedded:<model>"`, `"agent:<name>"`, or `"human"`),
  plus optional `Run`, `Commit` (`HEAD` when written), and RFC 3339 `At`
  ([`internal/knowledge/entry.go:163-205`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L163-L205)).
- `ScopeState` records `Files` count and `Hash` of scope membership when
  written for later drift detection ([`internal/knowledge/entry.go:163-205`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L163-L205)).

## Parsing, Rendering, and Identity Helpers

`Parse(data []byte) (*Entry, error)` parses an entry file strictly
([`internal/knowledge/entry.go:230-295`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L230-L295)):

1. Strips a UTF-8 BOM (`\xef\xbb\xbf`) and loops replacing `\r\n` with `\n`
   (handling repeated `\r` before `\n`).
2. Requires a leading `---\n` (otherwise returns `ErrNoHeader`) and a closing
   `\n---\n` or trailing `\n---` (otherwise returns an unterminated-header
   error).
3. Decodes the header with `yaml.NewDecoder` and `dec.KnownFields(true)` so
   unknown frontmatter keys fail.
4. On decode error, `fileLines` renumbers YAML `line N:` references by `+1` so
   file line `1` is the opening `---`, and `yamlHint` matches
   `yamlColonError` (`mapping values are not allowed`) to name the offending
   header field (defaulting to `"title"`) and suggest quoting values containing
   `": "`.
5. Trims leading `\n` from `Body`.

`Render(e *Entry) ([]byte, error)` copies `*e`, defaults `Schema == 0` to
`SchemaVersion`, encodes YAML with 2-space indentation in fixed struct field
order, writes `---\n\n`, and appends `strings.TrimSpace(c.Body) + "\n"` when
non-empty so rewriting an unchanged entry is byte-identical
([`internal/knowledge/entry.go:297-321`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L297-L321)).

Identity and path helpers ([`internal/knowledge/entry.go:323-381`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/entry.go#L323-L381)):

- `idPattern` accepts lowercase `[a-z0-9]` segments joined by `-`, `_`, or `.`,
  separated by `/`; `MaxIDLength` is `120`; `ValidID` enforces both.
- `FileName(id)` returns `id + ".md"`; `IDFromFile(rel)` strips `.md` and checks
  `ValidID`.
- `Slugify(s)` lowercases, keeps ASCII `[a-z0-9]`, collapses non-alphanumeric
  runs to single `-`, trims edge dashes, and truncates to 60 bytes (trimming any
  trailing `-`).
- `(*Entry).SourcePaths()` returns sorted distinct non-empty `Path` values from
  `e.Sources`.

## Body Parsing: Sections, Fences, and Citations

`Sections(body)` splits the body at ATX headings (`#{1,6}`, `headingRe`) outside
fenced code blocks ([`internal/knowledge/body.go:11-87`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L11-L87)). A non-empty preamble
before the first heading becomes a `Section` with empty `Anchor`, `Heading`, and
`Level: 0`. Each heading section runs until the next heading with
`next.level <= h.level` or end of body, using 1-based inclusive `StartLine` and
`EndLine` within the body (`Text` carries `json:"-"`). `Anchor` lowercases the
heading, preserves Unicode letters/digits plus `-` and `_`, converts spaces to
`-`, and drops other runes; duplicates receive `-1`, `-2`, and so on
([`internal/knowledge/body.go:89-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L89-L134)).

`fenceMarker` recognizes trimmed lines starting with ```` ``` ```` or `~~~`,
and closing checks `strings.HasPrefix(t, fence)` without requiring an equal
fence length—a pitfall if nested fences mix lengths of the same character.
`UnclosedFence(body)` returns the 1-based body line where an unclosed fence
opened, or `0` ([`internal/knowledge/body.go:89-134`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L89-L134)).

`Citations(body)` extracts `Citation{Path, Lines, Line, Explicit}` outside
fenced code blocks ([`internal/knowledge/body.go:136-227`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L136-L227)):

- `splitInlineCodeSpans` (with `findClosingBackticks`) splits matched inline
  backtick runs into `spans` and replaces them with spaces in `outside`,
  stripping one matched leading/trailing space pair. Link syntax inside inline
  code is never scanned as a Markdown link; an unmatched backtick run remains
  literal in `outside` ([`internal/knowledge/body.go:229-286`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L229-L286)).
- Markdown links on `outside` (`linkRe`, `linkTargetRe`) skip `://`, `mailto:`,
  and `#` targets, strip leading `./`, skip empty or template paths, parse
  optional `#L12` / `#L12-L40` via `rangeOf`, and set `Explicit: true`
  ([`internal/knowledge/body.go:158-227`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L158-L227), [`internal/knowledge/body.go:319-357`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L319-L357)).
- Inline code spans (`citeRe`) strip leading `./`, require `/` or `.`, reject
  trailing `.`, leading `..`, and `isTemplatePath` matches (`*?<>{}$` or
  `printfVerbRe` format verbs), and skip single-port `host:port` endpoints via
  `isNetworkHostPort` (IPs parsed by `net.ParseIP` or suffixes `.localhost`,
  `.local`, `.internal`, `.svc`, `.cluster`, `.com`, `.cn`, `.net`, `.org` when
  there is no `/` and no range end). Only spans with a line range set
  `Explicit: true`; bare single-segment dotfiles (no `/` and no range) are
  ignored ([`internal/knowledge/body.go:158-227`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L158-L227),
  [`internal/knowledge/body.go:319-357`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L319-L357)).

`IsEntryIDLink(target)` identifies extensionless cross-links to sibling entry
IDs: `target` must satisfy `ValidID`, contain no `.` in its last segment, and
equal `overview`, `architecture`, or `testing`, or have a non-empty suffix after
`modules/`, `workflows/`, `interfaces/`, `invariants/`, `decisions/`,
`troubleshooting/`, or `lessons/` ([`internal/knowledge/body.go:288-317`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/body.go#L288-L317)).

## Structural Validation and CLI Issue Codes

`Issue` pairs a CLI-contract `Code`, `Severity` (`Error` or `Warning`), optional
`Field`, and `Message`; `Issues.HasErrors()` reports whether any finding is an
`Error` ([`internal/knowledge/validate.go:12-63`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L12-L63),
[`internal/knowledge/validate.go:65-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L65-L91)). Size limits are
`MaxTitleRunes = 120`, `MaxSummaryRunes = 600`, `MaxTags = 16`,
`WarnBodyBytes = 24 << 10`, `MaxBodyBytes = 128 << 10`, and `MaxSources = 64`
([`internal/knowledge/validate.go:65-91`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L65-L91)).

`ValidateStructure(e, wantID)` enforces all project-independent checks:

- `schema` / `id` / `kind` / `title` / `summary` / `body`: rejects unsupported
  nonzero `Schema` (`schema_unsupported`), invalid ID (`id_invalid`), mismatch
  against non-empty `wantID` (`id_path_mismatch`), unknown `Kind`
  (`kind_invalid`), empty/multiline/`>120`-rune title (`title_invalid`),
  empty/`>600`-rune summary (error) or `\n\n` multi-paragraph summary (warning)
  (`summary_invalid`), empty body or unclosed code fence (`body_invalid`),
  `>128 KiB` body (error) or `>24 KiB` body (warning) (`body_too_large`), and
  conflict markers (`merge_conflict_markers`)
  ([`internal/knowledge/validate.go:93-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L93-L138)). `hasConflictMarkers` requires both
  `<<<<<<< ` and `>>>>>>> ` line prefixes so a lone `=======` Setext heading
  underline does not trigger ([`internal/knowledge/validate.go:209-249`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L209-L249)).
- `basis`: rejects unknown values (`basis_invalid`) and requires
  `KindDecision` entries to use `documented` or `confirmed`
  (`decision_needs_record`) ([`internal/knowledge/validate.go:93-138`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L93-L138)).
- `sources`: rejects `len(Sources) > 64` (`source_invalid`, while still
  inspecting each element), enforces exactly one of `Path`/`URL`/`Note`,
  validates `Path` via `fsx.Clean` (`err == nil && c != "." && c == s.Path`),
  disallows `Lines` on non-path sources, and requires `http://` or `https://`
  for `URL`. For basis coverage, `source` errors without a `Path` source,
  `documented` errors with no sources, `inferred` warns with no sources
  (`source_required`), and `confirmed` imposes no source-count check here
  ([`internal/knowledge/validate.go:139-181`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L139-L181)).
- `scope` / `related` / `tags` / secrets: compiles every `Scope` glob via
  `fsx.CompileGlob` (`scope_invalid`), rejects invalid or self-referential
  `Related` IDs (`related_invalid`), rejects `>16` tags or any tag that is empty,
  `>40` bytes, or contains space/tab/newline/comma (`tags_invalid`), and runs
  `secrets.Scan(secretText(e))` (`secret_detected`)
  ([`internal/knowledge/validate.go:182-207`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L182-L207)). `secretText` joins every
  submitter-controlled field one per line (`ID`, `Kind`, `Title`, `Summary`,
  `Body`, `Tags`, `Scope`, `Related`, source `URL`/`Note`/`Path`, and `Origin`
  fields `By`/`Run`/`Commit`/`At`), omitting RepoWiki-computed hashes, anchors,
  and `ScopeState` ([`internal/knowledge/validate.go:209-249`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L209-L249)).

| Group | Issue Code Constants (`Code` -> JSON string) |
| --- | --- |
| Emitted by `ValidateStructure` | `CodeSchema` (`schema_unsupported`), `CodeID` (`id_invalid`), `CodeIDPath` (`id_path_mismatch`), `CodeKind` (`kind_invalid`), `CodeTitle` (`title_invalid`), `CodeSummary` (`summary_invalid`), `CodeBody` (`body_invalid`), `CodeBodyLarge` (`body_too_large`), `CodeBasis` (`basis_invalid`), `CodeDecisionBasis` (`decision_needs_record`), `CodeSourceRequired` (`source_required`), `CodeSourceInvalid` (`source_invalid`), `CodeScope` (`scope_invalid`), `CodeRelated` (`related_invalid`), `CodeTags` (`tags_invalid`), `CodeConflict` (`merge_conflict_markers`), `CodeSecret` (`secret_detected`) |
| Shared contract for callers | `CodeSourceMissing` (`source_missing`), `CodeSourceExcluded` (`source_excluded`), `CodeSourceLines` (`source_lines_out_of_range`), `CodeCitation` (`citation_unresolved`), `CodeScopeEmpty` (`scope_matches_nothing`), `CodeParse` (`parse_failed`), `CodeDuplicate` (`id_duplicate`), `CodeUnhashed` (`source_unhashed`) |

All 25 constants are part of the CLI contract
([`internal/knowledge/validate.go:12-63`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go#L12-L63)).

## Related Pages

- [Knowledge Engine: Entries, Search & Freshness](knowledge-engine)
- [Evidence Anchoring, Freshness, and Drift](knowledge-engine--evidence-and-freshness)
- [Ignore Policy, Globbing, and Secrets](storage-and-policy--ignore-policy-and-secrets)
