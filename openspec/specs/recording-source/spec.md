# recording-source Specification

## Purpose

Who writes episodes: harnesses and connectors. `source.harness` names whatever recorded the episode, `source.model` is present only when a model took part, and recording is kept apart from selection and consolidation. Introduced by change `acts-and-containers`.
## Requirements
### Requirement: Episodes are written by harnesses and connectors
The specification SHALL describe the format as written by harnesses and connectors, and SHALL NOT describe it as written by AI harnesses only. It SHALL state, informatively, that a connector is a writer that parses a source deterministically, and that recording a reference episode requires no model.

#### Scenario: Reading the opening
- **WHEN** an implementor reads the opening paragraph
- **THEN** it does not say that a model sits on the path by which an episode is written

#### Scenario: A mailbox sync job
- **WHEN** a job with no model reads a mailbox and writes a reference episode for a message from its headers
- **THEN** it is a conformant writer

### Requirement: `source.harness` names whatever recorded the episode
`source.harness` SHALL name the software that recorded the episode, whether an AI harness or a connector. `source.model` SHALL be present only when a model took part in recording the episode, and a writer SHALL NOT write it otherwise.

#### Scenario: A connector
- **WHEN** a mailbox connector records an email on Ben's behalf
- **THEN** it writes `source: {author: <Ben>, harness: gmail-sync}` with no `model`

#### Scenario: A transcript
- **WHEN** a harness records a transcript that a speech model produced
- **THEN** it writes `source.model` naming that model

#### Scenario: A harness that parsed without its model
- **WHEN** an AI harness records a calendar event by parsing it, with no model call
- **THEN** it writes `source.harness` and no `source.model`

### Requirement: Recording is distinguished from what follows it
The specification SHALL state, informatively, that recording an episode is separate from selecting which episodes merit interpretation and from consolidating them into another format's objects, and that only recording belongs to this format. The statement SHALL NOT require any implementation to select or consolidate.

#### Scenario: Implementing episodes alone
- **WHEN** an implementation records episodes and does nothing else with them
- **THEN** it conforms, and the informative text places no requirement on it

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

