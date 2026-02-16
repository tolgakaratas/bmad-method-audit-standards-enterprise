---
title: "Enforcement Model"
description: "How ASE enforces zero-tolerance compliance with evidence-based findings"
---

ASE uses a zero-tolerance enforcement model where every active standard is fully enforced through mandatory checklists, evidence-based findings, and structured remediation. This page explains how enforcement works, what happens when checks fail, and how findings are structured.

## Zero-Tolerance Principle

The core rule is simple: when a standard is listed in `audit_active_standards`, all checklist items for that standard are mandatory. There are no implicit exceptions.

Every checklist item must be evaluated as PASS, FAIL, or N/A. Marking an item N/A requires a documented justification citing the standard's own scoping or tailoring provisions. "We ran out of time" or "it doesn't apply" without a standards-based reference are not valid justifications.

This principle ensures that compliance is binary and auditable. Either the standard is active and fully enforced, or it is not active. There is no middle ground where some items are selectively skipped.

## Two Enforcement Levels

ASE supports two enforcement levels that control what happens when checklist items fail. The level is set via the `audit_enforcement_level` configuration variable.

| Level | Behavior | Use Case |
| --- | --- | --- |
| `strict` | FAIL blocks progression. No waivers for CRITICAL findings. | Regulated industries, formal audits, compliance certification |
| `advisory` | FAIL produces a warning. Documented waivers allow progression. | Learning, adoption, exploration, early-stage projects |

### Strict Mode

In strict mode, CRITICAL and HIGH findings block phase gate progression. No waiver process exists for CRITICAL findings, meaning they must be remediated before the project can advance.

| Finding Severity | Blocks Progression | Waiver Available |
| --- | --- | --- |
| CRITICAL | Yes | No |
| HIGH | Yes | Requires formal waiver with project sponsor sign-off |
| MEDIUM | No | Tracked in remediation backlog |
| LOW | No | Advisory only |

The overall result is PASS only if zero CRITICAL and zero HIGH findings exist.

### Advisory Mode

In advisory mode, findings produce warnings instead of hard blocks. CRITICAL and HIGH findings can be formally waived through a documented process that includes risk assessment, compensating controls, and approver sign-off.

| Finding Severity | Blocks Progression | Waiver Available |
| --- | --- | --- |
| CRITICAL | Warning issued | Yes, with project sponsor approval |
| HIGH | Warning issued | Yes, with technical lead approval |
| MEDIUM | Noted in report | No action required to proceed |
| LOW | Noted in report | Informational only |

Advisory mode also uses a minimum compliance score threshold (default 70%) that must be met to proceed, even with waivers granted.

:::tip[Choosing an Enforcement Level]
Start with `advisory` when first adopting ASE. This lets your team learn the standards and build compliance habits without blocking delivery. Switch to `strict` when you are ready for formal audits or when regulatory requirements demand it.
:::

## Finding Severity Levels

Every finding produced by ASE is classified into one of four severity levels. Severity determines blocking behavior, escalation timelines, and remediation priority.

| Severity | Meaning | Remediation Expectation |
| --- | --- | --- |
| CRITICAL | Standard violation that fundamentally undermines compliance. | Must fix immediately. Cannot proceed in strict mode. |
| HIGH | Significant gap that materially affects compliance posture. | Should fix before next gate. Blocks in strict mode. |
| MEDIUM | Improvement needed to reach full compliance. | Plan fix within current or next iteration. |
| LOW | Advisory observation for incremental improvement. | Consider fixing when convenient. |

Severity classification is based on the normative keyword in the standard (SHALL violations are typically CRITICAL or HIGH, SHOULD violations are typically MEDIUM, MAY violations are typically LOW) and the potential downstream impact of non-compliance.

## Evidence-Based Findings

Every ASE finding is backed by concrete evidence. The module does not produce vague observations like "requirements could be improved." Instead, each finding follows the Finding-Evidence-Recommendation pattern.

### Finding-Evidence-Recommendation Pattern

Each finding contains three components.

**Finding**: A clear statement of what was observed, referencing the specific standard, clause, and control that is not satisfied.

**Evidence**: Exact references to the artifacts examined, including file paths and line numbers where the issue was observed. Evidence answers the question: "Where exactly is the problem?"

