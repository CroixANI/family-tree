# First family release

The [personal version](personal-version.md) comes first. The scope below remains the full family target.

## Scope (Q236–259)

Start with the founder's family using the UI and agents. Support independent deployment from the outset. This is a target, not a feature availability list.

| Decisions | Included |
| --- | --- |
| Q236–241 | Documented manual Docker Compose with local accounts and one cloud path with Google. Secure bootstrap, administrator MFA and recovery codes, invitations, session revocation, peer administrators, editors, readers, account linking, blocks, audit and batch review. Markdown, CLI and [Editor Skill](agents.md). |
| Q242–245 | Full [records](records.md) model. Visual and Markdown biography editing with restricted formatting, mentions and counters. Optimized mobile and desktop photo uploads, cropping, ordering, captions, full-screen viewing and permitted downloads. Shared graves, GPS, illustrated routes, external maps, directory and PDF guides. |
| Q246–249 | [List, graph and directory](experience.md), responsive navigation, instant name search including е/ё, filters and sorting. Named kinship, paths, common ancestors and alternatives between any two people. Full [privacy and review rules](access.md). |
| Q250–255 | [Recovery](recovery.md) including wizard, kit and handover checklist. [Markdown and GEDCOM](exchange.md). Card history, comparisons, reviewed undo, full conflict rules and documented CLI purge with impact, approvals, cleanup, register and verification. |
| Q256–259 | In-app notifications and optional email with no private details. Manual invitation links when mail is unavailable. Cover proposals, privacy expansion, publication and backup failures, sensitive administration and updates. English, Russian, Polish and Ukrainian UI, dates, ages, kinship, messages and PDF guides. Installable responsive PWA, themes, no persistent offline family cache. Pinned versions, release notes, checks, pre-migration backup, migration, CLI update and compatible rollback. |
| Q263–267 | Isolated public read-only Royal Family demo with cleared materials. Synthetic cases and generated large trees for testing. Static project site on GitHub Pages with features, privacy, demo and docs. Four languages for site, user, setup, recovery and handover guides. Reuse user docs for searchable bundled help, hints and remedies. English technical, administrator, CLI, API and project docs. |
| Q271.1–278, Q287–288, Q291–299 | External links, fact sources, place names and coordinates, server drafts and account lifecycle. |

## Readiness (Q260–262, Q268)

Ship incrementally. The proposed 0.x sequence is provisional. Use synthetic or cleared fixtures until all first-use checks pass.

1. Before real records, verify authentication, MFA, authorization, file protection, privacy, automated encrypted independent backups, clean-host recovery, lossless export, migrations, updates, permanent purge and automated security tests. Resolve critical defects.
2. Start privately, invite two to five trusted relatives, collect direct feedback and then expand family use.
3. Complete MVP scope and critical tests, exercise both deployments and migration between them, prove recovery from server loss and a data-preserving update. Require at least 30 days of family use, feedback from several relatives, documentation, a demo and no known critical defects.
4. Test unaided installation by another operator before 1.0. Refine the 5–10 minute installation target with prerequisites ready.
