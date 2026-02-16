# Validation Step: Validate StRS Against ISO 29148 Clause 7

**Purpose:** Comprehensive validation of an existing StRS document against all ISO 29148 Clause 7 requirements.

## Sequence

### 1. Load StRS and Checklist
- Load StRS from {audit_artifacts}/strs-{{project_name}}.md
- Load checklist from {installed_path}/checklist.md
- Load KB fragments: strs-clause-7-guide, requirement-quality-criteria

### 2. Structural Validation
Check every ISO 29148 Clause 7 mandatory section exists with substantive content.

### 3. Per-Requirement Quality Validation
Apply 9 quality criteria to each requirement.

### 4. Cross-Section Consistency
Verify terminology, scope, and priority consistency across all sections.

### 5. Downstream Readiness
Assess whether StRS provides sufficient input for PRD/SRS creation.

### 6. Generate Validation Report
Produce detailed report with:
- Section-by-section compliance status
- Per-requirement quality scores
- Consistency findings
- Overall compliance score (0-100)
- Remediation plan for any failures

### 7. Present Results
Show report with PASS/FAIL/CONDITIONS decision.
