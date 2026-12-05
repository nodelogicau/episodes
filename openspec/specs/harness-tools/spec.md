# harness-tools Specification

## Purpose

Defines the reference tool set through which a harness reaches an episodes implementation: one tool per operation, named after the verb, with the standing intentions gives its names. The names are a reference and an implementation may use others or none; one that exposes a listed name keeps its semantics, so that a skill written against one implementation works against another. The rules stated here are where the format's rules for writers (self-attestation only on the person's request and `via` its attestation, recording as parsing, nothing recorded before it happens) meet a call made by a model. The section is transport-neutral; MCP appears only in informative notes. Introduced by change `add-reference-tool-set`.
## Requirements
### Requirement: The reference tool set and its standing
The specification SHALL name a reference set of tools, one for each operation, grouped by what each acts on and named after the verb:
- **Record:** `episode_record_inline`, `episode_record_ref`, `conversation_start`, `conversation_turn`, `act_attest`, `episode_observe`, `episode_redact`.
- **Recall:** `episode_show`, `episode_list`, `episode_query`, `episode_thread`.
- **Workspace:** `validate`, `workspace_status`.

These names are a reference, not a requirement: an implementation MAY expose its operations under other names, or expose no tools. An implementation that exposes a listed name SHALL keep that tool's semantics and accept its parameters as the specification states them. The Conformance section SHALL name *Reference Tool Set* as normative for an implementation that exposes a listed name, and only for that implementation.

#### Scenario: No tools are exposed
- **WHEN** an implementation reads, writes and validates episodes and exposes no tools
- **THEN** it conforms, and nothing in this capability applies to it

#### Scenario: Names differ, nothing is bound
- **WHEN** an implementation exposes a tool called `record_act` with its own parameters
- **THEN** nothing in this capability applies to that tool

#### Scenario: A listed name is exposed
- **WHEN** an implementation exposes a tool called `act_attest`
- **THEN** it SHALL behave as the `act_attest` requirement below states, whatever else it does

### Requirement: Parameters follow the verbs, and results are the verbs' output
Each tool SHALL take the parameters the specification lists for it, named in snake case after the reference implementation's flags. Repeatable values SHALL be lists: `participants`, `links` as `{rel, href}` pairs, `mementos` and `fields`. Text SHALL be passed as a value. `hash_file` and `content_file`, where offered, SHALL be paths the implementation reads, so that exact bytes never pass through a caller's output. A relative path SHALL be resolved against the workspace root, and an absolute path SHALL be used as given. Identifiers SHALL be the episode ids the format defines. A tool's result SHALL be the implementation's non-interactive output for the corresponding operation, and every refusal the operation makes, the tool SHALL make. `validate`'s report SHALL be its result whatever the report finds, and SHALL state whether the workspace is valid; a workspace with errors SHALL NOT make `validate` a refusal.

#### Scenario: Links passed to a tool
- **WHEN** `episode_record_inline` receives `links: [{rel: "via", href: "epi_…"}]`
- **THEN** the written episode carries that `via` link, and the result equals what the operation prints as JSON

#### Scenario: A refused value
- **WHEN** `episode_record_inline` is passed a `uid`
- **THEN** it is refused as the operation refuses it, and nothing is written

#### Scenario: A relative hash_file
- **WHEN** `episode_record_ref` is called with `hash_file: "inbox/message.eml"` by a server launched from a directory other than the workspace root
- **THEN** the implementation reads `inbox/message.eml` under the workspace root

#### Scenario: An absolute content_file
- **WHEN** `episode_observe` is called with `content_file: "/tmp/fetched.html"`
- **THEN** the implementation reads `/tmp/fetched.html`

#### Scenario: Validating a workspace with errors
- **WHEN** `validate` is called on a workspace in which one file is in a directory its id does not derive
- **THEN** the tool returns the report as its result, the report says the workspace is not valid and names the file, and the call is not a tool error

### Requirement: The author, the harness and the clock are bound
No listed tool SHALL accept `source.author`, `source.harness`, or a value standing for the current time. A call that passes any of them SHALL be refused before anything is written. The author SHALL come from the implementation's configuration when it starts. The harness SHALL come from that configuration, or, when the configuration names none, MAY come from the client's own identification when the session opens; either way it SHALL be fixed for the session. `source.timestamp`, the instant an id is minted, and any time defaulted to now SHALL come from the implementation's clock. A tool MAY accept `source.model`. A tool SHALL accept `occurred` and `basis` where its operation does. The specification SHALL state, in an informative note, that in MCP the client's identification is the `clientInfo` it sends in `initialize`.

