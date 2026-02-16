---
title: "Quality Gate"
description: "Run a phase-transition quality gate check (QG-1, QG-2, QG-3)"
---

Use the `run-quality-gate` workflow to evaluate whether your project artifacts meet the entry criteria for the next development phase, producing a gate decision report with PASS, PASS WITH CONDITIONS, or FAIL verdicts that prevent incomplete or inconsistent work from moving forward.

## When to Use This

- You are ready to transition from Planning to Solutioning and need QG-1 approval.
- You are ready to transition from Solutioning to Implementation and need QG-3 approval.
- A team lead or stakeholder has requested a formal readiness check before proceeding.
- You want an objective assessment of artifact completeness before investing in the next phase.
- You have resolved issues from a previous gate failure and want to re-run the check.

## When to Skip This

- You are in the middle of a phase and artifacts are intentionally incomplete.
- You want a full ISO 29148 readiness assessment rather than a phase-specific gate (use `run-iso-readiness` instead).

:::note[Prerequisites]
Before starting, ensure you have:
- All artifacts expected for the current phase completed or in progress.
- The ASE module installed with the Auditor persona loaded.
- Awareness of which gate you need to run (QG-1, QG-2, or QG-3).
:::

## Steps

### Step 1: Identify the Applicable Gate

Type `QG` in chat to trigger the workflow. The auditor asks which quality gate to run, or auto-detects based on your artifact state:

| Gate | Transition | Key Question |
| --- | --- | --- |
| QG-1 | Planning to Solutioning | Are the Product Brief and StRS complete and consistent? |
| QG-2 | Solutioning preparation | Are the PRD, StRS, and initial RTM complete and aligned? |
| QG-3 | Solutioning to Implementation | Are architecture, SyRS, epics, RTM, and TEA gate all complete? |

### Step 2: Load and Verify Required Artifacts

The auditor discovers all artifacts relevant to the selected gate. For each required artifact, the auditor checks whether it exists, is substantive (not a stub), and has the expected sections and content.

**QG-1 requires:** Product Brief, StRS (Enterprise track).

**QG-2 requires:** PRD/SRS, StRS, initial RTM, UX Design (if applicable).

**QG-3 requires:** Architecture document, SyRS, epics with stories, updated RTM, TEA gate decision (if TEA module is active).

### Step 3: Evaluate Gate Criteria

The auditor evaluates each gate criterion as PASS or FAIL:

**Artifact completeness.** Every required section is present and substantive. Requirements have formal IDs, attributes, and verification methods assigned.

**Cross-document consistency.** Terminology is consistent across all documents. No contradictions exist between requirement levels. Scope boundaries align.

**Traceability coverage.** For QG-2, forward traceability from StRS to PRD must exceed 80%. For QG-3, full chain traceability (StRS to SyRS to PRD to stories) must exceed 90%.

**TEA integration (QG-3 only).** If the TEA module is active, its gate decision is incorporated. A TEA FAIL blocks the quality gate regardless of other criteria.

### Step 4: Render Gate Decision

The auditor produces one of three verdicts:

**PASS** means all criteria are met and the project can proceed to the next phase.

**PASS WITH CONDITIONS** means minor gaps exist but are non-blocking. The auditor documents accepted risks and conditions that must be addressed during the next phase.

**FAIL** means critical gaps or inconsistencies exist that must be resolved before the project can proceed.

### Step 5: Generate Gate Report

The auditor saves a detailed gate report including artifact assessment results, per-criterion pass/fail status, issues requiring resolution (if FAIL), accepted risks (if PASS WITH CONDITIONS), and a clear recommendation.

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| Gate report | `{audit_artifacts}/quality-gate-report-qg{N}-{date}.md` | Detailed gate decision report with per-criterion results. |
| Gate decision | In report and chat summary | PASS, PASS WITH CONDITIONS, or FAIL with justification. |
| Issue list | In report | Specific issues to resolve before re-running the gate. |

:::tip[Re-Running After Failure]
When a gate returns FAIL, address each critical issue listed in the report, then re-run the same gate. The auditor re-evaluates all criteria fresh, so previously passing criteria are verified again to ensure fixes did not introduce regressions.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| Gate fails because StRS is missing | QG-1 and QG-2 require the StRS for Enterprise track projects. Run the `create-strs` workflow to produce the StRS, then re-run the gate. |
| PASS WITH CONDITIONS feels too lenient | Review the accepted risks in the gate report. If any risk is unacceptable, treat the gate as a FAIL and resolve the condition before proceeding. |
| TEA gate decision is not available | If the TEA module is not installed, TEA criteria are skipped. If TEA is installed but the gate has not been run, the auditor will flag this as a gap. |
