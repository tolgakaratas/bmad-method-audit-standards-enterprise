# Clause 7: Stakeholder Requirements Specification (StRS) Guide

## Purpose

This knowledge fragment provides detailed guidance on ISO 29148 Clause 7, which defines the content and structure of the Stakeholder Requirements Specification (StRS). The auditor uses this guide to verify StRS compliance and to assess whether upstream documents (such as Product Briefs) adequately capture stakeholder requirements.

## Clause 7 Scope

The StRS captures stakeholder requirements in a structured format that:

- Documents the business context and objectives driving the need for the system
- Defines operational processes and workflows the system must support
- Identifies user classes and their specific requirements
- Establishes the proposed system concept and operational scenarios
- Documents project constraints that bound the solution space

The StRS is the first formal specification in the requirements hierarchy and serves as the authoritative source for all downstream requirements.

## Mandatory Sections per ISO 29148

### 7.1 Introduction

#### 7.1.1 Purpose

- States the purpose of the StRS document itself
- Identifies the system or product the StRS addresses
- Defines the intended audience for the document

**Content Expectation:** A clear, concise statement that names the system and explains why this StRS exists. Must not be confused with the purpose of the system itself.

#### 7.1.2 Scope

- Defines the boundaries of the system under consideration
- Identifies what is IN scope and what is OUT of scope
- Names the system and any subsystems covered

**Content Expectation:** Explicit scope boundaries that allow a reader to determine whether a given capability falls within or outside the system's responsibility.

#### 7.1.3 Document Overview

- Describes how the StRS is organized
- Provides reading guidance for different audiences
- Lists any companion documents

**Content Expectation:** A brief roadmap of the document's structure.

#### 7.1.4 Definitions, Acronyms, and Abbreviations

- Defines all domain-specific terms used in the document
- Lists all acronyms and abbreviations with their expansions
- References external glossaries where applicable

**Content Expectation:** Every term that could be interpreted differently by different readers must be defined. The glossary must be actively maintained as the document evolves.

### 7.2 References

- Lists all documents referenced by the StRS
- Includes applicable standards, regulations, and policies
- Provides version/date information for each reference

**Content Expectation:** Complete and current reference list. Each reference must include sufficient information (title, version, date, source) to locate the referenced document.

### 7.3 Business Management Requirements

#### 7.3.1 Business Environment

- Describes the business context in which the system will operate
- Identifies market conditions, competitive landscape, and business drivers
- Documents the organizational structure relevant to the system

**Content Expectation:** Sufficient context for a reader unfamiliar with the business to understand WHY the system is needed.

#### 7.3.2 Business Objectives

- States the measurable business goals the system must support
- Defines success criteria and key performance indicators (KPIs)
- Links objectives to organizational strategy

**Content Expectation:** Quantified, measurable objectives with clear success metrics. Avoid vague goals like "improve efficiency" without defining how efficiency is measured and what target is expected.

#### 7.3.3 Business Model

- Describes the business model the system supports
- Identifies revenue streams, cost structures, or value creation mechanisms
- Documents business rules that govern system behavior

**Content Expectation:** Clear description of how the system creates, delivers, or captures value within the business model.

#### 7.3.4 Information Environment

- Describes the current information systems landscape
- Identifies data sources, data flows, and information dependencies
- Documents integration points with existing systems

**Content Expectation:** A map of the information ecosystem showing where the new system fits and what data it consumes and produces.

#### 7.3.5 Policies and Regulations

- Lists applicable laws, regulations, and industry standards
- Documents organizational policies that constrain the system
- Identifies compliance requirements and their verification needs

**Content Expectation:** Specific references to applicable regulations (not just "must comply with applicable laws"). Each regulatory requirement must be traceable to specific system requirements downstream.

### 7.4 Business Operational Requirements

#### 7.4.1 Business Processes

- Documents the operational processes the system must support
- Describes current (as-is) processes and desired (to-be) processes
- Identifies process participants, inputs, outputs, and triggers

**Content Expectation:** Process descriptions at sufficient detail to derive system functional requirements. Use of process diagrams or workflow descriptions is expected.

#### 7.4.2 Business Operational Policies and Rules

- Defines the business rules that govern operations
- Documents decision criteria, authorization rules, and escalation procedures
- Identifies time-based rules (deadlines, SLAs, business hours)

**Content Expectation:** Explicit, unambiguous rules that can be directly translated into system behavior.

#### 7.4.3 Business Operational Modes

- Defines the operational modes of the business (normal, peak, degraded, maintenance)
- Describes how the system should behave in each mode
- Identifies transitions between modes and their triggers

**Content Expectation:** Each mode must be defined with entry/exit criteria and expected system behavior.

#### 7.4.4 Business Operational Quality

- Defines quality expectations for business operations
- Includes availability, reliability, and service level requirements
- Documents acceptable degradation levels

**Content Expectation:** Quantified quality metrics with acceptable ranges and escalation thresholds.

#### 7.4.5 Business Structure

- Describes the organizational structure relevant to system use
- Identifies roles, responsibilities, and authority levels
- Documents reporting relationships and decision-making hierarchies

**Content Expectation:** Role definitions sufficient to derive user classes and access control requirements.

### 7.5 User Requirements

#### 7.5.1 User Identification

- Identifies all user classes that will interact with the system
- Categorizes users by role, frequency of use, and expertise level
- Documents user demographics and geographic distribution

**Content Expectation:** A comprehensive list of user types with distinguishing characteristics that affect system design.

#### 7.5.2 User Profiles

- Defines the characteristics of each user class
- Documents skill levels, training needs, and accessibility requirements
- Identifies user environment constraints (devices, connectivity, location)

