# ISO 29148 Clause 9 -- Software Requirements Specification (SRS) Guide

## 1. Scope

Clause 9 of ISO/IEC/IEEE 29148 defines the content and structure of a **Software Requirements Specification (SRS)**. The SRS describes the requirements for a specific software product, program, or set of programs that performs certain functions in a specific environment. It may be written by representatives of the supplier, the acquirer, or both.

In the BMAD Method context, the **PRD (Product Requirements Document)** serves as the primary vehicle for capturing software-level requirements. This guide defines how PRD content maps to SRS sections and what ISO 29148 adds beyond standard PRD practice.

## 2. PRD-to-SRS Section Mapping

The following table establishes the correspondence between BMAD PRD sections and ISO 29148 SRS sections.

### 2.1 Direct Mappings

| PRD Section | SRS Section (ISO 29148) | Notes |
|---|---|---|
| Problem Statement / Vision | **Introduction** (Purpose, Scope, Overview) | PRD vision statement provides the SRS purpose and scope context. The PRD should articulate the product's objectives, intended audience, and boundaries. |
| User Stories / Journeys | **User Characteristics + Operational Scenarios** | User stories map to user class descriptions. User journeys map to operational scenarios. Each persona in the PRD corresponds to a user class with defined characteristics. |
| Functional Requirements | **Functional Requirements** | Each PRD functional requirement maps 1:1 to an SRS functional requirement. Must be assigned a formal ID in `FR-XXX-###` format. |
| Non-Functional Requirements | **Performance, Security, Usability Requirements** | PRD NFRs map to specific SRS quality attribute sections. Must be assigned a formal ID in `NFR-XXX-###` format. |

### 2.2 ISO 29148 Sections Without Direct PRD Equivalent

The following SRS sections are **not typically present** in a standard BMAD PRD. ISO 29148 compliance requires these to be explicitly addressed, either by enriching the PRD or generating supplementary documentation.

| SRS Section | What It Covers | Enrichment Action |
|---|---|---|
| **Interface Requirements** | External system interfaces, user interfaces, hardware interfaces, software interfaces, communication interfaces | Audit must verify these are explicitly documented. Extract implicit interface assumptions from PRD stories and formalize them. |
| **Design Constraints** | Hardware limitations, regulatory standards, technology mandates, compatibility requirements | Identify constraints scattered across PRD sections and consolidate into a dedicated constraints section. |
| **Verification Plan** | How each requirement will be verified (test, inspection, analysis, demonstration) | Assign a V&V method to every requirement. This is a mandatory ISO addition with no PRD equivalent. |

## 3. Enrichment Approach

ISO 29148 adds the following rigor to standard PRD requirements:

### 3.1 Formal Requirement Identifiers

Every requirement must carry a unique, persistent identifier following the convention:

- **Functional Requirements**: `FR-[AREA]-###`
  - Example: `FR-AUTH-001` (Authentication area, first requirement)
  - Example: `FR-PAY-012` (Payment area, twelfth requirement)
- **Non-Functional Requirements**: `NFR-[AREA]-###`
  - Example: `NFR-PERF-001` (Performance area, first requirement)
  - Example: `NFR-SEC-003` (Security area, third requirement)

The `[AREA]` tag must be a short, consistent abbreviation for the functional domain. Once assigned, an ID must never be reused even if the requirement is deleted.

### 3.2 Source Attribute

Every SRS requirement must trace to its origin. In the BMAD traceability chain, SRS requirements trace upward to **StRS (Stakeholder Requirements Specification)** references.

```
FR-AUTH-001:
  title: "User login with email and password"
  source: BO-001, UP-002
  rationale: "Enables registered users to access personalized features"
```

The `source` field references one or more StRS requirement IDs, establishing the upward trace link.

### 3.3 V&V Method Assignment

Each requirement must specify how it will be verified. ISO 29148 recognizes four methods:

