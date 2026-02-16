---
title: "ISO 29148 Primer"
description: "ISO/IEC/IEEE 29148:2018 requirements engineering for developers"
---

ISO/IEC/IEEE 29148:2018 is the international standard for requirements engineering. This primer explains its key concepts, specification types, and quality criteria in practical terms for developers and product teams who use ASE.

## What is ISO 29148

ISO/IEC/IEEE 29148:2018 (Systems and software engineering -- Life cycle processes -- Requirements engineering) defines how to write, organize, and manage requirements for systems and software. It provides templates for three specification documents, quality criteria for individual requirements, verification methods, and traceability rules.

The standard matters because poor requirements are the most expensive defect category in software development. A requirement that is ambiguous, untraceable, or unverifiable will propagate errors downstream into architecture, implementation, and testing. ISO 29148 provides a framework to catch these problems early.

## Key Clauses

The standard is organized into nine clauses. Clauses 1-4 cover scope, references, terms, and abbreviations. The substantive content lives in Clauses 5-9.

### Informative Clauses (5-6)

Clauses 5 and 6 establish concepts and processes. They are informative (guidance) rather than normative (mandatory).

| Clause | Title | Content |
| --- | --- | --- |
| 5 | Concepts | Foundational concepts: role of requirements in the lifecycle, characteristics of good requirements, relationship between requirements and design |
| 6 | Requirements Engineering Process | Process definitions: stakeholder needs elicitation (6.1), requirements analysis (6.2), requirements management (6.3), requirements construction rules (6.4) |

### Normative Clauses (7-9)

Clauses 7, 8, and 9 define the three specification document types. These are the clauses ASE enforces.

| Clause | Specification | Focus |
| --- | --- | --- |
| 7 | Stakeholder Requirements Specification (StRS) | Why: Business needs, user needs, operational context, project constraints |
| 8 | System Requirements Specification (SyRS) | What: System functions, interfaces, performance, security, operational modes |
| 9 | Software Requirements Specification (SRS) | How: Software behavior, data structures, external interfaces, quality attributes |

## Three Specification Types

ISO 29148 defines three distinct documents, each at a different abstraction level. Together they form a requirements hierarchy from business intent to software behavior.

| Spec | Clause | Focus | Audience | ASE Workflow |
| --- | --- | --- | --- | --- |
| StRS | 7 | Why: Business needs, user needs, constraints | Business analysts, product managers, stakeholders | CS (Create StRS) |
| SyRS | 8 | What: System functions, interfaces, performance | Systems engineers, architects | SY (Create SyRS) |
| SRS | 9 | How: Software behavior, data, interfaces | Software engineers, developers | EP (Enriches PRD) |

### How They Relate

Each level refines and decomposes requirements from the level above. The StRS captures stakeholder intent. The SyRS translates that intent into system-level technical requirements. The SRS (which maps to the BMAD PRD) specifies software-level behavior derived from system requirements.

```mermaid
graph TD
    A[Stakeholder Needs] --> B[StRS - Clause 7]
    B --> C[SyRS - Clause 8]
    C --> D[SRS/PRD - Clause 9]
    D --> E[Epics and Stories]
    E --> F[Test Cases]
```

:::note[SRS and PRD Mapping]
In the BMAD ecosystem, the SRS maps to the PRD (Product Requirements Document). The EP (Enrich PRD) workflow adds ISO 29148 Clause 9 sections to an existing BMAD PRD rather than creating a separate SRS document.
:::

## Nine Quality Criteria

ISO 29148 defines nine quality criteria that every individual requirement must satisfy. ASE evaluates requirements against all nine during compliance checks.

| # | Criterion | Key Question |
| --- | --- | --- |
| 1 | Necessary | If removed, would a stakeholder need go unmet? |
| 2 | Implementation-free | Could an architect choose from 3+ implementation approaches? |
| 3 | Unambiguous | Would 5 different engineers interpret this the same way? |
| 4 | Consistent | Does this requirement peacefully coexist with all others? |
| 5 | Complete | Could a developer implement this without asking questions? |
| 6 | Singular | Can a single pass/fail verdict be assigned? |
| 7 | Feasible | Can the team build this within project constraints? |
| 8 | Traceable | Can this be followed from origin to implementation to test? |
| 9 | Verifiable | Can a test or verification procedure prove this is satisfied? |

