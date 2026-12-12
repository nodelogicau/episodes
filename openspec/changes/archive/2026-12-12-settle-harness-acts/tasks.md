## 1. Self-attested acts

- [x] 1.1 After *It is self-attestation only*, add a paragraph: only a person attests an act; a writer MUST NOT record one whose `standpoint` is a harness or other software agent, even `via` its own turn or through `act_attest`; why (its acts leave records, and without one its word is recollection); and that it is a rule for writers, because a reference doesn't say whether it names a person. Point to *When an episode is recorded*.

## 2. When an episode is recorded

- [x] 2.1 After the three practices, add a passage on a harness's own acts: a reference episode where the record lives elsewhere; a tool call as one inline child of the conversation holding the call and its result, with its own `ordinal`, from the transcript; recording calls is optional.
- [x] 2.2 In the same passage: content with another home is left out and the text says so; a result can hold secrets, so a harness looks at it before recording it.
- [x] 2.3 In the same passage: a harness's note about a use is an episode of it saying so, and its truth is a judgement outside the format; the episode doesn't name the skill, and whatever was learned from the use cites the episode.
- [x] 2.4 Add a short YAML example of a tool call episode. Check that it validates with episodes-cli.

## 3. Status

- [x] 3.1 Remove the open question *A harness's own acts without a record*.

## 4. Finish

- [x] 4.1 Check that the only new normative sentence is the one in 1.1, and that it adds no validator check, so the edit can be made under `episodes/0.1`.
- [x] 4.2 Check that any mention of technes, DKF or skills is informative, so `standalone-conformance` holds.
- [x] 4.3 Proofread, and run `openspec validate settle-harness-acts --strict`.
- [x] 4.4 After archiving, close #53 with a comment naming the commit and answering its four questions.
- [x] 4.5 After archiving, raise an issue on episodes-cli for its skill to say that a harness never attests its own act, and raise the matching updates to technes (*episodes* and *Status*) and *Forgetting* (the draft note under procedural memory). (nodelogicau/episodes-cli#55, nodelogicau/technes#7, nodelogicau/forgetting#3)
