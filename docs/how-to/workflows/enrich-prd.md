---
title: "Enrich PRD"
description: "Add ISO 29148 Clause 9 sections to your existing PRD"
---

Use the `enrich-prd` workflow to add ISO 29148 Clause 9 compliant sections to your existing BMM PRD without modifying or removing any original content, supplementing it with formal requirement IDs, verification plans, interface specifications, and traceability attributes.

## When to Use This

- You have an existing BMM PRD and need to bring it into ISO 29148 compliance.
- Your PRD lacks formal requirement IDs (FR-XXX, NFR-XXX) needed for traceability.
- A quality gate or compliance audit requires Clause 9 sections that your PRD does not yet contain.
- You want to add V&V method assignments to existing requirements without rewriting them.
- You are preparing the PRD for RTM generation and need structured requirement identifiers.

## When to Skip This

- Your PRD was already created with ISO 29148 Clause 9 structure (run `validate-prd-iso` to confirm).
- You need to create a PRD from scratch (use the standard BMM PRD workflow first, then enrich).

:::note[Prerequisites]
Before starting, ensure you have:
- An existing `PRD.md` in your `planning_artifacts` directory.
- The ASE module installed with the Auditor persona loaded.
- Familiarity with your PRD content so you can confirm the auditor's enrichment suggestions.
:::

## Steps

### Step 1: Load PRD and Knowledge Base

Type `EP` in chat to trigger the workflow. The auditor loads your existing PRD and the ISO 29148 Clause 9 knowledge base fragment (`srs-clause-9-guide`).

The auditor reads the entire PRD to understand its current structure, content areas, and any existing requirement formatting. No changes are made during this step.

### Step 2: Run Gap Analysis Against Clause 9

The auditor compares your PRD structure against the ISO 29148 Clause 9 required sections and produces a gap report showing:

- **Present sections** that already satisfy Clause 9 requirements.
- **Partial sections** that exist but need additional ISO attributes (e.g., requirements without IDs).
- **Missing sections** that must be added (e.g., interface requirements, design constraints, V&V plan).

You review the gap report and confirm which sections to enrich.

### Step 3: Enrich Sections

The auditor adds ISO 29148 content to the PRD section by section:

**Requirement IDs.** Every functional requirement receives a formal ID using the pattern `FR-[AREA]-###`. Non-functional requirements receive `NFR-[AREA]-###` IDs. Original requirement text is preserved; IDs are added as prefixes or metadata.

**Requirement attributes.** Each requirement gains source traceability (link to StRS/SyRS if available), priority classification, and status tracking.

**V&V method assignments.** Each requirement is assigned a verification method (Inspection, Analysis, Demonstration, or Test) with brief rationale.

**Missing sections.** New sections are appended for interface requirements, design constraints, and any other Clause 9 gaps identified in Step 2.

All original PRD content remains untouched. New content is clearly marked as ISO 29148 additions.

### Step 4: Validate Enrichment Checklist

The auditor runs a final validation pass confirming:

- All functional and non-functional requirements have formal IDs.
- V&V methods are assigned to every requirement.
- Required Clause 9 sections are present.
- Original PRD content is preserved without modification.
- Frontmatter is updated with enrichment metadata and completion status.

The enriched PRD is saved back to its original location.

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| Enriched PRD | `{planning_artifacts}/PRD.md` | Original PRD with ISO 29148 Clause 9 sections added. All original content preserved. |
| Requirement IDs | Embedded in PRD | Formal FR-XXX and NFR-XXX identifiers on every requirement. |
| V&V plan | Embedded in PRD | Verification method assigned to each requirement. |

:::tip[Preservation Guarantee]
The enrich workflow operates under a strict "supplement, never overwrite" policy. Your original PRD content, structure, and formatting are preserved exactly as written. ISO sections are added alongside existing content, clearly distinguished from the original material.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| PRD has informal requirements without clear boundaries | The auditor identifies requirement-like statements and proposes formal requirement boundaries. Confirm or adjust each proposed requirement before IDs are assigned. |
| PRD already has some formal IDs but in a different format | The auditor maps existing IDs to the ISO-compliant format and creates a cross-reference table so no traceability is lost. |
| Enrichment makes the PRD too long | ISO sections are appended as discrete blocks. You can collapse them in your document viewer. The structure supports both human reading and automated traceability tooling. |
