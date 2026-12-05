## MODIFIED Requirements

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

## ADDED Requirements

### Requirement: The recall tools reckon a date in tz
`episode_list` and `episode_query` SHALL take `tz?`, an IANA time zone name. A `since` or `until` given as a date alone SHALL cover that calendar day in `tz`. `tz` SHALL have no effect on a `since` or `until` given as a date-time. Without `tz`, a date alone SHALL be reckoned in a zone the implementation chooses, and in UTC when it has none.

#### Scenario: A day in Melbourne
- **WHEN** `episode_list` is called with `since: "2026-11-14"`, `until: "2026-11-14"` and `tz: "Australia/Melbourne"`
- **THEN** it lists the episodes that occurred between 2026-11-14T00:00+11:00 and the end of that day in Melbourne

#### Scenario: A date-time bound
- **WHEN** `episode_query` is called with `since: "2026-11-14T09:00:00+11:00"` and `tz: "UTC"`
- **THEN** the bound is 09:00 at +11:00, and `tz` changes nothing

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
