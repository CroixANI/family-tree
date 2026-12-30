# First personal version

General discovery pauses after Q448. The owner's priority is a working private installation for personal use, followed by the [full family release](mvp.md) and eventually public 1.0. No application stack, visual direction or detailed personal scope has been approved. The options below are planning proposals.

## Start with one task

Ask the founder what they want to accomplish in the first session and whether they already have a source to import. Discuss data shape using fictional examples. Avoid requesting real records.

Candidate acceptance walkthrough for manual entry: sign in as the owner, create a person and parents, add a sibling, inspect the relationships, correct a date, find the person by name, restart and verify the saved tree. Reject a self-ancestry cycle without a partial save. If importing an existing tree is the priority, replace the entry step with a small synthetic import and check the result against the source.

| Milestone | Evidence before moving on |
| --- | --- |
| First working increment | Run the agreed walkthrough with synthetic data from a clean installation. Check persistence and a failure path. |
| Personal use | Meet the [real-record readiness criteria](mvp.md#readiness-q260262-q268) for the agreed scope. Recover an independent encrypted backup on a clean host and verify a lossless export. Keep real records outside the public repository, CI and design tools. |
| Family use | Invite trusted relatives gradually, collect feedback and complete the full family scope and readiness checks. |
| Public 1.0 | Verify installation by another operator and complete the remaining release obligations in the [project plan](project-plan.md). |

Candidate deferrals from the first walkthrough include multi-user review, a second deployment path, advanced graph interactions, burial guides, the public demo and release automation. Preserve the underlying decisions. Before real records, check authentication, MFA, authorization, file protection, privacy, backups, recovery, export, migrations, updates, permanent purge and automated security tests. Resolve critical defects. Record any proposed change to these criteria explicitly against its decision ID with owner approval.

## Review before writing code

Work through the following topics in order. Resolve only questions that change the near-term plan. Record decisions and trade-offs in English. Use diagrams, mockups and written comparisons at this stage. Defer application code, executable experiments and tooling setup until the owner reviews the plan.

1. **Personal scope.** Agree on one workflow, deployment location, must-have data and exclusions. Write an acceptance checklist and identify the gap between a demonstration and private use.
2. **Application architecture.** Draw request and data flows for editing, reading and recovery. Identify trust boundaries, authoritative storage, media handling, authentication, backup and export. Compare a simple single deployment with alternatives only where needed. Account for the later cloud path, long idle periods and [cost scenarios](evaluation.md).
3. **Technology stack.** Shortlist viable combinations for UI, server, persistence, media, testing and distribution. Compare maintenance, portability, licenses, accessibility, AI tooling, cost and migration paths. Node 24 currently serves documentation tooling only. Record the recommendation, rejected alternatives and evidence still needed.
4. **Code architecture.** Map the first workflow through modules, dependency directions, validation, permissions, transactions, error handling and storage adapters. Specify where tests live and which boundaries tooling can enforce. Avoid introducing components solely for deferred features.
5. **UX and design.** Use the [design brief](experience.md#design-brief). Choose Claude Design if available and suitable or another agreed prototyping method. Compare visual directions for the same mobile and desktop workflow with fictional data. Review loading, empty, error and keyboard states, typography, contrast and touch targets. Agree on reusable components and a design handoff.
6. **AI-assisted development environment.** Plan pinned tools, reproducible clean checkout and worktree setup, dependency installation, local services, synthetic fixtures and isolated test data. Specify formatter, linters, strict compiler or type checks where supported, architecture rules, migration checks, unit and integration tests, dependency and license checks, secret detection and CI parity. Define fast commands for agents and a clean start/reset procedure safe for personal data. Keep E2E out of PR checks per Q430–448. Update agent instructions when commands actually exist.

Finish with a short decision record, an agreed design reference, a development setup checklist and one narrowly scoped OpenSpec proposal with acceptance scenarios. Review these with the owner before implementation. Split later work by usable outcomes.

## Parked questions

Revisit these when the corresponding work starts. They are open questions, not numbered decisions or prerequisites for the initial discussion.

- **First deployment.** Which machine will host the personal instance, how will the founder connect from a phone, and which independent backup destination can be tested? What recovery time and tolerated data loss are acceptable?
- **Data and migration.** Which existing format needs importing first? How should a trial import report unmatched people, missing photos and unsupported fields? How will export and restore equivalence be measured?
- **Design.** Which reading and editing tasks need to work one-handed? Which languages and accessible interactions must be demonstrated first?
- **CI follow-up.** When does a missed-run issue close? How should the monitor handle a queued run that never starts, overlapping scheduled and recovery runs, or a failed monitor? How can the CI identity file issues under the trusted-collaborator policy? How long should aggregate test history be kept?
- **Release preparation.** Which deployment options meet the agreed budget? What rights and notices accompany each demo asset? How will signing key custody and succession be rehearsed? Which family feedback would change the release priorities?
