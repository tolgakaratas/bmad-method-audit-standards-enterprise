---
title: "ASE Overview"
description: "How Audit Standards Enterprise fits into the BMad ecosystem"
---

ASE (Audit Standards Enterprise) is a standalone BMAD enterprise module that brings formal standards compliance, quality governance, and multi-standard auditing to your development workflow. This page explains what ASE is, how it fits alongside other BMAD modules, and how its components work together.

## What is ASE

ASE is a compliance-focused BMAD module operated by a single expert agent, Tolga (Standards Auditor and Compliance Architect). It provides twelve guided workflows that produce formal requirement specifications, traceability matrices, quality gate reports, compliance dashboards, and change control artifacts, all aligned with international standards.

Where other BMAD modules focus on building the product, ASE focuses on proving the product meets its requirements. It enforces zero-tolerance compliance: when a standard is active, every checklist item is mandatory, every finding is evidence-based, and every output is auditable.

## How ASE Fits in BMAD

ASE plugs into the BMAD ecosystem as a compliance specialist alongside the other enterprise modules. It uses the same step-by-step workflow engine and shared knowledge base pattern, but is focused exclusively on requirements quality, traceability, and standards compliance.

| Module | Role | Focus |
| --- | --- | --- |
| BMM (Core) | Foundation | Product development workflows, PRD, architecture, stories |
| TEA (Testing) | Quality assurance | Test strategy, test design, NFR assessment, traceability |
| ASE (Audit) | Compliance | Standards enforcement, formal specs, quality gates, auditing |

All three modules share the same workflow engine conventions: agents load step files, step files reference JIT knowledge fragments, and templates produce consistent outputs. ASE yields formal artifacts (StRS, SyRS, RTM, reports) that complement and enrich the artifacts produced by BMM and TEA.

## Architecture

The ASE architecture follows the standard BMAD component model.

```
User -> Tolga (Auditor Agent) -> Workflow Entry -> Step Files -> Knowledge Fragments -> Templates
                                                                                         |
                                                                    Outputs: StRS, SyRS, RTM, Reports
                                                                         |
                                                              Validation (Checklist)
```

### Components

- **Agent**: Tolga, the Standards Auditor persona, defined in `audit.agent.yaml`. Knows all twelve workflows and selects the right one based on user intent.
- **Workflow**: A guided sequence of step files that produce a specific output. Each workflow has a two-letter trigger code (e.g., CS, EP, VP).
- **Step file**: One focused instruction set with frontmatter for state tracking. Steps declare which knowledge fragments to load.
- **Knowledge base**: 18 reusable markdown fragments loaded only when needed (JIT). Covers auditing principles, ISO 29148 clauses, traceability theory, and quality patterns.
- **Templates**: Output scaffolds for StRS, SyRS, RTM, reports, and dashboards that ensure structural consistency.
- **Checklists**: Mandatory validation gates attached to workflows. Every item includes a standard clause reference, evidence requirement, and remediation instructions.

## Workflow Modes

ASE workflows support three operational modes, each stored in its own subdirectory within the workflow folder.

| Mode | Directory | Purpose |
| --- | --- | --- |
| Create | `steps-c/` | Build a new document from scratch following the full step sequence |
| Enhance | `steps-e/` | Improve an existing document by filling gaps and raising quality |
| Validate | `steps-v/` | Audit an existing document against the standard without modifying it |

Not every workflow supports all three modes. Multi-step document creation workflows (CS, SY) support all three. Single-pass analytical workflows (VP, QG, CA, SD) operate in validate mode only.

## The Twelve Workflows

ASE provides twelve workflows organized by project phase.

### Planning Phase

| Trigger | Workflow | Purpose |
| --- | --- | --- |
| CS | Create StRS | Build an ISO 29148 Clause 7 Stakeholder Requirements Specification |
| EP | Enrich PRD | Add ISO 29148 Clause 9 sections to an existing PRD |
| VP | Validate PRD ISO | Score a PRD against ISO 29148 requirements (0-100) |

### Solutioning Phase

| Trigger | Workflow | Purpose |
| --- | --- | --- |
| SY | Create SyRS | Build an ISO 29148 Clause 8 System Requirements Specification |
| EE | Enrich Epics | Add requirement traceability IDs and coverage maps to epics |
| RT | RTM | Generate a Requirements Traceability Matrix linking all levels |
| QG | Quality Gate | Run a phase-transition gate check (QG-1, QG-2, or QG-3) |
| CV | Cross-Doc Validation | Check consistency across StRS, SyRS, PRD, and epics |

### Implementation Phase

| Trigger | Workflow | Purpose |
| --- | --- | --- |
| CM | Change Management | Formal change control for baselined requirement documents |
| IR | ISO Readiness | Comprehensive ISO readiness assessment with a 0-100 score |

### Anytime

| Trigger | Workflow | Purpose |
| --- | --- | --- |
| CA | Compliance Audit | Multi-standard compliance assessment against all active standards |
| SD | Standards Dashboard | Compliance status summary across all active standards |

## TEA Integration

When both ASE and TEA (Test Engineering Architect) are installed in the same project, TEA workflows automatically detect formal requirement IDs produced by ASE and extend traceability into the testing domain.

| TEA Workflow | Enhancement |
| --- | --- |
| TR (Trace) | Adds an FR ID column to the traceability matrix and computes FR coverage metrics |
| TD (Test Design) | Adds an FR ID column to the test coverage plan for requirement-to-test linking |
| NR (NFR Assessment) | Maps NFR IDs from ASE into the NFR assessment report |

This integration closes the traceability chain from stakeholder needs through system requirements, software requirements, epics, and all the way to test cases.

## Knowledge Base

ASE ships with 18 JIT-loaded knowledge fragments organized into four categories. Fragments are loaded only when the current workflow step needs them, keeping context focused and relevant.

| Category | Count | Fragments |
| --- | --- | --- |
| Core Auditing | 4 | auditor-principles, checklist-enforcement, standards-harmonization, future-standards-guide |
| ISO 29148 | 10 | iso-29148-overview, requirement-quality-criteria, vv-methods, strs-clause-7-guide, syrs-clause-8-guide, srs-clause-9-guide, traceability-principles, requirement-attributes, quality-gate-framework, change-control-principles |
| Quality and Consistency | 4 | cross-document-consistency, requirement-patterns, iso-terminology, document-versioning |

The knowledge index (`audit-index.csv`) maps fragment IDs to files with tags, enabling the agent to discover and load the right fragments for each task.

:::tip[Getting Started]
Run `EP` (Enrich PRD) as your first workflow. It takes an existing PRD and adds ISO 29148 sections, giving you immediate value without creating new documents from scratch.
:::

## Configuration

ASE is configured through three variables defined in `module.yaml` and prompted during installation.

| Variable | Purpose | Default |
| --- | --- | --- |
| `audit_artifacts` | Output folder for all audit artifacts | `{output_folder}/audit-artifacts` |
| `audit_active_standards` | Which standards to enforce | `iso-29148` |
| `audit_enforcement_level` | Strict (zero tolerance) or advisory (waivers allowed) | `strict` |

:::note[Enforcement Levels]
Strict mode treats every CRITICAL or HIGH finding as a blocker. Advisory mode issues warnings and allows documented waivers. Choose advisory when adopting ASE incrementally, and strict for formal audits or regulated projects.
:::
