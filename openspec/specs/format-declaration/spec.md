# format-declaration Specification

## Purpose
Defines how the specification declares a format version: the README declares `episodes/0.1`, the text at tag `v0.1` is the declaration, an edit that would invalidate or change the meaning of a 0.1 workspace names a new version, and declaring changes no rule. Introduced by change `declare-episodes-0-1`.

## Requirements
### Requirement: The specification declares episodes/0.1
The README SHALL state, near its title, that it declares `episodes/0.1`, and SHALL NOT describe itself as undeclared. Its *Status* section SHALL say that the condition for declaration was met: that a second reader, episodes-cli, implemented the format from the text alone, that the points it raised are recorded in its `SPEC-FEEDBACK.md`, how many there were, and that all are settled in the text.

#### Scenario: A reader opens the README
- **WHEN** the first screen of the README is read
- **THEN** it says the document declares `episodes/0.1`, and no line says nothing is declared

#### Scenario: The account of the second reader is checked
- **WHEN** the count in *Status* is compared with the rows of episodes-cli's `SPEC-FEEDBACK.md`
- **THEN** the counts of points raised and settled agree

### Requirement: The declared text is the tagged text
The README SHALL state that the text at tag `v0.1` of this repository is `episodes/0.1`, and that a later edit to the default branch does not change what `episodes/0.1` means.

#### Scenario: The README changes after the tag
- **WHEN** an informative note is added to the README on `main` after `v0.1` is tagged
- **THEN** `episodes/0.1` is still the text at the tag, and the README says so

### Requirement: The specification says which edits need a new version
The README SHALL state that an edit which would make a workspace conformant to `episodes/0.1` invalid, or would make an `episodes/0.1` reader misread one, names a new format version. It SHALL state that an edit which clarifies, adds an informative note, or settles an open question without changing any such workspace's validity or meaning may be made under `episodes/0.1`.

#### Scenario: A new required field is proposed
- **WHEN** a change would make a field required that `episodes/0.1` leaves optional
- **THEN** the versioning statement says the change needs a new format version

#### Scenario: An open question is settled informatively
- **WHEN** a change adds an informative note on how a reader may choose a zone, and no file's validity changes
- **THEN** the versioning statement allows it under `episodes/0.1`

### Requirement: Declaring changes no rule
Declaring `episodes/0.1` SHALL NOT change any normative rule. Every workspace that validates under the text before declaration SHALL validate under the declared text, and the passages on files written under an earlier draft SHALL remain.

#### Scenario: The example workspace is validated
- **WHEN** `docs/example/` is validated by the episodes-cli release named in the site, before and after the change
- **THEN** both report no errors

#### Scenario: A file from an earlier draft
- **WHEN** a workspace holds an act written with `content: {mode: none}` under an earlier draft
- **THEN** the declared text still says how a reader treats it

