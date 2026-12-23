# Keeping a family tree recoverable

## Publication and storage (Q149–152, Q158, Q161–164, Q172–173)

The installation enables local backups with limits and rotation. Recommend independent storage. Explain the difference between another directory, another store in the same account and a destination the family can reach after losing the host and account. Report local-only protection as limited. The MVP supports local storage and one external destination. Later, each destination can have its own schedule, limits, retention and publication requirement (Q163, Q250).

After approval, queue publication in the background. Readers keep the last complete revision until the candidate passes validation and its backup passes integrity checks at every required destination. Show review, approval, pending publication, pause, renewed review and publication states. A required failure pauses publication while editing continues. Warn administrators persistently with last success, cause and remedy, email when configured and tell editors about the delay. Retry automatically. On recovery recheck data, permissions and approvals, resume eligible proposals, return conflicts for review and summarize outcomes. Back up changed unpublished work hourly. Report gaps during outages.

Estimate a full copy's size, actual bytes used, free space when available, expected capacity and upcoming limits. Support count, age and tiered rotation with configurable space and count limits. Default to the last five publications, seven daily, four weekly, twelve monthly and three annual points. One point may cover several periods. Skip unchanged scheduled copies. Preserve dependencies and **never rotate away the last verified copy**. If safe rotation cannot make room, report failure.

Default to retaining current content, text history, authorship, approvals and comments indefinitely, replaced photos for 90 days and minimal decision metadata for rejected work. Purge rules take precedence. Avoid storing unchanged photos repeatedly. Restore any retained point in one operation and offer a standalone full download. Research the storage mechanism separately.

## Keys and succession (Q153–157, Q165–167, Q174–175)

Encrypt by default. Allow opting out after warning. With encryption enabled require downloading a recovery kit during setup. Include the key in text and QR form, identifier, creation date, storage locations and instructions for independent decryption and rebuilding. Use a documented open format. Support testing and fresh MFA for repeat downloads. Warn about storing keys beside copies. The owner shares the printable or password-manager kit manually with trusted people who could use it immediately. Defer individual keys and secret sharing.

After fresh MFA, rotate the key, require downloading the new kit and re-encrypt all accessible copies. Verify replacements before retiring old copies. Report unreachable destinations and limits on recalled copies. On administrator removal recommend rotation, reviewing external access and redistributing the kit.

Administrators are peers. Protect the last administrator from removal or demotion. Recommend a second administrator. Track handover of the kit, independent backup access, hosting, identity, billing and domain control separately. Later offer configurable annual reminders and checks for missing redundancy, failed backups, stale drills and unconfirmed kit handover. Never infer authority from inactivity or death.

If every administrator loses access, support audited CLI recovery with proof of infrastructure control, mandatory MFA and administrator notification. Test total host loss separately. A successor with the kit and backup can use the setup wizard, guided CLI and documentation to rebuild on a clean installation, establish new credentials, review access, configure backups and reopen the tree.

## Restoration (Q158–160, Q168–171)

Verify each copy automatically. Offer a manual trial restore isolated from live data and show the last result and date. Before replacing live data show affected records, photos and accounts and require a verified safety copy. A clean target needs no safety copy.

Restore portable policies, limits, presentation and notification preferences. Reconfigure external connections, credentials and MFA. Invalidate sessions and invitations. Preserve authorship, accounts, roles and links subject to administrator review before reopening. Require new sign-in.

Apply the current purge register before reopening or showing old records. If unavailable, restore privately pending explicit administrator review. Warn and require confirmation before inspecting such a copy. Require fresh MFA and audit read-only inspection and manual extraction. Defer automatic selective restore. Research how to establish register freshness after total loss and reconcile permanent purge with inaccessible backups.
