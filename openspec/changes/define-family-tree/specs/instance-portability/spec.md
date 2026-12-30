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

### Requirement: Whole-tree rollback approval
The system SHALL allow one active rollback request per tree and require a preview, fresh MFA and explicit confirmation. With multiple active administrators a second administrator SHALL approve, with no emergency bypass.

#### Scenario: Another publication during review
- **WHEN** a new revision is published while two administrators are reviewing a rollback
- **THEN** refresh the impact preview and require both administrators to confirm again without suspending ordinary publications

#### Scenario: Rejection or expiry
- **WHEN** any administrator rejects the request or the seven-day request period expires
- **THEN** close the request and require a new one for reconsideration
- **AND** record expiry in the audit log when the period elapses

#### Scenario: Administrator roster changes
- **WHEN** active administrator membership changes during review
- **THEN** cancel the request and audit the reason
- **AND** require a new request under the current roster

#### Scenario: One administrator remains
- **WHEN** the number of active administrators drops from multiple to one
- **THEN** notify current and directly affected former administrators and prohibit solo rollback for seven days before allowing sole confirmation

### Requirement: Rollback history and missing media
The system SHALL publish rollback as a new revision with the administrator, reason and source revision and preserve earlier history subject to current privacy and purge rules.

#### Scenario: Historical image expired from storage
- **WHEN** rolling revision 100 back to 90 with a historical photo unavailable in any accessible copy after retention expiry
- **THEN** list the missing photo before requiring explicit acceptance of partial rollback
- **AND** publish revision 101 with a missing-file placeholder and available metadata while retaining permitted comparisons with revisions 91–100
- **AND** never restore purged files or purged metadata

### Requirement: Rollback source protection
The system SHALL protect required photos, the selected recovery point and its dependencies from routine cleanup and rotation while a rollback request is active.

#### Scenario: Source material changes during review
- **WHEN** a required photo becomes unavailable after preview, including through permanent deletion
- **THEN** honor permanent deletion, update the preview and require renewed confirmation

#### Scenario: Temporary protection ends
- **WHEN** the request completes, expires, is cancelled or is rejected
- **THEN** release its temporary protections even if corrections remain available for reuse

### Requirement: Reconstruction and validation
The system SHALL support rollback to reliably reconstructible published revisions and enforce structural integrity, permanent deletions and current validation rules.

#### Scenario: No retained backup of the selected revision
- **WHEN** history reconstructs the revision reliably and the tree remains intact after applying the purge register
- **THEN** allow rollback preparation subject to validation and the missing-photo rules

#### Scenario: Structural damage
- **WHEN** history is structurally incomplete or applying the purge register breaks tree integrity
- **THEN** block whole-tree rollback, explain the failure and suggest the nearest eligible intact revisions

#### Scenario: A reviewer corrects a blocking error
- **WHEN** the second administrator revises a correction required by current validation
- **THEN** invalidate the initiator's confirmation and require renewed review and approval by the initiator
- **AND** include corrections in the preview and published history and exclude unrelated edits and warning-only fixes

### Requirement: Expired rollback corrections
The system SHALL expire requests seven days after creation regardless of edits or repeated reviews and retain corrections for 30 days after expiry.

#### Scenario: Reusing corrections after expiry
- **WHEN** an administrator chooses to reuse retained corrections within that period
- **THEN** require a new request for the same historical revision, recheck applicability, permissions and the purge register and obtain all approvals again

### Requirement: Rejected rollback requests
The system SHALL require a free-text reason for rejection, retain it in administrator-visible request history and retain corrections for 30 days after rejection.

#### Scenario: Corrections reused after rejection
- **WHEN** an administrator reuses retained corrections for the same revision within 30 days of rejection
- **THEN** show the prior reason and require a new request with all checks and approvals repeated

### Requirement: Rollback notifications
The system SHALL notify all active users after a successful rollback without disclosing personal details or confidential reasons.

#### Scenario: An author's published work was affected
- **WHEN** the author opens the impact details
- **THEN** show the effects on their own contributions subject to current privacy restrictions

### Requirement: Rollback withdrawal and cancellation
The system SHALL reserve voluntary withdrawal for the initiator and retain corrections for 30 days after withdrawal or automatic cancellation following administrator changes.

#### Scenario: Another administrator opposes a request
- **WHEN** an administrator other than the initiator wants to close the active request manually
- **THEN** require rejection with a reason and disallow withdrawal by that administrator

