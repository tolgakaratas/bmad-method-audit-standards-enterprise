# Traceability Principles -- ISO 29148 Alignment

## 1. Bidirectional Traceability Theory

Traceability is the ability to follow the life of a requirement in both **forward** and **backward** directions through the entire development lifecycle.

### 1.1 Forward Traceability

Forward traceability tracks a requirement **downstream** from its origin to its realization:

```
Stakeholder Needs (StRS)
  --> System Requirements (SyRS)
    --> Software Requirements (PRD/SRS)
      --> Design (Architecture)
        --> Implementation (Code)
          --> Verification (Test Cases)
```

**Purpose**: Ensures every stakeholder need is addressed by the delivered system. Answers the question: *"Has this need been implemented and tested?"*

### 1.2 Backward Traceability

Backward traceability tracks a requirement **upstream** from its current position to its origin:

```
Test Cases
  --> Implementation (Code)
    --> Design (Architecture)
      --> Software Requirements (PRD/SRS)
        --> System Requirements (SyRS)
          --> Stakeholder Needs (StRS)
```

**Purpose**: Ensures every implementation artifact is justified by a stakeholder need. Answers the question: *"Why does this exist?"*

### 1.3 The Bidirectional Imperative

ISO 29148 requires **both** directions to be maintained. Forward-only traceability misses gold-plating (implementation without justification). Backward-only traceability misses gaps (needs without implementation).

## 2. RTM Construction Methodology

The **Requirements Traceability Matrix (RTM)** is the primary artifact for capturing and maintaining traceability links.

### 2.1 RTM Structure

The RTM is a cross-reference matrix that links requirements at each level to their upstream sources and downstream realizations.

```
| StRS ID  | SyRS ID       | PRD/SRS ID    | Epic/Story ID | Test Case ID | Status     |
|----------|---------------|---------------|---------------|--------------|------------|
| BO-001   | SYS-FUNC-001  | FR-AUTH-001   | EPIC-001/US-001 | TC-AUTH-001 | Verified  |
| BO-001   | SYS-FUNC-002  | FR-AUTH-002   | EPIC-001/US-002 | TC-AUTH-002 | Implemented |
| BO-002   | SYS-PERF-001  | NFR-PERF-001  | EPIC-002/US-010 | TC-PERF-001 | Approved  |
| UP-003   | --            | --            | --              | --           | ORPHAN    |
```

### 2.2 Construction Steps

1. **Establish the StRS baseline**: List all StRS requirements as the leftmost column.
2. **Map StRS to SyRS**: For each StRS requirement, identify the corresponding SyRS requirement(s). Record the link.
3. **Map SyRS to PRD/SRS**: For each SyRS requirement, identify the corresponding PRD requirement(s). Record the link.
4. **Map PRD to Stories**: For each PRD requirement, identify the epic(s) and user story(ies) that implement it. Record the link.
5. **Map Stories to Tests**: For each user story, identify the test case(s) that verify it. Record the link.
6. **Flag gaps**: Any row with empty cells downstream indicates incomplete traceability and must be investigated.

### 2.3 Link Types

| Link Type | Description | Example |
|---|---|---|
| **Satisfies** | Downstream artifact satisfies the upstream requirement | FR-AUTH-001 *satisfies* SYS-FUNC-001 |
| **Derives-from** | Downstream requirement is derived from upstream | SYS-FUNC-001 *derives-from* BO-001 |
| **Verified-by** | Test case verifies the requirement | FR-AUTH-001 *verified-by* TC-AUTH-001 |
| **Implements** | Story implements the requirement | US-001 *implements* FR-AUTH-001 |
| **Refines** | Downstream requirement refines upstream at greater detail | FR-AUTH-001 *refines* SYS-FUNC-001 |

## 3. Coverage Metrics and Minimum Thresholds

Traceability coverage is measured as the percentage of requirements at one level that have valid links to requirements at the adjacent level.

### 3.1 Threshold Definitions

