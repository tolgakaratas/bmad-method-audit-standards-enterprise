---
title: "Cross-Document Validation"
description: "Check consistency across all project documents"
---

Use the `run-cross-doc-validation` workflow to systematically verify that all project documents (StRS, SyRS, PRD, architecture, UX, epics) are terminologically consistent, properly aligned in scope and priorities, and maintain unbroken traceability links, producing a consistency report with specific findings and remediation actions.

## When to Use This

- You have multiple requirement documents and want to verify they do not contradict each other.
- You are preparing for a quality gate and need to confirm cross-document consistency.
- A new document has been added or significantly revised and you need to check alignment.
- You suspect terminology drift across documents (same concept called different names).
- The RTM shows orphan requirements and you want to understand the root causes.

## When to Skip This

- You only have a single document (cross-document validation requires at least two documents).
- You want to validate a single document's internal quality (use `validate-prd-iso` for the PRD).

:::note[Prerequisites]
Before starting, ensure you have:
- At least two requirement documents (e.g., PRD and epics, or StRS and PRD).
- Documents accessible in your `planning_artifacts` and/or `audit_artifacts` directories.
- The ASE module installed with the Auditor persona loaded.
:::

## Steps

### Step 1: Discover and Load All Documents

Type `CV` in chat to trigger the workflow. The auditor scans both `planning_artifacts` and `audit_artifacts` for all project documents:

- StRS, SyRS, PRD/SRS, Architecture, UX Design, Epics and Stories, RTM, and Product Brief.

The auditor reports which documents were found and which are missing, then loads all discovered documents for analysis.

### Step 2: Check Terminology Consistency

The auditor extracts key terms from each document (domain terms, actor names, component names, feature names) and cross-references them:

**Same concept, different names.** Is "user" called "customer" in one document and "end-user" in another?

**Same name, different meanings.** Does "admin" mean different things across documents?

**Undefined terms.** Terms used but never defined in any glossary section.

**Conflicting definitions.** The same term defined differently in different documents.

The auditor produces a terminology consistency matrix with all findings.

### Step 3: Validate Requirements Alignment

The auditor checks alignment between each document pair:

**StRS and PRD alignment.** Every StRS requirement should trace forward to at least one PRD requirement. PRD scope should not exceed StRS boundaries. Priorities must be consistent (a "Must" in StRS should not become a "Could" in PRD).

**SyRS and PRD alignment.** System requirements should decompose correctly from software requirements. Interface specifications must not contradict. Performance attributes must align.

**StRS and SyRS alignment.** System scope must match the operational concept. Interfaces must cover all operational scenarios. Constraints must propagate correctly.

### Step 4: Validate Architecture and Epic Alignment

**Architecture and PRD.** Every PRD functional requirement must be addressable by the architecture. The tech stack must support all non-functional requirements.

**Epics and PRD.** Every PRD functional requirement must be covered by at least one story. No stories should introduce features beyond PRD scope.

**Architecture and Stories.** Story implementation approaches must be compatible with architecture decisions.

### Step 5: Verify RTM Integrity

If an RTM exists, the auditor verifies forward and backward traceability at every level, calculates coverage percentages, and identifies orphan requirements, stories, and tests.

### Step 6: Generate Consistency Report

The auditor produces a comprehensive report with an overall consistency rating (HIGH, MEDIUM, LOW, or CRITICAL ISSUES), per-phase findings with severity levels, coverage statistics, and a prioritized list of resolution actions.

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| Consistency report | `{audit_artifacts}/cross-document-validation-report-{date}.md` | Full cross-document consistency analysis with per-phase findings. |
| Terminology matrix | In report | Cross-reference of terms across all documents. |
| Alignment findings | In report | Specific contradictions, gaps, and misalignments with document references. |

:::tip[Run After Major Changes]
Cross-document validation is most valuable after significant changes to any requirement document. Run it after enriching the PRD, creating a new StRS or SyRS, or implementing a batch of change requests to catch inconsistencies early.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| Too many terminology findings | Start by establishing a shared glossary section in each document. Align on canonical term names and update documents to use them consistently. |
| Scope contradictions between StRS and PRD | The PRD may have evolved beyond original stakeholder scope. Either update the StRS to reflect expanded scope or trim the PRD to match StRS boundaries. |
| Orphan stories flagged as scope creep | Review each orphan story. If it addresses a legitimate need, add the corresponding requirement to the PRD and StRS. If it is true scope creep, remove or defer the story. |
