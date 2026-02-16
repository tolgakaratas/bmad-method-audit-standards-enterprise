---
title: "Multi-Standard Roadmap"
description: "ASE's path from ISO 29148 to 25+ compliance standards"
---

ASE is designed from the ground up for multi-standard compliance. While v1.0 ships with ISO 29148 as the foundation standard, the architecture, knowledge base, and harmonization framework are built to support dozens of standards across security, privacy, quality, and sector-specific domains. This page explains the roadmap, the rationale behind the sequencing, and how new standards are integrated.

## Current State

ASE v1.0 provides full compliance support for ISO/IEC/IEEE 29148:2018 (Requirements Engineering). This includes 10 knowledge fragments covering all normative clauses, 12 workflows spanning creation, enhancement, and validation, mandatory checklists with evidence-based enforcement, and a complete traceability chain from stakeholder needs to test cases.

ISO 29148 was chosen as the foundation because requirements quality is the prerequisite for every other compliance domain. You cannot audit security controls, privacy requirements, or quality attributes if the underlying requirements are ambiguous, untraceable, or unverifiable.

## Version Roadmap

The roadmap follows a deliberate sequence, starting with the foundation (requirements quality), then layering application security, information security, cyber and privacy, process maturity, lifecycle standards, and finally safety-critical and AI governance.

| Version | Standards | Focus Area |
| --- | --- | --- |
| v1.0 (current) | ISO/IEC/IEEE 29148:2018 | Requirements engineering |
| v1.1 | OWASP Top 10, OWASP ASVS 5.0, CWE/SANS Top 25 | Application security |
| v1.2 | ISO 27001, ISO 27002, SOC 2, OWASP SAMM | Information security |
| v1.3 | NIST CSF 2.0, NIST 800-53, GDPR, CCPA | Cyber and privacy |
| v1.4 | CMMI v3.0, ISO 9001, HIPAA | Quality and healthcare |
| v1.5 | ISO 12207, ISO 15288, PCI DSS, WCAG 2.2, Section 508 | Lifecycle and accessibility |
| v1.6 | FedRAMP, IEC 62443 | Government and industrial |
| v2.0 | DO-178C, IEC 62304, NIST AI RMF, ISO 42001 | Safety-critical and AI |

### Version Details

**v1.1 -- Application Security**: OWASP Top 10 and ASVS provide immediate, practical security auditing that most development teams can adopt. CWE/SANS Top 25 adds vulnerability pattern awareness. These standards have high overlap with each other and map well to ISO 29148 NFRs.

**v1.2 -- Information Security**: ISO 27001/27002 and SOC 2 are the most commonly requested enterprise compliance standards. OWASP SAMM adds a software security maturity model. These standards have extensive cross-mapping opportunities.

**v1.3 -- Cyber and Privacy**: NIST CSF 2.0 and NIST 800-53 provide the US federal cybersecurity framework. GDPR and CCPA add privacy regulations. These build directly on the security foundation from v1.2.

**v1.4 -- Quality and Healthcare**: CMMI v3.0 and ISO 9001 address organizational process maturity. HIPAA adds healthcare data protection. CMMI has significant overlap with ISO 29148's requirements management process.

**v1.5 -- Lifecycle and Accessibility**: ISO 12207 (software lifecycle) and ISO 15288 (system lifecycle) are companion standards to ISO 29148. PCI DSS covers payment card security. WCAG 2.2 and Section 508 address accessibility compliance.

**v1.6 -- Government and Industrial**: FedRAMP inherits NIST 800-53 controls (near-complete overlap with v1.3). IEC 62443 covers industrial automation and control systems security.

**v2.0 -- Safety-Critical and AI**: DO-178C (airborne software), IEC 62304 (medical device software), NIST AI RMF, and ISO 42001 (AI management systems) represent the most demanding compliance domains. These require the full foundation built by v1.0-v1.6.

## Standards Harmonization Approach

A naive approach to multi-standard compliance would audit each standard independently, resulting in massive duplication. ASE takes a different approach: common controls are mapped once and audited once.

### How Harmonization Works

Many standards address the same fundamental concerns (access control, encryption, incident response, change management) with different terminology. ASE's harmonization framework identifies these overlaps and designates a "superset" control for each group, which is the version that, when fully satisfied, automatically satisfies the overlapping controls in all other active standards.

```mermaid
graph TD
    A[Access Control Concern] --> B[ISO 27001 A.8.2]
    A --> C[SOC 2 CC6.3]
    A --> D[NIST CSF PR.AA-05]
    A --> E[NIST 800-53 AC-6]
    E -->|Superset| F[Single Audit]
    F --> G[Result mapped to all 4 standards]
```

### Example: Access Control

Access control appears in virtually every security and governance standard, each using different clause numbers.

