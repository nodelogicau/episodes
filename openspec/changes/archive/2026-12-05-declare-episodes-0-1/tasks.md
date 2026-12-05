## 1. Before editing

- [x] 1.1 Confirm nodelogicau/episodes-cli#44 is done, and that `SPEC-FEEDBACK.md` lists all twenty-five items as settled. If it is not done, do sections 2 and 3, and hold section 5.
- [x] 1.2 From that file, count the items settled differently from what episodes-cli chose, for use in *Status* and the release notes. (Not counted: "adopted in #N" doesn't say whether episodes-cli changed to match the text or built it that way first. *Status* says instead that episodes-cli follows the text on each item. The file now has twenty-five items; item 25 is #52, settled by this change.)

## 2. README

- [x] 2.1 Replace the banner: the document declares `episodes/0.1`, and the text at tag `v0.1` is the declaration.
- [x] 2.2 In *Conformance*, add the versioning statement: the tagged text is `episodes/0.1`; an edit that would make a 0.1 workspace invalid, or make a 0.1 reader misread one, names a new format version; clarifications, informative notes, and settlements that change no 0.1 file's validity or meaning may be made under 0.1.
- [x] 2.3 Rewrite the opening of *Status*: `episodes/0.1` is declared; episodes-cli implemented it from the text alone and raised twenty-five points, recorded in its `SPEC-FEEDBACK.md`; all are settled, N of them differently from what it chose. Keep the paragraphs on episodes-cli and episodes-bench.
- [x] 2.4 Introduce the open questions as "Deferred from this version", changing none of them.
- [x] 2.5 In the `defaults.zone` paragraph under *File Layout*, replace "Like every default it is read by writers only" with: no reader applies a default to a value in a file, so every file is interpretable on its own. Change the `episodes.yaml` example's comment `# optional; writers only` to match (#52).
- [x] 2.6 Under *Reference Tool Set*, after "in UTC when it has none", add the informative note: an implementation MAY reckon a date-alone bound in `defaults.zone` when the call gives no `tz` and its own configuration names no zone; this interprets the query, not any file (#52).
- [x] 2.7 Check that every other mention of `defaults.zone` (in *occurred*) still speaks only of writers, and needs no change.
- [x] 2.8 Leave the earlier-draft passages (`occasion`, `content: {mode: none}`, the redacted `content.ref`) as they are, and check that "earlier draft" still reads correctly.

## 3. episodes.fyi

- [x] 3.1 Hero lead: say the format is declared as `episodes/0.1`, with a reference implementation, in place of "An early draft".
- [x] 3.2 Proof paragraph: twenty-five points raised, all settled in the text, linking `SPEC-FEEDBACK.md`. Keep the figure and its v0.2.0 caption. (Also: the start section's "v0.2.0 release" link now points to the latest release.)
- [x] 3.3 Roadmap: today, `episodes/0.1` declared and the current episodes-cli release; open, the deferred questions.
- [x] 3.4 Read every changed sentence against the README's *Status*, and check the page has no `<script>` and no external request.

## 4. Finish

- [x] 4.1 Run `episodes validate docs/example` and `openspec validate declare-episodes-0-1 --strict`.
- [x] 4.2 Proofread.

## 5. Release (after archiving and pushing)

- [ ] 5.1 Tag `v0.1` on the commit that archives this change, and push the tag.
- [ ] 5.2 Publish a GitHub release "Episodes Format v0.1". Its notes say what the format is, that the condition (a second reader implementing from the text alone) was met with twenty-five points all settled, that the specification is the README at this tag, the CC0 licence, and the link to episodes.fyi.
- [ ] 5.3 Close #52, naming the commit. Comment on #14, #15 and #43 that they are deferred past `episodes/0.1`.
- [ ] 5.4 Tell episodes-cli (on #44, or a new issue) that #52 is settled as it already behaves.
