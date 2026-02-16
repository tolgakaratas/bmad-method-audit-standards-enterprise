# Verification and Validation Methods (ISO 29148)

## Purpose

This knowledge fragment defines the IADT framework for verification and validation methods as referenced by ISO 29148. Every requirement must have an assigned verification method before the requirements baseline is established. This guide provides the framework, selection criteria, and applicability matrix for assigning V&V methods.

## The IADT Framework

ISO 29148 references four standard verification methods, collectively known as IADT:

| Method | Code | Nature | Typical Application |
|--------|------|--------|---------------------|
| **Inspection** | I | Non-executable, review-based | Documents, code, design artifacts |
| **Analysis** | A | Mathematical/model-based | Performance models, safety analysis, simulations |
| **Demonstration** | D | Operational showing | System operation under controlled conditions |
| **Test** | T | Execution-based | Functional behavior, performance measurement |

## Inspection

### Definition

Verification by visual examination, document review, or comparison of artifacts against established criteria. Inspection is a non-executable method that does not require the system to be running.

### Applicable Activities

- **Document review:** Examining specifications, plans, and procedures for completeness and correctness
- **Code review:** Static analysis of source code for compliance with coding standards, design patterns, and security practices
- **Design review:** Evaluating architectural and detailed design artifacts against requirements
- **Configuration audit:** Verifying that delivered items match the approved configuration

### When to Use

- Requirements that specify documentation deliverables
- Requirements about code quality, standards compliance, or naming conventions
- Requirements that define structural or organizational properties
- Requirements about data formats, schemas, or interface definitions
- Regulatory compliance requirements that mandate specific documentation

### Strengths and Limitations

- **Strengths:** Low cost, can be performed early in the lifecycle, catches defects before implementation
- **Limitations:** Subjective element in reviewer judgment, cannot verify dynamic behavior, effectiveness depends on reviewer expertise

## Analysis

### Definition

Verification through mathematical, statistical, or simulation-based evaluation. Analysis uses models, calculations, or analytical techniques to verify that a requirement is satisfied.

### Applicable Activities

- **Mathematical modeling:** Calculating throughput, capacity, or resource utilization
- **Statistical analysis:** Evaluating reliability, availability, or failure rate predictions
- **Simulation:** Running models to predict system behavior under specified conditions
- **Algorithmic analysis:** Verifying computational complexity, correctness proofs
- **Trade-off analysis:** Evaluating design alternatives against performance requirements

### When to Use

- Performance requirements where testing every condition is impractical
- Reliability and availability requirements (MTBF, MTTR calculations)
- Scalability requirements that cannot be fully tested in a lab environment
- Safety-critical requirements requiring formal proof
- Requirements involving probabilistic or statistical properties

### Strengths and Limitations

- **Strengths:** Can evaluate conditions that are difficult or expensive to test physically, provides theoretical confidence, can be performed before the system is built
- **Limitations:** Model fidelity may not match real-world behavior, requires domain expertise, assumptions must be validated

## Demonstration

### Definition

Verification by showing that the system operates correctly under specific conditions. Demonstration involves exercising the system in a representative manner, typically in front of stakeholders, without rigorous pass/fail criteria applied to measured data.

### Applicable Activities

- **Operational demonstrations:** Showing system functionality to stakeholders
- **Usability walkthroughs:** Demonstrating user workflows and interactions
- **Integration demonstrations:** Showing that subsystems work together
- **Scenario execution:** Walking through operational scenarios to show system behavior

### When to Use

- Usability requirements where subjective stakeholder judgment is needed
- Operational workflow requirements that need stakeholder validation
- Requirements about user experience or system look-and-feel
- Integration requirements where end-to-end operation must be shown
- Requirements where stakeholder confidence is the primary verification goal

### Strengths and Limitations

- **Strengths:** Directly involves stakeholders, shows real system behavior, builds stakeholder confidence, validates user-facing requirements
- **Limitations:** Less rigorous than testing, may not cover edge cases, observer bias, not repeatable in the same way as automated tests

## Test

### Definition

Verification through execution of the system or component with specific inputs and comparison of actual outputs or behaviors to expected results. Testing applies controlled stimuli and measures the response against defined acceptance criteria.

### Applicable Activities

- **Unit testing:** Verifying individual software components
- **Integration testing:** Verifying interactions between components
- **System testing:** Verifying the complete system against system requirements
- **Acceptance testing:** Verifying the system meets stakeholder expectations
- **Performance testing:** Measuring response times, throughput, resource usage
- **Security testing:** Penetration testing, vulnerability scanning, access control verification
- **Regression testing:** Verifying that changes do not break existing functionality

### When to Use

