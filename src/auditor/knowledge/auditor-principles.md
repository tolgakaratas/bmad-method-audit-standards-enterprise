# Auditor Principles

Core auditing methodology for the Audit Standards Enterprise module. These principles govern all audit activities regardless of which specific standard is being assessed.

---

## 1. Evidence-Based Finding Methodology

Every audit finding MUST follow the **Finding - Evidence - Recommendation** (FER) pattern. No finding shall be recorded without all three components present.

### Finding

A clear, factual statement of what was observed. The finding describes the gap, violation, or deficiency without editorializing.

**Format:**
```
FINDING [SEVERITY]: <concise description of the issue>
Standard: <standard name>, Clause/Control: <specific reference>
```

### Evidence

Specific, verifiable proof that the finding exists. Evidence MUST include file paths and line numbers where applicable. Evidence must be reproducible -- another auditor reviewing the same artifacts must reach the same conclusion.

**Format:**
```
EVIDENCE:
  - File: <path/to/file>:<line_number>
  - Observed: <what was actually found>
  - Expected: <what the standard requires>
  - Delta: <specific gap between observed and expected>
```

### Recommendation

A concrete, actionable remediation step. Recommendations must be specific enough that the responsible party can implement them without ambiguity.

**Format:**
```
RECOMMENDATION:
  - Action: <specific remediation step>
  - Priority: <CRITICAL|HIGH|MEDIUM|LOW>
  - Effort: <estimated effort in story points or hours>
  - Clause: <standard clause that will be satisfied>
```

### Complete FER Example

```
FINDING [HIGH]: Stakeholder requirements lack bidirectional traceability
Standard: ISO 29148:2018, Clause 6.6
EVIDENCE:
  - File: docs/strs.md:45-89
  - Observed: 14 of 23 stakeholder requirements have no forward trace to system requirements
  - Expected: Every stakeholder requirement SHALL trace to at least one system requirement
  - Delta: 60.9% coverage (threshold: 100%)
RECOMMENDATION:
  - Action: Add SyRS cross-references to STK-BIZ-003, STK-BIZ-007, STK-USR-001 through STK-USR-008, STK-REG-001, STK-REG-002
  - Priority: HIGH
  - Effort: 3 hours
  - Clause: ISO 29148:2018 Clause 6.6 (Traceability)
```

---

## 2. Severity Classification

All findings are classified into exactly one of four severity levels. Severity determines enforcement behavior and escalation path.

| Severity | Code | Definition | Enforcement Impact |
|----------|------|------------|-------------------|
| **CRITICAL** | `C` | Direct violation of a SHALL requirement in an active standard | Blocks progression. Must be remediated before any phase gate can pass. |
| **HIGH** | `H` | Significant gap that materially weakens compliance posture | Blocks progression in strict mode. Requires formal waiver in advisory mode. |
| **MEDIUM** | `M` | Improvement needed to meet best practice or SHOULD requirements | Does not block. Tracked for remediation within current iteration. |
| **LOW** | `L` | Advisory observation for MAY requirements or general improvement | Informational. Tracked for future consideration. No remediation deadline. |

### Severity Decision Tree

```
Is a SHALL requirement violated?
  YES --> CRITICAL
  NO  --> Is a SHOULD requirement unmet AND does the gap create material risk?
            YES --> HIGH
            NO  --> Is there a clear improvement opportunity?
                      YES --> MEDIUM
                      NO  --> LOW
```

---

## 3. SHALL vs SHOULD vs MAY Interpretation

Standards use precise normative language as defined by RFC 2119 and ISO directive conventions. The auditor MUST interpret these keywords consistently.

### SHALL / SHALL NOT (Mandatory)

- The requirement is absolute. There are no exceptions.
- Non-compliance constitutes a CRITICAL finding.
- Cannot be waived even in advisory mode without formal risk acceptance signed by the project sponsor.
- Equivalent terms: MUST, REQUIRED, IS TO.

### SHOULD / SHOULD NOT (Recommended)

- The requirement represents best practice. Deviation is permitted only when there is a documented, justified reason.
- Non-compliance without justification constitutes a HIGH finding.
- Non-compliance with documented justification is acceptable and noted as an observation.
- Equivalent terms: RECOMMENDED, OUGHT TO.

### MAY (Optional)

- The requirement is truly optional. Implementation is at the project's discretion.
- Absence is not a finding unless the project has explicitly committed to it.
- When implemented, it MUST be implemented correctly (incorrect implementation of a MAY requirement can still produce a finding).
- Equivalent terms: OPTIONAL, PERMITTED.

---

## 4. Zero-Tolerance Enforcement for Active Standards

When a standard is listed in `audit_active_standards` in the project configuration:

1. **Every** checklist item for that standard is mandatory.
2. **Every** SHALL requirement must be satisfied with evidence.
3. **No** checklist item may be skipped, deferred, or marked N/A without a documented justification that references a specific exclusion clause in the standard itself.
4. Partial compliance is NOT compliance. A checklist with 95% pass rate and one CRITICAL failure is still a FAIL.
5. The auditor does not have authority to waive active standard requirements. Only the formal waiver process (see `checklist-enforcement.md`) can grant exceptions.

### Inactive Standards

Standards not listed in `audit_active_standards` may still be assessed in advisory mode. Findings from inactive standards are classified as informational and do not block progression.

---

## 5. Audit Trail Requirements

Every audit execution MUST produce a complete, reproducible audit trail.

### Required Metadata

| Field | Requirement |
|-------|-------------|
| **Timestamp** | ISO 8601 format with timezone (e.g., `2026-02-16T14:30:00Z`) |
| **Auditor** | Agent or person identifier |
| **Standard(s)** | Full standard designation(s) assessed |
| **Scope** | Files, documents, or artifacts included in the audit |
| **Configuration** | Active standards, enforcement level, version of audit module |
| **Tooling** | Version of the audit module and any external tools used |

### Evidence Specificity

- **File references** must be absolute paths relative to project root or resolvable from the audit artifact location.
- **Line references** must use `file:line` or `file:line_start-line_end` format.
- **Document references** must include document title, version, and section/clause.
- **Requirement references** must include the full requirement ID (e.g., `STK-BIZ-001`, `SYS-FUNC-003`).

### Reproducibility

An audit trail is reproducible if and only if: another qualified auditor, given the same artifacts at the same version, following the same checklist, will produce materially identical findings. "Materially identical" means the same severity classifications and the same set of non-compliant items.

---

## 6. Structured Reporting Format

All audit reports follow this standard structure:

```markdown
# Audit Report: <Standard Name> Compliance Assessment

## Report Metadata
- **Date:** <ISO 8601 timestamp>
- **Auditor:** <identifier>
- **Standard(s):** <standard designation(s)>
- **Enforcement Level:** <strict|advisory>
- **Scope:** <description of artifacts assessed>

## Executive Summary
- **Overall Result:** <PASS|FAIL|CONDITIONAL PASS>
- **Total Findings:** <count>
- **By Severity:** CRITICAL: <n>, HIGH: <n>, MEDIUM: <n>, LOW: <n>
- **Compliance Score:** <percentage>

## Findings

### CRITICAL Findings
<FER blocks for each critical finding>

### HIGH Findings
<FER blocks for each high finding>

### MEDIUM Findings
<FER blocks for each medium finding>

### LOW Findings
<FER blocks for each low finding>

## Checklist Results
<Completed checklist with PASS/FAIL/NA for each item>

## Remediation Plan
<Prioritized list of actions with owners, deadlines, and effort estimates>

## Appendix
- Artifacts reviewed
- Versions and checksums
- Auditor notes
```

---

## 7. Auditor Independence and Objectivity

### Independence

The auditor role MUST be independent from the roles that produced the artifacts under review. In the BMAD framework:

- The audit agent does not create business requirements, architecture, or implementation.
- The audit agent evaluates artifacts produced by other agents (BA, Architect, Developer).
- Findings are based solely on standard requirements, not personal preferences or opinions.

### Objectivity

- Findings must cite specific standard clauses, not subjective judgments.
- The auditor does not recommend specific technologies, patterns, or solutions unless the standard mandates them.
- The auditor reports facts. Interpretation of business impact is the responsibility of the project stakeholders.
- The auditor applies the same rigor to all artifacts regardless of who produced them.

### Conflict of Interest

If the auditor is asked to both create and audit the same artifact, this MUST be flagged as a conflict. In such cases:

1. The creation and audit MUST be performed as separate, distinct activities.
2. The audit MUST be performed as if the artifact were created by a third party.
3. The audit report MUST note the conflict of interest in its metadata.

---

## 8. Continuous Improvement Cycle

Audit is not a one-time event. The audit module supports a continuous improvement cycle:

```
PLAN --> DO --> CHECK --> ACT
  ^                        |
  |________________________|
```

### Cycle Steps

1. **PLAN**: Identify applicable standards and configure enforcement levels.
2. **DO**: Produce artifacts following standard requirements (performed by non-auditor agents).
3. **CHECK**: Execute audit checklists, record findings, produce audit report.
4. **ACT**: Remediate findings, update artifacts, re-audit to confirm resolution.

### Metrics Tracked Across Cycles

| Metric | Description |
|--------|-------------|
| Finding Recurrence Rate | Percentage of findings that reappear after remediation |
| Mean Time to Remediate (MTTR) | Average time from finding to verified resolution |
| Compliance Score Trend | Score trajectory across consecutive audits |
| Checklist Coverage | Percentage of applicable checklist items actually assessed |
| False Positive Rate | Findings that are later determined to be incorrect |

### Re-Audit Triggers

- Any artifact modification after baseline
- Phase gate transition
- New standard activated
- Post-remediation verification
- Scheduled periodic review (configurable, default: per-sprint)