| Concern | ISO 27001 | SOC 2 | NIST CSF | NIST 800-53 | PCI DSS |
| --- | --- | --- | --- | --- | --- |
| Least privilege | A.8.2 | CC6.3 | PR.AA-05 | AC-6 | Req 7 |
| Access review | A.5.18 | CC6.2 | PR.AA-06 | AC-2 | Req 8 |

NIST 800-53 AC family provides the most granular controls. By auditing against AC-6 and AC-2, ASE satisfies the access control requirements across ISO 27001, SOC 2, NIST CSF, and PCI DSS simultaneously.

### Conflict Resolution

When standards disagree on the same topic, ASE applies resolution rules in priority order: regulatory mandates take precedence over advisory standards, more stringent requirements win, domain-specific standards are authoritative within their domain, and all conflicts are documented with rationale.

## Adding a New Standard

The process for integrating a new standard into ASE follows eight documented steps. The `future-standards-guide` knowledge fragment provides detailed templates for each step.

| Step | Action | Artifact |
| --- | --- | --- |
| 1 | Create knowledge fragments | Overview, controls reference, and checklists in `src/auditor/knowledge/` |
| 2 | Register in knowledge index | New rows in `audit-index.csv` with tags for discovery |
| 3 | Create workflows | Workflow YAML and step files in `src/workflows/auditor/` |
| 4 | Register in module help | New rows in `module-help.csv` with trigger codes |
| 5 | Add agent menu triggers | Menu entries in `audit.agent.yaml` |
| 6 | Update standard options | New selection options in `module.yaml` |
| 7 | Update harmonization mappings | Cross-standard mapping tables in `standards-harmonization.md` |
| 8 | Update changelog | Version entry in `CHANGELOG.md` |

:::note[Versioning Convention]
Adding a single new standard with full support (knowledge + workflows + checklists) is a minor version bump (e.g., 1.0.0 to 1.1.0). Adding partial support or knowledge-only is a patch bump. Breaking changes to existing standard support require a major version bump.
:::

## Cross-Standard Synergies

Standards do not exist in isolation. Each new standard added to ASE creates synergies with existing standards.

### Security Reinforces Requirements

ISO 29148 NFRs (non-functional requirements) directly feed into security standards. When ASE captures NFR-SEC-001 ("The system shall encrypt data at rest using AES-256"), that requirement simultaneously satisfies ISO 29148 traceability and maps to ISO 27001 A.8.24, SOC 2 CC6.1, and NIST 800-53 SC-28.

### Requirements Quality Enables Auditing

Every compliance standard depends on clear, verifiable requirements. ISO 29148's quality criteria (unambiguous, traceable, verifiable) ensure that security controls, privacy requirements, and quality attributes are expressed in a form that can actually be audited. Without this foundation, auditing other standards produces subjective, inconsistent results.

### Traceability Connects Everything

ASE's traceability chain (StRS to SyRS to SRS to Epics to Tests) provides the backbone for all compliance evidence. When an auditor needs to prove that a security control is implemented and tested, the RTM provides the answer in a single lookup rather than requiring manual investigation across dozens of artifacts.

:::tip[Start with the Foundation]
The roadmap is deliberately sequenced. ISO 29148 first, because requirements quality is the foundation that makes every subsequent standard auditable. Teams that skip the requirements foundation typically find that their security and privacy audits produce inconsistent results because the underlying requirements are ambiguous or untraceable.
:::

## Scaling Without Linear Burden

A common concern with multi-standard compliance is that the audit burden grows linearly with each new standard. ASE's harmonization framework breaks this linear scaling by identifying shared controls across standards and auditing them once.

For example, when v1.2 adds ISO 27001, SOC 2, and OWASP SAMM, the access control, encryption, and change management controls overlap significantly across all three. Rather than tripling the audit effort, ASE identifies the superset controls and performs a single assessment mapped to all three standards. The net audit effort scales sub-linearly with the number of active standards.

## Why This Sequence

The layered roadmap reflects a fundamental insight: compliance standards are not independent checklists to be ticked off in isolation. They form an interconnected system where requirements quality enables security auditing, security controls inform privacy compliance, and traceability connects everything into a provable chain of evidence.

By starting with ISO 29148 and building outward, ASE ensures that each new standard is added to a solid foundation. The harmonization framework prevents the compliance burden from growing linearly with the number of active standards. And the JIT knowledge base keeps the agent focused on what matters for the current task, regardless of how many standards are installed.

## What This Means for Teams

Teams adopting ASE can start with ISO 29148 and add standards as their compliance needs grow. There is no requirement to adopt all standards at once. Each version in the roadmap is independently useful and builds on the previous versions without breaking changes.

For teams that already face multi-standard compliance requirements, the harmonization framework provides immediate relief by reducing duplicate auditing across overlapping standards. For teams just beginning their compliance journey, starting with requirements quality (ISO 29148) creates the foundation that makes all subsequent standards easier to adopt and audit.
