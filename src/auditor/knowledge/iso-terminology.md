# ISO 29148 Terminology

Authoritative glossary of terms used in requirements engineering as defined or referenced by ISO/IEC/IEEE 29148:2018 and related standards. All audit activities MUST use these definitions consistently.

---

## Core Terms

### Acquirer

Organization that acquires or procures a system, product, or service from a supplier. The acquirer may be internal (a business unit requesting software from an internal development team) or external (a client organization). The acquirer's needs are the primary input to the StRS.

### Acceptance Criteria

Set of conditions that must be met before a deliverable is accepted by the acquirer or stakeholder. Acceptance criteria must be objective, measurable, and agreed upon before development begins. Each requirement SHOULD have associated acceptance criteria.

### Baseline

A specification or artifact that has been formally reviewed, agreed upon, and serves as the basis for further development. Changes to a baselined artifact require a formal change request. The baseline version is recorded in the document frontmatter.

### Change Request (CR)

A documented proposal for modification to a baselined artifact. A CR must specify the artifact to be changed, the nature of the change, the rationale, the impact assessment, and the approval status. CRs are tracked with unique identifiers (e.g., CR-001).

### Completeness

The property of a requirement or specification that contains all necessary information for implementation and verification, with no missing elements or TBDs. A complete specification has no gaps, undefined terms, or unresolved placeholders.

### Configuration Item (CI)

An entity within a configuration that satisfies an end-use function and can be uniquely identified at a given reference point. In BMAD, configuration items include requirement documents (StRS, SyRS, PRD), architecture documents, epics, and stories.

### Consistency

The property of a set of requirements that contains no contradictions between any two requirements, and where all requirements use the same notation, terminology, and conventions.

### Constraint

A requirement that limits the design or implementation choices available to the developer. Constraints may be technical (platform, language), regulatory (GDPR, HIPAA), organizational (existing systems, standards), or resource-based (budget, timeline).

### Derived Requirement

A requirement that is deduced or inferred from other requirements rather than being directly stated by a stakeholder. Derived requirements typically emerge during analysis, architecture, or design activities. They must still be traced to their source requirements.

### Feasibility

The property of a requirement being achievable within the known constraints of budget, schedule, technology, and organizational capability. Requirements engineering includes feasibility assessment to identify requirements that cannot be practically implemented.

### Functional Requirement (FR)

A requirement that specifies a function that the system or system component must be able to perform. Functional requirements define the behavior of the system -- what it does in response to inputs or conditions. Each FR should be uniquely identified (e.g., FR-AUTH-001).

### Impact Analysis

The process of evaluating the potential consequences of a proposed change. Impact analysis considers effects on requirements, architecture, implementation, testing, schedule, and cost. Required before approving any change request to a baselined artifact.

### Interface Requirement

A requirement that specifies an external interface the system must support, including the protocol, data format, data rate, and interaction pattern. Interface requirements define how the system communicates with users, other systems, and hardware.

### MoSCoW Prioritization

A prioritization framework classifying requirements as Must-Have (non-negotiable), Should-Have (important but not critical), Could-Have (desirable if resources permit), or Won't-Have (explicitly excluded from scope). Used in BMAD for requirement prioritization in the PRD.

### Non-Functional Requirement (NFR) / Quality Attribute

A requirement that describes a system quality or constraint rather than a specific function. NFRs include performance, scalability, availability, security, usability, maintainability, and regulatory compliance. Also referred to as quality attribute requirements. Each NFR should have a measurable threshold.

### Operational Concept (OpsCon)

A description of how the system will be operated, maintained, and supported in its intended environment. The operational concept informs requirements by establishing the context of use, user roles, operational scenarios, and support procedures.

### Quality Gate (QG)

A defined decision point in the development lifecycle where artifact readiness is assessed against predefined criteria before proceeding to the next phase. In BMAD Enterprise track, quality gates include QG-1 (requirements complete), QG-2 (architecture complete), and QG-3 (implementation ready).

### Rationale

The justification or reasoning behind a requirement, design decision, or change. Recording rationale preserves the "why" behind decisions, enabling future teams to understand the context. ISO 29148 recommends that non-obvious requirements include rationale.

### Requirement

A statement that translates or expresses a need and its associated constraints and conditions. A requirement must be verifiable, unambiguous, and achievable. Requirements exist at multiple levels: stakeholder, system, and software.

### Requirements Engineering (RE)

The systematic set of activities involved in discovering, analyzing, documenting, validating, and managing requirements throughout the system lifecycle. Requirements engineering includes elicitation, analysis, specification, verification, and management.

### Requirements Traceability Matrix (RTM)

A document (typically a table or matrix) that links requirements to their sources (backward traceability) and to downstream artifacts such as design elements, code, and test cases (forward traceability). The RTM enables impact analysis and coverage verification.

### Risk

The combination of the probability of an event occurring and the severity of its consequence. In requirements engineering, risks include requirements that are incomplete, ambiguous, infeasible, or contradictory. Risk assessment informs prioritization and mitigation planning.

### Scope

The totality of features, functions, and constraints that define the boundaries of a system or project. Scope is established in the StRS and progressively refined in the SyRS, PRD, and implementation artifacts. Scope changes require formal change management.

