# Requirement Attributes -- ISO 29148 Alignment

## 1. ID Format Conventions

Every requirement must carry a unique, persistent identifier. The format varies by specification level to enable immediate recognition of requirement scope and type.

### 1.1 StRS (Stakeholder Requirements Specification) IDs

Stakeholder requirements use a category prefix followed by a three-digit sequence number.

| Prefix | Category | Description | Example |
|---|---|---|---|
| `BO-###` | Business Objective | High-level business goals and outcomes the system must support | `BO-001`: Increase user retention by 20% |
| `OP-###` | Operational | Operational environment requirements, deployment context, maintenance needs | `OP-001`: System must operate 24/7 with 99.9% uptime |
| `UP-###` | User Profile | User class definitions, demographics, technical proficiency, accessibility needs | `UP-001`: Primary user is a non-technical business analyst |
| `OS-###` | Operational Scenario | End-to-end usage scenarios describing how stakeholders interact with the system | `OS-001`: New customer onboarding flow |
| `BC-###` | Budget Constraint | Financial limitations, cost targets, licensing constraints | `BC-001`: Total development cost must not exceed $500K |
| `TC-###` | Timeline Constraint | Schedule milestones, deadlines, phasing requirements | `TC-001`: MVP must launch by Q3 2025 |
| `RC-###` | Regulatory Constraint | Legal, regulatory, and compliance requirements | `RC-001`: Must comply with GDPR data subject rights |

### 1.2 SyRS (System Requirements Specification) IDs

System requirements use the `SYS-` prefix followed by a category tag and three-digit sequence number.

| Prefix | Category | Description | Example |
|---|---|---|---|
| `SYS-FUNC-###` | Functional | System-level functional capabilities | `SYS-FUNC-001`: System shall authenticate users via OAuth 2.0 |
| `SYS-IF-###` | Interface | External and internal interface requirements | `SYS-IF-001`: System shall expose RESTful API on port 443 |
| `SYS-PERF-###` | Performance | Throughput, latency, capacity, scalability requirements | `SYS-PERF-001`: API response time shall be < 200ms at P95 |
| `SYS-USAB-###` | Usability | User experience, accessibility, learnability requirements | `SYS-USAB-001`: UI shall meet WCAG 2.1 AA standards |
| `SYS-SEC-###` | Security | Authentication, authorization, encryption, audit requirements | `SYS-SEC-001`: All data at rest shall be encrypted with AES-256 |
| `SYS-OPS-###` | Operations | Deployment, monitoring, backup, disaster recovery requirements | `SYS-OPS-001`: System shall support zero-downtime deployments |
| `SYS-MODE-###` | Modes/States | System operational modes, state transitions, degraded operation | `SYS-MODE-001`: System shall operate in maintenance mode with read-only access |

### 1.3 SRS/PRD (Software Requirements Specification) IDs

Software-level requirements use a functional/non-functional prefix followed by an area tag and three-digit sequence number.

| Prefix | Category | Description | Example |
|---|---|---|---|
| `FR-[AREA]-###` | Functional Requirement | Software functional capabilities within a domain area | `FR-AUTH-001`: User can log in with email and password |
| `NFR-[AREA]-###` | Non-Functional Requirement | Quality attributes within a domain area | `NFR-PERF-001`: Login response time < 500ms at P99 |

**Common AREA Tags**:

| Tag | Domain |
|---|---|
| `AUTH` | Authentication and authorization |
| `USER` | User management and profiles |
| `PAY` | Payment processing |
| `NOTIF` | Notifications |
| `SEARCH` | Search functionality |
| `REPORT` | Reporting and analytics |
| `ADMIN` | Administration |
| `DATA` | Data management |
| `IF` | Interface |
| `CON` | Constraints |
| `PERF` | Performance |
| `SEC` | Security |
| `USAB` | Usability |
| `REL` | Reliability |
| `OPS` | Operations |
| `LOG` | Logging and monitoring |

New AREA tags may be introduced as needed, but must be documented in the project glossary and used consistently.

## 2. Metadata Fields Per Requirement

Every requirement, regardless of specification level, must include the following metadata fields.

### 2.1 Required Fields

