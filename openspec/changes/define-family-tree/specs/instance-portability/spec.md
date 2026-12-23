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
