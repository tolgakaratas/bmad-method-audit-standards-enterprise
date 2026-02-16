---
title: "Requirements Traceability Matrix"
description: "Generate a bidirectional RTM with orphan detection"
---

Use the `run-rtm` workflow to generate a Requirements Traceability Matrix that maps every requirement from stakeholder needs (StRS) through system requirements (SyRS) to software requirements (PRD) to implementation stories to tests, with bidirectional links and orphan detection that reveals gaps in your traceability chain.

## When to Use This

- You need to demonstrate end-to-end requirement traceability for a compliance audit or quality gate.
- You want to find orphan requirements that have no downstream implementation.
- You want to find orphan stories that have no upstream requirement justification (scope creep).
- A quality gate (QG-2 or QG-3) requires forward traceability coverage above 80% or 90%.
- You have updated requirements and need to verify the traceability chain is still intact.

## When to Skip This

- You have fewer than two requirement documents (the RTM needs at least a PRD and epics to be useful).
- You are still drafting initial requirements and traceability would be premature.

:::note[Prerequisites]
Before starting, ensure you have:
- At minimum, a PRD with formal requirement IDs and epic/story files.
- For full traceability, a completed StRS and SyRS with formal requirement IDs.
- The ASE module installed with the Auditor persona loaded.
- Requirement documents accessible in your `planning_artifacts` and/or `audit_artifacts` directories.
:::

## Steps

### Step 1: Discover and Load All Requirement Documents

Type `RT` in chat to trigger the workflow. The auditor scans both `planning_artifacts` and `audit_artifacts` directories for all requirement documents:

- **StRS** with patterns like `BO-###`, `OP-###`, `UP-###`.
- **SyRS** with patterns like `SYS-###`, `SYS-FUNC-###`.
- **PRD/SRS** with patterns like `FR-###`, `NFR-###`, `FR-[AREA]-###`.
- **Epics and stories** with epic numbers and acceptance criteria.
- **Test artifacts** (optional) for test-level traceability.

The auditor reports which documents were found and how many requirements were extracted from each.

### Step 2: Map Forward Traceability

The auditor traces requirements downstream through the chain:

- **StRS to SyRS**: Match by explicit references, source fields, or content similarity.
- **SyRS to PRD**: Match by explicit references, source fields, or content similarity.
- **PRD to Stories**: Match by FR references in stories, acceptance criteria alignment.
- **Stories to Tests**: Match by test descriptions and acceptance criteria references.

Each link is recorded with the source ID, target ID, and the basis for the link (explicit reference or inferred).

### Step 3: Map Backward Traceability

The auditor verifies that every downstream artifact traces back to its source:

- Each test traces to a story.
- Each story traces to a PRD requirement.
- Each PRD requirement traces to a SyRS requirement (if SyRS exists).
- Each SyRS requirement traces to a StRS requirement (if StRS exists).

### Step 4: Detect Orphans and Gaps

The auditor identifies three categories of traceability issues:

**Orphan requirements** are upstream requirements with no downstream trace. These represent features that will not be implemented unless addressed.

**Orphan stories** are downstream stories with no upstream requirement. These represent potential scope creep or undocumented requirements.

**Coverage gaps** are levels in the chain where backward links are missing, indicating broken traceability.

### Step 5: Generate Coverage Statistics and RTM Document

The auditor calculates forward traceability coverage percentage at each level, total requirements per status, and orphan counts per category. The complete RTM is generated using the RTM template and saved to your audit artifacts.

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| RTM document | `{audit_artifacts}/rtm-{project_name}.md` | Full bidirectional traceability matrix with all requirement links. |
| Coverage statistics | In RTM and chat summary | Forward and backward traceability percentages at each level. |
| Orphan report | In RTM and chat summary | Lists of orphan requirements, stories, and tests. |

:::tip[Incremental Updates]
If an RTM already exists, the workflow updates it rather than replacing it. Change history is preserved so you can track how traceability has evolved over time. Run the RTM workflow after any significant requirement or epic changes to keep coverage current.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| Low coverage percentages | This usually means requirements lack formal IDs or stories do not reference source requirements. Run `enrich-prd` and `enrich-epics` first to establish formal links. |
| Many orphan stories detected | Review each orphan story to determine if it addresses a real requirement that should be documented, or if it represents scope creep that should be removed. |
| Traceability links are inferred rather than explicit | Inferred links (based on content similarity) are less reliable than explicit ID references. Strengthen your traceability by adding explicit requirement IDs to stories and test descriptions. |