| Trace Link | Minimum Threshold | Rationale |
|---|---|---|
| **StRS to SyRS** | > 90% | Some stakeholder needs may be deferred to future phases, but the vast majority must be addressed at the system level. |
| **SyRS to PRD** | > 90% | System requirements should be substantially covered by software requirements. Hardware-only requirements may not map. |
| **PRD to Stories** | > 95% | Nearly every software requirement must be decomposed into implementable stories. Only architectural constraints may lack story mapping. |
| **Stories to Tests** | > 80% | Integration with the TEA (Test Engineering Architect) framework. Non-functional stories and infrastructure stories may have lower direct test coverage. |

### 3.2 Coverage Calculation

```
Coverage(A -> B) = (Count of A items with at least one B link) / (Total A items) * 100%
```

Example:
- StRS has 50 requirements
- 47 have at least one SyRS link
- Coverage = 47/50 = 94% (PASS, exceeds 90% threshold)

### 3.3 Threshold Enforcement

- **Above threshold**: PASS. Proceed to next gate.
- **Within 5% of threshold**: PASS WITH CONDITIONS. Document gaps, create backlog items for resolution.
- **Below threshold by more than 5%**: FAIL. Must remediate before gate passage.

## 4. Orphan Detection

Orphans are artifacts that lack required traceability links. They indicate either missing work or unjustified artifacts.

### 4.1 Downstream Orphans

A requirement with **no downstream links** is a downstream orphan. It means the requirement has not been implemented or tested.

**Detection query**: Find all requirements at level N where no requirement at level N+1 references them.

```
Downstream Orphan Examples:
- StRS BO-003 has no SyRS mapping    --> Stakeholder need not addressed
- FR-AUTH-005 has no story mapping    --> Requirement not being implemented
- US-042 has no test case mapping     --> Story not being verified
```

**Resolution**: Either create the missing downstream artifact or formally defer/reject the orphaned requirement with documented justification.

### 4.2 Upstream Orphans

An artifact with **no upstream links** is an upstream orphan. It means the artifact exists without stakeholder justification.

**Detection query**: Find all artifacts at level N where no requirement at level N-1 is referenced as source.

```
Upstream Orphan Examples:
- SYS-FUNC-020 has no StRS source    --> Possible derived requirement or gold-plating
- US-099 has no PRD requirement link  --> Story may be unjustified scope creep
- TC-150 has no story link            --> Test case without requirement basis
```

**Resolution**: Either identify and document the upstream source or classify as a derived requirement (see Section 5).

### 4.3 Orphan Severity

| Orphan Type | Level | Severity |
|---|---|---|
| StRS requirement with no SyRS link | Downstream | HIGH -- stakeholder need unaddressed |
| SyRS requirement with no PRD link | Downstream | HIGH -- system requirement not in software scope |
| PRD requirement with no story | Downstream | MEDIUM -- requirement not yet decomposed |
| Story with no test case | Downstream | MEDIUM -- verification gap |
| SyRS requirement with no StRS source | Upstream | HIGH -- possible gold-plating |
| PRD requirement with no SyRS source | Upstream | MEDIUM -- possible derived requirement |
| Story with no PRD link | Upstream | HIGH -- unjustified implementation |

## 5. Derived Requirements

A derived requirement is one that **does not trace directly to an upstream requirement** but is necessary for the system to function correctly.

### 5.1 Common Sources of Derived Requirements

- **Technical necessity**: Infrastructure, logging, monitoring, deployment requirements
- **Regulatory compliance**: Security hardening, data retention, audit logging
- **Design decisions**: Requirements emerging from architecture choices
- **Integration needs**: Adapter layers, data transformation, protocol bridging

### 5.2 Documentation Requirements

Every derived requirement must include:

1. **Derived flag**: Explicitly marked as `derived: true` in the requirement metadata
2. **Justification**: A written rationale explaining why this requirement exists without an upstream source
3. **Impact statement**: Description of what would fail or degrade if this requirement were removed
4. **Approval**: Derived requirements must be reviewed and approved by the project lead or product owner