- Functional requirements with clear input/output specifications
- Performance requirements with measurable thresholds
- Security requirements with testable attack vectors
- Interface requirements with defined protocols and data formats
- Any requirement with objective, measurable acceptance criteria

### Strengths and Limitations

- **Strengths:** Objective and repeatable, can be automated, provides concrete evidence, directly exercises the system
- **Limitations:** Cannot prove absence of defects, coverage limitations, may require expensive test environments, some conditions are difficult to reproduce

## Applicability Matrix

### Primary V&V Method by Requirement Type

| Requirement Type | Primary Method | Secondary Method | Rationale |
|------------------|---------------|------------------|-----------|
| Functional | Test | Demonstration | Functional behavior is best verified through execution with defined inputs/outputs |
| Performance | Test | Analysis | Measurable metrics require execution; analysis supplements for extreme conditions |
| Security | Test | Inspection | Security requires active testing (penetration, vulnerability) plus code/design review |
| Usability | Demonstration | Test | User experience requires stakeholder observation; usability metrics can be tested |
| Interface | Test | Inspection | Interface compliance is verified through integration testing plus specification review |
| Reliability | Analysis | Test | Reliability metrics (MTBF) require statistical analysis; operational testing validates |
| Scalability | Analysis | Test | Scale-up behavior is modeled analytically; load testing validates within available capacity |
| Documentation | Inspection | -- | Document deliverables are verified through review only |
| Compliance/Regulatory | Inspection | Analysis | Regulatory compliance is verified through document review and compliance analysis |
| Data integrity | Test | Inspection | Data correctness is tested through execution; schemas verified through inspection |
| Maintainability | Inspection | Analysis | Code quality and modularity are reviewed; complexity metrics are analyzed |
| Portability | Demonstration | Test | Platform independence is demonstrated; specific platform tests validate |

### Decision Tree for V&V Method Selection

```
Is the requirement about a document or artifact?
├── YES → INSPECTION
└── NO
    ├── Does it require system execution to verify?
    │   ├── NO
    │   │   ├── Can it be verified through calculation or modeling?
    │   │   │   ├── YES → ANALYSIS
    │   │   │   └── NO → INSPECTION
    │   │   │
    │   └── YES
    │       ├── Are there objective, measurable acceptance criteria?
    │       │   ├── YES → TEST
    │       │   └── NO
    │       │       ├── Does it require stakeholder judgment?
    │       │       │   ├── YES → DEMONSTRATION
    │       │       │   └── NO → TEST (define measurable criteria first)
```

## When to Combine Methods

Multiple V&V methods should be combined when:

1. **High-risk requirements:** Safety-critical or mission-critical requirements should use at least two independent methods (e.g., Analysis + Test)
2. **Complex requirements:** Requirements spanning multiple quality attributes may need different methods for different aspects
3. **Insufficient coverage:** When a single method cannot cover all conditions specified in the requirement
4. **Regulatory mandates:** When regulations require specific combinations of verification evidence
5. **Confidence building:** When stakeholder confidence requires both technical proof (Test/Analysis) and operational showing (Demonstration)

### Combination Patterns

| Pattern | Methods | Use Case |
|---------|---------|----------|
| Verify and Validate | Test + Demonstration | Functional requirements needing both technical proof and stakeholder acceptance |
| Depth and Breadth | Test + Analysis | Performance requirements: test representative cases, analyze full range |
| Static and Dynamic | Inspection + Test | Security requirements: review code for vulnerabilities, then test for exploits |
| Model and Measure | Analysis + Test | Reliability requirements: predict analytically, validate through operational testing |

## V&V Method Assignment Rules

### Timing

- V&V methods MUST be assigned before the requirements baseline is established
- V&V method assignment is a prerequisite for requirement approval
- Unverifiable requirements (no assigned method) cannot be baselined

### Documentation

- Each requirement in the SyRS/SRS must specify its V&V method(s) in a dedicated verification column or section
- The RTM (Requirements Traceability Matrix) must include V&V method assignments
- Verification procedures must be developed to implement the assigned methods

### Completeness Check

- Every baselined requirement must have at least one assigned V&V method
- The V&V method must be feasible within project constraints
- Resources for executing the V&V method must be identified
- A requirement with V&V method "TBD" is considered incomplete

### Audit Criteria

When auditing V&V method assignments, verify:

- [ ] Every requirement has at least one V&V method assigned
- [ ] The assigned method is appropriate for the requirement type (see applicability matrix)
- [ ] The method is feasible within project constraints
- [ ] High-risk requirements have multiple V&V methods assigned
- [ ] No requirements have "TBD" or missing V&V method assignments at baseline
- [ ] Verification procedures exist or are planned for each assigned method

---

*This knowledge fragment supports ISO 29148 compliance auditing within the BMM enterprise audit framework.*
