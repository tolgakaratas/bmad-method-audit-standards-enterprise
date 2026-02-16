# Checklist Enforcement Rules

Rules governing how audit checklists are applied, enforced, and reported. This document defines the enforcement model for all standards managed by the Audit Standards Enterprise module.

---

## 1. Core Rule: Active Standard = Mandatory Checklist

**When a standard is listed in `audit_active_standards`, ALL checklist items for that standard are mandatory. There are no exceptions.**

This means:

- Every checklist item MUST be evaluated (PASS, FAIL, or N/A with documented justification).
- No item may be skipped without a justification referencing a specific exclusion clause in the standard.
- A single CRITICAL FAIL is sufficient to fail the entire audit.
- "We ran out of time" is not a valid reason to skip items.
- "It doesn't apply to our project" requires a documented justification citing why, referencing the standard's own scoping or tailoring provisions.

---

## 2. Enforcement Levels

The module supports two enforcement levels, configured via `audit_enforcement_level` in the project configuration.

### Strict Mode (`strict`)

| Aspect | Behavior |
|--------|----------|
| CRITICAL FAIL | **Blocks** phase gate progression. No waiver possible without project sponsor sign-off. |
| HIGH FAIL | **Blocks** phase gate progression. Requires remediation or formal waiver. |
| MEDIUM FAIL | Does not block. Tracked in remediation backlog. |
| LOW FAIL | Does not block. Advisory only. |
| Overall Result | PASS only if zero CRITICAL and zero HIGH findings. |
| Score Threshold | N/A -- binary pass/fail based on severity. |

### Advisory Mode (`advisory`)

| Aspect | Behavior |
|--------|----------|
| CRITICAL FAIL | **Warning** issued. Formal waiver required to proceed. |
| HIGH FAIL | **Warning** issued. Waiver with risk acceptance to proceed. |
| MEDIUM FAIL | Noted in report. No action required to proceed. |
| LOW FAIL | Noted in report. Informational only. |
| Overall Result | PASS with conditions if waivers are granted for all CRITICAL/HIGH items. |
| Score Threshold | Minimum 70% compliance score to proceed (configurable). |

---

## 3. Waiver Process (Advisory Mode)

When operating in advisory mode, CRITICAL and HIGH findings may be waived through a formal process. Waivers are NEVER available in strict mode for CRITICAL findings.

### Waiver Request Format

```markdown
## Waiver Request

- **Waiver ID:** WVR-<standard-code>-<sequence>
- **Date:** <ISO 8601 timestamp>
- **Requestor:** <name/role>
- **Finding Reference:** <finding ID from audit report>
- **Severity:** <CRITICAL|HIGH>
- **Standard:** <standard designation>
- **Clause/Control:** <specific clause or control number>

### Justification
<Detailed explanation of why the requirement cannot be met>

### Risk Assessment
- **Likelihood of Negative Impact:** <HIGH|MEDIUM|LOW>
- **Potential Impact:** <description of what could go wrong>
- **Mitigating Controls:** <compensating controls in place, if any>

### Compensating Controls
<Alternative controls or measures that partially address the requirement>

### Expiration
- **Waiver Valid Until:** <date or milestone>
- **Re-evaluation Trigger:** <condition that requires re-assessment>

### Approval
- **Approver:** <name/role -- must be project sponsor or designated authority>
- **Approval Date:** <ISO 8601 timestamp>
- **Signature/Confirmation:** <method of approval>
```

### Waiver Rules

1. Waivers MUST be documented in the audit artifact directory under `waivers/`.
2. Waivers have an expiration date or milestone trigger. They do not persist indefinitely.
3. Each waiver MUST include compensating controls or an explicit acceptance of residual risk.
4. Waivers for CRITICAL findings require project sponsor approval.
5. Waivers for HIGH findings require at minimum the technical lead's approval.
6. Waivers MUST be referenced in the audit report alongside the original finding.
7. Expired waivers revert findings to their original severity in the next audit cycle.

---

## 4. Checklist Item Structure

Every checklist item follows a standardized structure to ensure consistent evaluation.

### Item Fields

| Field | Description | Required |
|-------|-------------|----------|
| **Item ID** | Unique identifier: `CHK-<standard>-<clause>-<seq>` | Yes |
| **Standard Clause** | Specific clause, section, or control reference | Yes |
| **Control Description** | What the item checks, in plain language | Yes |
| **Normative Keyword** | SHALL, SHOULD, or MAY from the standard text | Yes |
| **Evidence Requirement** | What evidence must be provided to pass | Yes |
| **Status** | PASS, FAIL, or N/A | Yes |
| **Evidence Provided** | Actual evidence observed (file:line, artifact reference) | If PASS or FAIL |
| **Justification** | Reason for N/A or context for FAIL | If N/A or FAIL |
| **Remediation** | Required action to achieve PASS | If FAIL |
| **Severity if FAIL** | CRITICAL, HIGH, MEDIUM, or LOW | Yes |

