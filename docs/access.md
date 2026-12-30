# Family access and review

## Identity · Q3–6, Q22, Q46, Q50.1–5, Q102–108, Q118

A technically comfortable owner deploys the instance. Ordinary relatives need only a browser. Keep person, account and permissions separate. Losing or closing an account never removes genealogy.

The setup wizard requires a single-use deployment secret, successful sign-in and MFA enrollment before granting the first administrator role. Close bootstrap permanently after the claim. The first owner can create a tree before linking their own card. Public sign-up and requests to join are disabled.

Use Google initially in cloud deployments. Support local authentication without external services. Allow future Microsoft, Apple, GitHub and generic OIDC providers. Require verified MFA for every administrator, with an application-level factor such as TOTP when provider evidence is insufficient. Provide recovery codes. Verify identity before linking a new login method. Never merge accounts based solely on matching email.

Invite from an existing person card. Confirm recipient email, role and linkage. Default to reader. A single-use, revocable and replaceable link expires in seven days by default and requires the intended verified identity. Allow manual delivery and optional email. A curator's invitation requires administrator approval unless explicitly authorized. Appointment as curator is a separate action.

Default inactivity timeout is 30 days, configurable. Allow logout everywhere, forced revocation and fresh authentication for sensitive operations. Deny outsiders neutrally. Anonymous visitors see only generic sign-in and its essential resources.

## Roles · Q21–25, Q49–62

- **Reader** views permitted records and can save individual visible photos and burial guides.
- **Editor** may propose changes anywhere. Proposing grants no power to publish.
- **Administrator** manages access, policy and the entire tree. Only administrators can export GEDCOM, bulk photos or full backups. Start with these three roles.
- **Branch curator**, deferred, approves within delegated scope. A curator can explicitly promote a reader in their branch to editor. An account linked to a card receives no automatic editing privileges, even for that card. Offer direct correction and removal requests to administrators.
- **Guest**, deferred, may be invited without a card. Explore restricted branches, media, burial access and expiry. Details remain open.

Record permissions through an audited administrative interface outside content review. Never infer authority from age, marriage, parenthood, account linkage or death.

### Future delegation rules

A scope includes its root, descendants and their partners, including the root's partners. Exclude ancestors, siblings of the root and partners' extended families unless independently in scope. New descendants expand existing coverage. Preview changes to coverage before approval. A curator cannot annex existing records outside their authority unilaterally.

Allow multiple peer curators. One can approve ordinary edits. Cross-branch relationship changes require both sides or an administrator. A curator can delegate a nested branch and notify administrators. Exclusive delegation removes the parent curator's approval power there. Only administrators can revoke it, or the recipient can surrender it.

Recompute partner-derived scope after divorce. Keep historical relationships and independent rights over descendants. Leave uncovered records to administrators. On loss of a curator, remaining peers continue or administrators take over. Inactivity alone changes nothing. A recorded death prompts account review without automatic blocking or succession.

## Review and validation · Q15, Q21–33, Q41, Q120.3, Q130–134, Q140–146

Use the same checks and permissions through UI, CLI, imports and agent-assisted edits. A change set can include an entire branch. Keep rejected drafts out of published history. Show confirmation and publication status immediately. Short publication delays are acceptable.

1. Process images and check prohibited content before durable submission to version history. Avoid committing secrets even in rejected changes.
2. Preview the affected people, fields, media, links, removals and permission changes. Explain corrections to important facts and deletions. Other comments and sources are optional.
3. Validate again against current data. Block self-ancestry, contradictory exact dates, broken references, duplicate IDs, invalid coordinates, invalid uploads and explicit prohibited content. Warn on likely duplicates, possible date conflicts, parenthood under 12 and ages over 120.
4. An authorized administrator or curator can approve their own in-scope change after checks. Allow stricter independent review. An editor needs approval. Request revisions, reject or publish the complete set atomically.
5. Provide in-app notifications and optional email for review requests, failed checks, requested corrections and outcomes. Keep private details out of notification text. Other channels can wait.

Flag possible credentials, government identifiers, financial details, phone numbers, emails in prose and precise home addresses of living people under configurable family policies. Allow burial coordinates in dedicated fields. Warn about spelling, grammar, insults, suspicious links, accidental technical text and sensitive passages. Never rewrite family testimony silently.

Reject corrupt, disguised and oversized images. Warn about probable duplicates, poor quality and unexpected face counts on portraits. Require human review of flagged inappropriate material. Required checks must work without paid or external AI. Local AI is optional. Cloud AI is off by default and requires explicit configuration. Check accuracy and limitations during research.

## Privacy and administration · Q109–119

Members see the tree subject to family-wide visibility rules. Allow restricting exact birth dates, photos, biography and birthplace of living people. Default minors to names, connections and birth years only. Q217–235 below supersede the earlier deferral of individual exceptions. Allow hiding a person behind a placeholder.

Authorize every page, API response, photo, thumbnail, PDF, history entry, backup and export. A copied URL confers no rights. Prevent indexing, private previews and anonymous access to files. Bundle assets locally. No default analytics, advertising, external embeds, automatic map requests or developer telemetry.

Blocking is reversible. End sessions, deny re-entry, revoke outstanding invitations associated with the blocked account and suspend its open proposals. Preserve cards and previous authorship. Audit invitations, role changes, blocks, administrator appointments, privacy changes, backups and exports. Exclude secrets, biographies and searches or reading activity. Keep content history separate.

## Concurrent edits (Q206–216)