**Content Expectation:** Detailed profiles that enable the design team to make informed usability decisions.

#### 7.5.3 Personnel Requirements

- Identifies staffing needs for system operation and maintenance
- Documents training requirements for each user class
- Specifies required certifications or qualifications

**Content Expectation:** Concrete staffing and training requirements that can be planned and budgeted.

### 7.6 Proposed System Concept

#### 7.6.1 Operational Concept

- Describes how the system will be used in its operational environment
- Defines the system's role within the larger operational context
- Documents the interaction between the system and its users/operators

**Content Expectation:** A narrative or diagrammatic description that shows the system in operation, including human-system interaction patterns.

#### 7.6.2 Operational Scenarios

- Provides concrete scenarios illustrating system use
- Covers normal operations, exception handling, and edge cases
- Documents the expected system response for each scenario

**Content Expectation:** Scenarios that are detailed enough to validate with stakeholders and to derive test cases from. Each scenario should have preconditions, steps, and expected outcomes.

### 7.7 Project Constraints

Documents constraints that bound the solution space:

#### 7.7.1 Budget Constraints

- Total project budget or budget range
- Budget allocation across phases or components
- Funding timeline and dependencies

#### 7.7.2 Schedule Constraints

- Target delivery dates and milestones
- Dependencies on external events or deliverables
- Phase-gate dates or regulatory deadlines

#### 7.7.3 Technology Constraints

- Mandated technologies or platforms
- Prohibited technologies
- Compatibility requirements with existing infrastructure

#### 7.7.4 Environmental Constraints

- Physical environment requirements (temperature, humidity, space)
- Network and connectivity constraints
- Deployment environment restrictions

#### 7.7.5 Regulatory Constraints

- Regulatory approval timelines
- Certification requirements
- Audit and compliance obligations

#### 7.7.6 Organizational Constraints

- Available skill sets and team capacity
- Organizational change management considerations
- Governance and decision-making processes

**Content Expectation for All Constraints:** Each constraint must be specific and verifiable. "Budget is limited" is insufficient; "$500K total with $200K for development" is adequate.

## Quality Thresholds

### What Makes a Section "Complete"

A StRS section is considered complete when:

| Criterion | Threshold |
|-----------|-----------|
| **All mandatory subsections present** | 100% of subsections listed above exist in the document |
| **No TBD/TBC markers** | Zero placeholder values remain at baseline |
| **Stakeholder validation** | At least one stakeholder representative has reviewed and approved each section |
| **Cross-references valid** | All internal and external references resolve correctly |
| **Requirements are well-formed** | Individual requirements within the StRS pass the 9 quality criteria (see `requirement-quality-criteria.md`) |
| **Traceability established** | Each StRS requirement can be traced to a business need or source |

### Section Completeness Scoring

| Score | Meaning |
|-------|---------|
| **Complete** | All content present, validated, no TBDs |
| **Substantially Complete** | Content present but minor gaps exist (< 10% missing detail) |
| **Partially Complete** | Section exists but significant content is missing (10-50% gaps) |
| **Stub** | Section header exists with minimal or placeholder content |
| **Missing** | Section does not exist in the document |

## Common Gaps and How to Address Them

| Gap | Frequency | Impact | Remediation |
|-----|-----------|--------|-------------|
| Missing business objectives with measurable KPIs | High | Cannot validate system success | Workshop with business stakeholders to define SMART objectives |
| Incomplete user identification | High | Missing user classes lead to missing requirements | Conduct stakeholder analysis and user research |
| Vague operational scenarios | High | Cannot derive test cases or validate workflows | Develop detailed scenarios with preconditions, steps, and postconditions |
| Missing regulatory references | Medium | Compliance gaps discovered late | Conduct regulatory landscape analysis early |
| No operational modes defined | Medium | System behavior undefined for non-normal conditions | Define modes with entry/exit criteria |
| Missing information environment description | Medium | Integration requirements discovered late | Map current systems landscape and data flows |
| Constraints stated without specifics | High | Cannot make trade-off decisions | Quantify each constraint with specific limits |
| Business rules embedded in narrative | Medium | Rules are ambiguous and untestable | Extract rules into structured, numbered statements |

## Relationship to BMM Documents

### Upstream: Product Brief (Input)

The Product Brief in the BMM workflow serves as the primary input to the StRS. The mapping is:

| Product Brief Element | StRS Section |
|-----------------------|--------------|
| Product Vision | 7.3.2 Business Objectives |
| Target Users | 7.5 User Requirements |
| Problem Statement | 7.3.1 Business Environment |
| Business Model | 7.3.3 Business Model |
| Constraints | 7.7 Project Constraints |
| Success Metrics | 7.3.2 Business Objectives |

### Downstream: PRD/SRS and SyRS

The StRS feeds into downstream specifications:

| StRS Section | Downstream Document | Downstream Section |
|--------------|---------------------|-------------------|
| 7.3 Business Management Requirements | SyRS | 8.3.11 Policies and Regulations |
| 7.4 Business Operational Requirements | SyRS | 8.3.1 Functional Requirements |
| 7.5 User Requirements | SyRS/SRS | 8.3.4 Usability Requirements, User Stories |
| 7.6 Proposed System Concept | SyRS | 8.3.6 System Operations, 8.3.7 Modes and States |
| 7.7 Project Constraints | SyRS | 8.3.13 Design Constraints |

Every downstream requirement must trace back to at least one StRS requirement or section.

---

*This knowledge fragment supports ISO 29148 compliance auditing within the BMM enterprise audit framework.*
