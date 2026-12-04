# Export Pipeline and Secret Redaction

> End-to-end flow of `export`: confined target root, entry acceptance via Verify, markdown/json serialization, atomic file writes, marker-based pruning, and how `internal/secrets` keeps credentials out of exported artifacts. Read it before changing export output layout, marker pruning, or secret detection rules.

**Kind:** `workflow` · **Entry ID:** `storage-and-safety/export-and-secret-redaction` · **Tags:** `export` `secrets` `redaction` `atomic-write` `marker` `pruning` `os.root`

---

> Freshness when exported: **fresh**. The source files are the authority.

## Pipeline overview

`Export` (`internal/export/export.go:79-192`) is the single entry point. Ordered steps: validate `Format` (markdown/json, default markdown) → resolve target and project paths → refuse targets inside `.rwiki` state or project dir (`within`, `internal/export/export.go:288-292`) → `openExportRoot` → read the previous marker; a non-empty target that is not a previous export fails with `ErrNotEmpty` unless `Force` → `eng.Items()` + `eng.Verify` builds the acceptance policy → serialize → write the marker → `prune` stale outputs.

```mermaid
flowchart LR
  A[Export] --> B[openExportRoot\npinned os.Root]
  B --> C{valid marker?}
  C -- no --> D{empty?}
  D -- no, no Force --> E[ErrNotEmpty]
  B --> F[Items + Verify\nacceptance policy]
  F --> G[render: md pages / index.md\nor knowledge.json]
  G --> H[writeFile: temp+sync+rename\n+ OwnedFile stamp]
  H --> I[write rwiki-export.json marker]
  I --> J[prune previous OwnedFile\nnot in keep set]
```

## Content selection

The acceptance policy is computed before any byte is written (`internal/export/export.go:116-148`): an entry is exported only when `Verify` reports no `knowledge.Error` for it; every rejected file (including unparseable names) lands in `Snapshot.Invalid`. Freshness is recorded per entry (`Freshness`, `StaleSources`, `snapshot.Counts`) but stale is a snapshot property, never a rejection (`internal/export/export.go:139-148`).

## Serialization

JSON: `knowledge.json` = indented `Snapshot` (`internal/export/export.go:160-168`). Markdown: one `<id>.md` per entry via `renderPage` (`internal/export/export.go:202-217`), which splices a freshness note right after the YAML front matter using `splitHeader` (`internal/export/export.go:219-230`), plus `index.md` grouped by kind in fixed `kindOrder` (`internal/export/export.go:232-268`). The marker `rwiki-export.json` (constant `MarkerName`) carries the `Files` list and `Owned []OwnedFile` stamps — per-file size + SHA256 from `stampFile` (`internal/export/export.go:151-159`, `194-198`) — used only for the next export's conservative pruning.

## Confined, atomic writes

All target mutations go through an `os.Root` handle pinned by `openExportRoot` (`internal/export/root.go:56-116`): the dir is Lstat-checked against symlinks, created through the deepest existing ancestor when missing, and verified with `os.SameFile` that the handle and the path name the same directory (`internal/export/root.go:118-154`). `writeFile` (`internal/export/root.go:306-373`): `checkOutputName` gate → pin the parent via `pinDir`/`checkPinned` (real-directory chain, no symlinks, `internal/export/root.go:380-433`) → create a unique `.tmp-*` file (`createTempIn`, `internal/export/root.go:435-451`) → write, `Sync`, re-check pinned identity, confirm the destination did not change, then rename over it; failed writes remove the temp. Existing non-regular objects at the target are refused, not replaced. `prune` (`internal/export/root.go:472-531`) deletes only previous-export files still byte-identical to their `OwnedFile` record and named by `checkOutputName` (`internal/export/root.go:542-557`: marker, `index.md`, `knowledge.json`, or `<valid-id>.md`); symlinks, edited files, legacy digest-less records, and out-of-scope names are left in place.

## Secret detection

`internal/secrets` (`internal/secrets/secrets.go:1-19`) is a deliberately over-flagging scanner: `Scan` runs every rule per line and returns `Finding{Rule, Line, Redacted}`. Detected shapes (`internal/secrets/secrets.go:28-45`): PEM private-key headers; AWS access-key prefixes (`AKIA|ASIA|AGPA|AIDA|AROA|ANPA` + 16 alphanumerics); GitHub (`gh[pousr]_…`, `github_pat_…`); GitLab `glpat-`; Slack `xox[abposr]-`; OpenAI-style `sk-(proj|ant|or-v1)?…`; Google `AIza…(35)`; Stripe `sk_live_`/`rk_live_`; two-part JWTs; URL `user:password@` credentials; and an `assigned-secret` rule matching `api_key|secret|access_token|auth_token|password|passwd|client_secret = <value>`. The last two plus URL credentials require `looksRandom`: ≥12 chars, mixed letters and digits, character entropy ≥ 3.3 — so placeholders like `your-password-here` don't fire (`internal/secrets/secrets.go:68-87`). The placeholder shown in findings is the first 4 chars plus eight `*`s (`****` for values ≤4 chars) via `redact` (`internal/secrets/secrets.go:104-109`); that placeholder appears in error text, not in exported bytes.

