---
title: "Enrich Epics"
description: "Add requirement traceability to your existing epics"
---

Use the `enrich-epics` workflow to inject formal requirement traceability references into your existing BMM epic and story definitions, linking each story to its source functional requirements (FR), system requirements (SyRS), and stakeholder requirements (StRS), then generating an FR Coverage Map that confirms every functional requirement is covered by at least one story.

## When to Use This

- You have existing BMM epics and need to add requirement traceability for ISO 29148 compliance.
- A quality gate (QG-3) requires that every story references its source requirement IDs.
- You want to verify that no functional requirements are missing from your implementation plan.
- The RTM workflow needs story-to-requirement links that your epics do not currently contain.
- You are preparing for a compliance audit and need demonstrable traceability from requirements to implementation.

## When to Skip This

- Your epics were already created with requirement traceability references embedded.
- You do not yet have a PRD with formal requirement IDs (run `enrich-prd` first).

:::note[Prerequisites]
Before starting, ensure you have:
- Epic files in your `planning_artifacts` directory (e.g., `epic-1.md`, `epic-2.md`).
- A PRD with formal requirement IDs (`FR-[AREA]-###` format). If your PRD lacks IDs, run the `enrich-prd` workflow first.
- Optionally, a completed StRS and/or SyRS for deeper traceability linking.
- Optionally, an existing RTM for cross-referencing.
:::

## Steps

### Step 1: Load Epics and Requirement Artifacts

Type `EE` in chat to trigger the workflow. The auditor discovers and loads all epic files from your planning artifacts, plus the PRD, StRS, SyRS, and RTM (if any exist).

The auditor reports which documents were found and establishes a master list of all functional requirement IDs that need story coverage.

### Step 2: Inject Traceability References

For each story in each epic, the auditor:

- Identifies which functional requirements the story implements by analyzing acceptance criteria, description, and scope.
- Adds a `Requirements` metadata field listing the source FR IDs (e.g., `FR-AUTH-001`, `FR-AUTH-002`).
- If SyRS exists, adds SyRS requirement references (e.g., `SYS-FUNC-003`).
- If StRS exists, adds StRS requirement references for full chain traceability.

Original story content, acceptance criteria, and structure are preserved. Only traceability metadata is added.

### Step 3: Generate FR Coverage Map

The auditor builds an FR Coverage Map showing every functional requirement and which story (or stories) implement it:

| Requirement ID | Requirement Title | Covered By | Status |
| --- | --- | --- | --- |
| FR-AUTH-001 | User login | Epic 1, Story 1.2 | Covered |
| FR-DATA-003 | Data export | -- | NOT COVERED |

Requirements with no story coverage are flagged as gaps requiring attention.

### Step 4: Validate and Complete

The auditor runs a final validation confirming:

- Every story has at least one requirement reference.
- Every functional requirement in the PRD is covered by at least one story.
- No stories reference requirement IDs that do not exist in the PRD.
- The FR Coverage Map is complete and accurate.

Updated epic files are saved back to their original locations. The FR Coverage Map is embedded in the last enriched epic or saved as a separate summary artifact.

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| Enriched epic files | `{planning_artifacts}/epic-*.md` | Original epics with requirement traceability metadata added to each story. |
| FR Coverage Map | Embedded in epics or `{audit_artifacts}` | Matrix showing every FR and its implementing stories. |
| Gap report | Presented in chat | List of FRs not covered by any story. |

:::tip[Run Before RTM]
Enriching epics before running the RTM workflow significantly improves RTM quality. The RTM can automatically pick up story-to-requirement links from enriched epics rather than relying on content similarity matching.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| PRD requirements lack formal IDs | Run the `enrich-prd` workflow first to assign FR-XXX and NFR-XXX identifiers, then return to enrich epics. |
| Some stories map to multiple requirements | This is normal and expected. A single story can implement parts of several requirements. The auditor lists all applicable FR IDs. |
| Coverage map shows many gaps | Gaps indicate requirements that have no implementation stories. Add new stories to cover the missing requirements, or confirm that certain requirements are intentionally deferred. |
