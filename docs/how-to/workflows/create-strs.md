---
title: "Create StRS"
description: "Create an ISO 29148 Clause 7 Stakeholder Requirements Specification"
---

Use the `create-strs` workflow to produce a complete Stakeholder Requirements Specification (StRS) that satisfies ISO 29148 Clause 7, capturing business objectives, operational needs, user requirements, and project constraints in a single auditable document.

## When to Use This

- You are starting a new project and need to formally capture stakeholder needs before writing a PRD.
- Your organization requires ISO 29148 compliance and you need a Clause 7 artifact.
- You want to establish a traceable baseline of stakeholder requirements that flows into SyRS and PRD.
- A quality gate (QG-1) is upcoming and you need the StRS to pass the Planning phase transition.
- You are onboarding a new stakeholder group and need to document their requirements alongside existing ones.

## When to Skip This

- Your project uses a lightweight planning track that does not require formal stakeholder specifications.
- A valid StRS already exists and only needs enhancement (use the `steps-e` enhance mode instead).

:::note[Prerequisites]
Before starting, ensure you have:
- A PRD or Product Brief with initial project scope and vision.
- Access to stakeholder interviews, surveys, or documented business context.
- The ASE module installed and the Auditor persona loaded (`audit` in chat).
- Your `_bmad/audit/config.yaml` configured with `audit_artifacts` path and `audit_active_standards` including ISO 29148.
:::

## Steps

### Step 1: Load Context and Initialize

Type `CS` in chat to trigger the workflow. The auditor loads your project configuration from `_bmad/audit/config.yaml` and `_bmad/bmm/config.yaml`, then reads the initialization step file.

Provide any existing PRD, Product Brief, or stakeholder notes when prompted. The auditor creates the output file with frontmatter state tracking and sets up the StRS document skeleton.

### Step 2: Identify Stakeholders

The auditor guides you through a structured stakeholder identification exercise. For each stakeholder group, you define:

- **Name and role** within the project context.
- **Influence level** (decision-maker, contributor, observer).
- **Key concerns and expectations** for the system.

The auditor writes stakeholder profiles into the StRS using ISO 29148 Clause 7 formatting.

### Step 3: Define Business Management Requirements

Capture the business context that drives the project. This includes business objectives (using SMART criteria where possible), the business environment, organizational policies, and any regulatory obligations.

The auditor prompts you for each sub-area and records requirements with unique IDs (e.g., `BO-001`, `BP-001`).

### Step 4: Define Operational Requirements

Document the operational processes, workflows, and quality expectations the system must support. Cover operational scenarios, system interactions, and operational quality attributes like availability and response time.

Requirements are recorded with IDs such as `OP-001` and `OQ-001`.

### Step 5: Define User Requirements

For each stakeholder group identified in Step 2, define the specific user interaction requirements. Cover user tasks, usability expectations, accessibility needs, and user environment constraints.

Requirements use IDs like `UP-001` and are linked to their source stakeholder profiles.

### Step 6: Define Operational Concept and Scenarios

Describe how the system fits into the broader operational environment. Document key operational scenarios showing user-system interactions, system boundaries, and expected behaviors under normal and exception conditions.

### Step 7: Define Project Constraints and Assumptions

Capture all constraints that bound the project: budget, schedule, technology mandates, regulatory requirements, and organizational limitations. Document assumptions that underpin the requirements, flagging any that carry risk if they prove incorrect.

Constraints use IDs like `BC-001`, `TC-001`, and `RC-001`.

### Step 8: Quality Check and Complete

The auditor runs a quality check against the ISO 29148 Clause 7 checklist, verifying:

- All required sections are present and substantive.
- Every requirement has a unique ID and proper attributes.
- Stakeholder traceability is maintained (each requirement links to a stakeholder).
- No ambiguous or incomplete requirements remain.

Once the checklist passes, the auditor finalizes the StRS, updates frontmatter with all completed steps, and saves the document to your `audit_artifacts` directory.

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| StRS document | `{audit_artifacts}/strs.md` | Complete ISO 29148 Clause 7 Stakeholder Requirements Specification with frontmatter state tracking. |
| Stakeholder profiles | Embedded in StRS | Categorized stakeholder descriptions with influence levels. |
| Requirement IDs | Embedded in StRS | Unique IDs for every requirement (BO, OP, UP, OS, BC, TC, RC prefixes). |

:::tip[Tri-Modal Support]
This workflow supports three modes. Use `steps-c` (create) for a new StRS from scratch, `steps-e` (enhance) to improve an existing StRS with additional detail and quality improvements, and `steps-v` (validate) to run a standalone validation pass on an existing StRS without modification.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| Stakeholder interviews are incomplete | Run the workflow with available information and mark requirements as `proposed` status. Return to enhance mode (`steps-e`) after gathering more input. |
| Conflicting requirements across stakeholder groups | The auditor flags conflicts during the quality check. Resolve conflicts by documenting agreed priorities and recording the resolution rationale in the StRS. |
| StRS feels too large for the project scope | Focus on the sections most relevant to your project. ISO 29148 requires all sections to be present, but sections can note "Not applicable" with justification. |
