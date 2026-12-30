## ADDED Requirements

### Requirement: Independent operation
The system SHALL support self-hosted operation without a purchased domain or upstream maintainer services.

#### Scenario: Maintainer services disappear
- **WHEN** an installed local instance loses access to all external providers
- **THEN** authorized local users can still sign in, review and publish family records

### Requirement: Portable family data
The system SHALL support lossless Markdown package exchange for family content, GEDCOM exchange with limitation reports and full migration between cloud and local deployments.

#### Scenario: Recovery on a different host
- **WHEN** an administrator restores a complete backup to a clean local installation and configures new credentials
- **THEN** authorized users can access preserved relationships, photos, burial records, permitted history and portable settings without old sessions being valid

### Requirement: Independent recovery
The system SHALL verify backups, support isolated recovery drills and allow a successor with a kit and backup to rebuild without the original host.

#### Scenario: Missing purge register
- **WHEN** a successor restores an old backup without a current purge register
- **THEN** the tree stays closed pending explicit review of records and access, with new administrator credentials and MFA

#### Scenario: Unsafe replacement
- **WHEN** a live tree cannot be backed up and verified before replacement
- **THEN** replacement stops and the live tree remains intact

### Requirement: Profile-aware exchange
The system SHALL apply the chosen export profile across all included files and report GEDCOM losses for 5.5.1 and 7.x.

#### Scenario: Family export with default link settings
- **WHEN** an administrator exports family data with a hidden portrait and an external source URL
- **THEN** neither the portrait nor that URL is included

#### Scenario: Supported GEDCOM round trip
- **WHEN** a supported fixture with photos is exported and reimported into an empty tree for each supported version
- **THEN** representable facts and media associations survive and unsupported transformations appear in the report

### Requirement: Durable purge decisions
The system SHALL update a separate sequential purge register at every configured destination on each permanent deletion.

#### Scenario: Destination unavailable
- **WHEN** a register update fails
- **THEN** hide the data immediately and retry automatically until all destinations confirm
- **AND** exclude a lost destination only after fresh administrator MFA, explicit risk acceptance and an audited declaration retaining its details and warning about surviving copies

#### Scenario: Recover after total loss
- **WHEN** a successor compares register versions
- **THEN** verify integrity and lineage, apply the latest confirmed version and require review of gaps, conflicts or uncertain freshness before reopening
- **AND** always require administrator confirmation of a check for unfinished deletions and individual approval before enabling each restored account

#### Scenario: Old copy contains deleted work
- **WHEN** the register records account deletion, manual draft deletion or automatic expiry after warning
- **THEN** exclude deleted accounts, affected drafts and exclusive attachments while preserving genealogy, attribution and submitted proposals

### Requirement: Publication recovery
The system SHALL reconcile unique publication IDs with the actual published revision after interruption.

#### Scenario: Switch succeeded before status recording failed
- **WHEN** recovery confirms the publication already took effect
- **THEN** finish status recording without duplicate publication or notifications

#### Scenario: Uncertain switch
- **WHEN** the published revision cannot be determined
- **THEN** pause publication and alert an administrator

#### Scenario: Full restore includes an approved candidate
- **WHEN** the candidate was never published
- **THEN** reopen on the last published revision and automatically resume queued work after recovery and fresh permission, approval and backup checks

### Requirement: Intentional content rollback
The system SHALL preserve current access policy, privacy choices and unfinished work during intentional content rollback.

#### Scenario: Cards disappear or return
- **WHEN** rollback removes linked cards
- **THEN** retain current accounts, roles, blocks and security settings but suspend affected non-administrators pending review
- **AND** unlink affected active administrators without revoking access, notify all administrators and audit the exception
- **AND** apply the strictest available restrictions to returning people without current records pending review

#### Scenario: Work continued after the rollback point
- **WHEN** an administrator rolls back published content
- **THEN** preserve current drafts, warn authors of conflicts and allow permitted download or deletion even for missing cards
- **AND** retain proposals, comments and attribution, pause review and surface conflicts after revalidation for administrator resumption, return or rejection
- **AND** pause queued publications until explicit administrator resumption or rejection, including bulk decisions
