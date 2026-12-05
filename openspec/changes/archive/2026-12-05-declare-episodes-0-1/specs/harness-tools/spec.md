## MODIFIED Requirements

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
