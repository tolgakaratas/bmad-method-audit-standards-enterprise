---
title: "ID Formats"
description: "Requirement identification formats used across ASE specifications"
---

# ID Formats

ASE assigns structured identifiers to every requirement at each specification level. These IDs enable bidirectional traceability from stakeholder needs through system requirements to implementation artifacts and test cases.

## Format Summary

| Level | Pattern | Example | Used In |
|---|---|---|---|
| Stakeholder | `STK-{CATEGORY}-{NNN}` | `STK-BIZ-001` | StRS |
| System | `SYS-{CATEGORY}-{NNN}` | `SYS-FUNC-001` | SyRS |
| Functional | `FR-{AREA}-{NNN}` | `FR-AUTH-001` | PRD / SRS |
| Non-Functional | `NFR-{AREA}-{NNN}` | `NFR-PERF-001` | PRD / SRS |

All IDs use zero-padded three-digit sequence numbers starting at 001. The sequence resets per category or area within each specification document.

## Stakeholder Requirement IDs

Stakeholder requirements in the StRS use the `STK-{CATEGORY}-{NNN}` pattern. Categories classify the nature of the stakeholder need.

| Category | Code | Description |
|---|---|---|
| Business | `BIZ` | Revenue, market, or organizational objectives driving the project |
| User | `USR` | End-user needs, workflows, and experience expectations |
| Constraint | `CON` | External limitations such as regulatory, budgetary, or timeline constraints |
| Assumption | `ASM` | Conditions assumed true for planning purposes, subject to validation |

### Examples

| ID | Requirement |
|---|---|
| `STK-BIZ-001` | The platform shall increase customer retention by 15% within 12 months of launch. |
| `STK-USR-003` | Users shall complete the checkout process in fewer than 3 steps. |
| `STK-CON-002` | The system shall comply with GDPR data residency requirements for EU users. |

## System Requirement IDs

System requirements in the SyRS use the `SYS-{CATEGORY}-{NNN}` pattern. Categories map to ISO 29148 Clause 8 sections.

| Category | Code | Description |
|---|---|---|
| Functional | `FUNC` | System behaviors and capabilities |
| Performance | `PERF` | Response time, throughput, and capacity targets |
| Security | `SEC` | Authentication, authorization, and data protection controls |
| Usability | `USAB` | Accessibility, learnability, and user efficiency measures |
| Interface | `INTF` | External system, API, and hardware interface specifications |
| Modes/States | `MODE` | System operational modes, states, and transitions |
| Design Constraint | `DES` | Technical constraints on implementation (platform, language, protocol) |

### Examples

| ID | Requirement |
|---|---|
| `SYS-FUNC-001` | The system shall authenticate users via OAuth 2.0 with PKCE flow. |
| `SYS-PERF-002` | API responses shall return within 200ms at the 95th percentile under 1000 concurrent users. |
| `SYS-INTF-001` | The system shall expose a RESTful API conforming to OpenAPI 3.1 specification. |

## Functional Requirement IDs

Functional requirements in the PRD or SRS use the `FR-{AREA}-{NNN}` pattern. Areas are project-specific and describe the functional domain.

| Area | Code | Description |
|---|---|---|
| Authentication | `AUTH` | Login, registration, session management, and identity verification |
| Dashboard | `DASH` | Monitoring views, analytics displays, and status panels |
| Payment | `PAY` | Billing, transactions, refunds, and subscription management |
| Notification | `NOTIF` | Email, push, SMS, and in-app notification delivery |
| Search | `SRCH` | Full-text search, filtering, and result ranking |
| Reporting | `RPT` | Report generation, export, and scheduling |

**Project-specific areas**: Teams define additional area codes as needed. Each code must be 2-5 uppercase letters and unique within the project.

### Examples

| ID | Requirement |
|---|---|
| `FR-AUTH-001` | The system shall support multi-factor authentication using TOTP. |
| `FR-DASH-003` | The dashboard shall display real-time metrics with a maximum 5-second refresh interval. |
| `FR-PAY-002` | The system shall process refunds within 24 hours of approval. |

## Non-Functional Requirement IDs

Non-functional requirements use the `NFR-{AREA}-{NNN}` pattern. Areas correspond to quality attributes.

| Area | Code | Description |
|---|---|---|
| Performance | `PERF` | Latency, throughput, and resource utilization targets |
| Security | `SEC` | Encryption, access control, and vulnerability management |
| Usability | `USAB` | Accessibility compliance, error rates, and task completion metrics |
| Reliability | `REL` | Uptime, failover, recovery time, and data durability |
| Maintainability | `MAINT` | Code quality, deployment frequency, and technical debt thresholds |

### Examples

| ID | Requirement |
|---|---|
| `NFR-PERF-001` | Page load time shall not exceed 2 seconds on a 4G mobile connection. |
| `NFR-SEC-002` | All data at rest shall be encrypted using AES-256. |
| `NFR-REL-001` | The system shall maintain 99.9% uptime measured monthly. |

## Cross-Level Traceability Chain

Requirement IDs form a continuous traceability chain across all specification levels, from stakeholder needs down to test cases.

```
STK-BIZ-001 → SYS-FUNC-001 → FR-AUTH-001 → Epic-1/Story-1.1 → TC-AUTH-001
```

### Chain Rules

Each level links to the levels immediately above and below it. A single stakeholder requirement may trace to multiple system requirements. A single system requirement may trace to multiple functional requirements.

### Orphan Detection

The RTM workflow (`RT`) flags requirements that break the chain. Forward orphans lack downstream links (a requirement with no implementation). Backward orphans lack upstream links (an implementation with no traced requirement).

:::note[Chain Completeness]
A complete traceability chain means every stakeholder requirement can be traced forward to at least one test case, and every test case can be traced backward to at least one stakeholder requirement. The RTM workflow measures chain completeness as a percentage.
:::

## TEA Integration

When ASE is installed alongside the TEA (Test Engineering Automation) module, TEA workflows automatically detect ASE requirement IDs using regex patterns. This enables test-to-requirement linking without manual configuration.

### Detection Patterns

| Level | Regex Pattern |
|---|---|
| Functional | `FR-[A-Z]+-\d{3}` |
| Non-Functional | `NFR-[A-Z]+-\d{3}` |
| System | `SYS-(FUNC\|PERF\|SEC\|USAB)-\d{3}` |

### Integration Behavior

TEA scans test case descriptions and assertions for matching ID patterns. Detected IDs are added to the test-requirement traceability map automatically. When both ASE and TEA are active, the RTM includes test coverage data for each requirement.

:::tip[ID Consistency]
Always use the exact format specified here when writing requirements. Deviations such as lowercase letters, missing zero-padding, or non-standard category codes will prevent TEA auto-detection and RTM linking.
:::

## ID Lifecycle

Requirement IDs are permanent once assigned. When a requirement is retired, its ID is marked as `Retired` in the status field but never reassigned to a different requirement. This preserves audit trail integrity and historical traceability.

### Status Values

| Status | Meaning |
|---|---|
| Draft | Requirement is proposed but not yet reviewed |
| Approved | Requirement has passed review and is accepted for implementation |
| Implemented | Requirement has been implemented in code |
| Verified | Requirement has passed its assigned V&V method |
| Retired | Requirement is no longer active but retained for traceability history |
