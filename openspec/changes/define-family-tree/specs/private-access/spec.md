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
