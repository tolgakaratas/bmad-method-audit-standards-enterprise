# Cross-Document Consistency

Rules and validation patterns for ensuring consistency across all requirement and design documents within a project. Inconsistencies between documents are a primary source of downstream defects and scope disputes.

---

## 1. Terminology Alignment Rules

### Core Principle

**Same concept = same name across all documents.** If a concept is referred to differently in two documents, at least one document is wrong, or the glossary is incomplete.

### Enforcement

- Every project SHOULD maintain a canonical glossary. When a glossary exists, all documents MUST use the terms defined in it.
- When a term first appears in any document, it MUST match the glossary entry or be added to the glossary before the document is baselined.
- Acronyms MUST be defined on first use in every document. The expanded form MUST match the glossary.

### Common Terminology Inconsistencies to Check

| Concept | Variants Found in Practice | Required Action |
|---------|---------------------------|-----------------|
| End user | "user", "customer", "end-user", "client", "consumer", "subscriber" | Pick ONE canonical term. Define it in the glossary. Use it everywhere. |
| Administrator | "admin", "administrator", "system operator", "operator", "super user", "back-office user" | Distinguish roles precisely. If "admin" and "operator" are different roles, define both. If they are the same role, pick one term. |
| Feature names | "Search" in StRS, "Query Engine" in PRD, "Lookup" in stories | Feature names MUST be identical across all documents. If the PRD refines a StRS feature, it must reference the original name. |
| System components | "Auth Service" in architecture, "Login Module" in PRD, "Authentication" in epics | Component names flow from architecture. All other documents reference architecture names. |
| Actions/Operations | "create" vs "add" vs "register", "delete" vs "remove" vs "deactivate" | Verbs must be consistent per operation. "Delete" and "deactivate" are NOT the same operation and must not be used interchangeably. |
| Data entities | "Order" vs "Purchase" vs "Transaction" | Data entity names MUST match the data model. All documents reference the canonical entity name. |

### Detection Technique

1. Extract all nouns and noun phrases from each document.
2. Build a cross-reference index mapping concepts to the terms used in each document.
3. Flag any concept that has more than one term across the document set.
4. Flag any term that refers to more than one concept across the document set (overloading).

---

## 2. Scope Validation

### Scope Containment Hierarchy

Scope flows downward and MUST NOT expand at any level without a formal change request propagating upward.

```
StRS (broadest scope: all stakeholder needs)
  └── PRD (software scope: subset of StRS that software addresses)
        └── Architecture (technical scope: how PRD is realized)
              └── Epics/Stories (implementation scope: how architecture is built)
```

### Validation Rules

| Rule | Check | Severity if Violated |
|------|-------|---------------------|
| PRD scope <= StRS scope | Every PRD requirement MUST trace to at least one StRS requirement | CRITICAL |
| Story scope <= PRD scope | Every user story MUST trace to at least one PRD functional requirement | CRITICAL |
| Architecture scope = PRD scope | Architecture MUST address all PRD requirements; it MUST NOT introduce unrequested capabilities | HIGH |
| No orphan features | Any feature in a downstream document without an upstream trace is unauthorized scope | CRITICAL |
| No dropped features | Any upstream requirement without a downstream trace is a coverage gap | HIGH |

### Scope Creep Indicators

- Stories that reference features not in the PRD.
- Architecture components with no requirement justification.
- PRD requirements that do not map to any stakeholder need in the StRS.
- "Nice to have" items appearing in implementation documents without being in the PRD.
- Test cases covering behavior not specified in any requirement document.

---

## 3. Priority Consistency

### Priority Flow Rules

Priority assignments MUST be consistent across documents. The following rules govern priority transitions.

| Transition | Rule | Justification Required |
|-----------|------|----------------------|
| StRS Must-Have --> PRD Must-Have | Default mapping. No justification needed. | No |
| StRS Must-Have --> PRD Should-Have | **Downgrade.** Permitted only with documented justification and stakeholder approval. | Yes -- formal justification required |
| StRS Must-Have --> PRD Could-Have or Won't-Have | **Major downgrade.** Requires change request and stakeholder sign-off. | Yes -- change request required |
| StRS Should-Have --> PRD Must-Have | **Upgrade.** Requires change request documenting why priority increased. | Yes -- change request required |
| PRD Must-Have --> Story marked as low priority | **Conflict.** Must-have requirements cannot be deprioritized at the story level. | Not permitted without CR |

### Priority Conflict Detection

When checking priority consistency:

1. Extract the priority/MoSCoW classification from each requirement in the StRS.
2. Find the corresponding requirement in the PRD via the traceability link.
3. Compare priority levels.
4. Flag any mismatch where a downstream priority is lower than the upstream priority without a documented justification.
5. Flag any upgrade (downstream higher than upstream) without a change request.

---

## 4. Document-Pair Validation Patterns

### 4.1 StRS <-> PRD

**Purpose:** Verify that all stakeholder needs are fully addressed by software requirements.

| Check | Description | Finding Severity |
|-------|-------------|-----------------|
| Forward coverage | Every StRS requirement has at least one PRD requirement linked to it | CRITICAL |
| Backward traceability | Every PRD requirement traces to at least one StRS requirement | CRITICAL |
| Priority alignment | Priority levels are consistent (see Section 3) | HIGH |
| Constraint propagation | StRS constraints (regulatory, business) are reflected in PRD constraints | HIGH |
| Acceptance criteria alignment | StRS success criteria are testable via PRD acceptance criteria | MEDIUM |
| Terminology consistency | Same terms used for same concepts | MEDIUM |

