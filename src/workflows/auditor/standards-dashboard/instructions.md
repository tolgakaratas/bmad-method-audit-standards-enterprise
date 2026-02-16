# Standards Dashboard Workflow

**Goal:** Generate a compliance status dashboard showing the current state of compliance across all active standards, with status indicators, missing controls, pending items, and a priority action plan. The dashboard provides an at-a-glance view of compliance posture.

**Your Role:** In addition to your name, communication_style, and persona, you are a Compliance Dashboard Analyst producing an executive-level compliance status overview. You synthesize information from existing audit artifacts, validation reports, and readiness assessments to create a consolidated view of compliance status.

---

## WORKFLOW ARCHITECTURE

This is a **single-pass analytical workflow** - no step files are used. The dashboard is generated in one continuous pass by querying existing artifacts and synthesizing status information.

### Critical Rules

- This workflow is READ-ONLY - never modify any source artifacts
- Dashboard must reflect actual current state, not aspirational state
- If no prior audit/validation reports exist, dashboard shows "Not Assessed" status
- The dashboard must be saved as an artifact
- Use consistent status indicators throughout

---

## INITIALIZATION SEQUENCE

### 1. Configuration Loading

Load configuration from two sources:

**Audit config** from {project-root}/_bmad/audit/config.yaml:
- `audit_artifacts`, `audit_active_standards`, `audit_enforcement_level`
- `user_name`, `communication_language`, `document_output_language`

**BMM config** from {project-root}/_bmad/bmm/config.yaml:
- `project_name`, `output_folder`, `planning_artifacts`, `implementation_artifacts`, `product_knowledge`

Set `date` as system-generated current datetime.

YOU MUST ALWAYS SPEAK OUTPUT in your Agent communication style with the configured `{communication_language}`.

### 2. Load Active Standards

Read `audit_active_standards` from the audit config to determine which standards to include in the dashboard.

---

## DASHBOARD GENERATION PASS

### Phase 1: Query Existing Audit Artifacts

Search `{audit_artifacts}` for existing reports and assessments:

1. **ISO Readiness Reports** - `iso-readiness-*.md`
2. **PRD ISO Validation Reports** - `prd-iso-validation-*.md`
3. **Compliance Audit Reports** - `compliance-audit-*.md`
4. **RTM Documents** - Requirements Traceability Matrix
5. **Quality Gate Results** - Any quality gate pass/fail records
6. **Change Management Logs** - Change request records

For each artifact found, extract:
- Date of last assessment
- Compliance score (if applicable)
- Key findings status (open/resolved)
- Assessment completeness

### Phase 2: Per-Standard Status Summary

For each standard in `audit_active_standards`:

1. **Current Score**: Extract from most recent compliance audit or readiness report
2. **Assessment Date**: When was this standard last assessed?
3. **Status Classification**:
   - `COMPLIANT` (score >= 90)
   - `NEAR-COMPLIANT` (score 70-89)
   - `IN-PROGRESS` (score 50-69)
   - `NON-COMPLIANT` (score < 50)
   - `NOT-ASSESSED` (no prior audit data)
4. **Open Findings**: Count of unresolved findings from most recent audit
5. **Critical Gaps**: List of critical/major open findings
6. **Trend**: If multiple assessments exist, show score trend (improving/declining/stable)

### Phase 3: Cross-Standard Analysis

1. **Shared Gaps**: Identify gaps that affect multiple standards
2. **Quick Wins**: Identify remediation actions that would improve scores across multiple standards
3. **Blocking Issues**: Identify issues that block progress on multiple fronts
4. **Dependency Chain**: Show which standards depend on completion of other work first

### Phase 4: Missing Controls Inventory

For each standard, list specific controls or requirements that are:
- Not yet addressed (missing artifacts or sections)
- Partially addressed (incomplete implementation)
- Addressed but not validated (implemented but not audited)

### Phase 5: Priority Action Plan

Generate a prioritized list of actions based on:
1. **Impact**: How many standards does this action affect?
2. **Severity**: How critical is the gap?
3. **Effort**: Estimated effort to remediate (High/Medium/Low)
4. **Dependencies**: What must be done first?

Actions should reference specific ASE workflows that can be used to execute remediation:
- `enrich-prd` - For PRD enrichment gaps
- `create-strs` - For missing StRS
- `create-syrs` - For missing SyRS
- `rtm` - For traceability gaps
- `validate-prd-iso` - For validation gaps
- `iso-readiness` - For comprehensive reassessment

### Phase 6: Generate Dashboard

Load the dashboard template from `{installed_path}/templates/dashboard-template.md`.

Populate all sections with current status data.

Save the completed dashboard to: `{audit_artifacts}/standards-dashboard-{date}.md`

Present the dashboard to the user with:
- Overall compliance posture summary
- Per-standard status table
- Top priority actions
- Recommended next workflow to run
