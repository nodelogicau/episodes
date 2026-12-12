## ADDED Requirements

### Requirement: A harness's own acts are recorded with the existing modes
The specification SHALL state, in an informative passage, how a harness records an act of its own, such as a use of a skill or a tool:
- An act whose record lives outside the workspace is a reference episode, and its `standpoint` is the harness.
- A tool call in a conversation, when it is recorded, is one inline episode holding the call and its result. Its `standpoint` is the harness, its `container` is the conversation, and it has an `ordinal` of its own. It is neither part of the text of the turn that made the call nor a child of that turn.
- It is taken from the harness's transcript, not written by a model from what it recalls.
- Content in a result that has another home is recorded, if at all, as a reference episode, and is not copied into the call's text. The text says where something was left out.
- What the harness writes about how an act went is an inline episode of its own, recording that the harness said it. Whether it is true is a judgement outside the format.
- The episode does not name the skill that was used as a link.

The passage SHALL NOT require any harness to record its tool calls, and SHALL place no requirement on an implementation.

#### Scenario: A use that left a CI run
- **WHEN** a harness uses a deploy skill, the run has a URL, and the harness records the use
- **THEN** the passage has told it to write a reference episode whose `content.ref` is the run and whose `standpoint` is the harness

#### Scenario: A search that stopped at a hundred results
- **WHEN** a harness records a search call it made between its turns 4 and 5 of a conversation, and the call returned a hundred results
- **THEN** the passage has told it to write one inline child of the conversation holding the call and its result, at its place in the order

#### Scenario: A result that returns an email
- **WHEN** a tool call fetched an email, and the harness records the call
- **THEN** the passage has told it to leave the message out of the call's text and say so, and to record the email, if it is recorded, as a reference episode

#### Scenario: A note on how it went
- **WHEN** a harness writes "the search tool stops at a hundred results without saying so"
- **THEN** the passage has told a reader that the note is an episode of the harness saying so, and that the rule it states is a judgement outside the format

#### Scenario: A harness that records only turns
- **WHEN** a harness records the spoken turns of a conversation and none of its tool calls
- **THEN** it conforms
