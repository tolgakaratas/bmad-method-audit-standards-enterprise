# Quality Gate Framework -- ISO 29148 Alignment

## 1. Three-Gate Architecture

The BMAD Method defines three quality gates that govern phase transitions across the product development lifecycle. Each gate serves as a checkpoint ensuring that artifacts meet ISO 29148 standards before work proceeds to the next phase.

```
 Analysis        Planning        Solutioning       Implementation
 Phase           Phase           Phase              Phase
    |               |                |                  |
    |    QG-1       |     QG-2       |      QG-3        |
    |----[X]--------|------[X]-------|-------[X]--------|
    |               |                |                  |
  StRS            PRD/SRS          Architecture        Code
  Product Brief   RTM v1           SyRS               Tests
                                   Epics/Stories      Deployment
                                   RTM v2
                                   TEA artifacts
```

### 1.1 QG-1: Analysis to Planning

**Gate Purpose**: Validate that stakeholder needs have been sufficiently captured and the project has a clear direction before investing in detailed planning.

**Phase Transition**: From *Analysis* (understanding the problem) to *Planning* (defining the solution requirements).

### 1.2 QG-2: Planning to Solutioning

**Gate Purpose**: Validate that software requirements are complete, consistent, and traceable to stakeholder needs before investing in architecture and technical design.

**Phase Transition**: From *Planning* (defining what to build) to *Solutioning* (designing how to build it).

### 1.3 QG-3: Solutioning to Implementation

**Gate Purpose**: Validate that architecture, system requirements, implementation stories, and test strategy are complete and consistent before committing to development sprints.

**Phase Transition**: From *Solutioning* (designing the system) to *Implementation* (building the system).

## 2. Entry Criteria Per Gate

Entry criteria define **what must exist** before a gate review can be initiated.

### 2.1 QG-1 Entry Criteria

| # | Criterion | Artifact | Required State |
|---|---|---|---|
| E1.1 | Product Brief exists | Product Brief | Draft or higher |
| E1.2 | StRS exists | StRS document | Draft with all sections populated |
| E1.3 | Stakeholder interviews completed | Interview notes | At least 3 stakeholder perspectives captured |
| E1.4 | Business objectives defined | StRS BO-### requirements | At least 1 BO requirement in Proposed status |
| E1.5 | User profiles identified | StRS UP-### requirements | At least 1 UP requirement in Proposed status |
| E1.6 | Operational scenarios drafted | StRS OS-### requirements | At least 1 OS requirement in Proposed status |
| E1.7 | Constraints identified | StRS BC/TC/RC requirements | Known constraints documented |

### 2.2 QG-2 Entry Criteria

| # | Criterion | Artifact | Required State |
|---|---|---|---|
| E2.1 | QG-1 passed | Gate record | PASS or PASS WITH CONDITIONS (conditions resolved) |
| E2.2 | PRD/SRS exists | PRD document | Draft with functional and non-functional sections populated |
| E2.3 | StRS approved | StRS document | All requirements in Approved status |
| E2.4 | RTM v1 exists | RTM | StRS-to-PRD mappings populated |
| E2.5 | Requirement IDs assigned | PRD requirements | All requirements have formal IDs (FR-/NFR- format) |
| E2.6 | V&V methods assigned | PRD requirements | All requirements have V&V method specified |
| E2.7 | Source attributes populated | PRD requirements | All requirements trace to StRS source |

### 2.3 QG-3 Entry Criteria

| # | Criterion | Artifact | Required State |
|---|---|---|---|
| E3.1 | QG-2 passed | Gate record | PASS or PASS WITH CONDITIONS (conditions resolved) |
| E3.2 | Architecture document exists | Architecture doc | Draft or higher |
| E3.3 | SyRS exists | SyRS document | Draft with all sections populated |
| E3.4 | Epics and stories created | Backlog | Stories linked to PRD requirements |
| E3.5 | RTM v2 exists | RTM | Full chain StRS-to-Stories populated |
| E3.6 | TEA artifacts exist | TD + TR documents | Test Directive and Test Report templates created |
| E3.7 | Interface requirements documented | SRS/SyRS | All external interfaces specified |

## 3. Exit Criteria Per Gate

Exit criteria define **what must pass** for the gate to be cleared.

### 3.1 QG-1 Exit Criteria

| # | Criterion | Check Method | Pass Condition |
|---|---|---|---|
| X1.1 | Product Brief completeness | Checklist review | All required sections present and non-empty |
| X1.2 | StRS requirement quality | Quality criteria audit | All requirements meet ISO 29148 quality characteristics (necessary, unambiguous, complete, singular, feasible, verifiable, correct, conforming) |
| X1.3 | Stakeholder coverage | Stakeholder matrix review | All identified stakeholder classes have at least one representative requirement |
| X1.4 | Constraint completeness | Constraint checklist | Budget, timeline, and known regulatory constraints documented |
| X1.5 | No critical open questions | Issue tracker review | No unresolved blocking questions |

