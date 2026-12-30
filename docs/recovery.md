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

## Full restoration (Q158–160, Q168–171)

Verify each copy automatically. Offer a manual trial restore isolated from live data and show the last result and date. Before replacing live data show affected records, photos and accounts and require a verified safety copy. A clean target needs no safety copy.

Restore portable policies, limits, presentation and notification preferences. Reconfigure external connections, credentials and MFA. Invalidate sessions and invitations. Preserve authorship, accounts, roles and links subject to administrator review before reopening. Require new sign-in.

Apply the current purge register before reopening or showing old records. If unavailable, restore privately pending explicit administrator review. Warn and require confirmation before inspecting such a copy. Require fresh MFA and audit read-only inspection and manual extraction. Defer automatic selective restore.

## Permanent deletion across backups (Q303–311)

- Q303–304. Maintain a separate current purge register at every configured backup destination. Hide affected data immediately and update each register on every purge independently of backup schedules. Retry failures automatically. Keep deletion pending until every configured destination confirms the update.
- Q305. Ordinary configuration changes cannot waive a pending confirmation. To declare a destination lost, require fresh administrator MFA, explicit risk acceptance and an audit entry. Retain its details and warn that inaccessible copies may still contain deleted material. Continue pending purges with the remaining destinations.
- Q306–307. Number register versions sequentially, check integrity and lineage and use the latest confirmed version. Gaps, conflicts or uncertain freshness require administrator review before reopening. A valid sequence alone cannot prove that a later request survived. After total server loss always require explicit confirmation that an administrator checked for possible unfinished deletions, even with a valid register.
- Q308. After full restoration keep every restored account disabled until an administrator confirms it individually, including readers. Use recovery credentials for initial review.
- Q309–311. Register final account deletion with its drafts, preserving genealogy, historical attribution and submitted proposals. Also register individual draft deletions and automatic expiry after advance warning. Include attachments exclusive to deleted drafts. Apply these entries before exposing restored data. Never recreate deleted accounts or drafts from older copies.

## Interrupted publication (Q312–313)

Assign each publication a unique ID. After interruption check the actual published revision. If already switched, finish recording status without republishing or duplicating notifications. Pause and alert an administrator if the outcome is unclear.

After full restoration serve the last published revision once access reopens. Keep approved but unpublished candidates queued. Automatically resume after recovery and renewed checks of permissions, approval validity and required backups.

## Intentional content rollback (Q314–320)

This restores family content while retaining current access and work. Apply the purge register and require a verified safety copy before replacement.

- Q314 overrides Q313 for intentional rollback. Pause all pending publications until an administrator explicitly resumes or rejects them, individually or in bulk.
- Q315. Keep current privacy choices. For restored people absent from the current tree enforce the strictest available restrictions pending review.
- Q316 limits Q308 to full recovery. Preserve current accounts, roles, blocks and security settings. Suspend access when a linked card disappears pending administrator resolution.
- Q317–318 extend the exception for the sole administrator to every active administrator. Remove missing links, keep administrative access, notify all administrators and audit the exception.
- Q319. Preserve current personal drafts and warn authors of possible conflicts when source data changes. If a card disappears, allow the author to download or delete the draft subject to current access and privacy.
- Q320. Preserve current proposals, comments and authorship, including submissions after the rollback point. Pause review, revalidate against restored data and surface conflicts. Administrators may resume review, return work for revision or reject it.

## Whole-tree rollback approval and history (Q321–330)

Q321. Rolling revision 100 back to revision 90 publishes revision 101. Record the reason, administrator and source revision. Keep revisions 91–100 available for comparison subject to current privacy and permanent deletions.

Q322–323, Q325. Require a preview, fresh MFA and explicit confirmation. With multiple active administrators require a second administrator's approval even in emergencies. Ordinary publications continue during review. If the published revision changes, show the updated impact and require both administrators to confirm again.

Q324, Q328–329. Allow only one active request per tree. A rejection by any administrator closes it. Automatically close and audit requests that expire after seven days. After rejection or expiry, reconsideration requires a new request.

Q326–327. Cancel any pending request when the active administrator roster changes and audit why. A sole administrator may confirm alone, except for seven days after a transition from multiple active administrators to one. Notify current administrators and directly affected former administrators of that transition.

Q330. If retention has expired and no available copy contains a historical photo, list the missing file in the preview. Require explicit acceptance of partial rollback. Show a missing-file placeholder with available metadata. Never restore purged images or purged metadata.

## Preparing a rollback (Q331–340)

Q331–332. While a request is active, protect required photos from automatic cleanup and the selected recovery point and its dependencies from rotation. Warn administrators about resulting capacity shortages. Permanent deletion takes priority. If a photo becomes unavailable after preview, refresh the impact and require renewed confirmation. Release these temporary protections when the request completes, expires, is rejected or is cancelled.

