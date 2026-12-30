## ADDED Requirements

### Requirement: Comparable deployment costs
The evaluation SHALL compare regular cloud costs against a USD 10 monthly target for 10 GB of primary data and 20 GB of monthly outbound user traffic.

#### Scenario: Compare a promotional offer with a fixed tariff
- **WHEN** a candidate has a temporary credit
- **THEN** use recurring post-promotion rates for the target, including compute, storage and independent backups, with optional domains separate
- **AND** show one-, three- and five-year totals distinguishing standard prices, ongoing free allowances and temporary incentives

#### Scenario: Storage, traffic and activity vary
- **WHEN** a cloud configuration is evaluated
- **THEN** cover 5, 10, 25 and 50 GB of primary data and 5, 20 and 100 GB of monthly user egress
- **AND** account separately for retained deduplicated backups and traffic for backup, initial transfer and recovery
- **AND** compare ordinary and visitor-free months with background work preserved and treat idle savings as a preference

### Requirement: Spending safeguards
The project SHALL favor fixed rates and provider spending caps, document overage risks and provide resource limits and administrator warnings.

#### Scenario: Resource usage approaches a configured limit
- **WHEN** unusual activity risks exhausting a resource allowance
- **THEN** warn administrators and enforce configured resource limits

### Requirement: Responsiveness targets
The evaluation SHALL measure P95 separately for each operation in reproducible synthetic tests without family installation telemetry.

#### Scenario: Cold start
- **WHEN** the first visitor opens the application after idle shutdown
- **THEN** cold start P95 is at most 10 seconds

#### Scenario: Running server
- **WHEN** a midrange phone on stable 4G opens a synthetic tree of 500 people with photos and relationships
- **THEN** P95 time to browse, search and open cards is at most 2 seconds excluding manual credential entry
- **AND** photos and secondary elements may continue loading

#### Scenario: Navigate an open tree
- **WHEN** a user switches views, opens cards or navigates back
- **THEN** transition P95 is at most 300 milliseconds with immediate feedback for longer server operations
