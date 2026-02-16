---
name: 'step-e-02-quality-pass'
description: 'Quality criteria pass for all SyRS requirements - verify each requirement against the 9 ISO 29148 quality criteria'

# File References
thisStepFile: './step-e-02-quality-pass.md'
outputFile: '{audit_artifacts}/syrs-{{project_name}}.md'
checklistFile: '{installed_path}/checklist.md'

# Task References
advancedElicitationTask: '{project-root}/_bmad/core/workflows/advanced-elicitation/workflow.xml'
partyModeWorkflow: '{project-root}/_bmad/core/workflows/party-mode/workflow.md'
---

# Enhancement Step 2: Quality Criteria Pass

## STEP GOAL:

Perform a systematic quality criteria pass on ALL requirements in the SyRS. Each requirement is evaluated against the 9 ISO 29148 quality criteria, and any deficiencies are flagged for correction.

## PREREQUISITES:

- A completed or enhanced SyRS document must exist at `{outputFile}`
- Load the complete existing SyRS before proceeding

## QUALITY CRITERIA (per ISO 29148):

For EVERY requirement in the SyRS, verify:

1. **Necessary** - The requirement is essential for system success; removing it would create a gap
2. **Appropriate** - The requirement is at the correct level of abstraction (system level, not implementation or stakeholder level)
3. **Unambiguous** - The requirement has only one possible interpretation
4. **Complete** - The requirement is fully stated with all necessary information including conditions and constraints
5. **Singular** - The requirement addresses exactly one thing (atomic)
6. **Feasible** - The requirement is technically achievable within known constraints
7. **Verifiable** - The requirement can be verified by Inspection, Analysis, Demonstration, or Test with clear pass/fail criteria
8. **Correct** - The requirement accurately represents the stakeholder need it traces to
9. **Conforming** - The requirement conforms to the SyRS template format and ISO 29148 standard

## QUALITY PASS PROCESS:

### 1. Systematic Review

Process requirements by category:
- SYS-FUNC-### (Functional)
- SYS-IF-### (Interface)
- SYS-PERF-### (Performance)
- SYS-USAB-### (Usability)
- SYS-SEC-### (Security)
- SYS-OPS-### (Operations)
- SYS-MODE-### (Modes)
- SYS-PHYS-### (Physical)
- SYS-ENV-### (Environment)
- SYS-INFO-### (Information Management)
- SYS-POL-### (Policy)
- SYS-LIFE-### (Lifecycle)
- SYS-CON-### (Constraints)

### 2. For Each Requirement

- Evaluate against all 9 quality criteria
- Flag any criteria that fail
- Propose corrected wording for failing requirements
- Present findings to user for approval

### 3. Quality Report

Generate a quality assessment report:

```
**SyRS Quality Assessment**
- Total requirements reviewed: {{count}}
- Requirements passing all 9 criteria: {{count}} ({{percentage}}%)
- Requirements with issues: {{count}}
- Most common issue: {{issue_type}}

**Issues by Criterion:**
| Criterion | Failing Requirements | Percentage |
|-----------|---------------------|------------|
| Necessary | {{count}} | {{pct}}% |
| Appropriate | {{count}} | {{pct}}% |
| Unambiguous | {{count}} | {{pct}}% |
| Complete | {{count}} | {{pct}}% |
| Singular | {{count}} | {{pct}}% |
| Feasible | {{count}} | {{pct}}% |
| Verifiable | {{count}} | {{pct}}% |
| Correct | {{count}} | {{pct}}% |
| Conforming | {{count}} | {{pct}}% |
```

### 4. Apply Corrections

For each failing requirement:
- Present the issue and proposed correction
- Get user approval
- Update the requirement in the document
- Update the verification summary table if V&V method changed

### 5. Update Document

After all corrections:
- Update frontmatter version
- Record quality pass completion in frontmatter
- Update any affected traceability entries

## COMPLETION:

After the quality pass is complete, present:

"**Quality Pass Complete**

- {{pass_count}}/{{total_count}} requirements now pass all 9 quality criteria
- {{fixed_count}} requirements were corrected during this pass
- Document version updated to {{new_version}}

[D] Done - Quality pass complete"
