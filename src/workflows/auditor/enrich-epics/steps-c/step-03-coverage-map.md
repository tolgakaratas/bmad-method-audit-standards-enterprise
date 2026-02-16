# Step 03: FR Coverage Map - Generate Requirement Coverage Analysis

## Objective

Generate a comprehensive FR Coverage Map that shows which stories cover which functional requirements, identifies coverage gaps, and calculates coverage metrics.

---

## 1. Build Coverage Matrix

Using the traceability data injected in Step 02, build a complete coverage matrix:

### Forward Coverage (FR -> Stories)

For every FR in the PRD, identify which stories cover it:

| FR ID | FR Title | Covered By | Coverage Status |
|-------|----------|-----------|-----------------|
| FR-AUTH-001 | User login | Epic 1 / Story 1.1, Story 1.2 | Covered |
| FR-AUTH-002 | Password reset | Epic 1 / Story 1.3 | Covered |
| FR-DATA-001 | Data export | (none) | NOT COVERED |

### Backward Coverage (Story -> FRs)

For every story, confirm its FR references:

| Epic | Story | FR References | Orphan? |
|------|-------|---------------|---------|
| Epic 1 | Story 1.1 | FR-AUTH-001 | No |
| Epic 3 | Story 3.5 | (none) | YES - Derived |

## 2. Calculate Coverage Metrics

### Overall Metrics

- **Total FRs in PRD**: [count]
- **FRs covered by at least one story**: [count]
- **FRs NOT covered**: [count]
- **Overall FR coverage**: [percentage]%

### Coverage by Priority

| Priority | Total FRs | Covered | Coverage |
|----------|-----------|---------|----------|
| Must Have | [count] | [count] | [pct]% |
| Should Have | [count] | [count] | [pct]% |
| Could Have | [count] | [count] | [pct]% |
| Won't Have | [count] | [count] | N/A |

### Coverage by Area

| Area | Total FRs | Covered | Coverage |
|------|-----------|---------|----------|
| AUTH | [count] | [count] | [pct]% |
| DATA | [count] | [count] | [pct]% |
| ... | ... | ... | ... |

## 3. Identify Gaps

### Uncovered FRs

List all FRs that have no story coverage with their details:

For each uncovered FR:
- FR ID and title
- Priority level
- Recommended action: Plan / Defer / Out-of-Scope
- Suggested epic placement (if Plan)

### Orphan Stories

List all stories with no FR reference:

For each orphan story:
- Story reference (epic/story number)
- Story title
- Classification: Derived / Infrastructure / Technical Debt

## 4. Write FR Coverage Map

Add the FR Coverage Map as a new section in each epic document (or as a standalone coverage document if preferred).

The coverage map section should include:
- Coverage summary table
- Coverage by priority breakdown
- Uncovered FRs list with recommended actions
- Orphan stories list

Recommended placement: At the end of the epic document, before appendices.

If the user prefers a standalone document, save to: `{audit_artifacts}/fr-coverage-map-{date}.md`

## 5. Coverage Map Summary

Present coverage results:

```
FR COVERAGE MAP SUMMARY
========================
Overall FR Coverage: [X]% ([Y] of [Z] FRs covered)

MUST-HAVE Coverage:   [X]% - [status indicator]
SHOULD-HAVE Coverage: [X]% - [status indicator]
COULD-HAVE Coverage:  [X]% - [status indicator]

Uncovered FRs: [count]
Orphan Stories: [count]

Coverage Assessment: [PASS if Must-Have > 95% / WARN if 85-95% / FAIL if < 85%]
```

---

## MENU

Present the following options:

- **[A] Advanced** - Show full coverage matrix with all FRs and stories
- **[P] Party** - Show simplified coverage summary
- **[C] Continue** - Proceed to final validation (Step 04)
- **[Q] Quit** - Exit the workflow

Wait for user selection. On 'C', read fully and follow: `{installed_path}/steps-c/step-04-validate-complete.md`
