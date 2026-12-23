# Family data exchange

## Export profiles (Q176–179, Q189–193, Q275)

Administrators choose Family (default, family visibility rules), Historical (anonymize living and unknown-status people while preserving links) or Full (all family data with a warning). Apply rules to every included format, media, structured fields and mentions. Default external URLs including source URLs off except for Full. Preserve labels, categories and URLs for lossless full Markdown transfer. Backups preserve all links.

Keep export simple. Use at most two warning sentences about exposure and the limits of filtering free text and other people's photos. No content scan or mandatory review. Respect the profile in reports. Show a short loss summary and offer a detailed download listing affected records, fields and reasons.

Later offer manual, unencrypted, offline HTML export with navigation, search, biographies, photos and burial guides. Warn about confidentiality. The recipient controls distribution. Never host private exports through the product.

## GEDCOM (Q179–193)

Auto-detect 5.5.1 and 7.x and offer both for export, defaulting to 7.x. Research exact revisions and libraries. Test export, reimport and comparison of supported standard data for both versions. Use Markdown for lossless family exchange. Omit proprietary round-trip extensions.

- Move meaningful unsupported facts into biography text when allowed, including cause of death. Report transformations and omissions.
- Match photos by archive paths, apply normal media checks and report missing files and external URLs without fetching them. Default to exporting stored photos without recompression in a ZIP with relative paths. Offer a standalone file without photos and estimate size.
- Preview limit violations and offer a single action to increase configurable limits or explicitly proceed with listed losses. Keep valid records, omit invalid fields and links with a report. Block unreadable structure. Require the resulting tree to pass normal validation.
- Import into an empty tree or replace the entire tree after comparison, explicit confirmation and a verified safety backup. Include pending proposal counts. After success close those proposals and notify authors. Start fresh content history, keep the old history in the backup and audit replacement.
- Retain accounts and roles, clear person links and revoke invitations. Administrators retain management access. Other users await confirmed relinking. Defer merging.
