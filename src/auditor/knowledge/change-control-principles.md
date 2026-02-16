# Change Control Principles -- ISO 29148 Alignment

## 1. Baseline Management

### 1.1 What Is a Baseline?

A baseline is a **formally approved and frozen snapshot** of a set of requirement documents at a specific point in time. Once baselined, the documents represent the agreed-upon scope and specification against which all subsequent work is measured.

A baseline serves as:

- **A reference point** for measuring progress and change
- **A contractual anchor** between stakeholders and the development team
- **An audit trail origin** for traceability and compliance
- **A rollback target** if changes need to be reverted

### 1.2 When to Baseline

Baselines are established at quality gate passages:

| Trigger | Documents Baselined | Baseline ID Format |
|---|---|---|
| QG-1 PASS | Product Brief, StRS | `BL-QG1-[YYYYMMDD]` |
| QG-2 PASS | PRD/SRS, RTM v1 | `BL-QG2-[YYYYMMDD]` |
| QG-3 PASS | Architecture, SyRS, RTM v2, TD | `BL-QG3-[YYYYMMDD]` |
| Major CR implementation | Affected documents re-baselined | `BL-CR[###]-[YYYYMMDD]` |

### 1.3 Baseline Properties

- **Immutable**: A baseline version cannot be modified. Any change produces a new version.
- **Complete**: All documents in a baseline set must be internally consistent at the time of baselining.
- **Versioned**: Each baseline carries a unique identifier and the version numbers of all included documents.
- **Traceable**: The RTM at baseline time is part of the baseline, capturing all traceability links.

### 1.4 Baseline Record

Each baseline is documented with:

```markdown
# Baseline Record

- **Baseline ID**: BL-QG2-20250115
- **Gate**: QG-2
- **Date**: 2025-01-15
- **Approved By**: [Names and roles]
- **Status**: Final | Provisional

## Documents Included
| Document | Version | File Reference |
|---|---|---|
| PRD | 1.0.0 | /docs/prd-v1.0.0.md |
| StRS | 1.0.0 | /docs/strs-v1.0.0.md |
| RTM | 1.0.0 | /docs/rtm-v1.0.0.md |

## Notes
[Any conditions, caveats, or context]
```

## 2. Change Request (CR) Lifecycle

All changes to baselined documents must follow the formal Change Request process.

### 2.1 CR Lifecycle States

```
+----------+     +----------+     +--------------+     +----------+
| Proposed | --> | Approved | --> | Implemented  | --> | Verified |
+----------+     +----------+     +--------------+     +----------+
      |               |
      |          +----------+
      +--------> | Rejected |
      |          +----------+
      |
      +--------> +----------+
                 | Deferred |
                 +----------+
```

| Status | Definition | Responsible Party |
|---|---|---|
| **Proposed** | CR has been submitted with description, rationale, and preliminary impact assessment | Requestor (any team member) |
| **Approved** | CR has been reviewed and accepted for implementation | Change Control Board (CCB) or Product Owner |
| **Rejected** | CR has been reviewed and declined with documented rationale | CCB or Product Owner |
| **Deferred** | CR is valid but postponed to a future phase or release | CCB or Product Owner |
| **Implemented** | CR changes have been applied to all affected documents | Document authors |
| **Verified** | CR implementation has been reviewed and confirmed correct | Auditor or QA |

### 2.2 CR Document Format

```markdown
# Change Request

- **CR ID**: CR-###
- **Date Submitted**: [YYYY-MM-DD]
- **Requestor**: [Name and role]
- **Status**: [Proposed | Approved | Rejected | Deferred | Implemented | Verified]
- **Priority**: [Critical | High | Medium | Low]
- **Affected Baseline**: [Baseline ID]

## Change Description
[What is being changed and why]

## Rationale
[Business or technical justification for the change]

## Impact Analysis
[See Section 3 for methodology]

## Decision
- **Decision**: [Approved | Rejected | Deferred]
- **Decision Date**: [YYYY-MM-DD]
- **Decision By**: [Name and role]
- **Decision Rationale**: [Why this decision was made]
- **Conditions**: [Any conditions on approval]

## Implementation Record
- **Implemented By**: [Name]
- **Implementation Date**: [YYYY-MM-DD]
- **Documents Modified**: [List with old and new versions]
- **RTM Updated**: [Yes/No, new RTM version]

## Verification Record
- **Verified By**: [Name]
- **Verification Date**: [YYYY-MM-DD]
- **Verification Method**: [How correctness was confirmed]
```

### 2.3 CR Numbering

CRs are numbered sequentially: `CR-001`, `CR-002`, etc. Like requirement IDs, CR numbers are never reused. Rejected or deferred CRs retain their number permanently.

## 3. Impact Analysis Methodology

Impact analysis is performed for every proposed change request to understand the full scope of effects before approval.

### 3.1 Step 1: Identify Affected Requirements (Direct)

Determine which requirements are **directly** modified, added, or deleted by the change.

| Action | Description | Example |
|---|---|---|
| **Modify** | Existing requirement text or attributes change | FR-AUTH-001 description updated to add OAuth support |
| **Add** | New requirement introduced | FR-AUTH-010 added for social login |
| **Delete** | Existing requirement removed from scope | FR-PAY-003 removed (feature descoped) |

