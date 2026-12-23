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

### Requirement: Verified publication
The system SHALL verify the proposed revision at all required backup destinations before exposing it to readers and back up changed unpublished work hourly.

#### Scenario: A required store goes offline
- **WHEN** an approved proposal cannot be backed up
- **THEN** editing continues, readers see the previous revision and administrators receive a warning
- **AND** recovery triggers validation of permissions, approvals and data before retrying

### Requirement: Concurrent proposals
The system SHALL combine independent edits and preserve valid approvals while holding the whole proposal for unresolved conflicts.

#### Scenario: One disputed date in a batch
- **WHEN** a later publication changes one proposed date to a different value
- **THEN** the reviewer sees original, current and proposed values, unaffected approvals remain valid and no partial batch is published
