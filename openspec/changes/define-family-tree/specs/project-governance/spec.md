## ADDED Requirements

### Requirement: Distribution rights
The project SHALL use MIT for project-owned materials and preserve third-party terms and attribution.

#### Scenario: Mixed demo materials
- **WHEN** a release includes original documentation and an adapted CC BY-SA image
- **THEN** the documentation carries MIT terms and the image retains its applicable terms with source, author, license and modifications recorded

### Requirement: Dependency review
CI SHALL check direct and transitive dependency licenses and block unknown or unapproved terms pending review.

#### Scenario: A transitive dependency changes license
- **WHEN** an update introduces terms outside the approved policy
- **THEN** block acceptance until resolved and document any approved exception

#### Scenario: Release inventory
- **WHEN** a release is assembled
- **THEN** automatically generate a list of components, versions, licenses and required copyright notices

### Requirement: Trusted contributions and private reporting
The public repository SHALL limit issue and pull request creation to trusted collaborators and use GitHub Private Vulnerability Reporting as its sole external reporting channel.

#### Scenario: External vulnerability report
- **WHEN** a reader without collaborator access discovers a vulnerability
- **THEN** SECURITY.md directs them to confidential reporting without opening a public issue or pull request

#### Scenario: Trusted contribution
- **WHEN** a collaborator submits original work
- **THEN** CONTRIBUTING.md specifies MIT by default without a mandatory DCO sign-off or CLA

### Requirement: Security disclosure
The project SHALL avoid publishing response or remediation deadlines and disclose released security fixes through release notes and GitHub Security Advisories.

#### Scenario: A fix ships
- **WHEN** a security fix is released
- **THEN** mention it in the release notes and publish an advisory with impact, affected versions, recommended update and available mitigations

### Requirement: Signed advisory publication
The project SHALL automatically verify the source and publish a signed list weekly and on every advisory publication, change or withdrawal regardless of severity.

#### Scenario: Weekly check finds no changes
- **WHEN** the source is successfully checked and the list is unchanged
- **THEN** publish a newly signed list with the new verification date

#### Scenario: Source unavailable
- **WHEN** a scheduled or event-triggered source check fails
- **THEN** preserve the previous signed file and date, retry automatically and notify the maintainer

### Requirement: Optional advisory checks
The application SHALL support manual checks, opt-in background checks and offline signed file import with local version matching.

#### Scenario: Administrator enables checks during setup
- **WHEN** setup explains the benefits and external requests and an administrator enables the initially disabled feature
- **THEN** check daily by default even without visits and allow administrators to change the interval
- **AND** send no family data, instance identifier or installed version when fetching the common list

#### Scenario: Disconnected installation
- **WHEN** an administrator imports the downloadable list through the UI or CLI
- **THEN** verify its signature before import and compare the installed version locally
- **AND** always show the verification date and warn without blocking after a configurable threshold of 30 days by default

#### Scenario: Installed version is affected
- **WHEN** the list identifies a vulnerability affecting the installed version
- **THEN** notify all administrators in the application and by email when configured
- **AND** keep a nonblocking administrator warning visible until resolution with severity, affected version, recommended action and available fix

### Requirement: Advisory release verification
The application SHALL order releases by signed increasing number within a generation and use the verification date for freshness.

#### Scenario: Signature verification fails
- **WHEN** a list fails signature verification
- **THEN** reject it, retain the previous verified list, immediately notify administrators and audit the incident
- **AND** keep the warning until successful verification and shorten the retry interval when automatic checks are enabled

#### Scenario: Signed release is stale or conflicting
- **WHEN** a signed list has a lower number or different content under the same number in the current generation
- **THEN** reject it, retain the verified list, notify administrators, audit the incident and continue checking subsequent releases

### Requirement: Advisory signing key transitions
The application SHALL support planned rotation and require approval by two of three independent offline recovery keys for emergency revocation, emergency replacement and recovery key membership changes.

#### Scenario: Planned rotation on a disconnected installation
- **WHEN** an administrator imports an advance rotation notice verified with the current key
- **THEN** automatically accept the replacement and support both signing keys during the transition as for online delivery

#### Scenario: One recovery key is lost
- **WHEN** the two remaining recovery keys approve replacing the lost key
- **THEN** accept the new recovery set and reject changes authorized by only one key

#### Scenario: Confirmed compromise after a falsely inflated release number
- **WHEN** two recovery keys authorize emergency revocation and replacement
- **THEN** mark cached information and retained warnings untrusted, notify administrators and request a trusted list without blocking application use
- **AND** accept independently numbered releases in the new generation and reject every previous generation

### Requirement: Local recovery after quorum loss
The project SHALL support replacement trust sets through an application update or a manual change scoped to one instance.

#### Scenario: An administrator recovers a disconnected instance
- **WHEN** the project has lost quorum and an administrator chooses manual replacement
- **THEN** require independent origin verification, fresh MFA and explicit risk confirmation before changing local trust
- **AND** audit the replacement and notify all instance administrators