| Method | Abbreviation | When to Use |
|---|---|---|
| **Test** | T | Requirement can be verified by executing a test procedure against the software |
| **Inspection** | I | Requirement can be verified by visual examination of the artifact |
| **Analysis** | A | Requirement can be verified by analytical means (calculation, modeling, simulation) |
| **Demonstration** | D | Requirement can be verified by operating the system to show expected behavior |

Assignment rule: Every functional requirement defaults to **Test** unless a justification is provided for an alternative method. Non-functional requirements commonly use **Test** or **Analysis**.

### 3.4 Interface Requirements Section

The SRS must include an explicit interface requirements section covering:

- **External system interfaces**: APIs, data feeds, third-party integrations
- **User interfaces**: Screen layouts, interaction patterns, accessibility standards
- **Hardware interfaces**: Device capabilities, sensor inputs, peripheral requirements
- **Software interfaces**: OS dependencies, library versions, database engines
- **Communication interfaces**: Protocols, data formats, network requirements

Each interface requirement receives a formal ID: `FR-IF-###`.

### 3.5 Design Constraints Section

Constraints limit the design space and must be explicitly documented:

- Technology stack mandates
- Regulatory compliance requirements (GDPR, HIPAA, SOC 2)
- Backward compatibility obligations
- Performance budgets
- Deployment environment restrictions

Each constraint receives a formal ID: `FR-CON-###` or `NFR-CON-###`.

### 3.6 Verification Plan Section

The verification plan links each requirement to its verification approach:

```
| Requirement ID | V&V Method | Verification Description             | Responsible  |
|----------------|------------|---------------------------------------|--------------|
| FR-AUTH-001    | Test       | Automated login test with valid creds | QA           |
| NFR-PERF-001   | Analysis   | Load test analysis at 1000 concurrent | Performance  |
| FR-IF-001      | Demo       | API integration walkthrough           | Dev + QA     |
```

## 4. Quality Criteria Application to PRD Requirements

When auditing PRD requirements for ISO 29148 compliance, each requirement must satisfy the following quality characteristics:

### 4.1 Individual Requirement Quality

| Criterion | Definition | Audit Check |
|---|---|---|
| **Necessary** | The requirement is essential; removing it would create a deficiency | Is there a traced source (StRS reference) justifying this requirement? |
| **Appropriate** | The requirement is at the right level of abstraction for an SRS | Does it specify *what* without prescribing *how*? |
| **Unambiguous** | The requirement has exactly one interpretation | Can two independent readers derive the same meaning? |
| **Complete** | The requirement contains all needed information | Are all conditions, inputs, outputs, and exceptions specified? |
| **Singular** | The requirement addresses one capability | Does it contain conjunctions (and/or) that should split into separate requirements? |
| **Feasible** | The requirement can be implemented within constraints | Is there evidence of technical feasibility? |
| **Verifiable** | The requirement can be proven through test, inspection, analysis, or demonstration | Is a V&V method assignable with a concrete pass/fail criterion? |
| **Correct** | The requirement accurately represents a stakeholder need | Does it trace to a validated StRS requirement? |
| **Conforming** | The requirement follows the SRS template and conventions | Does it use the correct ID format, include all metadata fields? |

### 4.2 Specification-Level Quality

| Criterion | Definition | Audit Check |
|---|---|---|
| **Complete** | All necessary requirements are present | Are there gaps in the traceability matrix (unmapped StRS items)? |
| **Consistent** | No requirements contradict each other | Are there conflicting functional or non-functional requirements? |
| **Affordable** | The full set can be implemented within budget and schedule | Does the aggregate scope align with project constraints? |
| **Bounded** | The specification clearly defines what is in and out of scope | Is the scope boundary explicitly stated? |

## 5. Audit Application

When the auditor evaluates a PRD against Clause 9:

1. **Map**: Identify which PRD sections correspond to which SRS sections.
2. **Gap**: Identify SRS sections with no PRD equivalent (interfaces, constraints, verification plan).
3. **Enrich**: Flag missing ISO elements as findings with severity ratings.
4. **Quality**: Apply the quality criteria checklist to each requirement.
5. **Trace**: Verify every requirement has a source attribute linking to StRS.
6. **Score**: Calculate compliance percentage per section and overall.
