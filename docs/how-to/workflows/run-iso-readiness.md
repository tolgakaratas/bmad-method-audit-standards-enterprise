---
title: "ISO Readiness"
description: "Run a comprehensive ISO 29148 readiness assessment (0-100)"
---

Use the `run-iso-readiness` workflow to perform a full ISO 29148 readiness assessment across all project artifacts, scoring compliance clause by clause (Clauses 7, 8, and 9), evaluating cross-document consistency and traceability infrastructure, and producing a prioritized remediation plan that tells you exactly what to fix and in what order.

## When to Use This

- You want a comprehensive view of your project's ISO 29148 compliance posture across all clauses.
- You are preparing for a formal audit or certification review and need to know your readiness level.
- You have completed multiple workflows (StRS, SyRS, PRD enrichment) and want an overall score.
- Management has requested a compliance status report with a clear 0-100 score.
- You need a prioritized remediation plan showing the highest-impact actions to improve compliance.

## When to Skip This

- You only want to validate the PRD (use `validate-prd-iso` for a PRD-specific assessment).
- You have not created any requirement documents yet (the score will be 0 and the remediation plan will simply say "start from scratch").

:::note[Prerequisites]
Before starting, ensure you have:
- At least one requirement document (PRD, StRS, or SyRS) in your artifacts directories.
- The ASE module installed with the Auditor persona loaded.
- For the best results, complete the StRS, SyRS, and PRD enrichment workflows before running the readiness assessment.
:::

## Steps

### Step 1: Discover All Artifacts

Type `IR` in chat to trigger the workflow. The auditor scans all configured artifact locations and reports:

- Documents found (with their locations and apparent completeness).
- Documents missing (with their impact on the overall score).
- Documents that appear to be stubs or incomplete.

### Step 2: Assess Clause 7 Compliance (StRS)

If a StRS exists, the auditor evaluates it against ISO 29148 Clause 7 requirements covering document structure, stakeholder identification, business management requirements, operational requirements, user requirements, system concept, and project constraints.

If no StRS exists, Clause 7 scores 0 and is flagged as a critical gap.

### Step 3: Assess Clause 8 Compliance (SyRS)

If a SyRS exists, the auditor evaluates it against ISO 29148 Clause 8 requirements covering system purpose, functions, usability, performance, interfaces, operational modes, physical characteristics, security, design constraints, qualification requirements, and traceability to StRS.

If no SyRS exists, Clause 8 scores 0 and is flagged as a critical gap.

### Step 4: Assess Clause 9 Compliance (PRD/SRS)

If a PRD exists, the auditor evaluates it against ISO 29148 Clause 9 requirements covering functional requirements with formal IDs, non-functional requirements, interface specifications, design constraints, requirement quality (sampled against the 9 criteria), V&V method assignment, and traceability to SyRS.

If no PRD exists, Clause 9 scores 0 and is flagged as a critical gap.

### Step 5: Assess Cross-Document Consistency

The auditor checks terminology consistency, requirement ID format consistency, traceability chain integrity (StRS to SyRS to PRD to stories), scope alignment, constraint propagation, and stakeholder coverage across all available documents.

### Step 6: Calculate Overall Readiness Score

The composite readiness score (0-100) is calculated from weighted components:

| Component | Weight |
| --- | --- |
| Clause 7 (StRS) | 20% |
| Clause 8 (SyRS) | 20% |
| Clause 9 (SRS/PRD) | 25% |
| Cross-Document Consistency | 15% |
| Traceability Infrastructure | 20% |

The score maps to a readiness level:

| Score | Level | Meaning |
| --- | --- | --- |
| 90-100 | Audit-Ready | Minor polishing only. |
| 70-89 | Near-Ready | Targeted remediation needed. |
| 50-69 | In Progress | Significant work remaining. |
| 30-49 | Early Stage | Major gaps to address. |
| 0-29 | Not Started | Foundational work required. |

### Step 7: Generate Readiness Report

The auditor saves a comprehensive readiness report with per-clause scores, detailed findings, cross-document assessment, and a prioritized remediation plan ordered by impact and effort. The plan recommends specific ASE workflows to execute for each remediation action.

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| Readiness report | `{audit_artifacts}/iso-readiness-{date}.md` | Comprehensive ISO 29148 readiness assessment with clause-by-clause scoring. |
| Composite score | In report summary | 0-100 overall readiness score with level classification. |
| Remediation plan | In report | Prioritized actions with effort estimates and recommended workflows. |

:::tip[Iterative Improvement]
Run the ISO readiness assessment periodically as you complete workflows. After creating the StRS, re-run to see Clause 7 jump. After enriching the PRD, re-run to see Clause 9 improve. Each iteration shows measurable progress toward audit readiness.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| Score is very low because most documents are missing | This is expected for new projects. Use the remediation plan to prioritize which documents to create first. Typically the order is: StRS, then PRD enrichment, then SyRS, then RTM. |
| Cross-document consistency score is low despite good per-clause scores | Individual documents may be internally sound but inconsistent with each other. Run the `run-cross-doc-validation` workflow for detailed findings on specific inconsistencies. |
| Readiness report recommends workflows I have already run | Re-running a creation or enrichment workflow can improve quality. The auditor may detect issues that the initial run missed or that were introduced by subsequent changes. |