### 3.2 QG-2 Exit Criteria

| # | Criterion | Check Method | Pass Condition |
|---|---|---|---|
| X2.1 | PRD/SRS completeness | Section checklist | All ISO 29148 Clause 9 sections addressed (including interfaces, constraints, verification plan) |
| X2.2 | Requirement quality | Quality criteria audit | All requirements meet ISO 29148 quality characteristics |
| X2.3 | StRS-to-PRD traceability | RTM analysis | Coverage > 90% |
| X2.4 | No orphaned requirements | Orphan detection | No StRS requirements without PRD links (unless formally deferred) |
| X2.5 | Requirement ID consistency | ID format validation | All IDs follow naming conventions, no duplicates |
| X2.6 | V&V method coverage | Metadata audit | 100% of requirements have V&V method assigned |
| X2.7 | Derived requirements documented | Derived flag check | All derived requirements have justification |
| X2.8 | No conflicting requirements | Consistency check | No contradictions between requirements |

### 3.3 QG-3 Exit Criteria

| # | Criterion | Check Method | Pass Condition |
|---|---|---|---|
| X3.1 | Architecture alignment | Architecture review | Architecture addresses all SyRS requirements |
| X3.2 | SyRS-to-PRD traceability | RTM analysis | Coverage > 90% |
| X3.3 | PRD-to-Stories traceability | RTM analysis | Coverage > 95% |
| X3.4 | Stories-to-Tests traceability | RTM analysis | Coverage > 80% |
| X3.5 | Full RTM chain integrity | Chain validation | No broken chains from StRS to Test Cases |
| X3.6 | Orphan rate acceptable | Orphan detection | Orphan rate < 5% |
| X3.7 | TEA gate passed | TEA validation | Test Directive complete, Test Report template ready, coverage targets defined |
| X3.8 | Epic estimation complete | Backlog review | All epics have estimated story points or effort |
| X3.9 | Risk register updated | Risk review | Technical and schedule risks documented |
| X3.10 | Baseline ready | Document review | All documents ready for baseline (status: approved) |

## 4. Scoring Rubric

### 4.1 Criterion Scoring

Each exit criterion is scored on a 3-point scale:

| Score | Label | Definition |
|---|---|---|
| **2** | MET | Criterion fully satisfied. Evidence is complete and unambiguous. |
| **1** | PARTIALLY MET | Criterion partially satisfied. Minor gaps exist but are documented and have a remediation plan. |
| **0** | NOT MET | Criterion not satisfied. Significant gaps exist that could impact project success. |

### 4.2 Gate Score Calculation

```
Gate Score = (Sum of all criterion scores) / (Maximum possible score) * 100%

Maximum possible score = Number of criteria * 2
```

Example for QG-2 (8 criteria):
- Maximum possible score: 8 * 2 = 16
- Actual scores: 2, 2, 2, 1, 2, 2, 1, 2 = 14
- Gate Score: 14/16 = 87.5%

### 4.3 Criterion Weighting

Critical criteria receive a **2x weight multiplier**:

| Gate | Critical Criteria (2x weight) |
|---|---|
| QG-1 | X1.2 (StRS requirement quality) |
| QG-2 | X2.1 (PRD completeness), X2.3 (Traceability) |
| QG-3 | X3.5 (RTM chain integrity), X3.7 (TEA gate) |

Weighted calculation:
```
Weighted Gate Score = Sum(score * weight) / Sum(max_score * weight) * 100%
```

## 5. Decision Rules

### 5.1 PASS

| Condition | Action |
|---|---|
| Gate Score >= 90% AND no criterion scored 0 | **Proceed** to next phase |
| All critical criteria scored 2 | Documents are baselined |
|  | Gate record created with PASS status |

### 5.2 PASS WITH CONDITIONS

| Condition | Action |
|---|---|
| Gate Score >= 75% AND Gate Score < 90% | **Proceed** with documented conditions |
| No more than 2 criteria scored 0 | Conditions must list specific gaps and remediation deadlines |
| No critical criteria scored 0 | Conditional items tracked in issue tracker |
|  | Documents are provisionally baselined |
|  | Follow-up review scheduled within 2 weeks |

### 5.3 FAIL

| Condition | Action |
|---|---|
| Gate Score < 75% | **Do not proceed** |
| OR any critical criterion scored 0 | Specific failures documented with remediation guidance |
| OR more than 2 criteria scored 0 | Re-review scheduled after remediation |
|  | No documents baselined |
|  | Root cause analysis required if repeated failure |

## 6. Gate Report Format

Each gate review produces a formal gate report with the following structure:

