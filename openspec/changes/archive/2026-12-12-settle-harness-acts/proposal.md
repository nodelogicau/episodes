## Why

*Status* leaves open whether a harness may attest an act of its own that left
no record. #53 raises the specific case: a harness that revises its skills
learns from using them, and those uses should be episodes it can point back
at. technes and *Forgetting* both wait on the answer. The text does not give
one, and it doesn't rule out the wrong one: an episode with
`content: {mode: attested}` whose `standpoint` and `source.author` are both a
harness passes every check.

## What Changes

- **Only a person attests an act.** A writer MUST NOT record a self-attested
  act whose standpoint is a harness or another software agent. This is a rule
  for writers. A validator can't tell a person's reference from an agent's,
  so it checks nothing new.
- **How a harness's own acts are recorded.** An informative note in *When an
  episode is recorded* says the existing modes are enough:
  - a use whose record lives elsewhere, such as a CI run or a pull request,
    is a reference episode;
  - a tool call in a conversation is one inline episode holding the call and
    its result, a child of the conversation with its own `ordinal`, taken
    from the harness's transcript;
  - a result that returns content with another home, such as an email, is
    not copied into it;
  - what the harness says about a use is its own turn or note, and whether
    it is true is a judgement outside this format;
  - the episode does not name the skill that was used. Whatever was learned
    from the use cites the episode.
- **Status.** The open question *A harness's own acts without a record* goes.

No field, mode, tool or check is added. No `episodes/0.1` workspace changes
validity or meaning, so this is made under `episodes/0.1`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `self-attested-acts`: only a person attests an act.
- `recording-source`: an informative account of how a harness records its own
  acts.

## Impact

- **`README.md`:**
  - *Self-attested acts*: one paragraph after "It is self-attestation only".
  - *When an episode is recorded*: an informative passage after the three
    practices.
  - *Status*: one bullet removed.
- **episodes-cli:** no change to its checks. Its skill can say that a harness
  never attests its own act, which would be raised as an issue there.
- **technes and *Forgetting*:** each has a passage saying this is open, to be
  updated after this is archived.
- **episodes.fyi, episodes-bench:** no change.
