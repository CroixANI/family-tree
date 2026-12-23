# Agent access (Q194–205, Q238)

The family supplies its own agent and provider subscription. Family Tree issues only application tokens. Keep the Editor and Admin Skills separate. Ship Editor first. Publish open, model-independent Skills with version compatibility and manual or CLI installation, update and removal. Keep secrets and family records out of packages.

Q203–204 narrow Q195 and Q200. Only administrators create tokens for themselves. Allow disabling agent data access globally. Warn that external agents may send data to third parties. Show name, scopes, creation, expiry and last use. Default to 90 days, allow custom or indefinite expiry after warning. Support immediate revocation. Revoke on blocking or loss of administrator status. Audit both actor and agent.

Q200.1 and Q202 allow interactive CLI sessions for people. Official Skills require explicit scoped tokens and never fall back to a human session. A token cannot exceed current user rights. These controls do not isolate an agent with unrestricted host access.

| Action | Authority |
| --- | --- |
| Read, upload and propose batches | Editor token with corresponding scopes. A person approves publication. |
| Prepare export | Administrator confirms and downloads. Agent never receives the export. |
| Diagnose, check updates, create or verify backups in configured storage | Scoped Admin token in a later release |
| Update, restore, change security or manage access | Human approval via web or CLI, bound to exact parameters, single use and expiring. Require fresh MFA for sensitive actions. |
| Purge or retrieve recovery key | Human only |

Agent tokens cannot approve their own requests. Read access still allows collection of visible data.
