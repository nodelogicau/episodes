## Context

The *Reference Tool Set* was written ahead of a binary, from the episodes-cli
v0.2.0 verbs (`add-reference-tool-set`). episodes-cli v0.3.0 then
implemented it as `serve --mcp`. Writing the server raised items 19–23 of its
`SPEC-FEEDBACK.md`, and item 24 came from its later `list-after` change. They
were raised here as #46–#51. Item 14, what immutability a validator can
check, had been raised earlier as #32.

Each point either corrects a fact, picks between options the text left open,
or fills a gap the text did not cover. In every case episodes-cli has already
decided. The question for each is whether the text should take its decision.

## Goals / Non-Goals

**Goals:**

- Settle every outstanding point from the reference implementation, so that
  `episodes/0.1` can be declared on the same condition intentions met.
- Prefer one behaviour a skill can rely on over options an implementation
  picks between.
- Change nothing about what makes an episode or a workspace valid.

**Non-Goals:**

- New tools, or parameters other than `after`.
- Whether `defaults.zone` may serve a reader (see Open Questions).
- Any of the open questions in *Status*.

## Decisions

### #46: drawn from v0.3.0, and `tz` defined

The set as written has `tz` on `episode_list` and `episode_query`, which
v0.2.0 lacked. Saying the set is drawn from v0.2.0 is wrong, and "no
implementation exposes it yet" is no longer true. Name v0.3.0, the release
that exposes the set, and say so.

`tz` names an IANA zone. A `since` or `until` given as a date alone covers
that day in `tz`. A date-time bound already carries its offset, so `tz` has
no effect on it. Without `tz`, the implementation reckons the date in a zone
of its own choosing, or UTC if it has none, and its result does not have to
name the zone. *Alternative:* require UTC when `tz` is absent. Rejected: a
person asking about "yesterday" means their own day, and an implementation
that knows their zone should use it.

### #47: refuse, and refuse before writing

The current text allows two behaviours: refuse the call, or write the bound
author and say so in the result. A skill can't rely on either, and a result
that differs from the request is easy to miss when a model reads it.
episodes-cli refuses, because its schemas reject unknown properties. Keep
only the refusal, and say it happens before anything is written. This
applies equally to `source.harness` and to a value standing for now.
*Alternative:* keep both options, as #47 suggested in case another
implementation needs the second. Rejected: no implementation took it, and
one behaviour is what the set exists to give.

### #48: relative to the workspace root

A server's working directory is wherever its client launched it, and a
model cannot see it. The workspace root is reported by `workspace_status`.
A relative path is resolved against the workspace root, and an absolute path
is used as given. *Alternative:* absolute paths only. Rejected: it makes a
skill depend on where the workspace is mounted, and refuses paths that
resolve unambiguously.

### #49: `validate` reports, it does not refuse

"Every refusal the operation makes, the tool makes" could be read as making
a failed check a tool error. A check that finds problems has done its job.
`validate`'s report is its result whatever it finds, and it states whether
the workspace is valid. A tool error is kept for a call `validate` could not
carry out, such as a workspace it cannot read.

### #50: the harness may come from the session

`source.harness` says how an episode was recorded, and an episode without it
says less. When configuration names no harness, the client's own
identification when the session opens (in MCP, `clientInfo.name` from
`initialize`) is an honest answer. It is fixed for the session, and no call
can change it, which is what binding requires. intentions-cli and
particulars-cli do the same. The normative text says "the client's
identification when the session opens"; MCP is named only in an informative
note, so `standalone-conformance` holds. Configuration takes precedence over
the session.

### #51: `after` on `episode_list`

A watcher keeping only the last id it saw needs a cursor that a late
recording with an earlier `occurred` does not skip. Ids are UUIDv7 minted
with a monotonic counter, so id order is recording order for one writer.

- `after` is a canonical id. A non-canonical value is refused.
- Only episodes whose id sorts after it are listed, ordered by id.
- `after` fixes the order, so a `by` other than recording order is refused.
- Ids in `legacy/` have no minting instant and are never listed with
  `after`.
- `after` combines with every other filter, and `limit` applies after
  ordering, so a reader pages by passing the last id it received.
- The order holds for one clock. With several writers, an id minted on one
  machine can sort before one already seen from another, so a reader resuming
  in such a workspace re-reads an overlap. This is informative.

*Alternative:* a cursor on `occurred`. Rejected: it misses late recordings,
which the format expects ("an episode is often recorded long after it
happened").

### #32: an informative note, not a new rule

The rule ("any other change to an existing file is non-conformant") stays. A
note after it says what can be detected:

- a revised indexed field in a sealed month, by comparing the file with its
  segment;
- nothing in an open month, because rebuilding the root brings it into line
  with an edited file;
- no unindexed field (`content.text`, `label`, `links`) anywhere, except
  through the store's history.

The note sits in *File Layout*, which is normative, but is marked
informative. The requirement is added to `index-segments`, which already
covers what a rebuild and a validator do with segments.

## Risks / Trade-offs

- [#47 removes an option] → No implementation used it, and Status calls the
  document a draft. Note it in the proposal as the change's one breaking
  point.
- [#50 lets an unconfigured client name itself] → The name is a claim by the
  client, not a verified identity. `harness` is informative provenance and
  grants nothing, and the author stays bound by configuration only.
- [#51 order across writers] → Stated informatively. The same caveat already
  applies to "a directory listing is a chronological log".

## Open Questions

- **`defaults.zone` for readers.** episodes-cli reckons a date-alone bound
  in `--tz`, then `EPISODES_ZONE`, then `defaults.zone`, then UTC. The text
  says `defaults.zone` "is read by writers only". This change leaves the
  zone without `tz` to the implementation, so it doesn't conflict, but the
  CLI uses a writer's default for reading. Raise it as an issue on this
  repository, or on episodes-cli if the text is right.