### 4.2 SyRS <-> PRD

**Purpose:** Verify that system requirements properly decompose into software requirements.

| Check | Description | Finding Severity |
|-------|-------------|-----------------|
| Decomposition completeness | Every SyRS requirement that has a software component is addressed in the PRD | CRITICAL |
| Interface consistency | System interfaces defined in SyRS match PRD integration requirements | HIGH |
| Performance budget alignment | SyRS performance allocations are met or exceeded by PRD performance requirements | HIGH |
| Environment constraints | SyRS operational environment constraints are reflected in PRD NFRs | MEDIUM |

### 4.3 PRD <-> Architecture

**Purpose:** Verify that technical decisions support all requirements.

| Check | Description | Finding Severity |
|-------|-------------|-----------------|
| Requirement coverage | Every PRD FR is addressable by at least one architecture component | CRITICAL |
| NFR support | Architecture quality attribute decisions address all PRD NFRs | HIGH |
| Technology feasibility | Architecture technology choices do not contradict PRD constraints | HIGH |
| Scalability alignment | Architecture scaling strategy supports PRD performance/capacity requirements | HIGH |
| Security mapping | PRD security requirements have corresponding architecture security controls | CRITICAL |
| Integration points | PRD external integration requirements are modeled in architecture | MEDIUM |

### 4.4 PRD <-> Epics/Stories

**Purpose:** Verify that all functional requirements are covered by implementation work with no scope creep.

| Check | Description | Finding Severity |
|-------|-------------|-----------------|
| FR coverage | Every PRD functional requirement is addressed by at least one user story | CRITICAL |
| No orphan stories | Every user story traces to at least one PRD requirement | HIGH |
| Acceptance criteria derivation | Story acceptance criteria are consistent with PRD requirement details | MEDIUM |
| NFR representation | PRD NFRs are reflected in story acceptance criteria or dedicated NFR stories | HIGH |
| Estimation coverage | All stories have effort estimates; total effort is feasible within timeline | MEDIUM |

### 4.5 Architecture <-> UX/UI Specifications

**Purpose:** Verify that the API and system design support all required interaction patterns.

| Check | Description | Finding Severity |
|-------|-------------|-----------------|
| API completeness | Every UX interaction that requires backend data has a corresponding API endpoint | HIGH |
| Data model alignment | UX data display requirements match the architecture data model | HIGH |
| State management | UX state transitions are supported by architecture event/state mechanisms | MEDIUM |
| Error handling | UX error states have corresponding architecture error responses | MEDIUM |
| Performance expectations | UX responsiveness requirements (loading times, transitions) are achievable given architecture design | HIGH |
| Accessibility support | Architecture provides data in formats that support UX accessibility requirements | MEDIUM |

---

## 5. Contradiction Detection Rules

### Core Rule

**When two documents disagree on a factual matter, STOP and flag the contradiction.** Do not attempt to resolve contradictions by choosing one document over another. Contradictions must be explicitly resolved by the responsible stakeholders.

### What Constitutes a Contradiction

| Type | Example | Action |
|------|---------|--------|
| **Direct contradiction** | StRS says "support 10,000 users"; PRD says "support 5,000 users" | STOP. Flag as CRITICAL. Both cannot be correct. |
| **Implicit contradiction** | PRD requires real-time processing; Architecture specifies batch processing | STOP. Flag as HIGH. The approach conflicts with the requirement. |
| **Scope contradiction** | PRD lists 5 user roles; Stories only implement 4 | Flag as HIGH. Determine if role was intentionally dropped or accidentally omitted. |
| **Temporal contradiction** | StRS says "Phase 1"; PRD assigns the same feature to "Phase 2" | Flag as HIGH. Determine authoritative phasing. |
| **Constraint contradiction** | PRD requires HIPAA compliance; Architecture uses non-compliant data store | STOP. Flag as CRITICAL. Compliance gap. |

### Contradiction Resolution Process

1. **Identify** the contradicting statements with exact document references (file, section, line).
2. **Classify** the contradiction type (direct, implicit, scope, temporal, constraint).
3. **Record** as a CRITICAL or HIGH finding using the FER format.
4. **Escalate** to the document owners for resolution.
5. **Verify** that the resolution is applied consistently to ALL affected documents.
6. **Re-audit** the affected document pair after resolution.

### Contradictions vs. Refinements

Not every difference is a contradiction. Downstream documents legitimately add detail:

- PRD adding implementation-level acceptance criteria to a StRS requirement is **refinement** (acceptable).
- PRD changing the meaning or scope of a StRS requirement is a **contradiction** (not acceptable).
- Architecture adding technical constraints not in the PRD is **refinement** (acceptable if constraints do not conflict).
- Architecture removing or weakening a PRD requirement is a **contradiction** (not acceptable).

---

## 6. Cross-Document Audit Checklist

When performing a cross-document consistency audit, verify the following in order:

1. [ ] Glossary exists and is referenced by all documents.
2. [ ] Terminology is consistent across all document pairs.
3. [ ] Every requirement has bidirectional traceability (forward and backward).
4. [ ] No orphan requirements exist in any downstream document.
5. [ ] No dropped requirements exist (upstream without downstream trace).
6. [ ] Priority levels are consistent or justified where they differ.
7. [ ] Scope does not expand from upstream to downstream documents.
8. [ ] No direct contradictions exist between any document pair.
9. [ ] No implicit contradictions exist between any document pair.
10. [ ] Constraint propagation is complete (regulatory, performance, security).
11. [ ] Interface definitions are consistent across architecture, PRD, and UX.
12. [ ] Version references between documents point to current versions.