```markdown
# Quality Gate Report: [QG-1 | QG-2 | QG-3]

## Summary
- **Gate**: [Gate identifier]
- **Date**: [Review date]
- **Reviewer(s)**: [Names and roles]
- **Decision**: [PASS | PASS WITH CONDITIONS | FAIL]
- **Gate Score**: [Percentage]

## Entry Criteria Verification
| # | Criterion | Status |
|---|---|---|
| E_._ | [Criterion description] | MET / NOT MET |

## Exit Criteria Scoring
| # | Criterion | Score | Weight | Weighted Score | Evidence |
|---|---|---|---|---|---|
| X_._ | [Criterion description] | [0/1/2] | [1x/2x] | [score*weight] | [Reference to evidence] |

## Total Score
- Raw Score: [sum] / [max] = [percentage]
- Weighted Score: [sum] / [max] = [percentage]

## Findings
### Critical Findings (Score = 0)
1. [Finding description, affected criterion, impact, remediation]

### Minor Findings (Score = 1)
1. [Finding description, affected criterion, gap, remediation plan]

## Conditions (if PASS WITH CONDITIONS)
| # | Condition | Deadline | Owner |
|---|---|---|---|
| C1 | [What must be resolved] | [Date] | [Person] |

## Baseline Decision
- Documents baselined: [List of documents and versions]
- Baseline ID: [Identifier]

## Next Steps
1. [Action item]
2. [Action item]
```

## 7. TEA Integration at QG-3

QG-3 includes a dedicated **TEA (Test Engineering Architect) gate** that validates test readiness before implementation begins.

### 7.1 TEA Gate Requirements

| Artifact | Required State | Validation Check |
|---|---|---|
| **Test Directive (TD)** | Complete | Test scope defined, test types identified, entry/exit criteria for testing specified |
| **Test Report Template (TR)** | Ready | Template created with sections for each test type, metrics definitions established |
| **Coverage Targets** | Defined | Minimum coverage percentages defined per requirement priority level |
| **Test-to-Story Links** | Populated | > 80% of stories have at least one linked test case |
| **Risk-Based Test Priority** | Assigned | Test cases prioritized based on requirement risk levels |

### 7.2 TEA Gate Scoring

The TEA gate contributes to QG-3 as a critical criterion (2x weight). TEA gate scoring:

- **2 (MET)**: TD complete, TR template ready, coverage targets defined, > 80% test-story linkage
- **1 (PARTIALLY MET)**: TD complete, TR template exists, coverage targets defined, 60-80% test-story linkage
- **0 (NOT MET)**: TD incomplete, or coverage targets undefined, or < 60% test-story linkage

### 7.3 TEA Integration Flow

```
PRD Requirements (Approved)
  |
  +--> Stories (Created with acceptance criteria)
  |       |
  |       +--> TEA: Generate Test Directive
  |       |       |
  |       |       +--> Define test scope per story
  |       |       +--> Assign test types (unit, integration, e2e)
  |       |       +--> Set coverage targets
  |       |
  |       +--> TEA: Create Test-Story Links
  |               |
  |               +--> Link each story to test case(s)
  |               +--> Calculate coverage percentage
  |               +--> Flag stories without tests
  |
  +--> QG-3: TEA Gate Validation
          |
          +--> Verify TD completeness
          +--> Verify TR template readiness
          +--> Verify coverage > 80%
          +--> Score TEA gate criterion
```

## 8. Baseline Trigger

### 8.1 When to Baseline

Documents are baselined at gate passage:

| Gate | Documents Baselined |
|---|---|
| QG-1 PASS | Product Brief v1.0.0, StRS v1.0.0 |
| QG-2 PASS | PRD/SRS v1.0.0, RTM v1.0.0 |
| QG-3 PASS | Architecture v1.0.0, SyRS v1.0.0, RTM v2.0.0, TD v1.0.0 |

### 8.2 Baseline Rules

1. **Baseline is immutable**: Once baselined, a document version cannot be modified. Changes require a formal Change Request (see change-control-principles.md).
2. **All documents baseline together**: At a gate, all associated documents are baselined as a set with a common baseline identifier.
3. **Baseline ID format**: `BL-[QG number]-[date]` (e.g., `BL-QG2-20250115`).
4. **PASS WITH CONDITIONS**: Documents are provisionally baselined. The baseline becomes final when all conditions are resolved. If conditions are not resolved by the deadline, the baseline is revoked and the gate must be re-evaluated.
5. **FAIL**: No documents are baselined. Previous baselines remain in effect.

### 8.3 Post-Baseline Changes

Any modification to a baselined document must follow the change control process:

1. Submit a Change Request (CR)
2. Perform impact analysis across RTM
3. Obtain approval from gate reviewers
4. Implement the change
5. Increment document version
6. Update RTM
7. Establish new baseline (if change is significant)