```
FR-LOG-001:
  title: "Application event logging"
  derived: true
  justification: "Required for operational monitoring and incident response.
                   No explicit StRS requirement exists, but operational
                   excellence is implied by BO-010 (system reliability)."
  impact: "Without logging, incident diagnosis would be impossible,
           violating the 4-hour MTTR target in NFR-OPS-002."
  approved_by: "Product Owner, 2025-01-15"
```

### 5.3 Derived Requirement Limits

Derived requirements should not exceed **15% of total requirements** at any level. A higher ratio suggests that stakeholder requirements are incomplete and should be revisited.

## 6. Traceability Chain

The full BMAD traceability chain follows this path:

```
StRS (Stakeholder Requirements Specification)
  |
  |  derives-from / satisfies
  v
SyRS (System Requirements Specification)
  |
  |  refines / satisfies
  v
PRD/SRS (Product Requirements Document / Software Requirements Specification)
  |
  |  implements
  v
Epics / User Stories
  |
  |  verified-by
  v
Test Cases (TEA Integration)
```

### 6.1 Chain Integrity Rules

1. **No skipped levels**: A test case must not trace directly to a StRS requirement without intermediate links.
2. **Every link must be bidirectional**: If A traces to B, then B must trace back to A.
3. **Chain must be complete for verification**: A requirement cannot be marked "Verified" unless the entire chain from StRS to Test Case is populated.
4. **Broken chains block gate passage**: Any break in the chain at a quality gate constitutes a gate failure condition.

## 7. Many-to-Many Relationships

Requirements frequently exhibit many-to-many relationships across levels.

### 7.1 Patterns

| Pattern | Example | Handling |
|---|---|---|
| **One-to-many** | One StRS need maps to multiple SyRS requirements | Normal decomposition. Each SyRS requirement lists the single StRS source. |
| **Many-to-one** | Multiple StRS needs converge on one SyRS requirement | The SyRS requirement lists all StRS sources. All sources must be satisfied. |
| **Many-to-many** | Multiple StRS needs map to multiple SyRS requirements | Create explicit link records for each pair. Use the RTM to visualize the web. |

### 7.2 Management Guidelines

- **Avoid excessive fan-out**: If one requirement maps to more than 10 downstream requirements, consider whether the upstream requirement is too broad and should be decomposed.
- **Avoid excessive fan-in**: If one requirement maps to more than 5 upstream sources, consider whether it is overloaded and should be split.
- **Document the rationale**: For non-obvious many-to-many links, add a note explaining why the relationship exists.
- **Impact analysis**: Many-to-many relationships amplify change impact. A change to one requirement may affect all linked requirements across multiple levels.

## 8. RTM Maintenance

### 8.1 When to Update the RTM

| Trigger | Action |
|---|---|
| New requirement added at any level | Add row(s) to RTM, establish links |
| Requirement modified | Review and update all affected links |
| Requirement deleted/deferred | Mark links as deprecated, do not remove rows (maintain audit trail) |
| Quality gate review | Full RTM integrity check |
| Change request approved | Update RTM per impact analysis |
| Sprint planning | Verify story-to-requirement links for selected stories |
| Test planning | Verify test-to-story links for planned test cycles |

### 8.2 Version Control

- The RTM is a **versioned artifact** tracked in the same repository as the requirement documents.
- RTM version increments follow the same semantic versioning as requirement documents (see change-control-principles.md).
- Each RTM version must record:
  - Version number
  - Date of update
  - Author of update
  - Summary of changes
  - Associated CR number (if post-baseline)

### 8.3 RTM Health Metrics

The following metrics should be computed at each quality gate:

| Metric | Formula | Target |
|---|---|---|
| **Forward coverage** | Links present / Links required (per level pair) | Per thresholds in Section 3.1 |
| **Backward coverage** | Upstream links present / Artifacts at level | > 95% (except derived) |
| **Orphan rate** | Orphan count / Total artifacts | < 5% |
| **Derived ratio** | Derived requirements / Total requirements | < 15% |
| **Staleness** | Days since last RTM update | < 14 days |
