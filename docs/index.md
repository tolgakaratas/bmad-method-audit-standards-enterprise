---
title: Audit Standards Enterprise (ASE)
description: Standards compliance, quality governance, and multi-standard auditing for BMad Method
template: splash
hero:
  title: Audit Standards Enterprise (ASE)
  tagline: Standards compliance, quality governance, and multi-standard auditing for BMad Method
  actions:
    - text: Get Started
      link: ./tutorials/quickstart.md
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

- **First Time?** Start with the [Quickstart](./tutorials/quickstart.md) to install ASE and run your first workflow (10 minutes)
- **ISO 29148 Deep Dive**: Follow the [First ISO Audit](./tutorials/first-iso-audit.md) tutorial for a complete compliance walkthrough
- **Full Overview**: Read the [ASE Overview](./explanation/ase-overview.md) to understand all twelve workflows
- **Enterprise**: Jump to [ISO Readiness](./how-to/workflows/run-iso-readiness.md) for a comprehensive readiness assessment

## Core Workflows

| Workflow | Trigger | Phase | Purpose |
| --- | --- | --- | --- |
| [Create StRS](./how-to/workflows/create-strs.md) | CS | Planning | ISO 29148 Clause 7 Stakeholder Requirements |
| [Enrich PRD](./how-to/workflows/enrich-prd.md) | EP | Planning | Add ISO 29148 Clause 9 sections to existing PRD |
| [Validate PRD ISO](./how-to/workflows/validate-prd-iso.md) | VP | Planning | Score PRD against ISO 29148 (0-100) |
| [Create SyRS](./how-to/workflows/create-syrs.md) | SY | Solutioning | ISO 29148 Clause 8 System Requirements |
| [Enrich Epics](./how-to/workflows/enrich-epics.md) | EE | Solutioning | Add requirement traceability to epics |
| [RTM](./how-to/workflows/run-rtm.md) | RT | Solutioning | Requirements Traceability Matrix |
| [Quality Gate](./how-to/workflows/run-quality-gate.md) | QG | Solutioning | Phase-transition gate check (QG-1/2/3) |
| [Cross-Doc Validation](./how-to/workflows/run-cross-doc-validation.md) | CV | Solutioning | Cross-document consistency check |
| [Change Management](./how-to/workflows/run-change-management.md) | CM | Implementation | Formal change control for baselines |
| [ISO Readiness](./how-to/workflows/run-iso-readiness.md) | IR | Implementation | Comprehensive readiness assessment (0-100) |
| [Compliance Audit](./how-to/workflows/run-compliance-audit.md) | CA | Anytime | Multi-standard compliance assessment |
| [Standards Dashboard](./how-to/workflows/run-standards-dashboard.md) | SD | Anytime | Compliance status across all standards |

## Documentation Structure

- **[Tutorials](./tutorials/quickstart.md)**: Learn ASE step-by-step
- **[How-To Guides](./how-to/workflows/create-strs.md)**: Task-focused workflow instructions
- **[Explanation](./explanation/ase-overview.md)**: Understand concepts and architecture
- **[Reference](./reference/commands.md)**: Commands, configuration, knowledge base
- **[Glossary](./glossary/index.md)**: Terminology and definitions

## Support

- **Issues**: [GitHub Issues](https://github.com/bmad-code-org/bmad-method-audit-standards-enterprise/issues)
