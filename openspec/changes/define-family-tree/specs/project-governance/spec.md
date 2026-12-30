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
