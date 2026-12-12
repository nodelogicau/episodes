## ADDED Requirements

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
