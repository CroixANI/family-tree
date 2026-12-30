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

### Requirement: Selective resubmission after rollback
The system SHALL let authors create editable drafts from selected rolled-back contributions subject to current permissions, privacy, conflicts, permanent deletions and ordinary review.

#### Scenario: A selected photo depends on another author's card
- **WHEN** an author selects cards, fields, photos or relationships for resubmission
- **THEN** identify necessary dependencies and ask before including them
- **AND** include another author's work only for accessible required dependencies, preserving original credit separately from the initiator

#### Scenario: A likely match has a different ID
- **WHEN** the author compares permitted records and explicitly confirms attaching materials to the existing card
- **THEN** highlight the reassignment separately for administrator review without merging people

### Requirement: Linked restoration proposals
The system SHALL link proposals sharing a historical card at submission and preserve independent review.

#### Scenario: Another author proposed the same restoration
- **WHEN** the second author submits
- **THEN** alert them and show only the permitted author name, status and shared dependencies without unpublished values, photos, comments or unrelated work

#### Scenario: One proposal publishes
- **WHEN** a linked proposal restores the shared card
- **THEN** remove identical restored changes from the remaining proposal, retain credit and other changes and apply ordinary conflict rules to differences

#### Scenario: One proposal is rejected
- **WHEN** an administrator rejects one linked proposal
- **THEN** keep the other under review, revalidate shared dependencies and flag the rejection to the administrator
- **AND** require separate review of any shared dependency affected by the reason for rejection
