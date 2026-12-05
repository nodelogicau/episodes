## Why

episodes-cli exposes the *Reference Tool Set* over MCP and found six places
where the text was out of date, left a choice open, or said nothing
(#46–#51). It also found that readers can assume a validator enforces
immutability, which it mostly can't (#32). These are the last points from
the reference implementation that the text hasn't settled. Settling them is
a condition for declaring `episodes/0.1`, as it was for intentions.

## What Changes

- **The set's provenance (#46).** The set is drawn from episodes-cli
  v0.3.0, the first release that exposes it, not v0.2.0. The statement "No
  implementation exposes it yet" goes.
- **`tz` on the recall tools (#46).** `tz` is the IANA zone in which a
  `since` or `until` given as a date alone is reckoned. It has no effect on
  a date-time bound.
- **A passed author is refused (#47).** The option to write the bound author
  instead goes. A call that passes `source.author`, `source.harness` or a
  value standing for now is refused before anything is written. No
  implementation took the other option.
- **Relative paths (#48).** A relative `hash_file` or `content_file` is
  resolved against the workspace root. An absolute path is used as given.
- **`validate`'s result (#49).** `validate` returns its report as its result
  whatever it finds. Finding errors is not a refusal.
- **The harness from the session (#50).** When configuration names no
  harness, the implementation MAY take it from the client's own
  identification when the session opens. It is fixed for the session, and
  no call can set it.
- **`after` on `episode_list` (#51).** A new optional parameter. It lists
  only the episodes whose id sorts after a given canonical id, in id order,
  so a reader can resume from the last id it saw. Another `by` with `after`
  is refused, and `legacy/` ids are never listed with it. The order holds
  for one clock, so a reader resuming in a workspace with several writers
  re-reads an overlap.
- **What immutability can be checked (#32).** An informative note in *File
  Layout*: a validator can detect a revised indexed field only against a
  sealed segment. Every other revision shows only in the store's history,
  which is one reason the format is designed for review in git.

No valid workspace becomes invalid. **BREAKING** only for an implementation
that wrote the bound author when a call passed another. None does.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `harness-tools`:
  - paths are resolved against the workspace root;
  - `validate`'s report is its result;
  - a passed author is refused, and the harness may come from the session;
  - `tz` is defined on the recall tools;
  - `episode_list` gains `after`.
- `index-segments`: an informative note on which revisions a validator can
  detect.

## Impact

- **`README.md`:**
  - *Reference Tool Set*: the opening paragraph, the parameter conventions,
    the `episode_list` row and the bound-author rule.
  - *File Layout*: one informative paragraph after "Sealing stops a month
    gaining files".
  - *Status*: drop nothing. None of the open questions listed there is
    settled by this change.
- **episodes-cli:** already behaves as proposed. Its `SPEC-FEEDBACK.md`
  items 14 and 19–24 can be marked settled upstream once this is archived.
- **episodes-bench, episodes.fyi:** no change.
