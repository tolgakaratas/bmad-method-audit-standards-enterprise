# Step 01: Preflight - Load Epics and Supporting Artifacts

## Objective

Load all epic documents and supporting artifacts (PRD, StRS, SyRS, RTM) needed for requirement traceability enrichment. Confirm readiness with the user before proceeding.

---

## 1. Load Epic Documents

Scan `{planning_artifacts}` and `{implementation_artifacts}` for epic documents.

Epic files are typically named:
- `epic-*.md`
- `epics.md`
- `epics-*.md`

If no epics are found:
- Report: "No epic documents found at the configured artifact locations. This workflow requires existing epics to enrich."
- Halt the workflow.

If epics are found:
- Report the number of epic files found
- Report file names and locations
- Report total number of stories identified across all epics

## 2. Load PRD

Load the PRD from `{planning_artifacts}`.

If no PRD is found:
- Report: "WARNING: No PRD found. FR references cannot be validated without a PRD. Traceability injection will be limited."
- Ask user if they want to continue without PRD validation.

If PRD is found:
- Extract all formal requirement IDs (FR-[AREA]-###, NFR-[AREA]-###)
- Count total FRs and NFRs identified
- Report: "PRD loaded with [X] FRs and [Y] NFRs available for traceability mapping"

## 3. Load Upstream Documents

Check for StRS and SyRS:

- Check `{audit_artifacts}` and `{planning_artifacts}` for StRS
- Check `{audit_artifacts}` and `{planning_artifacts}` for SyRS

If found:
- Extract requirement IDs (STK-[AREA]-###, SYS-[AREA]-###)
- Report which upstream documents are available

If not found:
- Report: "No upstream StRS/SyRS found. Traceability will be limited to PRD FR references."

## 4. Load RTM

Check `{audit_artifacts}` for an existing RTM document.

If found:
- Report: "RTM found - enrichment will be cross-checked against existing traceability matrix"
- Extract existing traceability mappings for consistency validation

If not found:
- Report: "No RTM found - epic enrichment will proceed independently; RTM can be generated afterward"

## 5. Preflight Summary

Present a summary to the user:

```
PREFLIGHT SUMMARY
=================
Epics:       [X] files found with [Y] total stories
PRD:         [found/not found] - [X] FRs, [Y] NFRs identified
StRS:        [found/not found] - [X] stakeholder requirements
SyRS:        [found/not found] - [X] system requirements
RTM:         [found/not found]

Ready to proceed with epics traceability enrichment.
```

---

## MENU

Present the following options:

- **[C] Continue** - Proceed to traceability injection (Step 02)
- **[Q] Quit** - Exit the workflow

Wait for user selection. On 'C', read fully and follow: `{installed_path}/steps-c/step-02-traceability-injection.md`
