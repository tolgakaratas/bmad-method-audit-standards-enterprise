# Step 02: Gap Analysis - Compare PRD Against ISO 29148 Clause 9

## Objective

Analyze the existing PRD against the full ISO 29148 Clause 9 structure to identify what needs to be enriched. Produce a clear gap analysis report before making any changes.

---

## 1. Structural Gap Analysis

Compare existing PRD sections against the required ISO 29148 Clause 9 structure:

### Required Sections Checklist

| ISO 29148 Clause 9 Section | Status | Notes |
|---|---|---|
| 9.1 Introduction | ? | Purpose, scope, definitions |
| 9.2 References | ? | Standards, related documents |
| 9.3 Specific Requirements | ? | Functional requirements |
| 9.4 Non-Functional Requirements | ? | Performance, security, etc. |
| 9.5 Interface Requirements | ? | External, user, HW, SW, comms |
| 9.6 Design Constraints | ? | Standards, platform constraints |
| 9.7 Verification Requirements | ? | V&V methods per requirement |
| 9.8 Appendices | ? | Traceability, analysis models |

Mark each as: PRESENT / PARTIAL / MISSING

## 2. Requirement ID Analysis

Scan all requirements in the PRD:

- Count total functional requirements identified
- Count total non-functional requirements identified
- Check how many already have formal IDs (FR-[AREA]-###, NFR-[AREA]-###)
- Count requirements without formal IDs
- Identify the naming convention used (if any)

## 3. Requirement Attribute Analysis

For each requirement, check for the presence of:

- **Source attribute**: Does it trace to a stakeholder need, StRS, or SyRS requirement?
- **Priority attribute**: Is it classified as Must/Should/Could/Won't?
- **V&V Method**: Is a verification method assigned (Inspection/Analysis/Demonstration/Test)?
- **Status**: Is there a status indicator (Draft/Review/Approved)?

Calculate attribute coverage percentages.

## 4. Quality Term Analysis

Scan for ambiguous terms that violate requirement quality criteria:

- Vague quantifiers: "some", "several", "many", "few", "various"
- Subjective terms: "user-friendly", "fast", "intuitive", "easy"
- Unbounded terms: "etc.", "and so on", "as needed", "as appropriate"
- Conditional ambiguity: "if possible", "if applicable", "as required"

List specific instances with requirement references.

## 5. Gap Analysis Report

Present the complete gap analysis to the user:

```
GAP ANALYSIS REPORT
====================

STRUCTURAL GAPS:
- [List missing/partial sections]

REQUIREMENT ID GAPS:
- [X] of [Y] FRs missing formal IDs
- [X] of [Y] NFRs missing formal IDs

ATTRIBUTE GAPS:
- Source: [X]% coverage
- Priority: [X]% coverage
- V&V Method: [X]% coverage

QUALITY CONCERNS:
- [X] ambiguous terms found in [Y] requirements

ESTIMATED ENRICHMENT SCOPE:
- Sections to add: [count]
- Requirements to assign IDs: [count]
- Attributes to add: [count]
- Quality issues to address: [count]
```

---

## MENU

Present the following options:

- **[A] Advanced** - Show detailed per-requirement gap analysis
- **[P] Party** - Show gap analysis in a simplified summary format
- **[C] Continue** - Proceed to enrichment (Step 03)
- **[Q] Quit** - Exit the workflow

Wait for user selection. On 'C', read fully and follow: `{installed_path}/steps-c/step-03-enrich-sections.md`
