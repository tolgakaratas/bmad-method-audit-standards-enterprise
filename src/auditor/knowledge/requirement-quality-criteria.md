# Requirement Quality Criteria (ISO 29148)

## Purpose

This knowledge fragment defines the 9 quality criteria that every individual requirement must satisfy per ISO 29148. These criteria apply to all requirement statements in StRS, SyRS, and SRS (PRD) documents. The auditor uses these criteria to evaluate requirement quality during compliance checks.

## The 9 Quality Criteria

### 1. Necessary

The requirement traces to a real stakeholder need or business objective. Removing the requirement would leave a stakeholder need unmet. The requirement is not gold-plating or adding unnecessary complexity.

**Test:** "If we remove this requirement, would a stakeholder's need go unmet?"

**Red Flags:**
- No traceable link to a stakeholder need or business objective
- Requirement exists because it would be "nice to have"
- Requirement duplicates capability already covered elsewhere
- Cannot identify which stakeholder benefits from the requirement

### 2. Implementation-Free

The requirement states WHAT is needed, not HOW to build it. No technology choices are embedded unless the requirement IS a design constraint. No UI/UX specifics are included unless it IS an interface requirement. The requirement could be implemented in multiple different ways.

**Test:** "Could an architect choose from 3+ different implementation approaches?"

**Red Flags:**
- Technology names appear (e.g., "use PostgreSQL", "implemented in React")
- Algorithm choices are specified (e.g., "using binary search")
- UI specifics appear in functional requirements (e.g., "dropdown menu on the left sidebar")
- Architecture decisions are embedded (e.g., "microservice that...")

### 3. Unambiguous

The requirement has only ONE possible interpretation. No vague adjectives are used. Measurable criteria are provided where applicable. Terms are defined in the glossary or are industry-standard.

**Test:** "Would 5 different engineers interpret this the same way?"

**Red Flags:**
- Vague adjectives: "good", "fast", "easy", "user-friendly", "intuitive", "robust", "efficient"
- Subjective terms: "adequate", "sufficient", "reasonable", "appropriate"
- Unbounded quantifiers: "many", "several", "some", "few"
- Undefined acronyms or domain-specific terms without glossary entry

### 4. Consistent

The requirement does NOT contradict any other requirement. Terminology is consistent with the rest of the document. Scope aligns with the product vision and boundaries. No conflicting quality attribute targets exist.

**Test:** "Does this requirement peacefully coexist with all other requirements?"

**Red Flags:**
- Contradicting metrics (e.g., one requirement says <100ms response, another implies batch processing)
- Overlapping scope between requirements without clear boundaries
- Inconsistent terminology (same concept referred to by different names)
- Conflicting quality attribute targets (e.g., maximum security AND minimal latency without trade-off guidance)

### 5. Complete

The requirement contains enough detail to design and test against. All conditions and constraints are specified. Edge cases and boundary conditions are addressed or explicitly deferred. No TBD, TBC, or placeholder values remain.

**Test:** "Could a developer implement this without asking clarifying questions?"

**Red Flags:**
- TBD, TBC, "details to follow", "to be determined" placeholders
- Missing boundary conditions (what happens at limits?)
- Missing error/exception handling (what happens when things go wrong?)
- Implicit assumptions not stated explicitly

### 6. Singular

The requirement expresses exactly ONE capability or constraint. No compound requirements are joined by "and" or "or". The requirement can be independently verified. The requirement can be independently prioritized.

**Test:** "Can I assign a single pass/fail verdict to this requirement?"

**Red Flags:**
- Compound statements using "and" joining two distinct capabilities
- Compound statements using "or" introducing alternative behaviors
- Multiple acceptance criteria that test fundamentally different things
- Requirement that needs partial pass/fail scoring

### 7. Feasible

The requirement is technically achievable with known technology. The requirement is achievable within the project's constraints (budget, timeline, team). No physical impossibilities or contradictions with laws of physics or math. Required third-party capabilities or services are available.

**Test:** "Can the team actually build this within the project constraints?"

**Red Flags:**
- Unrealistic performance targets (e.g., zero latency, 100% uptime)
- Dependence on unavailable or unproven technology
- Scope exceeding team capacity or budget
- Requirements that violate fundamental technical constraints

### 8. Traceable

The requirement has a unique identifier (ID). The requirement's source is documented (stakeholder, regulation, business objective). The requirement can be linked to downstream artifacts (design, code, tests). The requirement can be linked to upstream sources (StRS, business needs).

**Test:** "Can I follow this requirement from origin to implementation to test?"

**Red Flags:**
- Missing unique identifier
- No source reference (where did this requirement come from?)
- Orphan requirement with no upstream link
- No downstream allocation to design or implementation

### 9. Verifiable

There exists a method to prove the requirement is satisfied. The verification method is identified (Test, Analysis, Demonstration, Inspection). Acceptance criteria are clear and objective. The verification can be performed within project constraints.

**Test:** "Can I write a test or create a verification procedure for this?"

**Red Flags:**
- Subjective acceptance criteria ("user should feel satisfied")
- No measurable threshold or success condition
- Verification would require impractical resources
- No identified verification method (IADT)

---

## Quick Reference Card

| # | Criterion | Key Question | Red Flags |
|---|-----------|-------------|-----------|
| 1 | Necessary | Would removing it leave a need unmet? | Gold-plating, nice-to-have disguised as must-have |
| 2 | Implementation-Free | Can it be built 3+ ways? | Technology names, UI specifics, algorithm choices |
| 3 | Unambiguous | Would 5 engineers agree? | "Good", "fast", "easy", "user-friendly", "robust" |
| 4 | Consistent | Does it conflict with others? | Contradicting metrics, overlapping scope |
| 5 | Complete | Can dev build without questions? | TBD, TBC, "details to follow", missing conditions |
| 6 | Singular | Can I give one pass/fail? | "and", "or" joining two capabilities |
| 7 | Feasible | Can the team actually build it? | Unrealistic targets, unavailable technology |
| 8 | Traceable | Can I follow origin to test? | Missing ID, no source reference |
| 9 | Verifiable | Can I test/prove it? | Subjective criteria, unmeasurable quality |

## Scoring Guide

| Score | Rating | Action Required |
|-------|--------|-----------------|
| **9/9** | High quality | Requirement is ready for baseline. No changes needed. |
| **7-8/9** | Minor issues | Address if time permits. Acceptable for draft baseline with noted exceptions. |
| **5-6/9** | Significant issues | Must address before approval. Requirement cannot be baselined in current state. |
| **<5/9** | Rewrite needed | Requirement is fundamentally flawed. Return to author for complete rewrite. |

## Application Context

### When to Apply

- During StRS review (Clause 7 compliance check)
- During SyRS review (Clause 8 compliance check)
- During PRD/SRS creation and validation
- During change management (new or modified requirements)
- At any requirements baseline review gate

### How to Apply

1. Select a requirement statement
2. Evaluate against all 9 criteria in sequence
3. Record pass/fail for each criterion with notes on failures
4. Calculate the score (criteria passed out of 9)
5. Determine action required based on the scoring guide
6. A requirement that fails ANY criterion needs attention; prioritize by severity

### Audit Integration

When auditing a document, the auditor should:

- Sample a representative set of requirements (minimum 20% or 10 requirements, whichever is greater)
- Apply all 9 criteria to each sampled requirement
- Track which criteria fail most frequently to identify systemic issues
- Report both individual requirement scores and aggregate quality metrics
- Flag patterns (e.g., "60% of requirements fail the Singular criterion") for process improvement

---

*This knowledge fragment supports ISO 29148 compliance auditing within the BMM enterprise audit framework.*
