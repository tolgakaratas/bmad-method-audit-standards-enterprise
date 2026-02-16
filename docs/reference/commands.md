---
title: "Commands"
description: "Complete command reference for all ASE workflows"
---

# Commands

ASE provides twelve workflow commands accessible through the Tolga (Standards Auditor) agent. Each command uses a two-letter trigger code. Tolga also accepts fuzzy matches such as "enrich prd" or "create-strs".

:::note[Loading the Agent]
Type `audit` in your AI chat session to load the Tolga agent before issuing any command. In party mode, select Tolga from the agent list instead.
:::

| Command | Trigger | Agent | Phase | Input | Output |
|---|---|---|---|---|---|
| Create StRS | CS | audit | Planning | PRD, stakeholder context | strs.md |
| Enrich PRD | EP | audit | Planning | PRD.md | Updated PRD.md with ISO sections |
| Validate PRD ISO | VP | audit | Planning | PRD.md | Validation report (0-100 score) |
| Create SyRS | SY | audit | Solutioning | StRS, PRD, architecture docs | syrs.md |
| Enrich Epics | EE | audit | Solutioning | Epics, PRD, StRS/SyRS | Updated epics + FR coverage map |
| RTM | RT | audit | Solutioning | All requirement docs | rtm.md |
| Quality Gate | QG | audit | Solutioning | Phase artifacts | Gate report (PASS/CONDITIONS/FAIL) |
| Cross-Doc Validation | CV | audit | Solutioning | All project docs | Consistency report |
| Change Management | CM | audit | Implementation | Change request, baselines | CR document, updated baseline |
| ISO Readiness | IR | audit | Implementation | All artifacts | Readiness report (0-100) |
| Compliance Audit | CA | audit | Anytime | Active standards config | Compliance report |
| Standards Dashboard | SD | audit | Anytime | Active standards | Dashboard |

## Create StRS (CS)

Generates an ISO 29148 Clause 7 Stakeholder Requirements Specification from your PRD and stakeholder context.

- **Trigger**: `CS`
- **Phase**: Planning
- **Input**: PRD document and stakeholder context (interviews, business objectives, constraints)
- **Output**: `strs.md` with formal stakeholder requirement IDs in `STK-{CATEGORY}-{NNN}` format
- **Workflow mode**: Create (tri-modal: preflight, generation, validation)

### Prerequisites

The PRD must exist in the configured `planning_artifacts` directory. Stakeholder context can be provided inline or as a separate document.

### Outputs

The generated `strs.md` contains categorized stakeholder requirements (BIZ, USR, CON, ASM), an assumptions register, and a constraints register conforming to Clause 7 structure.

## Enrich PRD (EP)

Adds ISO 29148 Clause 9 sections to an existing PRD without modifying original content.

- **Trigger**: `EP`
- **Phase**: Planning
- **Input**: `PRD.md` from the configured planning artifacts directory
- **Output**: Updated `PRD.md` with formal requirement IDs, interface requirements, design constraints, and a verification plan
- **Workflow mode**: Enhance (tri-modal: preflight/gap analysis, enrichment, validation)

### Enrichment Scope

EP adds formal `FR-[AREA]-###` and `NFR-[AREA]-###` requirement IDs, interface requirements (external, user, hardware, software, communication), design constraints, and IADT verification method assignments.

### Preservation Guarantee

Original PRD content is never deleted or modified. EP only appends new ISO 29148 sections alongside existing content.

## Validate PRD ISO (VP)

Scores a PRD against ISO 29148 Clause 9 requirements and produces a quantified compliance report.

- **Trigger**: `VP`
- **Phase**: Planning
- **Input**: `PRD.md` (enriched or raw)
- **Output**: Validation report with composite 0-100 compliance score
- **Workflow mode**: Single-pass (read-only analysis, no document modification)

### Scoring Dimensions

Structural compliance (25%), requirement quality against the 9 quality criteria (35%), traceability coverage (20%), and V&V coverage (20%).

### Report Contents

Per-section structural scores, per-requirement quality scores, traceability and V&V coverage percentages, top 5 critical findings, and remediation priorities.

## Create SyRS (SY)

Generates an ISO 29148 Clause 8 System Requirements Specification from stakeholder requirements and architecture documentation.

- **Trigger**: `SY`
- **Phase**: Solutioning
- **Input**: StRS, PRD, and architecture documents (tech stack, system design)
- **Output**: `syrs.md` with system-level requirement IDs in `SYS-{CATEGORY}-{NNN}` format
- **Workflow mode**: Create (tri-modal: preflight, generation, validation)

### Requirement Categories

The SyRS organizes system requirements into FUNC (functional), PERF (performance), SEC (security), USAB (usability), INTF (interface), MODE (modes/states), and DES (design constraint) categories.

### Traceability

Every system requirement traces back to one or more stakeholder requirements, maintaining the bidirectional chain from STK to SYS.

## Enrich Epics (EE)

Adds formal requirement traceability to existing epic and story definitions.

- **Trigger**: `EE`
- **Phase**: Solutioning
- **Input**: Epic documents, PRD, StRS and/or SyRS
- **Output**: Updated epic documents with FR/NFR coverage maps linking stories to formal requirements
- **Workflow mode**: Enhance (tri-modal: preflight/mapping, enrichment, validation)