**Output**: List of directly affected requirement IDs with the type of change (modify/add/delete).

### 3.2 Step 2: Trace RTM Links (Indirect/Downstream)

For each directly affected requirement, trace the RTM to identify all **indirectly affected** artifacts.

```
Direct change: FR-AUTH-001 (modified)
  |
  +--> Upstream: SYS-FUNC-001 (review needed -- does change still satisfy?)
  |       |
  |       +--> Upstream: BO-001 (review needed -- is business objective still met?)
  |
  +--> Downstream: US-AUTH-001 (story may need updating)
  |       |
  |       +--> Downstream: TC-AUTH-001 (test case may need updating)
  |
  +--> Related: FR-AUTH-002 (dependency -- may be affected)
```

**Output**: Full dependency tree of affected artifacts across all traceability levels.

### 3.3 Step 3: Assess Scope Impact

Categorize the overall scope impact of the change:

| Impact Category | Definition | Indicators |
|---|---|---|
| **Increase** | Change adds scope (new requirements, expanded functionality) | New requirement IDs, additional stories, additional test cases |
| **Decrease** | Change removes scope (deleted requirements, reduced functionality) | Deleted requirement IDs, removed stories, fewer test cases |
| **Neutral** | Change modifies existing scope without net addition or removal | Same requirement count, stories updated but not added/removed |

**Output**: Scope impact category with quantified change (e.g., "+3 requirements, +5 stories, +8 test cases").

### 3.4 Step 4: Estimate Effort and Timeline Risk

Assess the implementation cost of the change:

| Factor | Assessment | Scale |
|---|---|---|
| **Development effort** | Story points or person-days for implementation | Low (< 5 pts) / Medium (5-13 pts) / High (> 13 pts) |
| **Testing effort** | Additional test cases, regression scope | Low / Medium / High |
| **Documentation effort** | Documents to update, RTM changes | Low / Medium / High |
| **Timeline risk** | Impact on current sprint/release schedule | None / Minor delay / Major delay / Release slip |
| **Technical risk** | Complexity, unknowns, architectural impact | Low / Medium / High |

**Output**: Effort and risk summary with recommendation (proceed / proceed with mitigation / defer).

### 3.5 Step 5: Generate Implementation Plan

If the CR is approved, produce a concrete implementation plan:

```markdown
## Implementation Plan for CR-###

### Document Changes
| Document | Current Version | Action | New Version |
|---|---|---|---|
| PRD | 1.2.0 | Modify FR-AUTH-001, Add FR-AUTH-010 | 1.3.0 |
| RTM | 1.2.0 | Add new links, update existing | 1.3.0 |
| SyRS | 1.1.0 | No change | 1.1.0 |

### Story Changes
| Story | Action | Description |
|---|---|---|
| US-AUTH-001 | Update | Modify acceptance criteria for OAuth |
| US-AUTH-010 | Create | New story for social login |

### Test Changes
| Test Case | Action | Description |
|---|---|---|
| TC-AUTH-001 | Update | Add OAuth test scenarios |
| TC-AUTH-010 | Create | Social login test suite |

### Timeline
| Task | Owner | Deadline |
|---|---|---|
| Update PRD | Product Owner | 2025-02-01 |
| Update RTM | BA | 2025-02-01 |
| Update stories | Scrum Master | 2025-02-03 |
| Implement code | Dev Team | Sprint 12 |
| Update tests | QA | Sprint 12 |
| Verify CR | Auditor | Sprint 12 review |
```

## 4. Version Numbering

Requirement documents follow **semantic versioning** to communicate the nature and magnitude of changes.

### 4.1 Version Format

```
MAJOR.MINOR.PATCH
```

| Component | Incremented When | Example |
|---|---|---|
| **MAJOR** | Major restructuring, scope redefinition, or breaking changes that invalidate prior understanding | `1.0.0` -> `2.0.0` |
| **MINOR** | New requirements added or existing requirements significantly modified | `1.0.0` -> `1.1.0` |
| **PATCH** | Corrections to typos, formatting, metadata fixes, clarifications that do not change meaning | `1.0.0` -> `1.0.1` |

### 4.2 Increment Rules

| Change Type | Version Increment | Examples |
|---|---|---|
| **New requirements added** | `+0.1.0` | Adding FR-AUTH-010 to PRD: `1.2.0` -> `1.3.0` |
| **Existing requirements modified** | `+0.1.0` | Changing FR-AUTH-001 description: `1.2.0` -> `1.3.0` |
| **Requirements deleted** | `+0.1.0` | Removing FR-PAY-003 from scope: `1.2.0` -> `1.3.0` |
| **Corrections (no meaning change)** | `+0.0.1` | Fixing typo in FR-AUTH-001: `1.2.0` -> `1.2.1` |
| **Major restructuring** | `+1.0.0` | Reorganizing PRD sections, splitting document: `1.3.0` -> `2.0.0` |
| **Initial draft** | `0.1.0` | First version of a new document |
| **First baseline** | `1.0.0` | Document approved at quality gate for the first time |

