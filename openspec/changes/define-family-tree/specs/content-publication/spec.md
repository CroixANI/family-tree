## ADDED Requirements

### Requirement: Reviewed changes
The system SHALL validate and authorize the complete set of proposed edits before atomic publication.

#### Scenario: Invalid batch
- **WHEN** an editor submits twenty relatives with one link introducing self-ancestry
- **THEN** the system reports the invalid link and publishes none of the batch

#### Scenario: Publication fails
- **WHEN** preparing a new approved version fails
- **THEN** the last successful version remains visible and the administrator is notified

### Requirement: Traceable corrections
The system SHALL record authorship and review and represent undo as a new authorized change.

#### Scenario: Correcting a date after later work
- **WHEN** an approved correction reverses an earlier date edit after a portrait was added
- **THEN** the new revision keeps the portrait and records the correction