Q333–335. A published revision can be reconstructed from history without a retained backup of that revision. Verify its integrity and apply the current purge register. If structural history is damaged or applying permanent deletions breaks tree integrity, block whole-tree rollback, explain the problem and suggest the nearest intact eligible revisions. Individual intact records can still go through ordinary review. Q330 covers missing photos separately.

Q336–338. Validate the candidate against current rules. Only allow corrections needed to resolve blocking validation errors in otherwise intact historical data. Leave warnings and unrelated edits for ordinary proposals. Show corrections in the rollback review and record them in published history. If the second administrator edits a correction, invalidate the initiator's confirmation and require the initiator to review and approve the revised candidate again.

Q339–340. The seven days run from request creation. Edits and repeated reviews never extend the deadline. After expiry retain corrections for 30 days for optional reuse in a new request targeting the same historical revision. Recheck applicability, current permissions and the purge register. Require fresh approvals. Retaining corrections does not extend protection of photos or backups.

## Rejection and rollback notices (Q341–343)

Q341–342. A rejecting administrator must explain the decision in free text. Keep the reason in the request history for administrators. Extend Q340 to rejection. Retain corrections for 30 days after rejection and show the prior reason when reusing them for the same revision. Repeat all checks and approvals in a new request.

Q343. After a successful rollback notify all active users without personal details or confidential reasons. Give affected authors a separate view of the impact on their own work subject to current privacy. See [family access](access.md) for proposing selected changes again.

## Rollback withdrawal and cancellation (Q351–353)

Only the initiator may withdraw an active request. Other administrators can reject it with a reason (Q342). After withdrawal or automatic cancellation due to a change in administrators, retain corrections for 30 days under Q340. Reuse requires a new request for the same revision, fresh checks and new approvals. Highlight corrections by former administrators and require current administrators to review them separately.

## Restoring the audit log (Q359–360)

Before reopening, apply the [effective retention policy](access.md) to the original event dates. Exclude expired noncritical entries and preserve critical events subject to permanent deletion rules. If a reduction was still pending in the backup, use the previous policy for this cleanup. Restart the full seven-day cancellation window after recovery and notify all administrators again, even if the original deadline passed during downtime.

## Backup incidents and missing recovery points (Q362–370)

Q362–363. Treat an uninterrupted failure to back up to one destination as one incident even when the cause changes. Retain the summary indefinitely, including start, duration, cause timeline, attempt count, impact and resolution. Apply noncritical audit retention to individual attempts.

Q364, Q369. Close the incident automatically on the first successful, verified current backup. When nothing changed, check destination availability, write and read access, and the integrity and currency of the latest copy outside the normal schedule. If all checks pass and the copy matches current data, close without duplicating it. Warn administrators separately about irrecoverable gaps.

Q365–366. Once current data is protected, automatically copy available missing points according to destination retention, free space and the current purge register. Track incomplete transfers separately, notify administrators and retry automatically. Keep the incident closed and allow publication while current backups pass at all required destinations.

Q367–368. Temporarily protect local points awaiting transfer while external retention still calls for them. Warn administrators as capacity runs low. If current backups need the space, automatically thin the pending history across time periods, warn administrators and record irrecoverable gaps. Preserve dependencies, the last verified copy and active rollback protections. Report failure if safe rotation cannot make room.

Q370. After a formal loss declaration under Q305, close the incident as “Destination lost” and stop automatic contact. Retain the failure history, reason for declaring loss, irrecoverable gaps and possible surviving copies. Keep warning about limited protection if no independent destination remains.

## Connecting and retiring backup destinations (Q371–377)

Q371–373. Show the connecting state and keep existing publication requirements until the current backup and purge register have been transferred and verified. Then activate any new publication requirement and automatically transfer available historical points under the destination's retention policy. From the first transfer of family data, include the destination in purge confirmations, update its register immediately and exclude purged data from further transfers.

Q374–375. On cancellation stop transferring backups. After explicit confirmation delete only files created by this connection attempt and verify cleanup. If cleanup fails, show “Pending cleanup”, warn about possible remaining data, retry automatically and keep the destination in purge processing until verified clean or formally declared lost under Q305.

Q376–377. When retiring an established destination, offer confirmed deletion or archive mode. Archives stop receiving new backups but remain available for recovery and purge register updates. Before deletion show the unique recovery points and their count, warn about irreversible loss and require fresh MFA and confirmation. By default transfer unique points elsewhere and wait for verification. Skipping preservation requires separate explicit confirmation.

## Archive integrity (Q378–380)

Q378. By default check archive access and purge register status monthly and perform full integrity checks annually. Allow administrators to configure both schedules independently and run checks manually.

Q379–380. Respect permanent deletions. Automatically repair damaged files from verified copies only when identity is certain. Recheck integrity, notify administrators and audit the repair. Escalate ambiguous matches for manual resolution. When photos cannot be repaired, retain the original point, mark it partially damaged, list losses, record an incident and notify administrators. Allow partial recovery with the Q330 preview and explicit confirmation only when the tree remains structurally intact. Q334 still blocks whole-tree recovery from structural damage.