### 4.3 Version History Record

Every document must maintain a version history table:

```markdown
## Version History

| Version | Date | Author | Change Summary | CR Reference |
|---|---|---|---|---|
| 0.1.0 | 2025-01-01 | Jane Smith | Initial draft | -- |
| 0.2.0 | 2025-01-08 | Jane Smith | Added NFR section | -- |
| 0.2.1 | 2025-01-10 | Bob Jones | Fixed typos | -- |
| 1.0.0 | 2025-01-15 | Jane Smith | Baselined at QG-2 | -- |
| 1.1.0 | 2025-02-01 | Jane Smith | Added OAuth requirements | CR-005 |
| 1.1.1 | 2025-02-03 | Bob Jones | Corrected NFR-PERF-001 units | CR-005 |
```

### 4.4 Pre-Baseline vs. Post-Baseline Versioning

- **Pre-baseline** (version `0.x.y`): Changes do not require a CR. Version increments are at the author's discretion. The document is in active development.
- **Post-baseline** (version `1.0.0+`): All changes require a formal CR. Every version increment must reference a CR number. No changes without approval.

## 5. Document Status Lifecycle

### 5.1 Status Definitions

```
+-------+     +--------+     +----------+     +----------+
| Draft | --> | Review | --> | Approved | --> | Baseline |
+-------+     +--------+     +----------+     +----------+
                  |                                  |
                  v                                  v
              +-------+                      +-----------+
              | Draft |  (revisions needed)  | Superseded |
              +-------+                      +-----------+
```

| Status | Definition | Who Sets It |
|---|---|---|
| **Draft** | Document is being authored or revised. Content is incomplete or unreviewed. | Author |
| **Review** | Document has been submitted for formal review. Content is complete but not yet approved. | Author (submits), Reviewers (evaluate) |
| **Approved** | Document has been reviewed and accepted. Content is finalized. | Reviewer / Product Owner / CCB |
| **Baseline** | Document has been approved at a quality gate and frozen. Changes only via CR. | Quality Gate process |
| **Superseded** | Document has been replaced by a newer baseline version. Retained for historical reference. | Automatic (when new baseline established) |

### 5.2 Transition Rules

| From | To | Trigger | Condition |
|---|---|---|---|
| Draft | Review | Author submits for review | All required sections populated |
| Review | Draft | Reviewer returns for revisions | Review findings require changes |
| Review | Approved | Reviewer approves | All review comments resolved |
| Approved | Baseline | Quality gate PASS | Gate exit criteria met |
| Baseline | Superseded | New baseline established | Post-CR re-baseline |

## 6. Post-Baseline Change Rules

### 6.1 Fundamental Rule

**No change to a baselined document may be made without an approved Change Request.**

This rule is absolute. Even minor corrections (typos, formatting) require a CR, although they may follow an expedited approval path.

### 6.2 Change Categories

| Category | Description | Approval Path | Version Impact |
|---|---|---|---|
| **Critical** | Defect in requirement that blocks implementation or creates ambiguity | Expedited CCB review (24-48 hours) | `+0.1.0` or `+0.0.1` |
| **Enhancement** | New requirement or significant modification to existing | Standard CCB review (1 week) | `+0.1.0` |
| **Correction** | Typo, formatting, metadata fix with no meaning change | Lightweight review (Product Owner only) | `+0.0.1` |
| **Restructuring** | Major reorganization of document structure | Full CCB review with stakeholder input | `+1.0.0` |

### 6.3 Expedited Change Process

For critical changes that cannot wait for the standard review cycle:

1. CR submitted with `Priority: Critical`
2. Product Owner or delegate reviews within 24 hours
3. If approved, implementation proceeds immediately
4. Full CCB is notified and can challenge within 48 hours
5. If challenged, change is reverted pending full review

## 7. Change History Tracking

### 7.1 Requirement-Level Change History

Each requirement maintains its own change history as metadata:

```yaml
- id: FR-AUTH-001
  title: "User login with email and password"
  version: "1.1.0"
  change_history:
    - version: "1.0.0"
      date: "2025-01-15"
      change: "Initial baseline"
      cr: null
    - version: "1.1.0"
      date: "2025-02-01"
      change: "Added OAuth 2.0 support to login methods"
      cr: "CR-005"
```

### 7.2 Document-Level Change History

The document version history table (see Section 4.3) provides the document-level audit trail.

### 7.3 RTM Change History

The RTM maintains its own version history, recording:

- Links added
- Links removed
- Links modified (source or target changed)
- Coverage metrics at each version

### 7.4 Change Audit Trail

The complete change audit trail must support answering:

1. **What changed?** -- Specific requirements, documents, and RTM links affected
2. **When did it change?** -- Date and version of the change
3. **Who changed it?** -- Author of the change
4. **Why did it change?** -- CR reference with rationale
5. **What was the impact?** -- Impact analysis from the CR
6. **Who approved it?** -- CCB or Product Owner decision record

This audit trail is a key input for ISO 29148 compliance audits and serves as evidence of controlled, traceable requirements management.
