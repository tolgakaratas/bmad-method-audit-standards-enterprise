---
title: Audit Standards Enterprise (ASE)
description: Standards compliance, quality governance, and multi-standard auditing for BMad Method
template: splash
hero:
  title: Audit Standards Enterprise (ASE)
  tagline: Standards compliance, quality governance, and multi-standard auditing for BMad Method
  actions:
    - text: Get Started
      link: https://bmad-code-org.github.io/bmad-method-audit-standards-enterprise/tutorials/quickstart/
      icon: right-arrow
      variant: primary
    - text: View on GitHub
      link: https://github.com/bmad-code-org/bmad-method-audit-standards-enterprise
      icon: external
---

## What is ASE?

ASE (Audit Standards Enterprise) is a BMAD module for standards compliance and quality governance. It provides twelve workflows covering stakeholder requirements, system requirements, PRD enrichment, traceability, quality gates, change management, and multi-standard auditing.

- **ISO 29148 Compliance**: Full Clause 7/8/9 support for StRS, SyRS, and SRS specifications.
- **Zero-Tolerance Enforcement**: When a standard is active, every checklist item is mandatory.
- **Bidirectional Traceability**: From stakeholder needs through system requirements to tests.
- **Quality Gates**: QG-1, QG-2, QG-3 phase-transition checks that prevent downstream failures.

## Quick Install

```bash
npx bmad-method install
# Select: Audit Standards Enterprise
```

Then trigger workflows via chat:

```
audit       # Load Tolga (Standards Auditor)
EP          # Enrich PRD with ISO 29148 sections
CS          # Create Stakeholder Requirements Specification
```

## Getting Started

Pick a path:

- **First Time?** Start with the [Quickstart](/tutorials/quickstart) to install ASE and run your first workflow (10 minutes)
- **ISO 29148 Deep Dive**: Follow the [First ISO Audit](/tutorials/first-iso-audit) tutorial for a complete compliance walkthrough
- **Full Overview**: Read the [ASE Overview](/explanation/ase-overview) to understand all twelve workflows
- **Enterprise**: Jump to [ISO Readiness](/how-to/workflows/run-iso-readiness) for a comprehensive readiness assessment

## Core Workflows

| Workflow | Trigger | Phase | Purpose |
| --- | --- | --- | --- |
| [Create StRS](/how-to/workflows/create-strs) | CS | Planning | ISO 29148 Clause 7 Stakeholder Requirements |
| [Enrich PRD](/how-to/workflows/enrich-prd) | EP | Planning | Add ISO 29148 Clause 9 sections to existing PRD |
| [Validate PRD ISO](/how-to/workflows/validate-prd-iso) | VP | Planning | Score PRD against ISO 29148 (0-100) |
| [Create SyRS](/how-to/workflows/create-syrs) | SY | Solutioning | ISO 29148 Clause 8 System Requirements |
| [Enrich Epics](/how-to/workflows/enrich-epics) | EE | Solutioning | Add requirement traceability to epics |
| [RTM](/how-to/workflows/run-rtm) | RT | Solutioning | Requirements Traceability Matrix |
| [Quality Gate](/how-to/workflows/run-quality-gate) | QG | Solutioning | Phase-transition gate check (QG-1/2/3) |
| [Cross-Doc Validation](/how-to/workflows/run-cross-doc-validation) | CV | Solutioning | Cross-document consistency check |
| [Change Management](/how-to/workflows/run-change-management) | CM | Implementation | Formal change control for baselines |
| [ISO Readiness](/how-to/workflows/run-iso-readiness) | IR | Implementation | Comprehensive readiness assessment (0-100) |
| [Compliance Audit](/how-to/workflows/run-compliance-audit) | CA | Anytime | Multi-standard compliance assessment |
| [Standards Dashboard](/how-to/workflows/run-standards-dashboard) | SD | Anytime | Compliance status across all standards |

## Documentation Structure

- **[Tutorials](/tutorials/quickstart/)**: Learn ASE step-by-step
- **[How-To Guides](/how-to/workflows/create-strs)**: Task-focused workflow instructions
- **[Explanation](/explanation/ase-overview/)**: Understand concepts and architecture
- **[Reference](/reference/commands)**: Commands, configuration, knowledge base
- **[Glossary](/glossary)**: Terminology and definitions

## Support

- **Issues**: [GitHub Issues](https://github.com/bmad-code-org/bmad-method-audit-standards-enterprise/issues)
