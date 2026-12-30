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

### Requirement: Performance regression review
The project SHALL retain P95 history and automatically evaluate absolute targets and significant regressions independently.

#### Scenario: Regression within the target
- **WHEN** P95 increases by more than 20% since the previous stable release or more than 30% cumulatively over five stable releases
- **AND** the corresponding increase exceeds 1 second for cold start, 200 ms for initial opening or 50 ms for navigation
- **THEN** flag a significant regression even if the absolute target is met

#### Scenario: Release decision
- **WHEN** a target is missed or a significant regression is flagged
- **THEN** warn, analyze the cause, document the deviation and require explicit project owner approval before release

### Requirement: Reproducible performance evaluation
Automated measurements SHALL use emulation and one repeatable, realistically populated synthetic tree of 500 people with complex relationships, varied records, media, burials and privacy rules.

#### Scenario: Performance schedule
- **WHEN** evaluating a pull request
- **THEN** run lightweight performance checks
- **AND** reserve full controlled measurements for weekly main checks and stable release preparation

### Requirement: Browser compatibility
The application SHALL support the two latest major releases of Chrome, Edge, Firefox and Safari including Chrome on Android and Safari on iOS.

#### Scenario: Older browser lacks graph support
- **WHEN** security requirements can be met but interactive graph capabilities are missing
- **THEN** disable the graph and offer the list and compatible person views

#### Scenario: Required security capability is unavailable
- **WHEN** a browser cannot enforce required protections
- **THEN** deny access to family data and explain the limitation

### Requirement: E2E schedule
Automated browser E2E tests SHALL run only in Chromium during nightly and release runs.

#### Scenario: Ordinary CI checks
- **WHEN** a pull request or weekly performance schedule triggers checks
- **THEN** skip the E2E suite

#### Scenario: Stable release preparation
- **WHEN** preparing a stable release
- **THEN** run Chromium E2E, check other supported browsers manually and test on a real midrange smartphone

### Requirement: Nightly frequency
The project SHALL run nightly E2E after main changes and weekly during inactivity, returning to daily runs while regression, flaky test or infrastructure issues are open.

#### Scenario: An unresolved issue on unchanged main
- **WHEN** main is unchanged but a flaky test issue remains open
- **THEN** run the nightly suite every night independently of the weekly performance schedule

### Requirement: E2E failure classification
CI SHALL retry individual failed tests up to twice within the current run and track confirmed regressions separately from flaky tests and infrastructure failures.

#### Scenario: Regression and recovery
- **WHEN** a test still fails after retries
- **THEN** create or update one GitHub issue with the error, results and run link, block release and allow ongoing PR work
- **AND** automatically close that issue and remove its block on the first successful nightly or release run where the affected test passes on its first attempt

#### Scenario: Repeated recovery on retry
- **WHEN** a test passes only on retry in three runs within 30 days or two consecutive runs
- **THEN** open or reopen a nonblocking flaky test issue and automatically close it after five consecutive first-attempt passes

#### Scenario: CI infrastructure prevents verification
- **WHEN** the environment prevents test execution
- **THEN** retry the run up to twice, file a separate infrastructure issue if failure persists and exclude infrastructure failures from flaky test statistics
- **AND** require a successful release run before shipping

### Requirement: E2E evidence
CI SHALL use synthetic data and exclude secrets, tokens and sensitive information from artifacts.

#### Scenario: Test diagnostics
- **WHEN** a test fails
- **THEN** collect logs, screenshots, HTML report, browser trace, console errors and failed request details
- **AND** retain diagnostics for 7 days after retry recovery, 30 days for confirmed errors and 90 days for failed release runs, preserving issue summaries and history after expiry

#### Scenario: Successful run
- **WHEN** a nightly or release run succeeds
- **THEN** record test count, duration, retries, browser version and commit ID
- **AND** include the full successful HTML report in release materials only for release runs

### Requirement: E2E schedule monitoring
A separate GitHub Actions check SHALL run hourly against the expected nightly schedule including inactivity and open issue rules.

#### Scenario: Missed nightly slot
- **WHEN** three hours have passed since a required run was scheduled without a queued or started run
- **THEN** file an issue, recheck for duplicates and trigger at most one replacement nightly run for that slot
- **AND** apply ordinary infrastructure retries if the replacement encounters an infrastructure failure

#### Scenario: Long queue
- **WHEN** a run has waited six hours in the queue
- **THEN** file an infrastructure issue and notify the owner without cancelling or duplicating the run

#### Scenario: Infrastructure recovers
- **WHEN** two successive runs succeed without infrastructure failure
- **THEN** close the infrastructure issue automatically
- **AND** an open infrastructure issue alone does not prevent shipping after a successful release run

### Requirement: Bounded E2E execution
CI SHALL centrally configure individual timeouts of 30 seconds for ordinary operations, two minutes for complex journeys and five minutes for recovery, migration and bulk operations.

#### Scenario: Total execution limit reached
- **WHEN** execution reaches the configured run limit, initially 30 minutes
- **THEN** terminate the run, preserve available diagnostics and classify the cause under the regression, instability and infrastructure rules
