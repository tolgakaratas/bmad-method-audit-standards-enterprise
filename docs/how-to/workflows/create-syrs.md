---
title: "Create SyRS"
description: "Create an ISO 29148 Clause 8 System Requirements Specification"
---

Use the `create-syrs` workflow to produce a complete System Requirements Specification (SyRS) that satisfies ISO 29148 Clause 8, translating stakeholder needs into system-level functional, interface, performance, and operational requirements with full traceability.

## When to Use This

- You have completed the StRS and PRD and need to define system-level requirements before implementation.
- Your project requires ISO 29148 Clause 8 compliance for a formal SyRS artifact.
- You need to decompose software requirements into system functions, interfaces, and quality attributes.
- A quality gate (QG-3) is approaching and you need the SyRS for the Solutioning-to-Implementation transition.
- Your architecture document needs a formal requirements baseline to validate against.

## When to Skip This

- Your project operates on a lightweight track without system-level specification needs.
- A valid SyRS already exists and only requires enhancement (use `steps-e` enhance mode).

:::note[Prerequisites]
Before starting, ensure you have:
- A completed StRS (from the `create-strs` workflow or equivalent).
- A PRD with functional and non-functional requirements defined.
- Architecture documents or technical design notes (recommended but not mandatory).
- The ASE module installed with the Auditor persona loaded.
- Your `_bmad/audit/config.yaml` configured with ISO 29148 as an active standard.
:::

## Steps

### Step 1: Load Context and Initialize

Type `SY` in chat to trigger the workflow. The auditor loads project configuration, discovers existing StRS and PRD documents, and creates the SyRS output file with frontmatter state tracking.

You are prompted to confirm which source documents are available. The auditor establishes the traceability baseline by extracting requirement IDs from the StRS and PRD.

### Step 2: Define System Context and Boundaries

Define the system scope, purpose, and boundaries. The auditor guides you through documenting the system context diagram (what is inside vs. outside the system), key external actors, and the operational environment.

This step establishes the foundation for all subsequent system requirements.

### Step 3: Define System Functions

Map stakeholder and software requirements to system-level functions. For each major capability area, define what the system must do at the system level, with traceability back to StRS and PRD requirement IDs.

System function requirements use IDs like `SYS-FUNC-001` and include source traceability attributes.

### Step 4: Define Interface Requirements

Document all system interfaces across five categories:

- **External system interfaces** (third-party integrations, APIs).
- **User interfaces** (interaction patterns, accessibility).
- **Hardware interfaces** (devices, sensors, peripherals).
- **Software interfaces** (operating systems, libraries, databases).
- **Communication interfaces** (protocols, data formats, network requirements).

Interface requirements use IDs like `SYS-IF-001`.

### Step 5: Define Quality and Performance Requirements

Specify measurable quality attributes including performance targets (response time, throughput, capacity), reliability metrics (MTBF, availability), security requirements, and usability standards.

Each quality requirement must be quantified with acceptance criteria and assigned a verification method.

### Step 6: Define Operational Requirements and System Modes

Document how the system operates across different modes and states: normal operation, degraded mode, maintenance mode, startup/shutdown sequences, and emergency procedures.

Define state transitions, conditions that trigger mode changes, and behavioral expectations in each mode.

### Step 7: Define Design Constraints and Lifecycle Requirements

Capture constraints imposed by standards compliance, platform mandates, technology selections, and organizational policies. Document lifecycle considerations including installation, training, maintenance, and decommissioning requirements.

### Step 8: Define Verification Plan

For every system requirement, assign a verification method from the four standard V&V approaches:

- **Inspection** for documentation and design reviews.
- **Analysis** for mathematical or model-based verification.
- **Demonstration** for operational capability proof.
- **Test** for quantitative measurement against acceptance criteria.

The auditor generates a verification summary table linking each SyRS requirement to its method.

### Step 9: Quality Check and Complete

The auditor runs the ISO 29148 Clause 8 checklist, verifying all required sections are present, every requirement has proper IDs and attributes, traceability to StRS/PRD is maintained, and no quality criteria violations exist.

The finalized SyRS is saved with updated frontmatter to your `audit_artifacts` directory.

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| SyRS document | `{audit_artifacts}/syrs.md` | Complete ISO 29148 Clause 8 System Requirements Specification with state tracking. |
| Traceability links | Embedded in SyRS | Every system requirement traces to StRS and/or PRD source requirements. |
| Verification plan | Embedded in SyRS | V&V method assignment for every system requirement. |

:::tip[Tri-Modal Support]
This workflow supports three modes. Use `steps-c` (create) for a new SyRS, `steps-e` (enhance) to improve an existing SyRS with deeper detail and quality refinements, and `steps-v` (validate) to audit an existing SyRS without modification.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| StRS is not yet available | The workflow can proceed with PRD only, but traceability to stakeholder requirements will be incomplete. Create the StRS first for full compliance. |
| Too many interface categories feel irrelevant | Mark irrelevant interface categories as "Not applicable" with brief justification. ISO 29148 requires all categories to be addressed, even if the answer is N/A. |
| Verification methods are unclear for certain requirements | Default to "Test" for functional requirements and "Analysis" for quality attributes. The auditor provides guidance on method selection during Step 8. |
