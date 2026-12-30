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