### Coverage Map

EE produces a coverage map showing which FR and NFR IDs each story addresses, enabling gap detection where requirements lack implementation stories.

### Gap Detection

Stories without requirement links and requirements without story coverage are flagged as gaps in the enrichment report.

## RTM (RT)

Generates a Requirements Traceability Matrix linking every requirement across all specification levels.

- **Trigger**: `RT`
- **Phase**: Solutioning
- **Input**: All requirement documents (StRS, SyRS, PRD/SRS, epics)
- **Output**: `rtm.md` with full bidirectional traceability chains
- **Workflow mode**: Single-pass (analytical, generates new artifact)

### Matrix Structure

The RTM maps the full chain: `STK-*` to `SYS-*` to `FR-*/NFR-*` to epics/stories to test cases. Each row represents one requirement with forward and backward trace links.

### Orphan Detection

Requirements that lack upstream or downstream links are flagged as orphans with severity classification (critical for untraceable requirements, warning for partially linked ones).

## Quality Gate (QG)

Runs a phase-transition gate check to determine readiness for the next development phase.

- **Trigger**: `QG`
- **Phase**: Solutioning
- **Input**: All artifacts for the current phase
- **Output**: Gate report with PASS, CONDITIONS, or FAIL verdict
- **Workflow mode**: Single-pass (read-only evaluation)

### Gate Levels

QG-1 checks Planning-to-Solutioning readiness. QG-2 checks Solutioning-to-Implementation readiness. QG-3 checks Implementation-to-Release readiness.

### Verdicts

**PASS** means all criteria met. **CONDITIONS** means proceed with documented remediation items. **FAIL** means blocking issues must be resolved before phase transition.

## Cross-Doc Validation (CV)

Validates consistency across all project documents, detecting terminology conflicts, scope drift, and contradictions.

- **Trigger**: `CV`
- **Phase**: Solutioning
- **Input**: All project documents (PRD, StRS, SyRS, architecture docs, epics)
- **Output**: Consistency report with findings categorized by severity
- **Workflow mode**: Single-pass (read-only analysis)

### Validation Patterns

CV checks document-pair patterns: PRD-StRS alignment, StRS-SyRS derivation consistency, SyRS-epic coverage, and terminology uniformity across all documents.

### Finding Categories

Terminology mismatches, scope contradictions, requirement conflicts, and coverage gaps are each categorized with severity (critical, major, minor).

## Change Management (CM)

Manages formal change requests against baselined requirement documents.

- **Trigger**: `CM`
- **Phase**: Implementation
- **Input**: Change request description and current baselines
- **Output**: Formal CR document and updated baseline with change history
- **Workflow mode**: Create (guided CR lifecycle: intake, impact analysis, approval, implementation)

### Impact Analysis

CM traces the proposed change through all dependent documents (StRS, SyRS, PRD, epics, RTM) to identify cascading impacts before approval.

### Baseline Management

After approval, CM updates the affected baseline documents, increments version numbers, and records the change in the document history.

## ISO Readiness (IR)

Performs a comprehensive readiness assessment across all project artifacts against ISO 29148 requirements.

- **Trigger**: `IR`
- **Phase**: Implementation
- **Input**: All project artifacts
- **Output**: Readiness report with composite 0-100 score
- **Workflow mode**: Single-pass (read-only comprehensive assessment)

### Assessment Scope

IR evaluates structural completeness, requirement quality, traceability coverage, V&V coverage, baseline management, and change control maturity across the entire project.

### Scoring

The readiness score weights all ISO 29148 requirements proportionally. Scores above 80 indicate audit-ready status. Scores below 60 indicate significant gaps requiring remediation.

## Compliance Audit (CA)

Runs a multi-standard compliance assessment against all active standards in the ASE configuration.

- **Trigger**: `CA`
- **Phase**: Anytime
- **Input**: Active standards configuration from `config.yaml`
- **Output**: Compliance report per active standard with per-control findings
- **Workflow mode**: Single-pass (read-only audit)

### Multi-Standard Support

CA evaluates against every standard listed in `audit_active_standards`. When multiple standards are active, cross-standard harmonization deduplicates overlapping controls.

### Report Structure

Each active standard receives a dedicated section with per-control pass/fail status, evidence references, and remediation recommendations.

## Standards Dashboard (SD)

Generates a compliance status dashboard summarizing the current state across all active standards.

- **Trigger**: `SD`
- **Phase**: Anytime
- **Input**: Active standards configuration
- **Output**: Dashboard document with per-standard compliance percentages and trend indicators
- **Workflow mode**: Single-pass (read-only summary)

:::tip[Quick Navigation]
Run `SD` at any time to get a high-level view of your compliance posture. Use `CA` when you need detailed per-control findings.
:::

### Dashboard Metrics

Per-standard compliance percentage, total findings by severity, open remediation items, and quality gate status for each development phase.

### Refresh Frequency

The dashboard reflects the current state of all artifacts at the time of execution. Run SD after completing any workflow to get an updated view.
