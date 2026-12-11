# [2026-08-03] Canon and Status/Boundary Alignment

- Decision ID: DR-2026-08-03-CANON-STATUS-BOUNDARY
- Decision title: RABA Canonicality Requires an Explicit Human Owner Decision Recorded in a Traceable Status/Decision Record
- Human Owner: Oleksandr / Александр
- Decision date: 2026-08-03
- **Decision status:** Human Owner wording decision and the accuracy of this Decision Log record were explicitly confirmed in conversation. This is an accepted Decision Log record in PR #172, currently Ready for review / non-canonical / unmerged. Repository presence, commit, push, PR creation, merge, repeated use, or public visibility do not by themselves establish Canon. Canon requires a separate explicit Human Owner decision recorded in a traceable status or decision record.

---

## Exact Decision

> "RABA canonicality is established only by an explicit Human Owner decision recorded in a traceable status/decision record. Repository presence, commit existence, merge, operational-core use, or stable/completed labels do not by themselves establish Canon."

---

## Scope

This decision:

- confirms and records, as a traceable decision, the Canon/status boundary already stated in principle in [`AGENTS.md`](../../../AGENTS.md) and [`docs/decision-log/README.md`](../README.md);
- provides the substantive basis for a minimal local wording clarification in [`README.md`](../../../README.md) ("How RABA governs its own evolution" / "Canon and Decision Log"), for Human Owner review, to remove language that could be read as GitHub presence or merge alone establishing Canon; repository implementation remains subject to separate scoped confirmation;
- provides the substantive basis for a minimal local wording clarification in [`docs/project-status.md`](../../project-status.md), for Human Owner review, so that *operationally stable*, *operational core*, *core artifact*, *completed artifact*, *stable*, and *completed* are explicitly read as describing working role or degree of completion, not Canon; repository implementation remains subject to separate scoped confirmation.

---

## Consequences

- README.md's Canon definition and its "Canon and Decision Log" section now explicitly state that repository presence, commit existence, and merge (including merged non-canonical text) do not establish Canon, and that Canon requires an explicit Human Owner decision recorded in a traceable status/decision record.
- docs/project-status.md now explicitly states that its stability/completion language describes working role or degree of completion, not Canon.

---

## Non-Effects

This decision does not:

- assign canonical status to any existing document, concept, schema, or specification;
- change the current Status line of any file (including files currently marked Draft);
- create, adopt, or expand any architectural content;
- add reciprocal links between repositories;
- create a general source-of-truth registry;
- change CODEOWNERS, protected paths, or merge-restriction rules;
- constitute a public, compliance, validation, or adoption claim;
- constitute merge, push, branch creation, or any other GitHub write action.

---

## Status History

### Initial status — 2026-08-03

The Decision Log record was confirmed by the Human Owner and committed locally.

At that time:
- no push had occurred;
- no PR had been created;
- no merge had occurred;
- no canonicalization had occurred.

### Subsequent repository status — 2026-08-04

Following separate scoped Human Owner confirmations:
- branch `docs/canon-status-boundary-alignment` was pushed;
- PR #172 was created;
- the material remained non-canonical.

These repository actions did not establish Canon.

### Current status — 2026-09-06

PR #172 is Ready for review / non-canonical / unmerged.

The original Canon/status-boundary decision remains unchanged.

Merge remains blocked pending separate Human Owner confirmation.

Canonicalization remains blocked pending a separate explicit Human Owner decision.

### Subsequent implementation reconciliation — 2026-12-11

A read-only repository review identified a mismatch between the historical three-file PR description and the current two-file implementation scope of PR #172.

The verified pre-correction branch head was:

`ae0be52912d1faa229d8bdf883a81aa133806f3a`

The current PR diff contains:

- `docs/decision-log/2026-08/2026-08-03-canon-status-boundary-decision.md`
- `docs/project-status.md`

The historical README modification is no longer part of the PR diff. The current README on `main` already distinguishes repository presence and merge from explicit Human Owner canonicalization.

The original decision, its historical scope, and previous status records remain unchanged.

The December 2026 reconciliation is limited to correcting the implementation description and preserving verification traceability.

No new architectural decision, review authorization, merge authorization, or canonicalization decision is established by this reconciliation.

PR #172 remains Ready for review / non-canonical / unmerged.

Merge and canonicalization remain separately blocked pending explicit Human Owner decisions.

---

## Block 5 Verification

- Block 5 Verification Level: 2

- Critical Claims Checked:
  - Canon requires an explicit Human Owner canonicalization decision.
  - Repository presence does not establish Canon.
  - Commit existence does not establish Canon.
  - Merge does not establish Canon.
  - PR #172 is currently Ready for review / non-canonical / unmerged.
  - Merge and canonicalization remain separately blocked pending Human Owner confirmation.

- Sources Checked by Human:
  - Human Owner source conversation confirming the Canon/status boundary.

- Sources Extracted for Human Review:
  - `README.md`
  - `docs/decision-log/README.md`
  - `AGENTS.md`
  - `docs/project-status.md`
  - PR #172 current state and review threads

- Remaining Uncertainty:
  - No substantive contradiction was identified in the recorded Canon/status boundary during the December 2026 repository review.
  - The original Human Owner confirmation is documented in the existing Decision Log record. The originating conversation was not independently reverified during this reconciliation.
  - Historical authorization for the September 2026 branch synchronization was not independently reverified.
  - Merge and canonicalization remain separate future decisions requiring explicit Human Owner confirmation.

- Human Rationale:
  - Repository state and canonical status must remain separate so that commit, PR, merge, repeated use, or public visibility cannot silently create architectural authority.

- What Remains Blocked:
  - Merge of PR #172.
  - Canonicalization of this Decision Log record or any changed file.
  - Any broader repository alignment outside the bounded scope of this PR.
  - Public/provider/commercial/validation/compliance/certification claims.

---

## Traceability

- Originating conversation: local read-only repository analysis identifying a Canon/status wording conflict between README.md, docs/project-status.md, AGENTS.md, and docs/decision-log/README.md.
- Related files: [`../../../README.md`](../../../README.md), [`../../project-status.md`](../../project-status.md), [`../../../AGENTS.md`](../../../AGENTS.md), [`../README.md`](../README.md).
- Related governance documents (unchanged by this decision): [`../../governance/repository-change-control.md`](../../governance/repository-change-control.md), [`../../governance/project-roles-and-access-control.md`](../../governance/project-roles-and-access-control.md).