### Checklist Item Template

```markdown
#### CHK-<standard>-<clause>-<seq>

| Field | Value |
|-------|-------|
| **Clause** | <standard> Clause <number>: <title> |
| **Control** | <plain language description> |
| **Keyword** | SHALL / SHOULD / MAY |
| **Evidence Required** | <what must be shown to pass> |
| **Status** | PASS / FAIL / N/A |
| **Evidence** | <file:line or artifact reference> |
| **Justification** | <if N/A or FAIL> |
| **Remediation** | <if FAIL: specific action to fix> |
| **Severity** | CRITICAL / HIGH / MEDIUM / LOW |
```

### N/A Justification Requirements

Marking an item as N/A (Not Applicable) requires:

1. A reference to the standard's own scoping or tailoring clause that permits exclusion.
2. A statement explaining why the control does not apply to this specific project.
3. Confirmation that no alternative clause covers the same concern.

Invalid N/A justifications:
- "Not relevant" (too vague)
- "Will address later" (deferral, not exclusion)
- "Too complex" (not a scoping reason)
- "Team decided to skip" (not a standards-based justification)

---

## 5. Escalation Procedures

When findings remain unresolved, the following escalation path applies.

### Escalation Levels

| Level | Trigger | Action | Timeline |
|-------|---------|--------|----------|
| **L1 - Standard** | Finding recorded in audit report | Assigned to artifact owner for remediation | Immediate |
| **L2 - Escalated** | No remediation after one sprint/iteration | Escalated to technical lead, included in sprint retrospective | +1 sprint |
| **L3 - Critical** | No remediation after two sprints, OR any CRITICAL finding unaddressed for 5 business days | Escalated to project sponsor, compliance review meeting triggered | +2 sprints or +5 days |
| **L4 - Executive** | CRITICAL finding persists past L3 timeline | Formal non-compliance report to executive stakeholder, project risk register updated | +3 sprints |

### Escalation Report Format

```markdown
## Escalation Notice

- **Escalation Level:** L<1-4>
- **Date:** <ISO 8601>
- **Finding ID:** <reference>
- **Original Audit Date:** <date>
- **Days Unresolved:** <count>
- **Current Owner:** <name/role>
- **Escalated To:** <name/role>
- **Required Action:** <specific action with deadline>
```

---

## 6. Audit Report Format

Every audit execution produces a report following this format.

### Report Header

```markdown
# Audit Report: <Audit Title>

| Field | Value |
|-------|-------|
| **Report ID** | AUD-<standard>-<YYYYMMDD>-<seq> |
| **Date** | <ISO 8601 timestamp> |
| **Auditor** | <identifier> |
| **Standard(s)** | <standard designation(s)> |
| **Enforcement Level** | strict / advisory |
| **Scope** | <artifacts and documents assessed> |
| **Module Version** | <audit module version> |
```

### Findings Summary Table

```markdown
## Findings Summary

| Severity | Count | Blocking | IDs |
|----------|-------|----------|-----|
| CRITICAL | <n> | Yes | <list> |
| HIGH | <n> | Yes (strict) / Waivable (advisory) | <list> |
| MEDIUM | <n> | No | <list> |
| LOW | <n> | No | <list> |
| **Total** | **<n>** | | |
```

### Overall Result

```markdown
## Overall Result

| Metric | Value |
|--------|-------|
| **Result** | PASS / FAIL / CONDITIONAL PASS |
| **Compliance Score** | <percentage> |
| **Items Assessed** | <count> |
| **Items Passed** | <count> |
| **Items Failed** | <count> |
| **Items N/A** | <count> |
| **Waivers Granted** | <count> (advisory mode only) |
```

---

## 7. Partial Compliance Scoring

When a score is computed, it follows these rules.

### Score Calculation

```
Compliance Score = (Items Passed / (Items Assessed - Items N/A)) * 100
```

### Score Interpretation

| Score Range | Interpretation | Action |
|-------------|---------------|--------|
| 100% | Full compliance | No action required |
| 90-99% | Near compliance | Remediate remaining items within current iteration |
| 70-89% | Partial compliance | Remediation plan required, may proceed in advisory mode only |
| 50-69% | Significant gaps | Remediation sprint required, cannot proceed in strict mode |
| Below 50% | Non-compliant | Full remediation effort required, project risk escalation triggered |

### Score vs Severity Override

**A high compliance score does NOT override severity-based blocking.** For example:

- 98% compliance score with one CRITICAL finding = **FAIL** in strict mode.
- The score is a supplementary metric. Severity-based rules always take precedence.

### Threshold Configuration

The minimum compliance score for advisory mode progression is configurable:

```yaml
# In project audit configuration
audit_score_threshold: 70  # default, percentage
```
