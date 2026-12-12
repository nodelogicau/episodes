## Context

`self-attested-acts` left a harness's own acts as an open question, and
`acts-and-containers` and `add-reference-tool-set` each kept it open. #53 asks
it for the use of a skill.

- A validator requires a self-attested act's `standpoint` to equal its
  `source.author`. `author` may be "the person or agent", so an agent that is
  its own author passes.
- `act_attest` requires `via` to name a turn by the bound author. An
  implementation bound to an agent would accept that agent's own turn.
- The text says nothing about a tool call inside a conversation.
- `episodes/0.1` is declared. An edit may settle an open question if no
  conformant workspace changes validity or meaning.

## Goals / Non-Goals

**Goals:**

- Answer #53 with what the format already has.
- Close the path by which a model's recollection becomes an act.
- Say what one tool call looks like, so that two harnesses record it alike.

**Non-Goals:**

- Requiring tool calls to be recorded.
- A `kind`, media type or schema for tool calls.
- A link relation for "used this skill".
- Any new check in a validator or parameter on a tool.

## Decisions

### A harness does not attest

`attested` exists because a person acts where nothing is recording, and their
word is then the only record there is. A harness acts through calls, and its
transcript or the called system holds them. Where neither does, what is left
is a model's recollection. The rule that an act is never recorded from what a
writer infers exists to keep that out.

For a person, the explicit attestation is checked by there being two parties:
the one who attests and the scribe who writes. When a harness is both, the
rule binds nothing.

A harness with no record can still say what it did, in a turn or a note. That
is an inline episode under its own standpoint, and it claims only that the
harness said so.

*Alternative:* admit it with a required `via` to the harness's own turn.
Rejected: the turn already records everything the act would, and the act
would present it as a happening with a time of its own.

With this, how to match `standpoint` to `source.harness` no longer arises.

### A rule for writers, with no check

A reference does not say whether it names a person, so a validator would have
to guess. A rejection could also make an existing `episodes/0.1` workspace
invalid, which would need a new version. "Recorded only on explicit
attestation" is already a writer's rule of this sort.

### A call and its result are one episode

"One episode holds at most one piece of content" needs a reading here. The
piece is the use: what was asked and what came back, as the harness
experienced it. `standpoint` covers an "act, utterance or experience", so the
harness is the standpoint of the whole.

*Alternative:* two episodes, as many harness transcripts store them. It would
allow a more precise citation, but a result means little without its call, and
its standpoint would be the tool, which is no one's. A citing quote already
picks out the words relied on.

### A child of the conversation, not of the turn

The call takes its place among the turns by `ordinal`, so reading the
container's children in order replays what happened. Nesting it under the turn
would put it outside that order, and would need the turn written first, when
a turn's text can continue after its calls. Putting it in the turn's text
would mix what the harness said with what a tool returned.

A harness that records calls assigns their ordinals as it goes. It can't
insert one later: ordinals are never reused and episodes never revised. A call
recorded later takes the next `ordinal`, and its `occurred` says when it
happened.

### Content with another home stays there

A tool result is often an email, a file or a page. Copying it inline would
bring in by another route what "a reference episode MUST NOT carry `text`"
keeps out. The call is recorded and the text says what was left out. The
content gets its own reference episode if something needs to cite it.

### The skill is not named

The citation runs from the skill to the episode (technes' `drawn_from`), as it
runs from a claim to an episode. No registered relation means "used", and
`via` means something else. When a skill is loaded by a tool call, the
recorded call shows its name anyway.

### The note is informative

*When an episode is recorded* is an informative section, and recording a
harness's calls is a practice, as its other three are. Only the rule on
attestation is normative, in *Self-attested acts*.

## Risks / Trade-offs

- [A tool's output can hold secrets or personal data, and would go into a
  git-backed store] → Recording calls is optional, content with another home
  is left out, and *Redaction* applies to the rest. The note says to look at
  what a result holds before recording it.
- [Calls could swamp a conversation and its recall] → A harness may record
  only the calls something will cite. A reader already can't treat a gap as
  evidence.
- [A harness's act with no record stays unrecorded] → It can say so in a note,
  and *What a workspace does not say* covers the gap.
- [The writer's rule can't be checked] → Review sees it: `mode: attested`
  under an agent's reference is easy to spot.

## Open Questions

None.
