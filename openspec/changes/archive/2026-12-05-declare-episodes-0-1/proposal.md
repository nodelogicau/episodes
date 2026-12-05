## Why

The banner says field names and the file layout "will change before
`episodes/0.1`", and Status says nothing is declared. The family's condition
for declaring a version has now been met. A second reader, episodes-cli,
implemented the format from the text alone and raised twenty-five points
where the text was ambiguous or silent, recorded in its `SPEC-FEEDBACK.md`.
With `settle-tool-set-feedback`, the text settles twenty-four of them, and
this change settles the twenty-fifth (#52). The
remaining open issues (#14, #15, #43) are enhancements or questions that no
0.1 file depends on. One gap is left between the text and the reference
implementation (#52), and this change closes it. Every workspace written so
far already says `format: episodes/0.1`. Declaring it makes that claim mean
something.

## What Changes

- **The banner** no longer says the document is an undeclared draft. It
  says the document declares `episodes/0.1`, and that the text at tag `v0.1`
  is the declaration.
- **A versioning statement**, under *Conformance*:
  - the text at tag `v0.1` is `episodes/0.1`, and a later edit to `main`
    does not change what `episodes/0.1` means;
  - an edit that would make a conformant 0.1 workspace invalid, or make a
    0.1 reader misread one, names a new format version;
  - an edit that only clarifies, adds an informative note, or settles an
    open question without changing any 0.1 file's validity can be made under
    `episodes/0.1`.
- **Status:**
  - the opening says `episodes/0.1` is declared;
  - it says how the condition was met: twenty-five points raised by
    episodes-cli and all settled, some of them differently from what the
    implementation chose;
  - the open questions become what is deferred from this version,
    unchanged in substance.
- **episodes.fyi:**
  - the hero lead says the format is declared, not an early draft;
  - the proof section's counts match `SPEC-FEEDBACK.md` (twenty-five
    raised, all settled);
  - the roadmap line names `episodes/0.1` as declared and the current
    episodes-cli release.
- **`defaults.zone` and readers (#52).**
  - "Like every default it is read by writers only" becomes: no reader
    applies a default to a value in a file, so every file is interpretable on
    its own. That is the reason DKF gives for its own rule.
  - An informative note on the recall tools: when a call gives no `tz` and
    the implementation's own configuration names no zone, it MAY reckon a
    date-alone bound in `defaults.zone`. This interprets the query, not any
    file. It is what episodes-cli already does.
  - The `episodes.yaml` example's comment `# optional; writers only`
    changes to match.
- **The release, after archiving:** tag `v0.1` and publish a GitHub release,
  "Episodes Format v0.1", whose notes follow intentions' v0.1 release.

No file or field changes, and no valid workspace becomes invalid. The one
rule that changes (#52) is reworded to forbid what it was meant to forbid,
a reader applying a default to a file, and to stop forbidding a reader's use
of `defaults.zone` for a query.

## Capabilities

### New Capabilities

- `format-declaration`: the document declares `episodes/0.1`, says what
  text is the declaration, and says which later edits need a new version.

### Modified Capabilities

- `landing-site`: the hero lead says the format is declared, not that it is
  an early draft.
- `occurred-time`: `defaults.zone` is never applied to a file by a reader,
  in place of "read by writers only".
- `harness-tools`: an informative note that, without `tz`, an implementation
  may reckon a date-alone bound in `defaults.zone`.

## Impact

- **`README.md`:** the banner, *Conformance*, *Status*, the `defaults.zone`
  paragraph and the `episodes.yaml` example under *File Layout*, and the
  `tz` paragraph under *Reference Tool Set*.
- **`docs/index.html`:** the hero lead, the proof paragraph and the roadmap.
  The proof figure stays as drawn from episodes-cli v0.2.0, which its caption
  names.
- **GitHub:** a `v0.1` tag and release on nodelogicau/episodes.
- **Depends on** nodelogicau/episodes-cli#44, so that the feedback file the
  release notes and the site cite says all twenty-five points are settled.
- **episodes-cli:** no change. It already writes and reads
  `format: episodes/0.1`.
