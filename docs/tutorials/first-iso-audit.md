---
title: "First ISO 29148 Audit"
description: "Complete ISO 29148 compliance walkthrough from PRD to readiness assessment"
---

# First ISO 29148 Audit: Complete Compliance Walkthrough

A PRD alone covers roughly 30-40% of what ISO 29148 requires. This tutorial walks you through the full compliance journey: enriching your PRD, creating formal stakeholder and system requirement specifications, building a traceability matrix, passing a quality gate, and running a comprehensive readiness assessment. By the end, you will have a complete ISO 29148 documentation suite scored and ready for audit.

## What You'll Learn

- How to enrich a PRD with ISO 29148 Clause 9 sections and validate the result
- How to create a Stakeholder Requirements Specification (StRS) from ISO 29148 Clause 7
- How to create a System Requirements Specification (SyRS) from ISO 29148 Clause 8
- How to generate a Requirements Traceability Matrix with bidirectional trace
- How to run a quality gate check for phase transitions
- How to perform a comprehensive ISO readiness assessment with a 0-100 score

:::note[Before You Start]
This tutorial takes 30-45 minutes. You need BMAD Method installed with a PRD (`PRD.md`) already created in your `planning_artifacts` directory. If you completed the [Quickstart](/tutorials/quickstart), you already have ASE installed and can skip Step 1. Node.js 18+ is required.
:::

:::tip[Quick Path]
Here is the full workflow sequence. Each step builds on the previous one:

```
audit    # Load Tolga
EP       # Enrich PRD (Clause 9)
VP       # Validate PRD (score it)
CS       # Create StRS (Clause 7)
SY       # Create SyRS (Clause 8)
RT       # Generate RTM
QG       # Quality Gate check
IR       # ISO Readiness assessment
```
:::

## Understanding ISO 29148 and ASE

ISO/IEC/IEEE 29148:2018 defines the required content for three levels of requirement specifications:

| Clause | Document | What It Covers |
|---|---|---|
| Clause 7 | StRS (Stakeholder Requirements Specification) | Business objectives, stakeholder needs, operational concepts, project constraints |
| Clause 8 | SyRS (System Requirements Specification) | System functions, interfaces, performance, security, verification plans |
| Clause 9 | SRS (Software Requirements Specification) | Functional requirements, NFRs, interface requirements, design constraints, V&V |

In the BMAD workflow, your PRD serves as the SRS (Clause 9). ASE creates the StRS (Clause 7) and SyRS (Clause 8) as separate documents, then links all three through a Requirements Traceability Matrix (RTM).

The compliance journey follows this document hierarchy:

```
StRS (Clause 7)  -- Stakeholder needs and business context
    |
    v
SyRS (Clause 8)  -- System-level requirements derived from StRS
    |
    v
PRD/SRS (Clause 9)  -- Software requirements derived from SyRS
    |
    v
RTM  -- Bidirectional traceability across all three levels
```

## Step 1: Install and Configure ASE

If you have not installed ASE yet, run:

```bash
npx bmad-method install
```

Select **Audit Standards Enterprise** from the module list. When prompted for configuration:

| Setting | Recommended Value | Why |
|---|---|---|
| `audit_artifacts` | Accept default | Keeps audit outputs organized in a dedicated folder |
| `audit_active_standards` | `iso-29148` | The standard this tutorial covers |
| `audit_enforcement_level` | `strict` | Zero tolerance ensures full compliance |

Load the agent by typing `audit` in your AI chat session. Tolga will confirm activation and display the twelve available workflows.

:::note[Configuration File]
Your settings are stored in `_bmad/audit/config.yaml`. You can edit this file directly to change standards or enforcement level at any time.
:::

## Step 2: Enrich and Validate Your PRD (EP + VP)

Type `EP` to start the Enrich PRD workflow. This adds ISO 29148 Clause 9 sections to your existing PRD without modifying original content.

### What Happens During Enrichment

Tolga walks through four sequential steps:

1. **Preflight** -- Loads your PRD and identifies existing content that maps to ISO 29148 sections
2. **Gap Analysis** -- Compares your PRD structure against the full Clause 9 template and categorizes what is missing
3. **Enrich Sections** -- Adds the missing sections to your PRD
4. **Validate and Complete** -- Runs a checklist pass to confirm all mandatory sections are present

The enrichment adds formal requirement IDs in `FR-[AREA]-###` and `NFR-[AREA]-###` format, a dedicated interface requirements section (external, user, hardware, software, communication), and a verification plan assigning a V&V method (Test, Inspection, Analysis, or Demonstration) to every requirement.

:::caution[Enrichment Is Additive Only]
Tolga never deletes or rewrites your original PRD content. New sections are appended alongside existing ones. If your PRD already contains a section that maps to an ISO 29148 requirement, Tolga enhances it rather than replacing it.
:::

### Validating the Result

After enrichment completes, type `VP` to score your PRD against ISO 29148 Clause 9. This read-only workflow evaluates four dimensions:

| Dimension | Weight | What It Checks |
|---|---|---|
| Structural Compliance | 25% | Presence of all Clause 9 sections (Introduction, References, Specific Requirements, NFRs, Interfaces, Constraints, Verification, Appendices) |
| Requirement Quality | 35% | Each requirement scored against 9 quality criteria: necessary, implementation-free, unambiguous, consistent, complete, singular, feasible, traceable, verifiable |
| Traceability Coverage | 20% | Formal IDs present, source attributes linked, orphan detection |
| V&V Coverage | 20% | Every requirement has an assigned verification method |

The validation report is saved to `{audit_artifacts}/prd-iso-validation-{date}.md`. After running EP followed by VP, expect a score in the 70-90 range. The remaining gaps typically require the StRS and SyRS documents (created in the next steps) to achieve full traceability.

## Step 3: Create StRS (CS)

Type `CS` to start the Create StRS workflow. This builds a Stakeholder Requirements Specification compliant with ISO 29148 Clause 7 through a collaborative, step-by-step discovery process.

### What the StRS Captures

The StRS is the top-level requirements document. It captures why the system exists and for whom, before getting into what it does:

| Section | Content |
|---|---|
| Business Management Requirements | Business objectives, organizational environment, policies |
| Operational Requirements | Business processes, operational modes, quality expectations |
| User Requirements | User types, profiles, interaction requirements |
| System Operational Concept | Operational scenarios, use context, deployment model |
| Project Constraints | Budget, schedule, technology, regulatory constraints |

### How the Workflow Runs

This is an 8-step collaborative workflow. Tolga walks you through each section, asking questions about your stakeholders, business context, and constraints. You provide domain knowledge; Tolga structures it into ISO 29148 format.

Key steps include:

1. **Initialization** -- Loads project context and existing documents
2. **Stakeholder Identification** -- Categorizes all stakeholders with profiles and influence levels
3. **Business Context** -- Captures business objectives in SMART format
4. **Operational Requirements** -- Documents processes and quality expectations
5. **User Requirements** -- Defines user types and interaction needs
6. **Operational Concept** -- Builds operational scenarios
7. **Project Constraints** -- Formalizes budget, schedule, and regulatory constraints
8. **Review and Complete** -- Final validation against the Clause 7 checklist

:::tip[Working With Tolga]
Each step includes a menu. When you are satisfied with a section, select **C** (Continue) to proceed to the next step. Tolga will not advance until you explicitly confirm. If you need to revise a section, use the revision options before continuing.
:::

The completed StRS is saved to your `audit_artifacts` directory. Every requirement in the StRS receives a formal ID (e.g., `BO-001` for business objectives, `UP-001` for user requirements) that will be used for traceability.

## Step 4: Create SyRS (SY)

Type `SY` to start the Create SyRS workflow. This builds a System Requirements Specification compliant with ISO 29148 Clause 8, deriving system-level requirements from the StRS and PRD.

### What the SyRS Captures

The SyRS sits between the StRS and PRD in the requirements hierarchy. It translates stakeholder needs into system-level requirements:

| Section | Content |
|---|---|
| System Functions | Functions mapped to stakeholder needs from StRS |
| System Interfaces | All interface types (external, user, hardware, software, communication) |
| Performance Requirements | Quantified performance targets |
| Security Requirements | Access control, data protection, threat model |
| Design Constraints | Standards, platform, and technology constraints |
| Verification Plan | V&V methods assigned to every system requirement |