A requirement that fails any criterion needs attention. Requirements scoring below 5/9 typically need a complete rewrite, while those at 7-8/9 may be acceptable for draft baselines with noted exceptions.

## Verification and Validation Methods

ISO 29148 requires that every requirement have an identified verification method. The standard defines four methods, commonly abbreviated as IADT.

| Method | Abbreviation | When to Use |
| --- | --- | --- |
| Inspection | I | Reviewing documents, code, or artifacts for conformance. Best for static properties. |
| Analysis | A | Using models, calculations, or simulations. Best for performance and mathematical properties. |
| Demonstration | D | Operating the system under defined conditions. Best for user-visible behavior. |
| Test | T | Executing the system with instrumented inputs and measured outputs. Best for functional correctness. |

**Verification** confirms the system was "built right" (conforms to its specification). **Validation** confirms the "right system was built" (meets stakeholder intent). Both are required, but they operate at different levels: verification at SyRS/SRS, validation at StRS.

## Requirement ID Formats

ASE uses structured ID formats that encode the specification level and requirement category. These formats enable automated traceability linking across documents.

| ID Format | Level | Example |
| --- | --- | --- |
| `STK-BIZ-001` | Stakeholder (StRS) | Business objective requirement |
| `STK-USR-001` | Stakeholder (StRS) | User need requirement |
| `SYS-FUNC-001` | System (SyRS) | System functional requirement |
| `SYS-PERF-001` | System (SyRS) | System performance requirement |
| `FR-AUTH-001` | Software (SRS/PRD) | Functional requirement for authentication |
| `NFR-PERF-001` | Software (SRS/PRD) | Non-functional performance requirement |

The prefix encodes the specification level (STK, SYS, FR, NFR), the middle segment encodes the category (BIZ, USR, FUNC, PERF, AUTH), and the numeric suffix provides uniqueness within that category.

## The Traceability Chain

Traceability is the ability to follow a requirement in both forward (downstream) and backward (upstream) directions through the entire lifecycle. ISO 29148 requires bidirectional traceability.

```mermaid
graph LR
    A[Stakeholder Need] --> B[StRS Requirement]
    B --> C[SyRS Requirement]
    C --> D[SRS/PRD Requirement]
    D --> E[Epic / Story]
    E --> F[Test Case]
```

**Forward traceability** answers: "Has this stakeholder need been implemented and tested?" **Backward traceability** answers: "Why does this implementation artifact exist?" Without both directions, you cannot detect gaps (needs without implementation) or gold-plating (implementation without justification).

The Requirements Traceability Matrix (RTM) is the primary artifact for capturing these links. ASE's RT workflow generates it automatically from your existing documents.

:::caution[Broken Chains Block Gates]
At each quality gate (QG-1, QG-2, QG-3), ASE checks traceability chain integrity. Any break in the chain from StRS to test cases constitutes a gate failure in strict mode.
:::

## Why This Matters for Developers

ISO 29148 compliance is not bureaucratic overhead. It directly reduces development cost and risk.

### Prevents Costly Downstream Failures

Requirements defects caught during specification cost 10-100x less to fix than the same defects caught during testing or production. ISO 29148's quality criteria catch ambiguity, incompleteness, and untestability before a single line of code is written.

### Ensures Requirements Are Testable

Every requirement must have an identified verification method (IADT). This means when you read a requirement, you already know how it will be tested. No more discovering at QA time that a requirement is subjective or unmeasurable.

### Provides an Audit Trail

Bidirectional traceability means every piece of code traces back to a stakeholder need, and every stakeholder need traces forward to a test. When stakeholders ask "why did we build this?" or "is this requirement covered?", the RTM provides an immediate, evidence-based answer.

:::tip[Start with EP]
If you already have a PRD, run the EP (Enrich PRD) workflow first. It adds ISO 29148 sections to your existing document without requiring you to create StRS or SyRS from scratch. This gives you immediate quality improvements with minimal disruption.
:::
