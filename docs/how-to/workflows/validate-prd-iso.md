---
title: "Validate PRD ISO"
description: "Score your PRD against ISO 29148 compliance criteria (0-100)"
---

Use the `validate-prd-iso` workflow to run a read-only compliance assessment of your PRD against ISO 29148 Clause 9, producing a detailed validation report with structural scoring, per-requirement quality analysis, traceability coverage, and V&V completeness metrics that roll up into a 0-100 composite score.

## When to Use This

- You want to measure your PRD's current ISO 29148 compliance level before a quality gate.
- You have just enriched a PRD and want to verify the enrichment was thorough.
- A compliance audit is coming and you need to know your PRD's readiness score.
- You want objective, per-requirement quality feedback using the 9 ISO quality criteria.
- You need to identify specific gaps before deciding whether to run the `enrich-prd` workflow.

## When to Skip This

- Your PRD does not exist yet (create it first, then validate).
- You want to fix issues in the PRD (this workflow is read-only; use `enrich-prd` to remediate).

:::note[Prerequisites]
Before starting, ensure you have:
- An existing `PRD.md` in your `planning_artifacts` directory.
- The ASE module installed with the Auditor persona loaded.
- Optionally, a completed StRS or SyRS for traceability validation (not required but improves the traceability score).
:::

## Steps

### Step 1: Load PRD and Reference Documents

Type `VP` in chat to trigger the workflow. The auditor loads your PRD, the Clause 9 knowledge base guide, and the requirement quality criteria reference. If a StRS or SyRS exists in your artifacts directories, those are loaded for traceability checking.

### Step 2: Check Structural Compliance

The auditor verifies the PRD contains all ISO 29148 Clause 9 required sections:

| Section | What is checked |
| --- | --- |
| Introduction | Purpose, scope, product overview, definitions present. |
| References | Standards, regulations, related documents listed. |
| Specific Requirements | Functional requirements organized with formal IDs. |
| Non-Functional Requirements | Performance, security, reliability, usability covered. |
| Interface Requirements | External, user, hardware, software, communication interfaces. |
| Design Constraints | Standards compliance, platform limitations documented. |
| Verification Requirements | V&V methods assigned per requirement. |
| Appendices | Traceability matrix, analysis models included. |

Each section scores Present (1.0), Partial (0.5), or Missing (0.0).

### Step 3: Score Individual Requirements

Every requirement in the PRD is evaluated against the 9 quality criteria:

1. **Necessary** -- traces to a stakeholder need or business objective.
2. **Implementation-free** -- states what, not how.
3. **Unambiguous** -- only one interpretation is possible.
4. **Consistent** -- does not contradict other requirements.
5. **Complete** -- sufficient detail for implementation.
6. **Singular** -- one requirement per statement.
7. **Feasible** -- achievable within stated constraints.
8. **Traceable** -- has a source reference (StRS/SyRS ID or stakeholder).
9. **Verifiable** -- can be tested, inspected, analyzed, or demonstrated.

Each requirement scores 0-9 based on criteria met. The auditor calculates the average quality score across all requirements.

### Step 4: Assess Traceability Coverage

The auditor checks whether requirements have formal IDs, source attributes linking to upstream documents, and forward traceability to downstream artifacts. If StRS or SyRS documents are available, the auditor verifies coverage and identifies orphan requirements (no source) and orphan sources (no forward link).

### Step 5: Assess V&V Coverage

The auditor determines what percentage of requirements have an assigned verification method (Inspection, Analysis, Demonstration, or Test) and whether a verification plan section exists in the PRD.

### Step 6: Calculate Composite Score and Generate Report

The composite score (0-100) is calculated using weighted components:

| Component | Weight |
| --- | --- |
| Structural Compliance | 25% |
| Requirement Quality | 35% |
| Traceability Coverage | 20% |
| V&V Coverage | 20% |

The auditor saves the full validation report and presents you with the overall score, top critical findings, and recommended remediation priority.

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| Validation report | `{audit_artifacts}/prd-iso-validation-{date}.md` | Detailed compliance report with per-requirement scoring. |
| Composite score | In report summary | 0-100 score across four weighted dimensions. |
| Per-requirement breakdown | In report body | Each requirement scored against 9 quality criteria. |

:::tip[Score Interpretation]
A score of 90-100 means your PRD is audit-ready. Scores of 70-89 indicate targeted fixes are needed. Below 70, consider running the `enrich-prd` workflow to add missing ISO sections and requirement attributes before re-validating.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| Score is low because StRS/SyRS do not exist | Traceability scores will be reduced without upstream documents. Create the StRS and SyRS first, then re-validate for an accurate traceability assessment. |
| Many requirements fail the "implementation-free" criterion | Review flagged requirements and rewrite to state what the system must do rather than how it should be built. Then re-validate. |
| Report is very long for a large PRD | The report covers every requirement individually. Focus on the summary section and the requirements flagged as scoring below 5/9 for immediate attention. |
