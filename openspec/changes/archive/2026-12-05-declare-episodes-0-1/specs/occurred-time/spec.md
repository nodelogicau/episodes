## MODIFIED Requirements

### Requirement: The zone of a `recorded` time comes from the recording
The zone written with a `recorded` time SHALL be the zone in which the recording was made. A writer SHALL take it from the first of these that it has:

- the value it is given to record, when that value carries a zone;
- the device at which the person took part, as that device reports its zone at the time;
- `defaults.zone` in `episodes.yaml`.

A writer that has none of these SHALL write the offset alone. A writer SHALL NOT take the zone of a `recorded` time from anything else, including where the person lives or what the person has said about where they are.

`defaults.zone` SHALL be an optional key of `episodes.yaml` holding one IANA time zone name. No reader SHALL apply it, or any other default, to a value in a file: every file SHALL be interpretable on its own. A writer SHALL NOT apply it to a time whose basis is `stated` or `inferred`, and SHALL NOT apply it to a date alone.

#### Scenario: A zone in the value
- **WHEN** a writer is given `2026-11-07T14:24:00+11:00[Australia/Melbourne]` to record with `basis: recorded`, and `defaults.zone` is `Australia/Sydney`
- **THEN** it writes the value as given, with `Australia/Melbourne`

#### Scenario: A zone from the device
- **WHEN** a harness records a turn at the instant `2026-11-07T03:24:00Z`, and the device the person is typing on reports its zone as `Australia/Melbourne`
- **THEN** it writes `start: "2026-11-07T14:24:00+11:00[Australia/Melbourne]"`

#### Scenario: A zone from the default
- **WHEN** a writer is given `2026-11-07T14:24:00+11:00` to record with `basis: recorded`, has no zone from a device, and `defaults.zone` is `Australia/Melbourne`
- **THEN** it writes `start: "2026-11-07T14:24:00+11:00[Australia/Melbourne]"`

#### Scenario: No source for the zone
- **WHEN** a writer is given `2026-11-07T14:24:00+11:00` to record with `basis: recorded`, has no zone from a device, and `episodes.yaml` has no `defaults.zone`
- **THEN** it writes `start: "2026-11-07T14:24:00+11:00"`

#### Scenario: A stated time and a default zone
- **WHEN** a writer records an email whose `Date` header gives `+1100`, with `basis: stated`, and `defaults.zone` is `Australia/Melbourne`
- **THEN** it writes the offset alone

#### Scenario: What the person said
- **WHEN** the person has said in conversation that they live in Melbourne, and the writer has no zone from the value, the device or `defaults.zone`
- **THEN** it writes the offset alone

#### Scenario: A reader and a stored offset
- **WHEN** a reader reads `start: "2026-11-07T14:24:00+11:00"`, written with no zone, in a workspace whose `defaults.zone` is `Australia/Melbourne`
- **THEN** it treats the value as having an offset and no zone, and does not take `Australia/Melbourne` as its zone
