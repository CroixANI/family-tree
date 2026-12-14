# Decision boundaries and continuation guide

Discovery paused after Q148. The linked requirements are accepted product direction across releases. The MVP, technology stack and visual design remain undecided. Question numbers preserve the decision trail. Later decisions take precedence.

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

## Intentional limits

- No simultaneous document editing, live synchronization or traffic experiments. A small family can wait for review and publication.
- No disputed relationship states, inferred deaths or automatic grants of authority through kinship.
- No guarantee of erasing copies already taken by others. No end-to-end encryption requirement for the initial release. Trusted infrastructure operators may have technical access.
- No surveillance of family reading habits. No required cloud AI, mandatory paid domain, Kubernetes deployment or broad provider matrix.
- Defer disconnected groups (Q40), merging people or trees (Q41), shared photo tagging (Q72), guest access, nested branch stewardship (Q62), full offline operation, burial maps, advanced branding and automated purge administration. Keep duplicate detection and review.
- Application licensing, demo photo rights and the cost of each cloud configuration still need review.

## Continue discovery here

1. Resume with backups, recovery and succession. Distinguish application administrators from owners of hosting, identity, billing, domains and backup storage. Test loss of the only owner. Existing transfer mechanisms are preferred. A GitHub personal successor cannot inherit a private family repository through that feature. Google's inactivity mechanism shares selected data. Neither alone transfers the entire deployment.
2. Define GEDCOM compatibility, handling of unsupported fields and media, and round-trip tests. Specify AI skill permissions and privacy boundaries.
3. Agree on MVP scope and later releases. Keep a separate register of deliberately unsupported scenarios with reasons. Revisit the history questions in [operations](operations.md) before choosing storage.
4. Run small OpenSpec research changes for storage, identity and MFA, hosting, media, publication, portability and timed installation. Compare total cost, user steps, licenses, recovery and exit paths. Record decisions before choosing a stack.
5. Complete a separate UX and visual design phase before UI implementation. Validate with the founder's private tree, then refine installation before a public 1.0 release.

The prior list-view demo is a reference for interactions and a possible Royal Family fixture. Its Eleventy build embeds tree data in HTML and emits image files. Do not publish private records through that pipeline.

References: [GitHub successors](https://docs.github.com/en/repositories/creating-and-managing-repositories/access-to-repositories#about-successors), [Google Inactive Account Manager](https://support.google.com/accounts/answer/3036546).