### How the Workflow Runs

This is a 9-step collaborative workflow. Tolga loads both the StRS and PRD to derive system requirements that bridge stakeholder needs to software requirements. Steps proceed from system context definition through functional requirements, interfaces, quality requirements, operational requirements, constraints, verification planning, and a final review against the Clause 8 checklist.

System requirements receive IDs in `SYS-[AREA]-###` format (e.g., `SYS-FUNC-001`, `SYS-IF-003`). Each requirement includes a source attribute tracing back to the StRS requirement it satisfies.

:::note[Document Dependencies]
The SY workflow requires a StRS to exist. If you skip Step 3 and run SY directly, Tolga will still attempt to build the SyRS from your PRD alone, but traceability to Clause 7 will be incomplete and your readiness score will reflect the gap.
:::

## Step 5: Generate RTM (RT)

Type `RT` to generate the Requirements Traceability Matrix. This single-pass analytical workflow scans all your requirement documents and creates bidirectional traceability links.

The RTM maps the full traceability chain across all document levels:

```
StRS Requirements  ->  SyRS Requirements  ->  PRD Requirements  ->  Stories/Tests
     (Clause 7)           (Clause 8)           (Clause 9)
```

Tolga automatically discovers and scans all available requirement documents in your `planning_artifacts` and `audit_artifacts` directories. The RTM output includes:

- **Forward traceability** from StRS through SyRS to PRD and stories
- **Backward traceability** from stories through PRD to SyRS and StRS
- **Orphan detection** identifying requirements with no downstream trace, stories with no upstream requirement, and tests with no story
- **Coverage statistics** showing traceability percentage at each level

The RTM is saved to `{audit_artifacts}/rtm-{project_name}.md`.

:::caution[Orphan Requirements]
Orphan requirements (those with no downstream trace) represent features that will not be implemented unless addressed. Tolga flags these prominently in the RTM output. Review them carefully -- they often reveal scope gaps or requirements that fell through the cracks.
:::

## Step 6: Quality Gate and ISO Readiness (QG + IR)

These two workflows form the capstone of the compliance journey. The quality gate checks whether you are ready to transition phases; the readiness assessment scores your entire documentation suite.

### Running the Quality Gate (QG)

Type `QG` to run a quality gate check. Tolga will ask which gate to run. For this tutorial, select **QG-1** (Planning to Solutioning transition). QG-1 verifies:

| Check Category | What It Validates |
|---|---|
| PRD Completeness | All required sections present, FRs and NFRs defined, requirement attributes assigned |
| StRS Completeness | ISO 29148 Clause 7 structure, stakeholder profiles, SMART objectives, operational scenarios |
| StRS-PRD Consistency | Every PRD FR traces to a stakeholder need, no scope contradictions, consistent terminology |
| RTM Status | StRS-to-PRD traceability exists, forward coverage above 80%, no orphan StRS requirements |

The gate produces one of three outcomes: **PASS** (proceed to solutioning), **PASS WITH CONDITIONS** (minor gaps documented as accepted risks), or **FAIL** (critical gaps that must be resolved first). The report is saved to `{audit_artifacts}/quality-gate-report-qg1-{date}.md`.

:::tip[Fixing Gate Failures]
If QG-1 fails, Tolga lists the specific issues and which workflow to run to fix them. Common fixes: run EP again to address PRD gaps, update the StRS to cover missing stakeholder needs, or run RT to refresh traceability after document changes.
:::

### Running ISO Readiness (IR)

Type `IR` to run the comprehensive ISO readiness assessment. This evaluates your entire documentation suite across all three ISO 29148 clauses:

| Component | Weight | What It Evaluates |
|---|---|---|
| Clause 7 (StRS) | 20% | Full Clause 7 requirements |
| Clause 8 (SyRS) | 20% | Full Clause 8 requirements |
| Clause 9 (PRD) | 25% | Full Clause 9 requirements |
| Cross-Document Consistency | 15% | Terminology, ID formats, scope alignment, constraint propagation |
| Traceability Infrastructure | 20% | RTM completeness, accuracy, orphan detection |

