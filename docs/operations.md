# Operating an instance

## Distribution · Q1–4, Q9–20, Q121–129, Q135–142, Q145–148

One public project contains documentation, tooling, examples and application code. Real data stays in a private family instance. Private Git remotes remain optional. Use a separate rights-cleared Royal Family demo isolated from live records. Support starting with oneself, importing GEDCOM or Markdown, restoring a backup or exploring the demo.

Target 5–10 minutes from prepared prerequisites to a working instance. Offer one recommended cloud path, Docker Compose and optional advanced configuration. A domain is optional. Paid cloud is acceptable. Keep self-hosting functional offline from external providers, without subscription or domain purchase. Provide setup instructions, scripts and versioned amd64 and arm64 images. Long idle periods must not destroy data or require routine reactivation. A short cold start is acceptable.

Use one codebase and consistent behavior with different storage, identity and hosting integrations where needed. Separate family content from accounts, sessions, invitations, roles, audit data and secrets. Keep credentials outside family exports. Give integrations only the access they need. The family owns external accounts and can move in either direction between local and cloud installations.

Offer a guided CLI to initialize, deploy, update, inspect status, diagnose, validate, preview, publish, view history, roll back, import, export, back up and restore. Support automation with JSON, dry runs, clear exit codes and noninteractive operation. Command names remain illustrative. A documented AI skill can use the same validated interface. Never require Git, Markdown syntax or AI for family editors.

Pin application versions. Offer update notices, release notes, compatibility checks, pre-migration backups, automatic data migrations and owner-initiated one-command updates. Avoid forced updates. Provide diagnostics for storage, identity, validation, last publication, backup age and updates, with plain-language remedies.

## Three different records · Q31–32, Q120, Q130–132, Q143–144

| Record | Purpose | Example |
| --- | --- | --- |
| Activity history | Explain who changed and approved what, when and why | A relative corrected a birth year and cited a certificate. |
| Published tree revision | Identify the coherent family state readers see | Revision 42 includes the corrected birth year and two new siblings. |
| Recovery backup | Recover after storage loss or a failed migration | Restore a complete package on another host. |

Track software release, data format version and published tree revision separately. Show permitted per-person diffs, authors, reviewers, comments and sources. Minimize retained rejected content. Keep a limited record of author, outcome, date and request.

A correction, including an undo, is another reviewed change. For example, if revision 43 adds a portrait after revision 42 changed a date, reverting the date in revision 44 should keep the portrait. A whole-tree restore needs a distinct preview of everything it would replace. Never silently resurrect purged data.

Publish only validated changes. Readers see the previous complete revision until a new one is ready. On failure retain the last successful state and notify an administrator. When an upstream service is down, allow read-only access where current access rights can still be enforced. Never bypass identity checks.

**Research hypothesis:** capture a recoverable checkpoint before each publication and switch the active revision after success. Compare full copies, snapshots referencing unchanged media, and change records with periodic backups. Measure restore time, retained bytes, deletion cost and failure behavior. A checkpoint on the same disk cannot cover loss of that disk. Q149–173 define [backup and retention policy](recovery.md). Storage mechanics remain open.

## Portability and recovery · Q2, Q10, Q17, Q20, Q34–35, Q139, Q142

Provide administrator download of a self-contained package with readable Markdown, stable IDs, relationships, media, burial information, GEDCOM, versioned manifest and recovery README. Organize person files in readable directories independent of kinship. Preserve relative references and record precision. Support lossless two-way Markdown exchange for family content. Report GEDCOM limitations during import and export. Defer repeat-import merging.

Full migration should preserve permitted history and portable settings. Reconfigure credentials, active sessions, MFA and deployment-specific integrations securely. Test recovery on an empty instance after losing the original host. Plan for more than one administrator and independent recovery of infrastructure control. See [succession and recovery](recovery.md).

## Deletion · Q111, Q120.1–8

Distinguish reversible hiding, ordinary reviewed removal with history, and exceptional permanent purging. Permit removal of identifiers while preserving a placeholder or complete removal of a person and links. Relationships may still identify a person.

For purge operations require fresh MFA, an impact report, explicit confirmation and a second administrator's approval when available. Record the operation without retaining removed content. Cover current records, revisions, proposals, media, derived files, caches, artifacts, and controlled backups. Check results. Document provider limitations and copies outside family control.

Start with a documented procedure and helper tooling. Plan a minimal deletion register to apply during older backup restores when a current register is available. Q159 requires private review when the current register is unavailable. Indefinite retention of replaced photos is unnecessary. If Git is selected, address historical objects, PR references and other clones separately.
