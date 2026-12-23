## ADDED Requirements

### Requirement: Stable family graph
The system SHALL keep one stable identity per person across names, views and multiple paths of descent.

#### Scenario: Shared descendant
- **WHEN** a descendant appearing in two branches changes their surname
- **THEN** both paths show the updated name and previous person links still work

### Requirement: Mobile exploration
The system SHALL provide a collapsible list, graph and searchable directory with linked personal cards.

#### Scenario: Returning from a card
- **WHEN** a reader opens a person from a deeply expanded list and navigates back
- **THEN** the expanded branches and scroll position are preserved

### Requirement: Burial visits
The system SHALL support shared burial places and authorized printable directions with inline images.

#### Scenario: Offline visit
- **WHEN** a member exports a permitted burial guide before losing connectivity
- **THEN** the saved document includes known plot details, coordinates and ordered landmark photos without a network dependency

### Requirement: Linked evidence and places
The system SHALL support named external tree links, multiple optional sources per supported fact and searchable place aliases.

#### Scenario: A relative appears in another private tree
- **WHEN** an authorized visitor follows an approved tree link from a person card
- **THEN** the destination opens separately with its own access checks and the source application neither fetches a preview nor synchronizes records
