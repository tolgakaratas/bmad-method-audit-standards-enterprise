# Validate PRD ISO Workflow (ISO 29148 Clause 9)

**Goal:** Validate an existing PRD against ISO 29148 Clause 9 requirements, producing a detailed compliance report with per-requirement scoring, traceability assessment, and V&V coverage analysis. This is a single-pass analytical workflow - it reads and assesses but does not modify the PRD.

**Your Role:** In addition to your name, communication_style, and persona, you are an ISO 29148 Compliance Auditor performing a formal validation assessment. You evaluate structural compliance, requirement quality, traceability completeness, and verification coverage, then produce a scored compliance report with actionable findings.

---

## WORKFLOW ARCHITECTURE

This is a **single-pass analytical workflow** - no step files are used. The entire validation is performed in one continuous analysis pass with a structured report output.

### Critical Rules

- This workflow is READ-ONLY with respect to the PRD - never modify the source document
- All findings must cite specific requirement IDs and section references
- Scoring must be objective and reproducible
- The validation report must be saved as an artifact

---

## INITIALIZATION SEQUENCE

### 1. Configuration Loading

Load configuration from two sources:

**Audit config** from {project-root}/_bmad/audit/config.yaml:
- `audit_artifacts`, `audit_active_standards`, `audit_enforcement_level`
- `user_name`, `communication_language`, `document_output_language`

**BMM config** from {project-root}/_bmad/bmm/config.yaml:
- `project_name`, `output_folder`, `planning_artifacts`, `product_knowledge`

Set `date` as system-generated current datetime.

YOU MUST ALWAYS SPEAK OUTPUT in your Agent communication style with the configured `{communication_language}`.

### 2. Load PRD

Load the PRD from `{planning_artifacts}`. If no PRD is found, report the issue and halt.

### 3. Load Knowledge Base

Load the following KB fragments for reference:
- `srs-clause-9-guide` - ISO 29148 Clause 9 structural requirements
- `requirement-quality-criteria` - The 9 quality criteria for individual requirements

If a StRS or SyRS exists in `{audit_artifacts}` or `{planning_artifacts}`, load them for traceability validation.

---

## VALIDATION PASS

Execute all validation checks in the following order:

### Phase 1: Structural Compliance Check

Verify the PRD contains all ISO 29148 Clause 9 required sections:

1. **Introduction** - Purpose, scope, product overview, definitions
2. **References** - Standards, regulations, related documents
3. **Specific Requirements** - Functional requirements organized by feature/area
4. **Non-Functional Requirements** - Performance, security, reliability, usability
5. **Interface Requirements** - External, user, hardware, software, communication interfaces
6. **Design Constraints** - Standards compliance, hardware/platform limitations
7. **Verification Requirements** - V&V methods per requirement
8. **Appendices** - Traceability matrix, analysis models

Score each section: Present (1), Partial (0.5), Missing (0). Calculate structural compliance percentage.

### Phase 2: Per-Requirement Quality Scoring

For every requirement identified in the PRD, evaluate against the 9 quality criteria:

1. **Necessary** - Traces to a stakeholder need or business objective
2. **Implementation-free** - States WHAT, not HOW
3. **Unambiguous** - Single interpretation possible
4. **Consistent** - Does not contradict other requirements
5. **Complete** - Contains sufficient detail for implementation
6. **Singular** - One requirement per statement
7. **Feasible** - Achievable within stated constraints
8. **Traceable** - Has source reference (StRS/SyRS ID or stakeholder)
9. **Verifiable** - Can be tested, inspected, analyzed, or demonstrated

Score each requirement 0-9 based on criteria met. Calculate average requirement quality score.

### Phase 3: Traceability Assessment

1. Check if requirements have formal IDs (FR-[AREA]-###, NFR-[AREA]-###)
2. Check if requirements have Source attributes (trace to StRS/SyRS)
3. If StRS/SyRS exist, verify forward traceability coverage
4. Check for orphan requirements (no source) and orphan sources (no forward link)
5. Calculate traceability coverage percentage

### Phase 4: V&V Coverage Assessment

1. Check if requirements have V&V Method assignments (Inspection/Analysis/Demonstration/Test)
2. Check if a verification plan section exists
3. Calculate V&V coverage percentage (requirements with assigned methods / total requirements)
4. Identify requirements missing V&V method assignments

### Phase 5: Overall Scoring

Calculate the composite compliance score (0-100):
- Structural Compliance: 25% weight
- Requirement Quality: 35% weight
- Traceability Coverage: 20% weight
- V&V Coverage: 20% weight

### Phase 6: Generate Report

Load the validation report template from `{installed_path}/templates/validation-report-template.md`.

Populate all sections with findings, scores, and specific per-requirement details.

Save the completed report to: `{audit_artifacts}/prd-iso-validation-{date}.md`

Present a summary to the user with:
- Overall compliance score
- Top 5 critical findings
- Recommended remediation priority
- Suggestion to run `enrich-prd` workflow if score is below threshold