**Recommendation**: Specific, actionable remediation steps that explain exactly what to change to achieve compliance. Recommendations answer the question: "What exactly should I do to fix this?"

### Example Finding

```
Finding: FR-AUTH-003 fails the Singular criterion (ISO 29148 Clause 5.2.7).
         The requirement combines authentication AND session management
         into a single statement.

Evidence: docs/prd.md:142 -- "The system shall authenticate users and
          maintain their session for 30 minutes of inactivity."

Recommendation: Split into two requirements:
  1. FR-AUTH-003: "The system shall authenticate users using
     multi-factor authentication."
  2. FR-SESS-001: "The system shall maintain user sessions for
     30 minutes of inactivity, after which re-authentication
     is required."
```

## How Checklists Work

Checklists are the primary enforcement mechanism in ASE. Each workflow has a mandatory checklist that must be completed before the workflow output is considered valid.

### Checklist Item Structure

Every checklist item contains a standardized set of fields.

| Field | Description |
| --- | --- |
| Item ID | Unique identifier in the format `CHK-<standard>-<clause>-<seq>` |
| Standard Clause | Specific clause or control reference from the standard |
| Control Description | Plain-language description of what the item checks |
| Normative Keyword | SHALL, SHOULD, or MAY from the standard text |
| Evidence Requirement | What evidence must be provided to pass |
| Status | PASS, FAIL, or N/A (set during audit) |
| Evidence Provided | Actual evidence observed, with file and line references |
| Remediation | Required action to achieve PASS (populated if FAIL) |
| Severity if FAIL | CRITICAL, HIGH, MEDIUM, or LOW |

### Evaluation Rules

Each item is evaluated independently. PASS requires the evidence requirement to be fully satisfied with documented proof. FAIL requires the auditor to record what evidence was expected, what was actually found, and what specific remediation is needed. N/A requires a justification citing the standard's scoping provisions.

:::note[N/A Justification]
Marking an item N/A requires three things: a reference to the standard's own scoping clause that permits exclusion, a statement explaining why the control does not apply, and confirmation that no alternative clause covers the same concern. Vague justifications like "not relevant" or "too complex" are rejected.
:::

## Compliance Scoring

When a compliance score is computed, it follows a specific formula and interpretation scale.

### Score Calculation

```
Compliance Score = (Items Passed / (Items Assessed - Items N/A)) * 100
```

### Score Interpretation

| Score Range | Interpretation | Action Required |
| --- | --- | --- |
| 100% | Full compliance | None |
| 90-99% | Near compliance | Remediate remaining items within current iteration |
| 70-89% | Partial compliance | Remediation plan required. May proceed in advisory mode only. |
| 50-69% | Significant gaps | Remediation sprint required. Cannot proceed in strict mode. |
| Below 50% | Non-compliant | Full remediation effort required. Project risk escalation triggered. |

:::caution[Score Does Not Override Severity]
A high compliance score does not override severity-based blocking. A project at 98% compliance with one CRITICAL finding is still FAIL in strict mode. The score is a supplementary metric. Severity-based rules always take precedence.
:::

## Audit Report Structure

Every audit execution produces a structured report that serves as the official compliance record. The report contains a header (report ID, date, auditor, standards, enforcement level, scope), a findings summary table (counts by severity with blocking status), the overall result (PASS/FAIL/CONDITIONAL PASS with compliance score), and detailed findings with evidence and remediation for each failed item.

Reports are stored in the `audit_artifacts` directory and follow a naming convention that includes the standard code and date, making them easy to locate and compare across audit cycles.

## Reproducibility and Escalation

Because every finding cites exact standard clauses, control references, and file-line evidence, any auditor can reproduce the assessment. Running the same workflow against the same artifacts will produce consistent results. This makes ASE findings suitable for formal audit documentation and regulatory submission.

### Escalation Path

Unresolved findings follow a four-level escalation path based on time elapsed without remediation.

| Level | Trigger | Escalated To |
| --- | --- | --- |
| L1 Standard | Finding recorded in audit report | Artifact owner for immediate remediation |
| L2 Escalated | No remediation after one sprint | Technical lead, included in sprint retrospective |
| L3 Critical | No remediation after two sprints, or CRITICAL unaddressed for 5 business days | Project sponsor, compliance review meeting triggered |
| L4 Executive | CRITICAL finding persists past L3 timeline | Executive stakeholder, project risk register updated |
