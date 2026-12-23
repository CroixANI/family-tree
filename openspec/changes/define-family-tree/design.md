## Context

The earlier demo built a static list and graph. The product needs private media, mobile editing and family-controlled review. See [the philosophy](../../../docs/philosophy.md).

## Goals / Non-Goals

Preserve readable data, authenticated access, coherent publication and owner independence. Avoid tying family data to a particular forge. Real-time co-editing, traffic splitting and large-scale optimization are outside the initial goals.

## Decisions

- Separate person, account and grants. Kinship determines scope only after a grant.
- Keep public application code separate from private content and identity secrets.
- Model a change set as a unit of review. Keep software versions, tree revisions and disaster recovery independent.
- Require portable exchange instead of prescribing the live store. Compare database and managed content options with Git in research.

## Risks / Trade-offs

- Provider lock-in → test cloud-to-local restoration on a clean host.
- A historical revision may contain purged records → test deletion and recovery together.
- Stale approvals may affect related records → revalidate before publishing and define conflict behavior.
- Long inactivity may leave one owner unreachable → exercise succession before release.

## Migration Plan

There is no production installation to migrate. Use isolated synthetic fixtures for round-trip and upgrade experiments. Document prerequisites before importing real family content.

## Open Questions

See [remaining discovery](../../../docs/boundaries.md#continue-discovery-here) and [history options](../../../docs/operations.md). Test storage options against the [MVP criteria](../../../docs/mvp.md), including verified backups before publication, private drafts and restoration after total loss.
