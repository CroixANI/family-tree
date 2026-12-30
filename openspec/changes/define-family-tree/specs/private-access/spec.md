## ADDED Requirements

### Requirement: Secure ownership
The system SHALL require proof of deployment control and MFA for the first administrator and mandatory MFA for every subsequent administrator.

#### Scenario: Unclaimed site
- **WHEN** a visitor signs in before the owner without the setup secret
- **THEN** the visitor cannot claim ownership or view family information

### Requirement: Explicit membership
The system SHALL require identity-bound invitations after setup and enforce permissions on every protected resource.

#### Scenario: A child receives an invitation
- **WHEN** the child of a curator accepts a reader invitation
- **THEN** the child cannot propose or approve edits regardless of kinship

#### Scenario: A photo link is forwarded
- **WHEN** a nonmember requests the exact URL of a private image
- **THEN** no photo or identifying preview is returned

### Requirement: Current privacy restrictions
The system SHALL enforce current individual and family restrictions across reads, searches, proposals and history.

#### Scenario: A subject hides a previously visible field
- **WHEN** an editor revisits their pending proposal after the subject hides the field
- **THEN** the editor can see the status but cannot read or edit restricted values

### Requirement: Scoped agent access
The system SHALL limit agent tokens to their issuing administrator and require human approval for publication.

#### Scenario: Administrator loses privileges
- **WHEN** a demoted administrator's Editor Skill attempts to submit a batch
- **THEN** the revoked token fails and the Skill does not fall back to an interactive CLI session

### Requirement: Private drafts
The application SHALL restrict unsubmitted draft content to its author.

#### Scenario: An editor becomes a reader
- **WHEN** the former editor opens their drafts
- **THEN** they can read permitted material and delete drafts but cannot edit or submit them

### Requirement: Draft access after recovery
The application SHALL enforce author-only access to unsubmitted content throughout backup inspection, extraction and restoration.

#### Scenario: Administrator inspects a backup
- **WHEN** an administrator inspects or extracts another author's draft through the application
- **THEN** the content remains hidden and users are warned that decrypted copies are readable outside the application

#### Scenario: Author replaces a surviving account
- **WHEN** a new account is linked to the same person
- **THEN** draft access requires separate identity verification and an audited transfer with fresh administrator MFA without exposing content to the administrator

### Requirement: Administrative history
The system SHALL grant new administrators access to retained administrative history subject to current privacy, retention and permanent deletion rules.

#### Scenario: Review before handover
- **WHEN** a newly appointed administrator inspects events predating their appointment
- **THEN** include retained decisions, reasons and rollback corrections without exposing private drafts

### Requirement: Audit retention changes
The system SHALL retain critical events indefinitely subject to permanent deletions and default to one configurable year for noncritical events.

#### Scenario: Shortening noncritical retention
- **WHEN** an administrator proposes reducing the retention period
- **THEN** preview the affected count, require fresh MFA and explicit confirmation, notify all administrators and defer the reduction for seven days
- **AND** retain policy changes as critical events alongside authority changes, privacy changes, permanent deletions, restores and rollbacks

#### Scenario: Another administrator cancels
- **WHEN** any active administrator cancels during the seven-day window
- **THEN** require a reason, keep the previous policy, audit the cancellation and notify the other administrators

#### Scenario: Initiator loses administrator privileges
- **WHEN** the administrator who requested a retention reduction loses that role before it takes effect
- **THEN** automatically cancel the reduction, audit the reason and notify all current administrators
