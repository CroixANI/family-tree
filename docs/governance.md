# Project governance

These decisions define the intended policy. Repository settings, legal files and CI enforcement still need verification before release.

## Licensing (Q381–387)

Q384 supersedes Q381 and Q382 to simplify reuse. Use MIT for project-owned code, documentation, OpenSpec specifications, translations and original demo materials. Commercial use and closed derivatives, including hosted modifications, are welcome. Keep the MIT notice. Family records remain private and outside the project license.

Q387 selects the collective notice `Copyright (c) 2026 Family Tree Contributors`.

Q383 remains in force. Accept public domain, CC0 and openly licensed third-party demo materials including CC BY and CC BY-SA. Preserve their original terms. Record each asset's source, author, license or public domain status and modifications. Verify rights before distribution.

Q385–386. Prefer permissive dependencies such as MIT, BSD, Apache-2.0 and ISC. Review additional obligations individually before adoption. CI must check direct and transitive dependencies, block unknown or unapproved licenses and track approved exceptions in writing. Generate a component inventory with versions, licenses and required copyright notices for every release.

## Participation and security (Q388–390)

Keep the repository public. Restrict issue and pull request creation to trusted collaborators. Document in CONTRIBUTING.md that contributions are offered under MIT unless explicitly agreed otherwise. Require contributors to respect third-party rights. No DCO sign-off or separate CLA is required.

Provide no general external intake for support, feature requests or routine bug reports. Enable GitHub Private Vulnerability Reporting and describe it in SECURITY.md as the sole external reporting channel for vulnerabilities. Keep reports confidential and avoid real family data in reproductions.

## Vulnerability disclosure and advisory checks (Q391–400)

Q391–392. Review private reports as availability permits. Publish no target or guaranteed response or remediation times in SECURITY.md. Once a fix ships, mention it in the release notes and publish a GitHub Security Advisory describing impact, affected versions, the recommended update and available mitigations.

Q393–396. Offer automatic checks during setup, explaining their benefits and external requests. Leave them off by default. Allow manual checks. When enabled, check daily in the background by default, even with no visitors. Administrators can adjust the interval. Retrieve the common advisory list and compare versions locally without sending family data, instance identifiers or the installed version.

For disconnected installations, provide a downloadable signed advisory file and verify its signature before import through either UI or CLI. Always display the date through which the information was verified. Show a nonblocking stale-data warning after 30 days by default, with an administrator-configurable threshold.

Q397–399. Automatically recheck the source and republish the signed list weekly even if unchanged. Also trigger publication whenever any advisory is published, changed or withdrawn, regardless of severity. If the source cannot be checked, keep the previous signed file and its original date, retry automatically and notify the maintainer.

Q400. When the installed version is affected, notify all administrators in the application and by email if configured. Keep email free of private details. Show administrators a persistent warning until the vulnerability is resolved, including severity, affected version, recommendations and any available fix. Keep the application operational.
