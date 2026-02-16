# Step 04: Validate and Complete - Final Enrichment Verification

## Objective

Load the enrichment checklist, validate all enrichment items against the enriched PRD, check that original content was fully preserved, and present a completion report.

---

## 1. Load Checklist

Load the validation checklist from `{installed_path}/checklist.md`.

## 2. Validate Content Preservation

Perform a preservation check:

- Compare original PRD structure against enriched PRD structure
- Verify all original sections are present
- Verify original requirement text is unmodified
- Verify original frontmatter is preserved (with enrichment additions)
- Report any preservation concerns

Result: PASS / FAIL with details

## 3. Validate Requirement IDs

- Verify all FRs have formal IDs (FR-[AREA]-###)
- Verify all NFRs have formal IDs (NFR-[AREA]-###)
- Check for duplicate IDs
- Check for ID format consistency
- Count: [X] FRs assigned, [Y] NFRs assigned

Result: PASS / FAIL with details

## 4. Validate Attributes

For each attribute type, calculate coverage:

- **Source**: [X]% of requirements have Source attribute
- **Priority**: [X]% of requirements have Priority attribute
- **V&V Method**: [X]% of requirements have V&V Method
- **Status**: [X]% of requirements have Status attribute

Target: 100% coverage for all attributes.

Result: PASS / FAIL with coverage percentages

## 5. Validate Added Sections

Check presence and completeness of enriched sections:

- [ ] Interface Requirements section: present and populated
- [ ] Design Constraints section: present and populated
- [ ] Verification Plan section: present and populated
- [ ] Requirement Attribute Table: present and complete

Result: PASS / FAIL with details

## 6. Validate Requirement Quality

Sample check requirements against the 9 quality criteria:

- Check a representative sample (minimum 5 requirements or 20%, whichever is larger)
- Flag any requirements with quality concerns
- Report quality score for sampled requirements

Result: PASS / FAIL with quality score

## 7. Validate Traceability

- Check that Source attributes reference valid upstream IDs (if upstream docs exist)
- Check for orphan requirements (no source)
- Check for derived requirements (proper justification documented)
- Report traceability coverage percentage

Result: PASS / FAIL with coverage percentage

## 8. Completion Report

Present the final enrichment completion report:

```
ENRICHMENT COMPLETION REPORT
=============================
Date: {date}
PRD: [filename]

VALIDATION RESULTS:
  Content Preservation:    [PASS/FAIL]
  Requirement IDs:         [PASS/FAIL] - [X] FRs, [Y] NFRs assigned
  Attribute Coverage:      [PASS/FAIL] - Source [X]%, Priority [Y]%, V&V [Z]%
  Added Sections:          [PASS/FAIL] - [X] of 3 sections added
  Requirement Quality:     [PASS/FAIL] - [X]/9 average quality score
  Traceability:            [PASS/FAIL] - [X]% coverage

OVERALL RESULT: [PASS/FAIL]

ENRICHMENT SUMMARY:
  - [X] functional requirements formally identified
  - [Y] non-functional requirements formally identified
  - [Z] interface requirements added
  - [W] design constraints added
  - Verification plan with [N] requirements mapped

RECOMMENDED NEXT STEPS:
  1. Run validate-prd-iso workflow for formal compliance scoring
  2. Run rtm workflow to update traceability matrix
  3. Run enrich-epics workflow to add FR coverage to epics
```

Update frontmatter: `stepsCompleted`: ["step-01", "step-02", "step-03", "step-04"]

---

## MENU

Present the following options:

- **[R] Review Issues** - Show detailed view of any FAIL items with specific locations
- **[F] Finalize** - Save final enriched PRD and mark workflow as complete
- **[A] Approve** - Approve the enrichment and update PRD status to "Enriched"

Wait for user selection. On 'F' or 'A', the workflow is complete.
