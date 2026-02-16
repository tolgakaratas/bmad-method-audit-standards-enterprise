# Step 01: Preflight - Load and Assess PRD

## Objective

Load the existing PRD and all supporting artifacts needed for ISO 29148 Clause 9 enrichment. Confirm readiness with the user before proceeding.

---

## 1. Load PRD

Load the existing PRD from `{planning_artifacts}`.

If no PRD is found:
- Report: "No PRD found at the configured planning_artifacts location. This workflow requires an existing PRD to enrich."
- Halt the workflow.

If PRD is found:
- Report the file name and location
- Report the PRD title and version (from frontmatter if available)
- Report the approximate number of sections and requirements identified

## 2. Load Knowledge Base

Load the following KB fragments for reference during enrichment:

- **srs-clause-9-guide** - ISO 29148 Clause 9 structural and content requirements
- **requirement-quality-criteria** - The 9 quality criteria for evaluating individual requirements

Report which KB fragments were successfully loaded.

## 3. Check for Upstream Documents

Check for existing StRS and SyRS documents:

- Check `{audit_artifacts}` for StRS and SyRS
- Check `{planning_artifacts}` for StRS and SyRS

If found:
- Report which upstream documents exist
- Note: "Upstream documents will be used for Source attribute traceability during enrichment"

If not found:
- Report: "No upstream StRS/SyRS found. Source attributes will reference stakeholder needs or business objectives directly."

## 4. Check for Existing RTM

Check `{audit_artifacts}` for an existing RTM document.

If found:
- Report: "RTM found - enrichment will maintain consistency with existing traceability matrix"

If not found:
- Report: "No RTM found - this is acceptable; RTM can be generated after enrichment"

## 5. Preflight Summary

Present a summary to the user:

```
PREFLIGHT SUMMARY
=================
PRD:          [found/not found] - [filename]
StRS:         [found/not found]
SyRS:         [found/not found]
RTM:          [found/not found]
KB Fragments: [loaded count] / 2

Ready to proceed with PRD enrichment.
```

---

## MENU

Present the following options:

- **[C] Continue** - Proceed to gap analysis (Step 02)
- **[Q] Quit** - Exit the workflow

Wait for user selection. On 'C', read fully and follow: `{installed_path}/steps-c/step-02-gap-analysis.md`
