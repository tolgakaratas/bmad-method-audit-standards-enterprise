# Step 04: Validate and Complete - Final Traceability Verification

## Objective

Load the enrichment checklist, validate all traceability enrichment items, check that original content was fully preserved, and present a completion report.

---

## 1. Load Checklist

Load the validation checklist from `{installed_path}/checklist.md`.

## 2. Validate Content Preservation

Perform a preservation check across all enriched epic documents:

- Compare original epic structure against enriched epic structure
- Verify all original stories are present with unmodified content
- Verify original acceptance criteria are preserved
- Verify original epic metadata is preserved
- Report any preservation concerns

Result: PASS / FAIL with details

## 3. Validate Traceability Injection

For each enriched epic:
- Verify every story has a `Traces To:` block
- Verify all FR IDs referenced are valid (exist in the PRD)
- Verify all SyRS IDs referenced are valid (if SyRS was loaded)
- Verify all StRS IDs referenced are valid (if StRS was loaded)
- Check for formatting consistency across all traceability blocks
- Count: [X] stories with traceability, [Y] stories without

Result: PASS / FAIL with details

## 4. Validate FR Coverage Map

- Verify FR Coverage Map section is present
- Verify all PRD FRs appear in the coverage map
- Verify coverage percentages are accurately calculated
- Check Must-Have coverage meets minimum threshold (> 95%)
- Verify uncovered FRs have status assignments (Plan/Defer/Out-of-Scope)
- Verify orphan stories are classified

Result: PASS / FAIL with coverage percentage

## 5. Validate Cross-Document Consistency

- Verify FR IDs in epics match exactly with PRD
- Verify SyRS IDs match source document (if applicable)
- Verify StRS IDs match source document (if applicable)
- Check for any typos or mismatched IDs
- If RTM exists, verify consistency with RTM traceability data

Result: PASS / FAIL with details

## 6. Completion Report

Present the final enrichment completion report:

```
EPICS ENRICHMENT COMPLETION REPORT
====================================
Date: {date}

VALIDATION RESULTS:
  Content Preservation:     [PASS/FAIL]
  Traceability Injection:   [PASS/FAIL] - [X] stories enriched
  FR Coverage Map:          [PASS/FAIL] - [X]% overall coverage
  Cross-Document Consistency: [PASS/FAIL]

OVERALL RESULT: [PASS/FAIL]

ENRICHMENT SUMMARY:
  - [X] epic files enriched
  - [Y] stories with traceability references
  - [Z] FR references injected
  - [W] FRs covered by stories ([V]% coverage)
  - [U] uncovered FRs identified
  - [T] orphan stories classified

COVERAGE BY PRIORITY:
  Must-Have:   [X]% [PASS/FAIL threshold: 95%]
  Should-Have: [X]%
  Could-Have:  [X]%

RECOMMENDED NEXT STEPS:
  1. Run rtm workflow to update/generate Requirements Traceability Matrix
  2. Address uncovered Must-Have FRs by creating new stories
  3. Run iso-readiness workflow for comprehensive compliance assessment
```

Update frontmatter in all enriched epics: `stepsCompleted`: ["step-01", "step-02", "step-03", "step-04"]

---

## MENU

Present the following options:

- **[R] Review Issues** - Show detailed view of any FAIL items with specific locations
- **[F] Finalize** - Save all enriched epics and mark workflow as complete
- **[A] Approve** - Approve the enrichment and update epic status to "Enriched"

Wait for user selection. On 'F' or 'A', the workflow is complete.
