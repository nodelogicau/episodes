## Context

`episodes.yaml` has carried `format: episodes/0.1` since the first draft, and
a reader MUST refuse a workspace whose `format` it does not implement. So
the version string already exists, but the banner and Status say nothing is
declared yet. intentions declared v0.1 by tagging its README and publishing
a release. Its notes said the condition, a second reader implementing from
the text alone, was met, and that every point the reader raised was settled.
particulars (DKF) did the same.

episodes-cli has raised twenty-five points (items 1–25). Twenty-four are
closed here: #19–#36 earlier, and #32 and #46–#51 in
`settle-tool-set-feedback`. The twenty-fifth, #52, is settled by this change.
Its own table is up to date (episodes-cli#44).

The text keeps three passages about files written "under an earlier draft"
(`occasion`, `content: {mode: none}`, a redacted `content.ref` that still
carries `content.uid`). Those files also say `episodes/0.1`.

## Goals / Non-Goals

**Goals:**

- Declare `episodes/0.1` without changing any rule, so that every workspace
  that validates today still validates.
- Say plainly which text is the declaration, and when a later edit needs a
  new version.
- Keep the site and the release notes in step with the README and the
  feedback file.

**Non-Goals:**

- Settling #14, #15 or #43, or any open question in *Status*.
- Regenerating the proof figure with a newer episodes-cli. The figure names
  the version it was drawn from, and the example workspace still validates.
- A JSON Schema, a test suite or a conformance badge.

## Decisions

### The tag is the declaration

`v0.1` tags the commit that archives this change. The README at that tag is
`episodes/0.1`, as intentions' and DKF's tags are. *Alternative:* a separate,
frozen `spec/0.1.md`. Rejected: the family keeps one README, and a tag
already freezes it.

### What a later edit may do under 0.1

An edit that could change whether a file is valid, or what a reader takes a
file to mean, needs a new format version. An edit that clarifies, adds an
informative note, or settles a question without changing any 0.1 file's
validity can be made under 0.1. This is the test the family has applied
informally: intentions froze its projection fields "while v0.1 was still
undeclared, which is the last moment such a change costs nothing".
*Alternative:* freeze `main` until 0.2. Rejected: settling an open question
such as #52 informatively should not wait for a version.

### Keep the earlier-draft passages

The files they describe say `episodes/0.1`, and a reader must still read
them. Leave the passages as they are. "An earlier draft" stays accurate, and
it now means a draft of 0.1. *Alternative:* drop them, now that 0.1 is
declared. Rejected: that would make files that already exist unreadable or
invalid.

### #52: defaults are never applied to a file, and a query may use one

"Like every default it is read by writers only" was copied from DKF, which
gives the reason: "every object file is interpretable on its own". A
date-alone bound in a query is the caller's input, not a file. Reckoning it
in `defaults.zone` changes what is asked, not what any episode says. So the
rule is restated as its purpose: no reader applies a default to a value in a
file. An informative note on the recall tools then allows `defaults.zone` as
the zone for a date-alone bound, after `tz` and after any zone the
implementation's own configuration names. In a workspace shared across
zones, the reader's own setting comes before the workspace's.

This changes no file's validity or meaning. Under this change's own
versioning statement it could land after 0.1. It goes in before, so that
the release can say the text and the reference implementation agree.
*Alternative:* keep writers-only, and ask episodes-cli to stop using
`defaults.zone` when reading. Rejected: a tool called without `tz` would
then reckon "yesterday" in UTC, which protects no file.

DKF's wording ("Readers never consult `defaults`") stays broader than this.
DKF has no zone default, so nothing conflicts. The family shares the
reason, not the wording.

### Status keeps its open questions as what is deferred

Every open question stays, introduced as "Deferred from this version", as
intentions phrased it. None is dropped or settled here.

### Gate the release on episodes-cli#44

The release notes and the site's proof counts cite `SPEC-FEEDBACK.md`. Tag
only after that file shows all twenty-five items as settled. Count how many
were settled differently from what the implementation chose, from that
file, and use the same number in the README and the notes.

## Risks / Trade-offs

- [A later edit is judged "clarifying" but changes a reader's behaviour] →
  The versioning statement names the test (validity or meaning of an
  existing file). A reviewer applies it at each change.
- [The site's figure shows v0.2.0 output] → Its caption names the version,
  and the landing-site spec requires only a released binary. Regenerating
  it can be its own change.
- [episodes-cli#44 is slow] → Everything up to tagging can be merged first.
  Only the tag and the release wait.

## Migration Plan

None. No file changes. A workspace's `format: episodes/0.1` now names a
declared version.
