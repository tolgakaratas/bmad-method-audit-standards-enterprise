---
title: "Glossary"
description: "Terminology and definitions for Audit Standards Enterprise"
---

# Glossary

Authoritative definitions for all terms used across ASE documentation, workflows, and generated artifacts. Terms are grouped by domain and alphabetized within each category.

## Standards and Compliance

| Term | Definition |
|---|---|
| **ASE** | Audit Standards Enterprise, a BMAD module that adds formal standards compliance, quality governance, and multi-standard auditing to development workflows. |
| **Audit Trail** | Chronological record of all compliance evaluations, findings, waivers, and remediation actions taken during a project. |
| **Checklist Enforcement** | Mandatory application of standard-specific checklists during every workflow step, with severity-classified findings for each failed item. |
| **Compliance Audit** | Systematic evaluation of project artifacts against one or more active standards, producing a per-control pass/fail report with evidence references. |
| **Cross-Standard Harmonization** | Mapping of equivalent controls across multiple standards (ISO 27001, SOC 2, NIST, OWASP) to eliminate redundant evaluations when multiple standards are active. |
| **Finding** | Documented non-conformity discovered during an audit or validation workflow, classified by severity (critical, major, minor) and linked to a specific standard clause. |
| **ISO 29148** | International standard for requirements engineering processes and products, defining structure and quality criteria for StRS, SyRS, and SRS specifications. |
| **Remediation** | Corrective action taken to resolve a finding, tracked from identification through implementation to verification of closure. |
| **Standard** | Published normative document establishing requirements, guidelines, or characteristics for activities or their results. ASE enforces standards through checklist-driven workflows. |
| **Waiver** | Documented exception to a checklist item, available only in advisory enforcement mode, requiring justification and approver sign-off. |
| **Zero Tolerance** | Enforcement philosophy where every checklist item is mandatory with no exceptions. Active in strict enforcement mode. |

## Requirements Engineering

| Term | Definition |
|---|---|
| **Constraint** | Externally imposed limitation that restricts the solution space, such as regulatory requirements, budget caps, or technology mandates. |
| **Functional Requirement (FR)** | Specifies a behavior or capability the system must exhibit, identified by the `FR-{AREA}-{NNN}` pattern. |
| **Non-Functional Requirement (NFR)** | Specifies a quality attribute or performance target the system must meet, identified by the `NFR-{AREA}-{NNN}` pattern. |
| **Quality Criteria** | Nine attributes every well-formed requirement must satisfy: necessary, implementation-free, unambiguous, consistent, complete, singular, feasible, traceable, and verifiable. |
| **Requirement** | Statement that identifies a capability, condition, or constraint a system must satisfy, expressed in a form that permits verification. |
| **Requirement Attribute** | Metadata field attached to a requirement, including priority, status, source, rationale, and assigned V&V method. |
| **Software Requirements Specification (SRS)** | ISO 29148 Clause 9 document specifying software-level functional and non-functional requirements. In BMAD projects, the enriched PRD serves as the SRS. |
| **Stakeholder Requirements Specification (StRS)** | ISO 29148 Clause 7 document capturing stakeholder needs, constraints, and assumptions before system-level decomposition. |
| **System Requirements Specification (SyRS)** | ISO 29148 Clause 8 document specifying system-level requirements derived from stakeholder requirements, covering functions, interfaces, modes, and constraints. |

## Traceability and Governance

| Term | Definition |
|---|---|
| **Baseline** | Approved snapshot of a requirement document at a specific point in time, serving as the reference for change control. |
| **Backward Traceability** | Links from a lower-level artifact (implementation, test case) back to the requirement it satisfies, answering "why does this exist?" |
| **Change Request (CR)** | Formal proposal to modify a baselined requirement, subject to impact analysis, approval, and controlled implementation. |
| **Forward Traceability** | Links from a requirement down to the artifacts that implement and verify it, answering "is this requirement addressed?" |
| **Orphan Requirement** | Requirement that lacks either upstream traceability (no source) or downstream traceability (no implementation or test), flagged by the RTM workflow. |
| **Quality Gate (QG)** | Phase-transition checkpoint that evaluates whether all entry criteria for the next development phase are satisfied. ASE defines QG-1, QG-2, and QG-3. |
| **Requirements Traceability Matrix (RTM)** | Table mapping every requirement to its source, implementation, and verification artifacts across all specification levels. |

:::note[Quality Gate Levels]
QG-1 governs Planning-to-Solutioning transition. QG-2 governs Solutioning-to-Implementation transition. QG-3 governs Implementation-to-Release transition. Each gate has distinct entry and exit criteria.
:::

## Verification and Validation

| Term | Definition |
|---|---|
| **Analysis** | V&V method that uses mathematical or logical reasoning to confirm a requirement is met, applied when testing is impractical or insufficient. |
| **Demonstration** | V&V method that shows system behavior through operation, proving capability without measuring precise values. |
| **IADT** | Acronym for the four V&V methods defined by ISO 29148: Inspection, Analysis, Demonstration, and Test. |
| **Inspection** | V&V method that examines artifacts (documents, code, configurations) to verify conformance without executing the system. |
| **Test** | V&V method that executes the system under controlled conditions and compares actual results against expected outcomes. |
| **V&V Plan** | Document assigning a specific verification and validation method (from IADT) to every requirement, ensuring each requirement has a defined path to confirmation. |
| **Verification** | Process of evaluating whether a system or component satisfies the conditions imposed by its requirements specification. Answers "did we build it right?" |
| **Validation** | Process of evaluating whether a system satisfies the stakeholder needs and intended use. Answers "did we build the right thing?" |

## ASE Architecture

| Term | Definition |
|---|---|
| **Agent** | AI persona with a defined role, knowledge bindings, and workflow access. ASE provides one agent: Tolga (Standards Auditor). |
| **Knowledge Fragment** | Self-contained document providing standards expertise on a specific domain, loaded by the agent on demand during workflow execution. |
| **Step File** | Individual workflow step definition containing instructions, checklist items, and completion criteria for one phase of a workflow. |
| **Tri-Modal Workflow** | Workflow pattern with three phases: preflight analysis, core execution (create/enhance), and validation. Used by CS, EP, SY, and EE workflows. |
| **Workflow** | Sequence of step files that together accomplish a specific compliance task, triggered by a two-letter command code. |

:::tip[Architecture Overview]
ASE follows a modular architecture where the agent (Tolga) orchestrates workflows by loading the appropriate knowledge fragments for each step. The 18 knowledge fragments, 12 workflows, and single agent compose the complete ASE system.
:::
