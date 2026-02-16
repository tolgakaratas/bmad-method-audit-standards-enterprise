---
title: "Change Management"
description: "Formal change control for baselined requirements"
---

Use the `run-change-management` workflow to create, analyze, approve, and implement formal change requests against baselined requirements, ensuring every modification is impact-analyzed, traceable, and properly versioned across all affected documents.

## When to Use This

- A stakeholder has requested a change to a requirement that has already been baselined.
- A technical discovery during implementation requires modifying an existing requirement.
- You need to add, modify, or remove a requirement after the Planning or Solutioning phase is complete.
- A defect has been traced back to a requirements issue that needs formal correction.
- You want to review the history of all change requests for audit or reporting purposes.

## When to Skip This

- Requirements are still in draft status and have not been baselined (edit them directly).
- The change is purely cosmetic (typo fixes, formatting) and does not affect requirement meaning or traceability.

:::note[Prerequisites]
Before starting, ensure you have:
- At least one baselined requirement document (PRD, StRS, or SyRS with a version number in frontmatter).
- The ASE module installed with the Auditor persona loaded.
- A clear description of what needs to change and why.
:::

## Steps

### Step 1: Create the Change Request

Type `CM` in chat to trigger the workflow. The auditor discovers all baselined requirement documents and their current versions, then asks you to select a mode:

- **NC** (New Change): Create a new change request.
- **RC** (Review Change): Review an existing pending change request.
- **IC** (Implement Change): Implement an approved change request.
- **SH** (Show History): View all change requests and statistics.

For a new change, the auditor collects three pieces of information: what is changing (specific requirement ID or area), why it is changing (business reason, technical discovery, defect), and what the proposed new state should be.

### Step 2: Run Impact Analysis

The auditor traces the affected requirement through the full traceability chain and assesses impact on every connected document:

| Document | Analysis |
| --- | --- |
| StRS | Does the change affect stakeholder requirements? |
| SyRS | Does the change affect system-level requirements? |
| PRD/SRS | Does the change affect software requirements? |
| Architecture | Does the change affect architectural decisions? |
| Epics and Stories | Which stories need updating or new stories? |
| Test Cases | Which tests need modification or creation? |

The auditor also assesses scope impact (increase, decrease, or neutral), effort impact, and timeline risk.

### Step 3: Route for Approval

The auditor generates a formal change request document using the change request template, populates it with the impact analysis, and presents it with a recommendation:

- **Approve** the change and proceed to implementation.
- **Reject** the change with documented rationale.
- **Defer** the change with conditions for future revisiting.
- **Modify** the change request before making a decision.

You make the approval decision. The auditor records it in the change request document.

### Step 4: Implement the Change

For approved changes, the auditor guides you through updating each affected document:

- Modify the requirement text in the source document.
- Update requirement attributes (status set to "Modified", change reference added).
- Update the RTM with new or modified traceability links.
- Flag downstream stories and tests that need corresponding updates.

### Step 5: Update the RTM

The auditor ensures the Requirements Traceability Matrix reflects the change. New traceability links are added, removed links are documented, and coverage statistics are recalculated.

### Step 6: Re-Baseline Affected Documents

After all changes are implemented, the auditor increments the baseline version in each affected document's frontmatter, adds a change log entry, and updates the change request status to "IMPLEMENTED".

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| Change request document | `{audit_artifacts}/change-requests/{change_id}.md` | Formal change request with impact analysis and approval decision. |
| Updated requirement documents | Original locations | Affected documents with modified requirements and incremented baselines. |
| Updated RTM | `{audit_artifacts}/rtm-{project_name}.md` | Traceability matrix reflecting the change. |

:::caution[Baseline Protection]
The change management workflow enforces a strict rule: baselined requirements are never modified without a formal change request. This audit trail is essential for ISO 29148 compliance and ensures every change is justified, impact-analyzed, and traceable.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| Unsure whether a document is baselined | Check the document's frontmatter for a `baseline_version` or `version` field. If present with a version number, the document is baselined. |
| Impact analysis reveals too many affected documents | Large impact chains are common for foundational requirements. The auditor prioritizes changes by document and helps you plan the implementation sequence. |
| Need to revert a previously implemented change | Create a new change request that reverses the previous change. This maintains the full audit trail rather than silently undoing changes. |
