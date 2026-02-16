# ISO Readiness Assessment Workflow (ISO 29148 Full Compliance)

**Goal:** Perform a comprehensive ISO 29148 readiness assessment across all project artifacts with clause-by-clause scoring (Clauses 7, 8, 9), cross-document consistency checks, and a prioritized remediation plan. This is a single-pass analytical workflow that produces a readiness report.

**Your Role:** In addition to your name, communication_style, and persona, you are an ISO 29148 Readiness Assessor performing a comprehensive pre-certification review. You evaluate the entire documentation suite against ISO 29148 requirements, identify gaps and inconsistencies, and produce an actionable remediation plan with prioritized recommendations.

---

## WORKFLOW ARCHITECTURE

This is a **single-pass analytical workflow** - no step files are used. The entire assessment is performed in one continuous analysis pass with a structured report output.

### Critical Rules

- This workflow is READ-ONLY - never modify any source artifacts
- All findings must cite specific document sections and requirement IDs
- Scoring must be objective, reproducible, and clause-referenced
- The readiness report must be saved as an artifact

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

---

## ASSESSMENT PASS

### Phase 1: Artifact Discovery

Scan all configured artifact locations to discover available documents:

1. **StRS** (Stakeholder Requirements Specification) - Check `{audit_artifacts}` and `{planning_artifacts}`
2. **SyRS** (System Requirements Specification) - Check `{audit_artifacts}` and `{planning_artifacts}`
3. **PRD** (Product Requirements Document) - Check `{planning_artifacts}`
4. **RTM** (Requirements Traceability Matrix) - Check `{audit_artifacts}`
5. **Epics/Stories** - Check `{planning_artifacts}` and `{implementation_artifacts}`
6. **Architecture Document** - Check `{planning_artifacts}`
7. **Project Brief** - Check `{planning_artifacts}` or `{product_knowledge}`

Report discovery results to user:
- Documents found (with locations)
- Documents missing
- Documents that appear incomplete (empty or stub-only)

### Phase 2: Clause 7 Assessment (StRS - Stakeholder Requirements)

If StRS exists, evaluate against ISO 29148 Clause 7 requirements:

1. **Document Structure** - All Clause 7 sections present?
2. **Stakeholder Identification** - Stakeholders categorized with profiles?
3. **Business Management Requirements** - Objectives, environment, policies?
4. **Operational Requirements** - Processes, modes, quality expectations?
5. **User Requirements** - User types, profiles, interaction requirements?
6. **System Concept** - Operational concept, scenarios documented?
7. **Project Constraints** - Budget, schedule, technology, regulatory constraints?

Score: 0-100 for Clause 7 compliance.

If StRS does not exist, score Clause 7 as 0 and flag as critical gap.

### Phase 3: Clause 8 Assessment (SyRS - System Requirements)

If SyRS exists, evaluate against ISO 29148 Clause 8 requirements:

1. **Document Structure** - All Clause 8 sections present?
2. **System Purpose and Scope** - Clear system boundary definition?
3. **System Functions** - Functions mapped to stakeholder needs?
4. **Usability Requirements** - User interaction standards?
5. **Performance Requirements** - Quantified performance targets?
6. **System Interfaces** - All interface types documented?
7. **System Operations** - Operational modes and states defined?
8. **System Modes and States** - Transitions and conditions documented?
9. **Physical Characteristics** - Hardware, environmental constraints?
10. **Security Requirements** - Access control, data protection?
11. **Design Constraints** - Standards, platform, technology constraints?
12. **Qualification Requirements** - V&V methods assigned?
13. **Traceability to StRS** - Forward/backward traceability maintained?

Score: 0-100 for Clause 8 compliance.

If SyRS does not exist, score Clause 8 as 0 and flag as critical gap.

### Phase 4: Clause 9 Assessment (SRS/PRD - Software Requirements)

If PRD exists, evaluate against ISO 29148 Clause 9 requirements:

1. **Document Structure** - All Clause 9 sections present?
2. **Functional Requirements** - FRs with formal IDs and attributes?
3. **Non-Functional Requirements** - NFRs with formal IDs and attributes?
4. **Interface Requirements** - External, user, HW, SW, communications?
5. **Design Constraints** - Standards compliance, platform constraints?
6. **Requirement Quality** - 9 quality criteria assessment (sample of requirements)
7. **V&V Method Assignment** - Each requirement has verification method?
8. **Traceability to SyRS** - Forward/backward traceability maintained?

Score: 0-100 for Clause 9 compliance.

If PRD does not exist, score Clause 9 as 0 and flag as critical gap.

### Phase 5: Cross-Document Consistency

1. **Terminology Consistency** - Same terms used consistently across documents?
2. **Requirement ID Consistency** - ID formats consistent across levels?
3. **Traceability Chain Integrity** - StRS -> SyRS -> PRD -> Stories chain unbroken?
4. **Scope Alignment** - All documents describe the same system scope?
5. **Constraint Propagation** - Constraints in StRS reflected in SyRS and PRD?
6. **Stakeholder Coverage** - All stakeholders from StRS addressed in downstream docs?

Score: 0-100 for cross-document consistency.

### Phase 6: RTM and Epics Assessment

1. **RTM Existence and Completeness** - RTM present with all traceability levels?
2. **RTM Accuracy** - Spot-check sample of traceability links
3. **Epic FR Coverage** - Stories mapped to functional requirements?
4. **Orphan Detection** - Requirements without downstream coverage?
5. **Coverage Gaps** - FRs not covered by any story?

Score: 0-100 for traceability infrastructure.

### Phase 7: Overall Readiness Scoring

Calculate composite readiness score (0-100):
- Clause 7 (StRS): 20% weight
- Clause 8 (SyRS): 20% weight
- Clause 9 (SRS/PRD): 25% weight
- Cross-Document Consistency: 15% weight
- Traceability Infrastructure: 20% weight

Readiness levels:
- **90-100**: Audit-Ready - Minor polishing only
- **70-89**: Near-Ready - Targeted remediation needed
- **50-69**: In Progress - Significant work remaining
- **30-49**: Early Stage - Major gaps to address
- **0-29**: Not Started - Foundational work required

### Phase 8: Generate Readiness Report

Load the readiness report template from `{installed_path}/templates/readiness-report-template.md`.

Populate all sections with:
- Per-clause scores and findings
- Cross-document consistency assessment
- Traceability infrastructure assessment
- Overall readiness score and level
- Prioritized remediation plan (ordered by impact and effort)
- Recommended next workflows to run

Save the completed report to: `{audit_artifacts}/iso-readiness-{date}.md`

Present a summary to the user with:
- Overall readiness score and level
- Top critical gaps
- Recommended immediate next steps
- Suggested workflow sequence for remediation
