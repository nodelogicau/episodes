# self-attested-acts Specification

## Purpose

The episode shape for an act that left no record of its own: an act attested by the person who did it, timed from the act, recorded only on their explicit attestation, and recognised by its content shape rather than its kind. Introduced by change `self-attested-acts`.
## Requirements
### Requirement: An act with no record can be recorded as self-attested
The specification SHALL admit a self-attested act: an episode recording something its standpoint did, whose record is that standpoint's own attestation, with `occurred` giving when the act took place. Its `content` SHALL be exactly `{mode: attested}`, with no other key. When the attestation is an episode in the same workspace, the act SHALL name it with a `via` link. `content.ref` SHALL NOT be an episode id, on a self-attested act or on any episode.

#### Scenario: Attested in conversation
- **WHEN** the person tells the harness at 11:00 "log ninety minutes of deep work from nine", and the harness records an episode with `occurred` 09:00–10:30, `basis: stated`, `standpoint` and `source.author` the person, `content: {mode: attested}`, and `links: [{rel: via, href: <the turn's id>}]`
- **THEN** the episode is valid

#### Scenario: Attested through a logging action
- **WHEN** the person presses a "log it" control with no conversation, and the writer records an episode with `content: {mode: attested}`, no `links`, and `standpoint` equal to `source.author`
- **THEN** the episode is valid

#### Scenario: An episode id in `content.ref`
- **WHEN** an episode carries `content: {mode: ref, ref: epi_01a1…}`
- **THEN** a validator rejects it, naming the field

#### Scenario: Other content keys on an act
- **WHEN** an episode carries `content: {mode: attested, text: "ran 5 km"}`
- **THEN** a validator rejects it, naming the field

### Requirement: Self-attestation only
A self-attested act's `standpoint` SHALL equal its `source.author`. When it has a `via` link to an episode that resolves in the workspace, that episode's `standpoint` SHALL equal the act's `standpoint`. A `via` link that does not resolve SHALL be reported as unresolved, not invalid.

#### Scenario: Recording another person's act
- **WHEN** a writer records a self-attested act whose `standpoint` is Jane and whose `source.author` is Ben
- **THEN** a validator rejects it

#### Scenario: Attestation by someone else
- **WHEN** a self-attested act by Ben links `via` an email episode whose standpoint is Jane
- **THEN** a validator rejects it

#### Scenario: The attestation was dropped
- **WHEN** a self-attested act links `via` an episode id that is not in the workspace
- **THEN** a validator reports the link as unresolved and does not reject the episode

### Requirement: Recorded only on explicit attestation
A writer SHALL record a self-attested act only when its standpoint explicitly attests it, by asking for it to be recorded or through an action whose purpose is recording it. A writer SHALL NOT record one from what it infers.

#### Scenario: A passing remark
- **WHEN** the person says in passing "finally got the budget done" without asking for anything to be recorded
- **THEN** a conformant writer records no self-attested act; the turn stays a turn

### Requirement: Timing follows the happening
A self-attested act's `occurred` SHALL be when the act took place: `stated` when the person gave the time, `inferred` when it was worked out. It SHALL satisfy the rule that nothing is recorded before it happens.

#### Scenario: Logged before it ends
- **WHEN** at 10:00 the person logs a block "nine to half past ten"
- **THEN** a conformant writer does not record the stated `end`; it may record the act with `start` 09:00 and no `end`

### Requirement: The mode makes a self-attested act
A validator SHALL treat as a self-attested act every episode with `content.mode: attested`, and no other episode. It SHALL apply the self-attestation rules to these whatever their `kind`, and whether or not any episode names them as its `container`. `kind: activity` SHALL be recommended and SHALL remain descriptive.

#### Scenario: An unusual kind
- **WHEN** a self-attested act carries `kind: workout`
- **THEN** it is valid if the self-attestation rules hold, and the kind changes nothing

#### Scenario: A childless container
- **WHEN** a conversation container with `content: {mode: none}` has no children, and its standpoint differs from `source.author`
- **THEN** a validator does not apply the self-attestation rules to it, and it is valid

#### Scenario: An act with children
- **WHEN** a self-attested act for a meeting is named as `container` by two note episodes
- **THEN** it is still a self-attested act, and the self-attestation rules apply to it

#### Scenario: An act written under the earlier draft
- **WHEN** a validator reads an episode with `content: {mode: none}`, no children, `kind: activity` and a `via` link
- **THEN** it treats the episode as a container with no children, not as a self-attested act

### Requirement: An attestation made in conversation is recorded and named
When an act is attested in an episode the writer records, which includes every attestation made in a conversation the writer is recording, the writer SHALL record that episode and SHALL link the act `via` it. A writer SHALL NOT omit the link by leaving the attesting episode unrecorded. When nothing the writer records holds the attestation, as with a control whose only purpose is to log the act, the act SHALL have no `via` link for it. The rule SHALL NOT depend on whether `source.harness` is present.

#### Scenario: A harness asked in conversation
- **WHEN** the person asks a harness in conversation to log a run, and the harness records the act
- **THEN** a conformant harness has recorded the turn, and the act links `via` it

#### Scenario: A connector with a logging control
- **WHEN** a connector named in `source.harness` records an act from a "log my run" button, and no episode holds the attestation
- **THEN** the act has no `via` link, and it is valid

### Requirement: Only a person attests an act
A writer SHALL NOT record a self-attested act whose `standpoint` is a harness or any other software agent, whether or not `source.author` is the same agent, and whether or not the agent said in a recorded turn that it did the act. The specification SHALL label this a rule for writers that no validator can check, because a reference does not say whether it names a person. A validator SHALL NOT reject an episode on the ground that its `standpoint` appears to name an agent.

#### Scenario: A harness with no record of its own act
- **WHEN** a harness has no record of a tool call it believes it made, and records an episode with `content: {mode: attested}` and itself as `standpoint` and `source.author`
- **THEN** the writer is non-conformant

#### Scenario: A harness attesting via its own turn
- **WHEN** `act_attest` is called on an implementation whose bound author is an agent, with a `via` naming that agent's own turn
- **THEN** recording the act is non-conformant, although each reference matches

#### Scenario: A person asks for their own act to be logged
- **WHEN** a person asks a harness to log ninety minutes of their own deep work, and the harness records the act with the person as `standpoint` and `source.author`
- **THEN** the writer conforms, and `source.harness` naming the harness changes nothing

#### Scenario: A validator meets an agent's act
- **WHEN** a validator reads an episode with `content: {mode: attested}` whose `standpoint` and `source.author` are both `https://claude.ai`
- **THEN** it does not reject the episode