| Field | Type | Description | Example |
|---|---|---|---|
| **ID** | String | Unique, persistent identifier per the format conventions above | `FR-AUTH-001` |
| **Title** | String | Short, descriptive name (< 80 characters) | "User login with email and password" |
| **Description** | Text | Full requirement statement. Must be unambiguous, complete, and verifiable. | "The system shall allow registered users to authenticate using their email address and password combination. Upon successful authentication, the system shall issue a session token valid for 24 hours." |
| **Priority** | Enum | MoSCoW classification | `Must` |
| **Source** | String[] | Upstream requirement ID(s) this requirement traces to | `[SYS-FUNC-001, SYS-SEC-001]` |
| **Status** | Enum | Current lifecycle status (see Section 3) | `Approved` |
| **V&V Method** | Enum | Verification and validation method: Test, Inspection, Analysis, Demonstration | `Test` |
| **Rationale** | Text | Justification for why this requirement exists | "Required to protect user accounts and enable personalized experience" |

### 2.2 Optional Fields

| Field | Type | Description | Example |
|---|---|---|---|
| **Risk** | Enum | Risk level: High, Medium, Low | `Medium` |
| **Dependencies** | String[] | Other requirement IDs this requirement depends on | `[FR-USER-001]` |
| **Derived** | Boolean | Whether this is a derived requirement (no upstream source) | `false` |
| **Justification** | Text | Required if `derived: true`. Explains why no upstream source exists. | "Needed for operational monitoring" |
| **Acceptance Criteria** | Text[] | Specific, testable conditions for acceptance | `["Given valid credentials, login succeeds in < 2s"]` |
| **Notes** | Text | Additional context, assumptions, or open questions | "Password policy TBD pending security review" |
| **Version** | String | Version when this requirement was last modified | `1.2.0` |
| **Modified Date** | Date | Date of last modification | `2025-01-15` |
| **Author** | String | Person who authored or last modified this requirement | "Jane Smith" |

### 2.3 Full Requirement Example

```yaml
- id: FR-AUTH-001
  title: "User login with email and password"
  description: >
    The system shall allow registered users to authenticate using their
    email address and password combination. Upon successful authentication,
    the system shall issue a JWT session token valid for 24 hours.
  priority: Must
  source: [SYS-FUNC-001, SYS-SEC-001]
  status: Approved
  vv_method: Test
  rationale: >
    Required to protect user accounts and enable personalized experience.
    Traces to stakeholder need for secure access (BO-001).
  risk: Medium
  dependencies: [FR-USER-001]
  derived: false
  acceptance_criteria:
    - "Given valid credentials, user is authenticated and receives a token"
    - "Given invalid credentials, user receives an error message"
    - "Given a locked account, user receives a lockout notification"
  version: "1.0.0"
  modified_date: "2025-01-15"
  author: "Product Owner"
```

## 3. Status Lifecycle

Requirements follow a defined lifecycle from inception to completion or retirement.

### 3.1 Status Definitions

```
                                  +----------+
                                  | Rejected |
                                  +----------+
                                       ^
                                       |
+----------+     +----------+     +----------+     +---------+     +----------+
| Proposed | --> | Approved | --> |Implemented| --> |Verified |     | Deferred |
+----------+     +----------+     +----------+     +---------+     +----------+
                      |                                                  ^
                      +--------------------------------------------------+
```

| Status | Definition | Entry Condition | Exit Condition |
|---|---|---|---|
| **Proposed** | Requirement has been drafted but not yet reviewed | Requirement document created | Formal review completed |
| **Approved** | Requirement has been reviewed and accepted for implementation | Review board approval or product owner sign-off | Development begins on associated story/epic |
| **Implemented** | Requirement has been realized in code | Associated story/epic marked as "Done" in sprint | Testing begins |
| **Verified** | Requirement has been verified through V&V method | All associated test cases pass or verification evidence provided | Requirement closed |
| **Deferred** | Requirement is valid but postponed to a future phase | Stakeholder agreement to defer | Re-prioritized in a future cycle (returns to Proposed or Approved) |
| **Rejected** | Requirement has been reviewed and determined to be invalid, duplicate, or out of scope | Review board rejection with documented rationale | Requirement archived (ID never reused) |

### 3.2 Transition Rules

