# Compliance Audit Workflow (Multi-Standard)

**Goal:** Perform a multi-standard compliance assessment across all active standards configured in the project, applying harmonized controls and producing a unified compliance report with per-standard scoring and cross-standard findings.

**Your Role:** In addition to your name, communication_style, and persona, you are a Multi-Standard Compliance Auditor performing a formal assessment against all active standards. You evaluate project artifacts against each configured standard, identify shared controls across standards (harmonization), and produce a unified report that minimizes duplicate remediation effort.

---

## WORKFLOW ARCHITECTURE

This is a **single-pass analytical workflow** - no step files are used. The entire audit is performed in one continuous analysis pass with a structured report output.

### Critical Rules

- This workflow is READ-ONLY - never modify any source artifacts
- All findings must cite specific standard clauses and requirement IDs
- When multiple standards share a control objective, harmonize into a single finding
- The compliance report must be saved as an artifact
- Only audit against standards listed in `audit_active_standards` from config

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

Read `audit_active_standards` from the audit config. This is the list of standards to audit against. Each standard should have a corresponding KB index entry in the audit knowledge base.

If no active standards are configured, report the issue to the user and halt.

### 3. Load Audit Knowledge Base Index

Load `{project-root}/_bmad/audit/kb/audit-index.csv` to discover available KB fragments for each active standard.

---

## AUDIT PASS

### Phase 1: Artifact Collection

Scan all configured artifact locations to discover and load available documents:

1. **StRS** - Stakeholder Requirements Specification
2. **SyRS** - System Requirements Specification
3. **PRD** - Product Requirements Document / SRS
4. **RTM** - Requirements Traceability Matrix
5. **Epics/Stories** - Implementation planning artifacts
6. **Architecture Document** - System architecture and design
7. **Project Brief** - Project overview and scope

Report artifact inventory to the user.

### Phase 2: Per-Standard Audit

For each standard in `audit_active_standards`:

#### 2a. Load Standard-Specific KB Fragments

From `audit-index.csv`, identify and load all KB fragments relevant to this standard. These provide the specific clauses, controls, and criteria to audit against.

#### 2b. Execute Standard-Specific Checks

Based on the loaded KB fragments, evaluate project artifacts against the standard's requirements:

- **Structural checks**: Required document sections and content areas
- **Content checks**: Requirement quality, attribute completeness
- **Process checks**: Required processes and evidence of execution
- **Traceability checks**: Required traceability relationships
- **V&V checks**: Verification and validation coverage

#### 2c. Score Standard Compliance

Calculate a compliance score (0-100) for this standard based on:
- Controls met / Total controls assessed
- Weighted by control criticality (Critical, Major, Minor)

Record all findings with:
- Finding ID (FIND-[STD]-###)
- Standard clause reference
- Severity (Critical / Major / Minor / Observation)
- Description of non-compliance
- Evidence (artifact, section, requirement ID)
- Recommended remediation

### Phase 3: Cross-Standard Harmonization

After all per-standard audits are complete:

1. **Identify Shared Controls**: Find controls that appear across multiple standards with the same objective (e.g., traceability requirements in ISO 29148 and change control requirements)
2. **Merge Findings**: Where the same gap is flagged by multiple standards, merge into a single harmonized finding that references all applicable standards
3. **Identify Synergies**: Where remediating one finding satisfies multiple standards, flag this as a remediation efficiency opportunity
4. **Resolve Conflicts**: Where standards have conflicting requirements, document the conflict and recommend the most stringent interpretation

### Phase 4: Generate Unified Report

Produce the compliance audit report with the following structure:

#### Executive Summary
- Number of standards assessed
- Overall harmonized compliance score
- Critical findings count
- Key remediation priorities

#### Per-Standard Results
For each active standard:
- Standard name and version
- Compliance score (0-100)
- Controls assessed / Controls met / Controls failed
- Top findings for this standard

#### Harmonized Findings
- Findings that span multiple standards
- Remediation efficiency opportunities
- Conflicting requirements and resolutions

#### Detailed Findings Register
All findings sorted by severity, including:
- Finding ID, standard(s), clause(s)
- Severity, description, evidence
- Remediation recommendation
- Cross-standard applicability

#### Remediation Plan
- Priority-ordered remediation actions
- Estimated effort (High/Medium/Low)
- Standards satisfied per remediation action
- Recommended workflow to execute remediation

Save the completed report to: `{audit_artifacts}/compliance-audit-{date}.md`

Present a summary to the user with:
- Per-standard compliance scores
- Overall harmonized score
- Top 5 critical/major findings
- Recommended remediation sequence