#### Scenario: Corrections reused after cancellation or withdrawal
- **WHEN** retained corrections are reused within 30 days
- **THEN** require a new request for the same revision with fresh checks and approvals
- **AND** highlight corrections by former administrators for mandatory separate review by current administrators

### Requirement: Audit retention during recovery
The system SHALL exclude expired noncritical events under the effective policy before reopening and preserve critical events subject to permanent deletion rules.

#### Scenario: A pending reduction would have elapsed during downtime
- **WHEN** a backup contains a pending reduction from one year to 90 days and recovery finishes after the original deadline
- **THEN** apply the one-year policy before reopening, retaining six-month-old noncritical events and excluding those older than one year
- **AND** notify all administrators again and restart seven full days for cancellation after recovery

### Requirement: Backup incident lifecycle
The system SHALL track each continuous backup outage per destination as one incident and retain its summary indefinitely while applying noncritical retention to individual attempts.

#### Scenario: The cause changes during an outage
- **WHEN** a network failure becomes an authorization failure without successful backup in between
- **THEN** keep one incident with start, duration, cause timeline, attempt count, impact and resolution

#### Scenario: Current protection resumes
- **WHEN** the first current backup succeeds and passes integrity checks
- **THEN** close the incident automatically and warn administrators separately about irrecoverable gaps

#### Scenario: No data changed during the outage
- **WHEN** an unscheduled check confirms availability, write and read access and an intact latest copy matching current data
- **THEN** close the incident without creating a duplicate

#### Scenario: Destination formally declared lost
- **WHEN** an administrator completes the loss procedure
- **THEN** close the incident as “Destination lost”, stop automatic contact and retain its history, loss reason, irrecoverable gaps and possible surviving copies
- **AND** keep warning about limited protection if no independent destination remains

### Requirement: Historical backup transfers
The system SHALL protect current data first and automatically transfer available missing recovery points subject to retention, capacity and permanent deletions.

#### Scenario: Historical transfers fail after current protection resumes
- **WHEN** the destination lacks space for some historical points but current backups pass at all required destinations
- **THEN** track incomplete transfers separately, notify administrators and retry automatically without reopening the incident or blocking publication

#### Scenario: Local capacity runs low during an outage
- **WHEN** local points awaiting transfer are still needed under external retention
- **THEN** temporarily protect them and warn administrators as capacity runs low
- **AND** if current backups need space, automatically reduce historical detail across periods, warn administrators and record irrecoverable gaps
- **AND** preserve the last verified copy, active rollback points and required dependencies even if the new backup must fail

### Requirement: Connecting a backup destination
The system SHALL enforce purge rules from the first transfer of family data and gate new publication requirements on verified current protection.

#### Scenario: Purge during initial transfer
- **WHEN** a purge starts while a destination is connecting and has received family data
- **THEN** immediately update its register, require its confirmation and exclude purged data from further transfer
- **AND** keep existing publication requirements until the current backup and register are verified there, then activate the new requirement and automatically transfer eligible history

#### Scenario: Cancelled connection cannot be cleaned up
- **WHEN** an administrator cancels setup and confirms cleanup but the destination is offline
- **THEN** stop backups, warn about residual data and show pending cleanup
- **AND** automatically retry removing only files created by this attempt and require purge participation until verified cleanup or formal loss

### Requirement: Destination retirement
The system SHALL offer archive mode or confirmed deletion when retiring an established destination.

#### Scenario: Unique historical points remain
- **WHEN** an administrator chooses deletion
- **THEN** show unique points and their count, warn about irreversible loss and require fresh MFA and confirmation
- **AND** transfer and verify unique points before deletion unless preservation is explicitly waived separately

#### Scenario: An administrator chooses archive mode
- **WHEN** a destination becomes an archive
- **THEN** stop new backups, retain recovery access and continue purge register updates
- **AND** default to monthly access and register checks and annual full integrity checks with independently configurable schedules and manual checks

### Requirement: Archive repair
The system SHALL respect permanent deletions and automatically repair damaged archive files only from verified identical copies.

#### Scenario: An identical source is available
- **WHEN** the archive can be repaired from a confirmed identical copy
- **THEN** repair automatically, verify integrity again, notify administrators and audit the repair

#### Scenario: Identity is uncertain
- **WHEN** a candidate replacement cannot be confirmed identical
- **THEN** require a manual decision before replacement

#### Scenario: Historical photos cannot be repaired
- **WHEN** an archive contains damaged photos with no surviving replacements
- **THEN** retain the original point, mark partial damage, list losses, record an incident and notify administrators
- **AND** require explicit acceptance after preview for partial recovery of an intact tree and block whole-tree recovery if structural data is damaged
