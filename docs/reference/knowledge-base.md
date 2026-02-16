---
title: "Knowledge Base"
description: "Complete reference for all 18 ASE knowledge fragments"
---

# Knowledge Base

ASE includes 18 knowledge fragments that provide the standards expertise used by the Tolga agent during workflow execution. Each fragment is a self-contained document covering a specific domain. Fragments are loaded on demand based on the active workflow.

## Fragment Catalog

| ID | Name | Category | Tags |
|---|---|---|---|
| auditor-principles | Core Auditing Methodology | Core Auditing | auditing, methodology, evidence |
| checklist-enforcement | Checklist Enforcement Rules | Core Auditing | enforcement, checklists, waivers |
| standards-harmonization | Cross-Standard Harmonization | Core Auditing | harmonization, mapping, deduplication |
| future-standards-guide | Future Standards Guide | Core Auditing | extensibility, onboarding, standards |
| iso-29148-overview | ISO 29148 Overview | ISO 29148 | iso-29148, structure, clauses |
| requirement-quality-criteria | Requirement Quality Criteria | ISO 29148 | quality, criteria, assessment |
| vv-methods | Verification & Validation Methods | ISO 29148 | verification, validation, iadt |
| strs-clause-7-guide | StRS Clause 7 Guide | ISO 29148 | strs, clause-7, stakeholder |
| syrs-clause-8-guide | SyRS Clause 8 Guide | ISO 29148 | syrs, clause-8, system |
| srs-clause-9-guide | SRS Clause 9 Guide | ISO 29148 | srs, clause-9, prd-mapping |
| traceability-principles | Traceability Principles | ISO 29148 | traceability, rtm, orphans |
| requirement-attributes | Requirement Attributes | ISO 29148 | ids, metadata, lifecycle |
| quality-gate-framework | Quality Gate Framework | ISO 29148 | gates, scoring, rubrics |
| change-control-principles | Change Control Principles | ISO 29148 | baselines, change-requests, impact |
| cross-document-consistency | Cross-Document Consistency | Quality & Consistency | consistency, terminology, scope |
| requirement-patterns | Requirement Patterns | Quality & Consistency | patterns, ambiguity, examples |
| iso-terminology | ISO Terminology | Quality & Consistency | glossary, definitions, terms |
| document-versioning | Document Versioning | Quality & Consistency | versioning, status, lifecycle |

## Core Auditing

Four fragments that define ASE's auditing methodology and enforcement framework.

### auditor-principles

Defines the core auditing methodology including evidence-based findings, zero-tolerance enforcement philosophy, and the auditor's role boundaries. Establishes that every finding must cite a specific standard clause, provide evidence, and classify severity.

- **Tags**: `auditing`, `methodology`, `evidence`
- **Used by**: All workflows (loaded as foundational context)

### checklist-enforcement

Specifies rules for mandatory checklist application across all workflows. Covers the waiver process for advisory mode, severity classification of checklist failures (critical, major, minor), and the escalation path when strict mode blocks a workflow.

- **Tags**: `enforcement`, `checklists`, `waivers`
- **Used by**: All workflows during validation steps

### standards-harmonization

Provides cross-standard control mapping tables for deduplication when multiple standards are active. Maps equivalent controls across ISO 27001, SOC 2, NIST, and OWASP so that overlapping requirements are evaluated once with findings attributed to all applicable standards.

- **Tags**: `harmonization`, `mapping`, `deduplication`
- **Used by**: CA (Compliance Audit), SD (Standards Dashboard)

### future-standards-guide

Documents the process for adding new standards to ASE. Covers knowledge fragment authoring conventions, checklist structure requirements, harmonization mapping integration, and testing procedures for new standard support.

- **Tags**: `extensibility`, `onboarding`, `standards`
- **Used by**: Reference only (not loaded during workflows)

## ISO 29148

Ten fragments covering the ISO 29148 standard structure, quality criteria, and specification guides.

### iso-29148-overview

Provides the complete standard structure including clause summary, specification types (StRS, SyRS, SRS), and the relationship between clauses. Serves as the entry point for understanding how ISO 29148 organizes requirements engineering.

- **Tags**: `iso-29148`, `structure`, `clauses`
- **Used by**: VP (Validate PRD ISO), IR (ISO Readiness)

### requirement-quality-criteria

Defines the 9 quality criteria that every requirement must satisfy: necessary, implementation-free, unambiguous, consistent, complete, singular, feasible, traceable, and verifiable. Includes assessment rubrics and failure examples for each criterion.

- **Tags**: `quality`, `criteria`, `assessment`
- **Used by**: EP (Enrich PRD), VP (Validate PRD ISO), EE (Enrich Epics)

### vv-methods

