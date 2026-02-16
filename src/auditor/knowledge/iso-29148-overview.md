# ISO/IEC/IEEE 29148:2018 Overview

## Full Title

**ISO/IEC/IEEE 29148:2018 - Systems and software engineering -- Life cycle processes -- Requirements engineering**

This international standard provides unified treatment of the processes and products involved in engineering requirements for systems and software products and services throughout the life cycle. It defines the construct of a good requirement, provides attributes and characteristics of requirements, and discusses the iterative and recursive application of requirements processes throughout the life cycle.

## Standard Structure

### Clause 5: Concepts

Establishes foundational concepts for requirements engineering including:

- The role of requirements in the system life cycle
- Characteristics of individual requirements and sets of requirements
- Requirements engineering process context within the broader system/software life cycle
- Language constructs and characteristics for well-formed requirements
- The relationship between requirements and design

### Clause 6: Requirements Engineering Process

Defines the processes for requirements engineering:

- **6.1 Stakeholder needs and requirements definition process** -- Elicitation, analysis, and definition of stakeholder needs
- **6.2 Requirements analysis process** -- Transformation of stakeholder requirements into technical requirements
- **6.3 Requirements management** -- Maintaining requirements throughout the life cycle including change control, traceability, and status tracking
- **6.4 Requirements construction** -- Rules for writing well-formed requirements using proper language constructs

### Clause 7: Stakeholder Requirements Specification (StRS)

Defines the content and structure of the Stakeholder Requirements Specification. Captures business, operational, and user requirements from the stakeholder perspective. See `strs-clause-7-guide.md` for detailed coverage.

### Clause 8: System Requirements Specification (SyRS)

Defines the content and structure of the System Requirements Specification. Translates stakeholder requirements into technical system-level requirements. See `syrs-clause-8-guide.md` for detailed coverage.

### Clause 9: Software Requirements Specification (SRS)

Defines the content and structure of the Software Requirements Specification. Specifies software-level requirements derived from system requirements or directly from stakeholder requirements for software-only projects.

## Three Specification Types

ISO 29148 defines three distinct specification documents, each serving a different abstraction level:

### StRS -- Stakeholder Requirements Specification

- **Perspective:** Business and user viewpoint
- **Author:** Business analysts, product managers, stakeholders
- **Content:** Business objectives, operational processes, user needs, project constraints
- **Language:** Domain-specific, non-technical where possible
- **BMM Mapping:** Product Brief (input source) and early PRD sections

### SyRS -- System Requirements Specification

- **Perspective:** System-level technical viewpoint
- **Author:** Systems engineers, architects
- **Content:** Functional requirements, interfaces, performance, security, system modes, design constraints
- **Language:** Technical but not implementation-specific
- **BMM Mapping:** PRD functional/non-functional requirements, architecture decisions

### SRS -- Software Requirements Specification

- **Perspective:** Software component viewpoint
- **Author:** Software engineers, developers
- **Content:** Software functions, external interfaces, performance, logical database requirements, design constraints, software quality attributes
- **Language:** Software-specific technical language
- **BMM Mapping:** Detailed user stories, acceptance criteria, technical specifications

## Requirements Hierarchy

```
Stakeholder Needs (Business Goals, User Needs, Regulatory Mandates)
    │
    ▼
StRS: Stakeholder Requirements Specification (Clause 7)
    │   - WHY the system is needed
    │   - WHAT stakeholders expect
    │
    ▼
SyRS: System Requirements Specification (Clause 8)
    │   - WHAT the system must do
    │   - HOW WELL it must perform
    │
    ▼
SRS: Software Requirements Specification (Clause 9)
        - WHAT the software must do
        - Detailed behavioral specifications
```

Each level refines and decomposes requirements from the level above. Traceability must be maintained both upward (to source) and downward (to implementation).

## Applicability Guidance

### When to Use Each Specification Type

| Specification | Use When | Skip When |
|---------------|----------|-----------|
| **StRS** | Multiple stakeholder groups exist; business context must be formally documented; regulatory or contractual requirements demand it | Very small projects with a single stakeholder and clear needs |
| **SyRS** | The system includes hardware, software, and human elements; multiple subsystems interact; system-level trade-offs must be documented | Pure software projects with no hardware or external system integration |
| **SRS** | Software is being developed or modified; software requirements must be communicated to developers; contractual obligations require it | Off-the-shelf software procurement with no custom development |

### Project Type Mapping

- **Enterprise software product:** StRS + SRS (SyRS optional if software-only)
- **Embedded system:** StRS + SyRS + SRS (all three needed)
- **Web application:** StRS (as Product Brief) + SRS (as PRD)
- **System of systems:** StRS + SyRS for each subsystem + SRS for software components

## Relationship to Other Standards

### ISO/IEC/IEEE 12207 -- Software Life Cycle Processes

- 29148 provides detailed requirements for the requirements engineering processes referenced in 12207
- 12207 Clause 6.4.1 (Stakeholder Needs and Requirements Definition) maps to 29148 Clause 6.1
- 12207 Clause 6.4.2 (System/Software Requirements Definition) maps to 29148 Clause 6.2

### ISO/IEC/IEEE 15288 -- System Life Cycle Processes

- 29148 provides detailed content for the requirements activities in 15288
- 15288 Clause 6.4.1 (Stakeholder Needs and Requirements Definition) maps to 29148 StRS
- 15288 Clause 6.4.2 (Requirements Analysis) maps to 29148 SyRS

### ISO/IEC/IEEE 15289 -- Content of Life Cycle Information Items

- 29148 provides specific content templates that satisfy the information item requirements in 15289
- StRS, SyRS, and SRS are information items as defined by 15289
- 29148 clause structures align with 15289 documentation requirements

### Relationship Summary

```
ISO 15288 (System Processes) ──┐
                                ├──► ISO 29148 (Requirements Content & Process)
ISO 12207 (Software Processes) ┘         │
                                          ▼
                                   ISO 15289 (Documentation Standards)
```

## Key Principles

### Traceability

- Every requirement must be traceable to its source (upstream traceability)
- Every requirement must be traceable to its implementation and verification (downstream traceability)
- Traceability must be maintained across all three specification levels (StRS -> SyRS -> SRS)
- A requirements traceability matrix (RTM) is the standard mechanism

### Verification

- Every requirement must have an identified verification method
- The four verification methods are: Inspection, Analysis, Demonstration, Test (IADT)
- Verification confirms the system was "built right" (conforms to specification)
- Verification methods must be assigned before the requirements baseline is established

### Validation

- Validation confirms the "right system was built" (meets stakeholder intent)
- Validation operates at the stakeholder requirements level
- Validation ensures the delivered system satisfies the original stakeholder needs
- Validation is distinct from verification and typically involves stakeholder participation

### Completeness

- The set of requirements must fully describe the needed capability
- No TBD, TBC, or placeholder values should remain at baseline
- All conditions, exceptions, and boundary cases must be addressed
- Completeness applies both to individual requirements and to the requirement set as a whole

---

*This knowledge fragment supports ISO 29148 compliance auditing within the BMM enterprise audit framework.*
