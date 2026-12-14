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

Members see the tree subject to family-wide visibility rules. Allow restricting exact birth dates, photos, biography and birthplace of living people. Default minors to names, connections and birth years only. Decide how to handle unknown age before launch. Defer per-person field exceptions. Allow hiding a person behind a placeholder.

Authorize every page, API response, photo, thumbnail, PDF, history entry, backup and export. A copied URL confers no rights. Prevent indexing, private previews and anonymous access to files. Bundle assets locally. No default analytics, advertising, external embeds, automatic map requests or developer telemetry.

Blocking is reversible. End sessions, deny re-entry, revoke outstanding invitations associated with the blocked account and suspend its open proposals. Preserve cards and previous authorship. Audit invitations, role changes, blocks, administrator appointments, privacy changes, backups and exports. Exclude secrets, biographies and searches or reading activity. Keep content history separate.