## Where redaction gates the export

`internal/export` never calls `secrets` directly. The gate is entry-level: `ValidateStructure` scans every submitter-controlled field — body, title, summary, tags, scope, related, source URLs/notes/paths, joined by `secretText` (`internal/knowledge/validate.go`) — and any finding is a `knowledge.Error`. Since `Export` refuses entries with any `knowledge.Error` (`internal/export/export.go:116-148`), an entry that still contains a detected secret is dropped from the snapshot and listed in `Invalid` rather than rewritten. Separately, the ignore engine's `DefaultSecretPatterns` (`internal/fsx/policy.go`) keep credential files (`.env*`, `*.pem`/`*.key`/key stores, `.netrc`/`.git-credentials`, `secrets.*`, cloud auth JSONs, `.aws/`, `.ssh/`, `*.tfstate`, …) out of discovery, model reads, and citations; projects may add patterns but never remove them, with a `secretAllow` exception for `*.example` templates.

## The no-leak guarantee

A credential reaches an exported artifact only through an entry's own fields, so three layers cover it: (1) the ignore engine prevents secret-file content from ever entering entries; (2) entry validation rejects any entry whose fields match a secret rule, and `Export` publishes only verified entries, so the guarantee holds for both `knowledge.json` and markdown pages alike; (3) atomicity (`temp + sync + identity checks + rename`) ensures no partially written or diverted file can carry bytes into the target — the final scheduling window between checks and the rename is documented as accepted in `internal/export/root.go:3-8`. The `OwnedFile` digest record then bounds pruning to files RepoWiki itself wrote byte-for-byte. Caveat: detection is regex/entropy based and over-flags; a genuinely novel credential shape that no rule and the entropy check catch will pass validation — the pipeline's guarantee is "no unredacted secret of a known shape", not a proof of absence.

<details>
<summary>Cited Source Files (24)</summary>

- [`internal/export/export.go:1-60`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/export.go#L1-L60)
- [`internal/export/export.go:79-192`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/export.go#L79-L192)
- [`internal/export/export.go:288-292`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/export.go#L288-L292)
- [`internal/export/export.go:116-148`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/export.go#L116-L148)
- [`internal/export/export.go:139-148`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/export.go#L139-L148)
- [`internal/export/export.go:160-168`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/export.go#L160-L168)
- [`internal/export/export.go:202-217`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/export.go#L202-L217)
- [`internal/export/export.go:219-230`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/export.go#L219-L230)
- [`internal/export/export.go:232-268`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/export.go#L232-L268)
- [`internal/export/export.go:151-159`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/export.go#L151-L159)
- [`internal/export/root.go:56-116`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/root.go#L56-L116)
- [`internal/export/root.go:118-154`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/root.go#L118-L154)
- [`internal/export/root.go:306-373`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/root.go#L306-L373)
- [`internal/export/root.go:380-433`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/root.go#L380-L433)
- [`internal/export/root.go:435-451`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/root.go#L435-L451)
- [`internal/export/root.go:472-531`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/root.go#L472-L531)
- [`internal/export/root.go:542-557`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/root.go#L542-L557)
- [`internal/secrets/secrets.go:1-19`](https://github.com/edynasty/RepoWiki/blob/main/internal/secrets/secrets.go#L1-L19)
- [`internal/secrets/secrets.go:28-45`](https://github.com/edynasty/RepoWiki/blob/main/internal/secrets/secrets.go#L28-L45)
- [`internal/secrets/secrets.go:68-87`](https://github.com/edynasty/RepoWiki/blob/main/internal/secrets/secrets.go#L68-L87)
- [`internal/secrets/secrets.go:104-109`](https://github.com/edynasty/RepoWiki/blob/main/internal/secrets/secrets.go#L104-L109)
- [`internal/knowledge/validate.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/knowledge/validate.go)
- [`internal/fsx/policy.go`](https://github.com/edynasty/RepoWiki/blob/main/internal/fsx/policy.go)
- [`internal/export/root.go:3-8`](https://github.com/edynasty/RepoWiki/blob/main/internal/export/root.go#L3-L8)

</details>