#### Scenario: A caller passes an author
- **WHEN** a listed tool is called with `source.author` naming someone other than the bound author
- **THEN** the call is refused, and nothing is written

#### Scenario: A caller passes a harness
- **WHEN** a listed tool is called with `source.harness`
- **THEN** the call is refused, and nothing is written

#### Scenario: A caller passes a time for now
- **WHEN** a listed tool is called with a `now` or `timestamp` parameter
- **THEN** the call is refused, nothing is written, and no later call's `source.timestamp` is affected

#### Scenario: No harness is configured
- **WHEN** an implementation's configuration names no harness, and a client that identifies itself as `claude-desktop` opens a session and records an episode
- **THEN** the episode's `source.harness` is `claude-desktop` or absent, and no call in that session can change it

#### Scenario: Configuration names a harness
- **WHEN** the configuration names the harness `claude` and a client identifying itself as `claude-desktop` opens a session
- **THEN** episodes recorded in that session carry `source.harness: claude`

### Requirement: act_attest requires via
`act_attest` SHALL take `via`, `occurred` and `basis`, all required, and SHALL take no parameter that records an act as logged from a dedicated control. `via` SHALL name an episode present in the workspace when the call is made, whose `standpoint` equals the bound author. The act's `standpoint` SHALL be the bound author and its content SHALL be `{mode: attested}`. The specification SHALL state, in an informative note, that a dedicated logging control records through the implementation directly and not through a model's tool call.

#### Scenario: No via
- **WHEN** `act_attest` is called without `via`
- **THEN** the call is refused and nothing is written

#### Scenario: via names an episode not recorded
- **WHEN** `act_attest` is called with a `via` that names no episode in the workspace
- **THEN** the call is refused and nothing is written

#### Scenario: via names someone else's turn
- **WHEN** `act_attest` is called with a `via` naming a turn whose `standpoint` is Jane, and the bound author is Ben
- **THEN** the call is refused and nothing is written

#### Scenario: A requested act
- **WHEN** Ben's turn asks for ninety minutes of deep work from nine to be logged, the turn is recorded, and `act_attest` is called `via` that turn
- **THEN** an act is written with `standpoint` Ben, `content: {mode: attested}` and a `via` link to the turn

### Requirement: A conversation is captured from the harness's transcript
The specification SHALL recommend that a harness record a conversation's turns from its own transcript, through a hook or a connector, and not by having a model call `conversation_turn` with text the model writes. It SHALL say that an implementation MAY leave `conversation_start` and `conversation_turn` out of the tools it lists to a model, and SHALL label the recommendation a rule for writers that no validator can check.

#### Scenario: Reading the recommendation
- **WHEN** an implementor reads the *Reference Tool Set* section
- **THEN** it says that turns come from the harness's transcript, that the two conversation tools may be withheld from a model, and that no validator can check this

#### Scenario: The tools are withheld
- **WHEN** an implementation lists every tool except `conversation_start` and `conversation_turn` to a model
- **THEN** it conforms

### Requirement: episode_record_ref refuses a duplicate
`episode_record_ref` SHALL refuse a call whose `(standpoint, media_type, uid)` matches an existing reference episode, unless `allow_duplicate` is true, and the refusal SHALL name the existing episode.

#### Scenario: The same email cited twice
- **WHEN** `episode_record_ref` is called twice with the same standpoint, `media_type: message/rfc822` and `message_id`
- **THEN** the second call is refused, nothing is written, and the refusal names the first episode

### Requirement: episode_redact states what it did
`episode_redact` SHALL take `id`, `fields` and `reason`, and apply the format's redaction rules: the closed set of paths, the merged block, no cascade. Its result SHALL list every field it removed, including those removed with `content.ref`, and SHALL say that the redaction cannot be undone and that version history may still hold the text.

#### Scenario: Redacting a reference
- **WHEN** `episode_redact` removes `content.ref` from a reference episode that carries a `uid` and links
- **THEN** the result lists `content.ref`, `content.uid` and `links` as removed, and says history may still hold them

#### Scenario: A thread is not redacted with its container
- **WHEN** `episode_redact` removes `content.text` from a container
- **THEN** no child episode changes

### Requirement: Recall tools write nothing
`episode_show`, `episode_list`, `episode_query`, `episode_thread`, `validate` and `workspace_status` SHALL write nothing. `episode_query` SHALL follow *Recall by query*, and each result SHALL carry `resolution`. Withdrawn episodes SHALL be returned by `episode_list` only when `include_withdrawn` is true, and never by `episode_query`.