The composite score maps to a readiness level: **90-100** (Audit-Ready), **70-89** (Near-Ready), **50-69** (In Progress), **30-49** (Early Stage), **0-29** (Not Started).

The report is saved to `{audit_artifacts}/iso-readiness-{date}.md` and includes per-clause scores, a cross-document consistency assessment, and a **prioritized remediation plan** ordered by impact and effort. If you followed all the steps in this tutorial, expect a score in the 75-95 range.

## What You've Accomplished

You now have a complete ISO 29148 documentation suite:

| Document | ISO 29148 Clause | Created By |
|---|---|---|
| Enriched PRD | Clause 9 (SRS) | EP workflow |
| PRD Validation Report | Clause 9 scoring | VP workflow |
| StRS | Clause 7 | CS workflow |
| SyRS | Clause 8 | SY workflow |
| RTM | Traceability | RT workflow |
| Quality Gate Report | QG-1 | QG workflow |
| ISO Readiness Report | Full assessment | IR workflow |

Your requirements are formally identified, traced bidirectionally across three specification levels, assigned verification methods, and scored against the standard. This is the foundation for formal audits, regulatory submissions, or internal quality governance.

## Quick Reference

| Step | Trigger | Input | Output |
|---|---|---|---|
| Enrich PRD | `EP` | Existing PRD | PRD with Clause 9 sections |
| Validate PRD | `VP` | Enriched PRD | Compliance report (0-100) |
| Create StRS | `CS` | Project context + PRD | StRS (Clause 7) |
| Create SyRS | `SY` | StRS + PRD | SyRS (Clause 8) |
| Generate RTM | `RT` | All requirement docs | Bidirectional traceability matrix |
| Quality Gate | `QG` | All phase artifacts | Gate decision (Pass/Fail) |
| ISO Readiness | `IR` | All project documents | Readiness report (0-100) |

## Common Questions

**Do I have to run every workflow in this exact order?**
The order in this tutorial is recommended because each step builds on the previous one. However, all workflows can be run independently. Running them out of order means some traceability links will be incomplete.

**How long does the full sequence take?**
The EP, VP, RT, QG, and IR workflows are single-pass analytical workflows that complete in a few minutes each. The CS and SY workflows are collaborative and take 10-20 minutes each depending on project complexity and how much detail you provide.

**Can I re-run a workflow after making changes?**
Yes. All workflows are designed to be re-run. The RT workflow preserves change history when updating an existing RTM. The VP and IR workflows generate timestamped reports so you can track improvement over time.

**What if my readiness score is below 70?**
The readiness report includes a prioritized remediation plan telling you exactly which workflows to run and which sections to improve. Address the highest-impact items first and re-run IR to measure progress.

**What comes after ISO 29148?**
ASE has a multi-standard roadmap. ISO 29148 is the v1.0 standard. Future releases add OWASP, ISO 27001, SOC 2, NIST CSF, CMMI, and 20+ additional standards. The architecture is designed for cross-standard harmonization so overlapping controls are mapped once.

## Getting Help

- **GitHub Issues**: [bmad-method-audit-standards-enterprise/issues](https://github.com/bmad-code-org/bmad-method-audit-standards-enterprise/issues)
- **Workflow details**: Each workflow directory in `_bmad/audit/workflows/auditor/` contains an `instructions.md` file with the full specification
- **Knowledge base**: The 18 fragments in `_bmad/audit/auditor/knowledge/` contain detailed standards guidance, including `srs-clause-9-guide.md`, `strs-clause-7-guide.md`, and `syrs-clause-8-guide.md`

:::tip[Key Takeaways]
ISO 29148 compliance requires three levels of specification (StRS, SyRS, SRS/PRD) linked by bidirectional traceability. ASE builds all three through guided workflows, then scores the result. Run EP and VP for a quick compliance check on your PRD. Run the full CS-SY-RT-QG-IR sequence for complete audit readiness. The quality gate (QG) prevents you from moving to the next phase with unresolved gaps.
:::