### Shall / Should / May

Normative keywords defining the obligation level of a requirement. **Shall** indicates a mandatory requirement. **Should** indicates a recommended practice (deviation requires justification). **May** indicates an optional provision. Consistent with RFC 2119 and ISO directive conventions.

### Software Requirements Specification (SRS)

A specification document that describes the software requirements for a system or component. In BMAD, the PRD (Product Requirements Document) serves as the SRS-equivalent, containing functional requirements, non-functional requirements, constraints, and acceptance criteria.

### Stakeholder

An individual, group, or organization that has an interest in or influence over the system. Stakeholders include users, acquirers, developers, operators, maintainers, regulators, and other parties affected by the system.

### Stakeholder Requirements Specification (StRS)

A specification document that describes the requirements of stakeholders for a system. The StRS captures business needs, user needs, operational needs, and constraints from the stakeholder perspective. It is the highest-level requirement document and the source of truth for project scope.

### System Requirements Specification (SyRS)

A specification document that describes the requirements for a system. The SyRS decomposes stakeholder requirements into system-level requirements, including hardware, software, operational, and interface requirements. It bridges the gap between stakeholder needs and software-specific requirements.

### Testability

The property of a requirement being stated in terms that permit establishment of test criteria and performance of tests to determine whether those criteria have been met. An untestable requirement cannot be verified and must be rewritten.

### Traceability

The ability to relate requirements to their sources (backward traceability), to downstream artifacts (forward traceability), and to peer artifacts (lateral traceability). Traceability enables impact analysis, coverage verification, and audit compliance.

### Validation

Confirmation, through the provision of objective evidence, that the requirements for a specific intended use or application have been fulfilled. Validation answers: "Are we building the right product?" Validation ensures the system meets the user's actual needs.

### Verification

Confirmation, through the provision of objective evidence, that specified requirements have been fulfilled. Verification answers: "Are we building the product right?" Verification ensures the implementation conforms to its specification.

### V&V Methods (IADT)

The four standard methods for verification and validation of requirements:

- **Inspection (I):** Visual examination of the artifact to verify conformance. Used for documentation, code reviews, and configuration checks.
- **Analysis (A):** Use of mathematical, statistical, or logical techniques to evaluate conformance. Used for performance modeling, algorithm verification, and constraint satisfaction.
- **Demonstration (D):** Operation of the system or component under representative conditions to show that requirements are met. Used for functional walkthroughs and UI verification.
- **Test (T):** Execution of the system or component with controlled inputs and comparison of actual results to expected results. Used for functional testing, performance testing, and security testing.

---

## Additional Terms

### Allocation

The process of assigning a system-level requirement to a specific subsystem, component, or development team. Allocation creates derived requirements and establishes the requirement decomposition hierarchy.

### Ambiguity

The property of a requirement having more than one possible interpretation. Ambiguous requirements are non-compliant with ISO 29148 and must be rewritten. Common sources of ambiguity include subjective terms, vague verbs, and undefined acronyms.

### Bidirectional Traceability

Traceability that operates in both directions: from a requirement to its source (backward) and from a requirement to its downstream artifacts (forward). ISO 29148 requires bidirectional traceability for all requirements.

### Elicitation

The process of gathering requirements from stakeholders and other sources. Elicitation techniques include interviews, workshops, observation, prototyping, document analysis, and surveys. Elicitation is the first phase of requirements engineering.

### Gold Plating

The addition of functionality or features not requested by the stakeholder or defined in the requirements. Gold plating introduces untested scope, increases cost, and violates scope containment. It is detectable via traceability audits (orphan features).

### Modifiability

The property of a requirement specification being structured so that changes can be made easily, completely, and consistently without introducing errors. Modifiability requires unique identification, cross-referencing, and minimal redundancy.

### Necessary

The property of a requirement being essential for the system to fulfill its purpose. A requirement is necessary if its removal would create a deficiency that cannot be met by other requirements. Unnecessary requirements add cost without value.

### Priority

The relative importance of a requirement compared to other requirements. Priority determines implementation order and resource allocation. ISO 29148 requires that each requirement be assigned a priority. See also MoSCoW Prioritization.

### Singularity

The property of a requirement addressing exactly one concern. A singular requirement can be independently verified, traced, and maintained. Compound requirements (those joined by "and" or "or") violate the singularity principle and must be decomposed.

### TBD (To Be Determined)

A placeholder indicating that a requirement detail has not yet been specified. TBDs are acceptable in draft documents but MUST be resolved before the document is baselined. The number of remaining TBDs is a key readiness metric at quality gates.

### Unique Identification

The property of every requirement having a distinct, persistent identifier that does not change over the life of the requirement. Identifiers follow a structured scheme (e.g., STK-BIZ-001, FR-AUTH-003, NFR-PERF-002) and are frozen at baseline.

### Waiver

A formal, documented exception to a requirement that would otherwise be mandatory. A waiver must specify the requirement being waived, the justification, the risk acceptance, the approving authority, and the expiration conditions. Waivers do not remove the requirement; they defer enforcement.
