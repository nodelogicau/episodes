## MODIFIED Requirements

### Requirement: The hero states the headline and the two calls to action
The hero SHALL carry the eyebrow "Episodes · an open format for episodic memory", the headline "You don't reconcile the past.", a lead paragraph that says the format is declared as `episodes/0.1` and has a reference implementation, a primary call to action linking to the start section, and a secondary call to action linking to the specification README on GitHub. A muted line beneath the hero diagram SHALL credit the sources the headline and diagram draw on; no heading on the page SHALL name a philosopher.

#### Scenario: A reader arrives
- **WHEN** the page loads at the top on a desktop viewport
- **THEN** the headline, lead, both calls to action and the hero diagram are visible without scrolling

#### Scenario: A reader follows the second call to action
- **WHEN** "Read the spec" is activated
- **THEN** the browser lands on the README of `github.com/nodelogicau/episodes`

#### Scenario: The lead is read after declaration
- **WHEN** the hero lead is read
- **THEN** it says the format is declared as `episodes/0.1`, and does not call it an early draft
