## 1. Reference Tool Set

- [x] 1.1 In the opening paragraph, say the set is drawn from the verbs of episodes-cli v0.3.0, which exposes it, and remove "No implementation exposes it yet" (#46).
- [x] 1.2 In the parameter conventions, say that a relative `hash_file` or `content_file` is resolved against the workspace root and an absolute path is used as given (#48).
- [x] 1.3 After "every refusal the operation makes, the tool makes", say that `validate`'s report is its result whatever it finds, states whether the workspace is valid, and is not a refusal (#49).
- [x] 1.4 Define `tz` on the recall tools: the IANA zone in which a date-alone `since` or `until` covers a day, with no effect on a date-time bound, and a zone of the implementation's choosing, or UTC, without it (#46).
- [x] 1.5 Add `after?` to the `episode_list` row, and a rule saying what it does: a canonical id, id order, combined with the other filters, refused with another `by` or a non-canonical value, no `legacy/` ids, `limit` after ordering. Add an informative note on one clock and re-reading an overlap (#51).
- [x] 1.6 In *The author, the harness and the clock are bound*:
  - a passed author, harness or value for now is refused before anything is written, and the option to write the bound author goes (#47);
  - the harness comes from configuration or, when that names none, from the client's identification when the session opens, fixed for the session (#50);
  - add an informative note that in MCP this is `clientInfo` from `initialize`.

## 2. File Layout

- [x] 2.1 After *Sealing stops a month gaining files, not its files changing*, add an informative paragraph on which revisions can be detected: an indexed field in a sealed month against its segment; nothing in an open month; an unindexed field only through the store's history, which is one reason the format is designed for review (#32).

## 3. Finish

- [x] 3.1 Check that no normative sentence added names MCP, so `standalone-conformance` holds.
- [x] 3.2 Check *Status* for any line these settle (none expected), and that it still names episodes-cli correctly.
- [x] 3.3 Proofread, and run `openspec validate settle-tool-set-feedback --strict`.
- [x] 3.4 Raise the `defaults.zone`-for-readers question from design.md's Open Questions as an issue. (#52)
- [ ] 3.5 After archiving, close #32 and #46–#51, each with a comment naming the commit. Ask episodes-cli to mark items 14 and 19–24 settled upstream in its `SPEC-FEEDBACK.md`, and to fix the items it still lists as open (#19, #23, #29–#31, #33, #35).