#### Scenario: A query
- **WHEN** `episode_query` is called with `text: "certificate"`
- **THEN** the results are those *Recall by query* defines, in its order, each with `resolution`, and no file in the workspace changes

### Requirement: The section is transport-neutral
The normative text of *Reference Tool Set* SHALL NOT name MCP or any other transport, and SHALL NOT define a rule by reference to another specification. Any mention of MCP, resource templates or tool annotations SHALL be informative. An informative note SHALL offer the templates `episode://{id}` and `episode://{id}/thread`, and SHALL say:
- the scheme is local to the server and is never written into an episode;
- a server that takes subscriptions notifies subscribers after `observe` and `redact`;
- a client keeps no copy of text a redaction removed.

#### Scenario: Reading the normative text
- **WHEN** the section's normative sentences are read without its informative notes
- **THEN** none names MCP or depends on another specification

#### Scenario: An episode is redacted while a client holds it
- **WHEN** a client has read `episode://epi_…` as a resource and the episode's `content.text` is then redacted
- **THEN** the informative note tells the server to notify the subscribed client, and tells the client to drop the text

### Requirement: The recall tools reckon a date in tz
`episode_list` and `episode_query` SHALL take `tz?`, an IANA time zone name. A `since` or `until` given as a date alone SHALL cover that calendar day in `tz`. `tz` SHALL have no effect on a `since` or `until` given as a date-time. Without `tz`, a date alone SHALL be reckoned in a zone the implementation chooses, and in UTC when it has none. The specification SHALL state, in an informative note, that an implementation MAY choose `defaults.zone` when the call gives no `tz` and its own configuration names no zone, and that this interprets the query, not any file.

#### Scenario: A day in Melbourne
- **WHEN** `episode_list` is called with `since: "2026-11-14"`, `until: "2026-11-14"` and `tz: "Australia/Melbourne"`
- **THEN** it lists the episodes that occurred between 2026-11-14T00:00+11:00 and the end of that day in Melbourne

#### Scenario: A date-time bound
- **WHEN** `episode_query` is called with `since: "2026-11-14T09:00:00+11:00"` and `tz: "UTC"`
- **THEN** the bound is 09:00 at +11:00, and `tz` changes nothing

#### Scenario: No tz, and a default zone
- **WHEN** `episode_list` is called with `since: "2026-11-14"` and no `tz`, the implementation's configuration names no zone, and `defaults.zone` is `Australia/Melbourne`
- **THEN** the implementation MAY reckon the day in Melbourne, and no episode file is read any differently

#### Scenario: The reader's own zone comes first
- **WHEN** `episode_query` is called with a date-alone `since` and no `tz`, the implementation is configured with `Europe/London`, and `defaults.zone` is `Australia/Melbourne`
- **THEN** the day is reckoned in `Europe/London`

### Requirement: episode_list resumes after an id
`episode_list` SHALL take `after?`, a canonical episode id. With `after`, it SHALL list only the episodes whose id sorts after `after`, ordered by id, and SHALL combine `after` with every other filter it is given. A non-canonical `after` SHALL be refused. A `by` other than recording order SHALL be refused with `after`. An episode in `legacy/` SHALL NOT be listed with `after`. `limit` SHALL apply after ordering. The specification SHALL state, in an informative note, that id order is recording order for one clock, and that a reader resuming in a workspace with several writers re-reads an overlap.

#### Scenario: Resuming a watch
- **WHEN** a reader last saw `epi_A`, and then an episode is recorded with an `occurred` a week earlier than `epi_A`'s
- **THEN** `episode_list` with `after: "epi_A"` lists the new episode

#### Scenario: Paging
- **WHEN** `episode_list` is called with `after: "epi_A"` and `limit: 100`, and called again with `after` set to the last id it returned
- **THEN** the second call continues where the first stopped, with no episode repeated or skipped

#### Scenario: after with another order
- **WHEN** `episode_list` is called with `after` and `by: occurred`
- **THEN** the call is refused

#### Scenario: A legacy id
- **WHEN** a workspace holds `episodes/legacy/epi_imported-1.yaml`, and `episode_list` is called with any `after`
- **THEN** that episode is not listed

#### Scenario: A non-canonical cursor
- **WHEN** `episode_list` is called with `after: "epi_imported-1"`
- **THEN** the call is refused

