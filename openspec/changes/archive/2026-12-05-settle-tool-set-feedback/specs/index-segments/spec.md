## ADDED Requirements

### Requirement: The specification says which revisions can be detected
After the rule that a file may change only by `source_status` and `redacted`, the specification SHALL state, in an informative note:
- that a validator can detect a revised indexed field only in a sealed month, by comparing the file with its segment;
- that in an open month, rebuilding the root brings the index into line with an edited file, so nothing is detected;
- that a revision of an unindexed field, such as `content.text`, `label` or `links`, is detectable in any month only through the store's history, for example by reviewing diffs in git;
- that this is one reason the format is designed for review.

The note SHALL NOT weaken the rule: any other change to an existing file stays non-conformant, whether or not it is detected.

#### Scenario: A revised kind in a sealed month
- **WHEN** a file in a sealed month has its `kind` changed, and the workspace is validated
- **THEN** the validator can report that the file disagrees with its segment entry

#### Scenario: A revised text
- **WHEN** a file has its `content.text` changed
- **THEN** no validator check is required to detect it, the change is still non-conformant, and it shows in the store's history

#### Scenario: Reading the note
- **WHEN** an implementor reads *File Layout*
- **THEN** the note says which revisions a validator can detect, and is marked informative
