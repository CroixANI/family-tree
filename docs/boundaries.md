# Decision boundaries and continuation guide

Decisions through Q448 define the [mission](philosophy.md), [MVP](mvp.md) and [deliberate limits](limits.md). Later decisions take precedence. Architecture and visual design remain open.

## What changed and why

| Earlier idea | Current decision |
| --- | --- |
| Q1–10, Q8 as a general archive | Focus on genealogy, photos, biographies and graves. No general document, video or audio library. |
| Q11–14, Q20–25, Q120 A, Q126–130, Q133 | Q138–142 reopen storage. GitHub hosts development. Family content may live in a database or managed platform. Git, real PRs, repository templates, direct commits, GitHub Apps and organization ownership are conditional options. |
| Q2, Q17, Q34–35 | Q139 requires lossless exchange in our Markdown package. Families can use a visual editor. The live store can differ. GEDCOM is an interoperability format. |
| Q9, Q18 | Q137 removes the free-cloud constraint. Low traffic and long idle periods still matter. |
| Q16 | Design initially for 50–500 people, 5–30 users, 2–5 editors and 1–5 concurrent visitors. No artificial family-size cap. Large-scale optimization waits for demand. |
| Q46 | Q50.3 requires an existing person for ordinary invitations. Initial setup is the exception. |
| Q63–71 | No cause-of-death field. Store optimized photos by default. Keep approved GPS only for burial images. |
| Q104, Q118 | No self-registration. Deployment owner claims the first account securely. Administrator MFA is mandatory. |
| Q123, Q132, Q134 | Target 5–10 minutes with prerequisites ready. Separate software deployment from content publication. No canary traffic split. |
| Q381–382 | Q384 replaces source-sharing and documentation share-alike requirements with MIT for project-owned materials. Q383 still applies to third-party demo assets. |
| Q406, Q408 | Q409 replaces single-key emergency authority with approval by two of three independent recovery keys. Q410 provides a local fallback after loss of quorum. |
| Q442 | Q448 replaces daily CI monitoring with hourly checks to detect late and queued runs promptly. |

## Intentional limits

- No simultaneous document editing, live synchronization or traffic experiments. A small family can wait for review and publication.
- No disputed relationship states, inferred deaths or automatic grants of authority through kinship.
- No guarantee of erasing copies already taken by others. No end-to-end encryption requirement for the initial release. Trusted infrastructure operators may have technical access.
- No surveillance of family reading habits. No required cloud AI, mandatory paid domain, Kubernetes deployment or broad provider matrix.
- Defer disconnected groups (Q40), merging people or trees (Q41), shared photo tagging (Q72), guest access, nested branch stewardship (Q62), burial maps, advanced branding and automated purge administration. Keep duplicate detection and review.
- Verify rights for each demo asset and review the cost of each cloud configuration.

## Continue discovery here

1. Stop general grilling at Q448. Start with the [personal version](personal-version.md), including the deferred questions. Reserve Q449 for the next agreed decision.
2. See [recovery](recovery.md) and [access](access.md) for Q301–380. Distinguish full recovery from intentional content rollback.
3. Follow [project governance](governance.md) for Q381–410. Review demo rights and independent deployment costs.
4. Compare architecture and stack options on paper first. Plan targeted OpenSpec changes. Defer executable experiments until the pre-code review is complete.
5. Complete a separate UX and visual design phase before UI implementation. Validate with the founder's private tree, then refine installation before a public 1.0 release.

The prior list-view demo is a reference for interactions and a possible Royal Family fixture. Its Eleventy build embeds tree data in HTML and emits image files. Do not publish private records through that pipeline.

References: [GitHub successors](https://docs.github.com/en/repositories/creating-and-managing-repositories/access-to-repositories#about-successors), [Google Inactive Account Manager](https://support.google.com/accounts/answer/3036546).
