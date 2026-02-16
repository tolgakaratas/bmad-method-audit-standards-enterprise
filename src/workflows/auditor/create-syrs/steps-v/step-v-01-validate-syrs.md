---
name: 'step-v-01-validate-syrs'
description: 'Comprehensive SyRS validation against ISO 29148 Clause 8 - full document audit without modification'

# File References
thisStepFile: './step-v-01-validate-syrs.md'
outputFile: '{audit_artifacts}/syrs-{{project_name}}.md'
checklistFile: '{installed_path}/checklist.md'
---

# Validation Step 1: Comprehensive SyRS Validation

## STEP GOAL:

Perform a comprehensive, read-only validation of an existing System Requirements Specification against ISO 29148 Clause 8. This validation produces an audit report without modifying the source document. It is used to assess compliance, identify gaps, and generate findings for review.

## PREREQUISITES:

- A completed SyRS document must exist at `{outputFile}`
- Load the complete existing SyRS before proceeding
- Load the checklist from `{checklistFile}`

## VALIDATION SCOPE:

This validation covers all aspects of ISO 29148 Clause 8 compliance:

### 1. Document Structure Validation

Verify the SyRS contains all required sections per ISO 29148 Clause 8:

- Section 1: Introduction (purpose, scope, overview, glossary)
- Section 2: References
- Section 3: System Requirements (3.1 through 3.13)
- Section 4: Verification (methods, summary table, TEA integration)
- Section 5: Assumptions and Dependencies
- Section 6: Traceability (StRS and PRD matrices)
- Appendices (glossary, requirements index)

### 2. Requirements Completeness Validation

For each requirement section, verify:

- All requirements use proper identifier format (SYS-FUNC-###, SYS-IF-###, etc.)
- All requirements have Enterprise attributes (priority, source, V&V method)
- No placeholder text remains ({{...}} patterns)
- Requirements are organized logically by category/group

### 3. Requirements Quality Validation

Sample requirements from each category and evaluate against the 9 quality criteria:

1. Necessary
2. Appropriate
3. Unambiguous
4. Complete
5. Singular
6. Feasible
7. Verifiable
8. Correct
9. Conforming

### 4. Verification Plan Validation

- Every requirement has an assigned verification method
- Verification methods are appropriate to requirement types
- Verification summary table is complete (no gaps)
- Pass/fail criteria are defined
- TEA module integration is documented

### 5. Traceability Validation

- Every system requirement traces to at least one source (StRS or PRD)
- No orphan requirements (requirements without source)
- No coverage gaps (all StRS/PRD requirements addressed)
- Traceability matrices are complete and accurate

### 6. Cross-Section Consistency Validation

- No conflicting requirements between sections
- Terminology is consistent throughout
- Identifier numbering is sequential and gap-free
- All cross-references between sections are valid
- Performance aligns with functional requirements
- Security aligns with interface requirements
- Operational requirements align with system modes

### 7. ISO 29148 Clause 8 Specific Checks

- System purpose and scope clearly differentiated from product scope
- System context includes external entities and boundaries
- Functional requirements are at system level (not product level)
- Performance requirements have measurable targets
- Security requirements are at system level (not implementation level)
- System modes and states include transition conditions
- Physical characteristics addressed (or explicitly N/A)
- Lifecycle sustainability covers maintenance, evolution, AND decommission

## VALIDATION REPORT:

Generate a comprehensive validation report:

```markdown
# SyRS Validation Report

**Document:** {{document_path}}
**Validated:** {{current_date}}
**Validator:** {{user_name}} + ASE Audit Module
**Standard:** ISO/IEC/IEEE 29148:2018 Clause 8

## Executive Summary

**Overall Compliance:** [COMPLIANT / PARTIALLY COMPLIANT / NON-COMPLIANT]
**Total Requirements:** {{count}}
**Critical Findings:** {{count}}
**Minor Findings:** {{count}}
**Recommendations:** {{count}}

## Section-by-Section Compliance

| Section | Status | Findings |
|---------|--------|----------|
| 1. Introduction | [Pass/Fail] | {{count}} findings |
| 2. References | [Pass/Fail] | {{count}} findings |
| 3.1 Functional | [Pass/Fail] | {{count}} findings |
| 3.2 Interfaces | [Pass/Fail] | {{count}} findings |
| 3.3 Performance | [Pass/Fail] | {{count}} findings |
| 3.4 Usability | [Pass/Fail] | {{count}} findings |
| 3.5 Security | [Pass/Fail] | {{count}} findings |
| 3.6 Operations | [Pass/Fail] | {{count}} findings |
| 3.7 Modes | [Pass/Fail] | {{count}} findings |
| 3.8 Physical | [Pass/Fail] | {{count}} findings |
| 3.9 Environment | [Pass/Fail] | {{count}} findings |
| 3.10 Info Mgmt | [Pass/Fail] | {{count}} findings |
| 3.11 Policy | [Pass/Fail] | {{count}} findings |
| 3.12 Lifecycle | [Pass/Fail] | {{count}} findings |
| 3.13 Constraints | [Pass/Fail] | {{count}} findings |
| 4. Verification | [Pass/Fail] | {{count}} findings |
| 5. Assumptions | [Pass/Fail] | {{count}} findings |
| 6. Traceability | [Pass/Fail] | {{count}} findings |

## Requirement Quality Assessment

- Sample size: {{count}} requirements
- Pass rate: {{percentage}}%
- Common issues: [list]

## Traceability Assessment

- StRS coverage: {{percentage}}%
- PRD coverage: {{percentage}}%
- Orphan requirements: {{count}}

## Critical Findings

[Numbered list of critical findings that must be addressed]

## Minor Findings

[Numbered list of minor findings that should be addressed]

## Recommendations

[Numbered list of recommendations for improvement]

## Checklist Results

[Complete checklist with all items marked pass/fail]
```

## COMPLETION:

Present the validation report and offer options:

"**SyRS Validation Complete**

**Overall Compliance:** [status]
**Critical Findings:** {{count}}
**Minor Findings:** {{count}}

[V] View full validation report
[E] Enter enhancement mode to address findings
[D] Done - Validation complete"

## RULES:

- This is a READ-ONLY validation - do NOT modify the source document
- All findings must reference specific requirement IDs or section numbers
- Critical findings are issues that prevent ISO 29148 compliance
- Minor findings are issues that reduce quality but do not prevent compliance
- Recommendations are suggestions for improvement beyond minimum compliance