Covers the four verification and validation methods defined by ISO 29148: Inspection, Analysis, Demonstration, and Test (IADT). Includes selection guidance for choosing the appropriate method based on requirement type and risk level.

- **Tags**: `verification`, `validation`, `iadt`
- **Used by**: EP (Enrich PRD), VP (Validate PRD ISO), CS (Create StRS), SY (Create SyRS)

### strs-clause-7-guide

Walkthrough of ISO 29148 Clause 7 for Stakeholder Requirements Specification creation. Covers required sections, stakeholder identification, need-to-requirement mapping, and the assumptions/constraints register format.

- **Tags**: `strs`, `clause-7`, `stakeholder`
- **Used by**: CS (Create StRS)

### syrs-clause-8-guide

Walkthrough of ISO 29148 Clause 8 for System Requirements Specification creation. Covers system function allocation, interface specification, modes and states, and the derivation chain from stakeholder requirements.

- **Tags**: `syrs`, `clause-8`, `system`
- **Used by**: SY (Create SyRS)

### srs-clause-9-guide

Walkthrough of ISO 29148 Clause 9 for Software Requirements Specification. Includes the mapping between BMM PRD sections and SRS required sections, enabling EP to enrich existing PRDs with formal SRS structure.

- **Tags**: `srs`, `clause-9`, `prd-mapping`
- **Used by**: EP (Enrich PRD), VP (Validate PRD ISO)

### traceability-principles

Defines bidirectional traceability requirements, orphan detection rules, and RTM construction methodology. Covers forward traceability (requirement to implementation), backward traceability (implementation to requirement), and the complete trace chain across specification levels.

- **Tags**: `traceability`, `rtm`, `orphans`
- **Used by**: RT (RTM), EE (Enrich Epics), QG (Quality Gate)

### requirement-attributes

Specifies requirement ID formats, mandatory metadata fields (priority, status, source, rationale, V&V method), and the status lifecycle (Draft, Approved, Implemented, Verified, Retired). Defines naming conventions for each specification level.

- **Tags**: `ids`, `metadata`, `lifecycle`
- **Used by**: All creation and enrichment workflows

### quality-gate-framework

Defines the three quality gates (QG-1, QG-2, QG-3), their entry/exit criteria, scoring rubrics, and verdict thresholds. QG-1 governs Planning-to-Solutioning, QG-2 governs Solutioning-to-Implementation, and QG-3 governs Implementation-to-Release.

- **Tags**: `gates`, `scoring`, `rubrics`
- **Used by**: QG (Quality Gate), IR (ISO Readiness)

:::note[Gate Thresholds]
QG pass/fail thresholds differ between strict and advisory enforcement levels. In strict mode, all mandatory criteria must pass. In advisory mode, a minimum score threshold applies with waivers for individual criteria.
:::

### change-control-principles

Covers baseline management, change request lifecycle (intake, impact analysis, approval, implementation, verification), and impact analysis methodology. Defines how changes propagate through the specification hierarchy.

- **Tags**: `baselines`, `change-requests`, `impact`
- **Used by**: CM (Change Management)

## Quality and Consistency

Four fragments focused on cross-document quality, requirement writing patterns, terminology, and versioning.

### cross-document-consistency

Defines validation patterns for terminology alignment, scope consistency, and contradiction detection across document pairs. Covers PRD-StRS, StRS-SyRS, SyRS-epic, and other document-pair validation rules.

- **Tags**: `consistency`, `terminology`, `scope`
- **Used by**: CV (Cross-Doc Validation)

### requirement-patterns

Catalog of good and bad requirement writing patterns with concrete examples. Includes ambiguity indicators (weasel words, passive voice, unbounded lists), testability patterns, and rewrite guidance for common anti-patterns.

- **Tags**: `patterns`, `ambiguity`, `examples`
- **Used by**: EP (Enrich PRD), VP (Validate PRD ISO)

### iso-terminology

Authoritative glossary of ISO 29148 terms with precise definitions aligned to the standard. Serves as the single source of truth for terminology used across all ASE workflows and generated documents.

- **Tags**: `glossary`, `definitions`, `terms`
- **Used by**: All workflows (terminology reference)

### document-versioning

Defines semantic versioning rules for requirement documents, the document status lifecycle (Draft, Under Review, Approved, Baselined, Superseded), and version increment triggers tied to change control events.

- **Tags**: `versioning`, `status`, `lifecycle`
- **Used by**: CM (Change Management), all creation workflows

:::tip[Fragment Loading]
Workflows load only the fragments they need. The "Used by" field for each fragment indicates which workflows reference it. The Tolga agent definition in `_bmad/audit/agents/audit.md` contains the complete binding map.
:::