Merge independent fields and independent photo or relationship edits, then validate the whole batch. Escalate competing values, portrait or photo replacements, limits, disputed parent links and delete-versus-edit conflicts. Block cycles. Show original, current and proposed values. An administrator can resolve or return to the author with a comment. Record the decision, resolver and authorship. Preserve valid approvals for unaffected parts and publish atomically.

Keep proposals on ordinarily deleted people for restoration or rejection. Purge clears associated proposals. Recheck duplicates before publication. Remember distinct pairs until relevant names, dates or relationships change. Mark identical changes already applied, preserving credit, sources and comments. Continue reviewing remaining edits.

Suspend all pending work including approvals awaiting publication when authors lose editing rights. Administrators may resume review or reject in bulk. Invalidate former administrators' approvals on unpublished edits, retaining history and other valid approvals. Review only missing approvals.

## Individual privacy (Q217–235, Q272)

Layer independent restrictions over family rules. Administrators and linked people may immediately tighten visibility. Only the living person can lift their own restrictions, including after confirmed relinking. Blocking or account deletion preserves restrictions. Administrators and the person retain visibility. Explain that exception. Audit changes.

Allow hiding names, exact dates, birth year and age, birthplace, photos, biography and external links. Keep relationships and show a neutral placeholder for hidden names. Explain inference from links and possible disclosure in prose or other people's photos. Enforce current restrictions across structured mentions, search, filters, graphs, history, diffs, previews, notifications and family or historical exports. Full administrator export remains available with a warning. Editors cannot propose hidden values. Existing proposals remain reviewable by administrators. Authors see status without restricted values.

Apply configurable minor protections by default for uncertain age unless an administrator confirms adulthood without inventing dates. Respect date precision. At the threshold (default 18) notify administrators and the linked user. Keep protection until the linked user releases age restrictions, or an administrator does so when no account is linked. Death ends living and minor rules even for childhood deaths. Prompt review of individual restrictions and retain them by default.

Preview affected counts and confirm before widening general visibility. Notify affected users only when actual visibility increases, in app and optionally by email.

## Drafts and accounts (Q291–299)

Autosave changed drafts to the server, show status, retry on reconnection, keep unsent changes in page memory and warn before leaving. Resume across devices. List personal drafts with modification times and delete controls. Count attachments toward quotas. Retain indefinitely by default with configurable cleanup and advance warning.

Before submission only the author sees content through the application. Administrators see counts, size, last change and expiry. After demotion permit reading and deletion subject to current privacy, resume editing upon renewed rights and deny access while blocked.

On self-deletion warn and offer Markdown download of accessible draft material. Remove drafts and exclusive attachments on deletion. Administrator-initiated deletion requires blocking and a cancellable 30-day wait. Email when configured, directing the user to contact an administrator. No special download link. Preserve people, relationships, attribution and submitted proposals. Suspended proposals require explicit resumption. Never return work to a deleted account.

Never block or delete for inactivity. Administrators see last successful login, status, role and active session count without reading analytics.

## Draft recovery (Q301–302)

Q301 narrows Q169 without excluding drafts from backups (Q149). During application inspection and extraction, Q293 still applies. Other users, including administrators, cannot read unsubmitted content. After restoration only a verified author may regain access, subject to current restrictions. Explain that anyone holding a decrypted backup can technically read it outside the application.

Q302 requires a separate audited administrator action to transfer draft access to a replacement account after verifying the author's identity and completing fresh administrator MFA. Linking the same person card alone is insufficient. The administrator cannot inspect the drafts during transfer. This applies to a surviving account's drafts. See [recovery](recovery.md) for permanent deletions and content rollback.

## Proposing work again after rollback (Q344–350)

Q344–345. Let an author choose cards, fields, photos and relationships from their rolled-back contributions to create an editable personal draft. Identify required dependencies and ask before including them. Check current permissions, privacy, conflicts and permanent deletions. Use ordinary review before publication.

Q346–347. Only include another author's work as an accessible, necessary dependency. Keep original credit and record the person proposing it again separately. If a likely match has a different ID, let the author compare permitted data and explicitly confirm attaching materials to the existing person. Highlight the reassignment separately for administrator review. This does not merge cards.

Q348–349. At submission, link proposals restoring the same historical card and alert the submitting author. Under current privacy rules show only the other author's name, proposal status and shared dependencies. Keep unpublished values, photos, comments and unrelated changes private. Once one proposal publishes, remove identical restored items from the other's pending changes, retain credit and remaining work, and route differences through ordinary conflict handling.

Q350. Keep a linked proposal under review when its counterpart is rejected. Recheck shared dependencies and flag the rejection to the administrator. Require separate review of any shared dependency implicated by the rejection.

## Administrative history and retention (Q354–358)

New administrators can inspect all retained administrative history, including earlier decisions, reasons and retained rollback corrections. Enforce current privacy, retention periods and permanent deletions. This access does not expose private drafts.

Keep critical events indefinitely, including authority and privacy changes, permanent deletions, restores, rollbacks and retention policy changes. Permanent deletion rules take precedence. Keep noncritical events such as successful scheduled backups, invitations and routine integrity checks for one year by default. Administrators may configure this period.

Before shortening retention, preview the number of affected entries, require fresh administrator MFA and explicit confirmation, then notify all administrators. Keep the existing policy in force for seven days before applying the reduction. During this window any active administrator may cancel with a mandatory reason. Audit the cancellation and notify the other administrators. See [recovery](recovery.md) for restored logs and pending reductions.

Q361. If the initiator loses administrator privileges while a reduction is pending, automatically cancel it, audit the reason and notify all current administrators. A new reduction requires a new request.