- **Proposed to Approved**: Requires review by at least one stakeholder representative.
- **Proposed to Rejected**: Requires documented rationale. ID is permanently retired.
- **Proposed to Deferred**: Requires stakeholder agreement and a target phase for reconsideration.
- **Approved to Implemented**: Requires the implementing story/epic to reach "Done" status.
- **Approved to Deferred**: Scope change or priority shift. Requires CR if post-baseline.
- **Implemented to Verified**: Requires V&V evidence (test results, inspection report, analysis report, or demonstration record).
- **Deferred to Proposed**: Requirement re-enters the review cycle when its target phase begins.

### 3.3 Status at Quality Gates

| Quality Gate | Expected Minimum Status |
|---|---|
| QG-1 (Analysis to Planning) | All StRS requirements: Proposed or Approved |
| QG-2 (Planning to Solutioning) | All StRS requirements: Approved. All PRD requirements: Proposed or Approved |
| QG-3 (Solutioning to Implementation) | All PRD requirements: Approved. Epics/stories created for all Approved requirements |

## 4. Cross-Level Flow

Requirement IDs reference each other across specification levels to establish traceability.

### 4.1 Reference Conventions

The `source` field of a requirement at level N contains the ID(s) of the requirement(s) at level N-1 from which it derives.

```
Level 0 (StRS):     BO-001  "Increase user retention"
                       |
                       v
Level 1 (SyRS):     SYS-FUNC-001  "User authentication system"
                     source: [BO-001]
                       |
                       v
Level 2 (PRD/SRS):  FR-AUTH-001  "Login with email/password"
                     source: [SYS-FUNC-001]
                       |
                       v
Level 3 (Stories):   US-AUTH-001  "As a user, I can log in"
                     source: [FR-AUTH-001]
                       |
                       v
Level 4 (Tests):     TC-AUTH-001  "Login success test"
                     verifies: [US-AUTH-001, FR-AUTH-001]
```

### 4.2 Cross-Reference Rules

1. **Always reference by full ID**: Use `SYS-FUNC-001`, not `FUNC-001` or `001`.
2. **Include all sources**: If a requirement derives from multiple upstream requirements, list all of them.
3. **Never use circular references**: A requirement must not directly or indirectly reference itself as a source.
4. **Level adjacency preferred**: References should primarily link adjacent levels. Skip-level references (e.g., PRD directly to StRS) are permitted but must also maintain the intermediate link.

## 5. Unique ID Rules

### 5.1 Never Reuse Deleted IDs

When a requirement is rejected or permanently removed, its ID is **retired permanently**. The ID must never be assigned to a new requirement. This rule prevents confusion in historical traceability records and audit trails.

```
Example:
  FR-AUTH-003 was rejected on 2025-02-01.
  Next new authentication requirement receives FR-AUTH-004, not FR-AUTH-003.
```

### 5.2 Maintain Sequence Continuity

IDs are assigned sequentially within each prefix-area combination. Gaps in the sequence are acceptable and expected (due to rejected or deleted requirements). Do not renumber existing requirements to fill gaps.

```
Valid sequence:   FR-AUTH-001, FR-AUTH-002, FR-AUTH-005, FR-AUTH-006
                  (003 and 004 were rejected -- gaps are normal)

Invalid action:   Renumbering FR-AUTH-005 to FR-AUTH-003
                  (breaks all existing traceability links)
```

### 5.3 ID Assignment Authority

- **StRS IDs**: Assigned by the Business Analyst or Product Owner during stakeholder analysis.
- **SyRS IDs**: Assigned by the System Architect during system requirements derivation.
- **PRD/SRS IDs**: Assigned by the Product Manager or Product Owner during PRD authoring.
- **Story IDs**: Assigned by the project management tool (Jira, Linear, etc.) automatically.
- **Test Case IDs**: Assigned by the QA lead or TEA framework during test planning.

### 5.4 ID Registry

Each project should maintain an **ID registry** that tracks:

| Field | Description |
|---|---|
| ID | The requirement identifier |
| Assigned Date | When the ID was first assigned |
| Current Status | Active, Rejected, Deferred |
| Specification | Which document contains this requirement |
| Last Modified | Date of last change |

The registry serves as the authoritative source for ID uniqueness validation.
