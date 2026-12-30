# Family Tree

**Every instance belongs to its family.**

A private, portable family tree for ordinary families. A relative should be able to add a photograph from a phone, find a grave from a saved guide, or trace a connection to a grandparent. The family should still be able to read and recover its records decades later, even if this project disappears.

**Stage: [planning the first personal version](docs/personal-version.md).** This repository contains decisions and a proposed specification. There is no deployable application yet. Never put real family data in this public project.

## Read the decisions

- [MVP scope and readiness](docs/mvp.md) summarizes discovery through Q300.
- [Limits and later work](docs/limits.md) distinguishes exclusions from deferred capabilities.
- [Recovery](docs/recovery.md), [exchange](docs/exchange.md) and [agent access](docs/agents.md) cover operational decisions through Q380.
- [Project governance](docs/governance.md) covers licensing, contribution policy, private reporting and security advisories (Q381–410).
- [Deployment evaluation](docs/evaluation.md) defines cloud costs, performance targets, browser checks and E2E reporting (Q411–448).

- [Project philosophy](docs/philosophy.md) explains how we choose features and defaults.
- [Project plan](docs/project-plan.md) tracks the eleven stages through v1.0.
- [Family records](docs/records.md) covers people, relationships, photographs and burials.
- [Family access](docs/access.md) covers invitations, review, delegation and privacy.
- [Using the tree](docs/experience.md) covers mobile navigation and the separate design phase.
- [Operating an instance](docs/operations.md) covers installation, versioning, exports and recovery.
- [Decision boundaries](docs/boundaries.md) records superseded ideas, deliberate limits and unfinished work.
- [OpenSpec proposal](openspec/changes/define-family-tree/proposal.md) connects these decisions to scenarios and remaining discovery tasks.

## Working on the specification

Use Node.js 24 and npm for the documentation tooling. This choice does not determine the application stack.

```sh
npm ci
npm run check
npx openspec status --change define-family-tree
```

Use [OpenSpec](https://github.com/Fission-AI/OpenSpec) for product changes. Keep proposed behavior in changes until it is delivered and verified. Keep product decisions in English. Use fictional or rights-cleared examples only.
