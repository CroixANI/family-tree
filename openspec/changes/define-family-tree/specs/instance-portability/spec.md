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
