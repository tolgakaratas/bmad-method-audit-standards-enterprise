# Audit Standards Enterprise (ASE)

[![Version](https://img.shields.io/badge/version-1.0.0-blue)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![BMad Module](https://img.shields.io/badge/BMad-Module-purple)](https://github.com/bmad-code-org/BMAD-METHOD)

**Standards Auditor for compliance, security auditing, traceability, and multi-standard governance** — A standalone BMAD module that brings formal requirements engineering, quality gates, and compliance enforcement to your development workflow.

Single expert agent: **Tolga** (Standards Auditor and Compliance Architect). Twelve workflows covering: stakeholder requirements, system requirements, PRD enrichment and validation, traceability matrices, quality gates, change management, cross-document validation, ISO readiness assessment, compliance audit, and standards dashboard.

## Why ASE

- **ISO 29148 compliance** with full Clause 7/8/9 support for StRS, SyRS, and SRS
- **Zero-tolerance enforcement** — when a standard is active, every checklist item is mandatory
- **Bidirectional traceability** from stakeholder needs through system requirements to tests
- **Quality gates** (QG-1, QG-2, QG-3) that prevent costly downstream failures
- **Multi-standard roadmap** — ISO 29148 today, OWASP, ISO 27001, SOC 2, CMMI, and 20+ standards planned

## How BMad Works

BMad turns complex work into repeatable workflows. Each workflow breaks into small steps with clear instructions. A shared knowledge base (standards and patterns) keeps outputs consistent. Structured steps + shared standards = reliable, auditable results.

## How ASE Fits In

ASE plugs into BMad as a compliance specialist. Same step-by-step workflow engine and shared standards, focused exclusively on requirements quality, traceability, and standards compliance. Yields: formal requirement specifications, traceability matrices, quality gate reports, and compliance dashboards aligned with the rest of the BMad process.

## Architecture

```
User -> Tolga (Auditor Agent) -> Workflow Entry -> Step Files -> Knowledge Fragments -> Templates
                                                                                         |
                                                                    Outputs: StRS, SyRS, RTM, Reports
                                                                                         |
                                                                              Validation (Checklist)
```

- **Agent** = expert persona (Standards Auditor)
- **Workflow** = a guided sequence of step files
- **Step file** = one focused instruction set with frontmatter state tracking
- **Knowledge base** = 18 reusable fragments loaded only when needed (JIT)
- **Modes** = steps-c/ (Create), steps-e/ (Enhance), steps-v/ (Validate)

## Install

```bash
npx bmad-method install
# Select: Audit Standards Enterprise
```

ASE is automatically added to party mode after installation.

## Quickstart

1. Install ASE
2. Load the agent: type `audit` or select Tolga from party mode
3. Run your first workflow:
   - `EP` — Enrich your existing PRD with ISO 29148 sections
   - `IR` — Run an ISO readiness assessment on your project
   - `CS` — Create a Stakeholder Requirements Specification

## Workflows

| Trigger | Phase | Purpose |
|---------|-------|---------|
| **CS** | Planning | Create StRS — ISO 29148 Clause 7 Stakeholder Requirements |
| **EP** | Planning | Enrich PRD — Add ISO 29148 Clause 9 sections to existing PRD |
| **VP** | Planning | Validate PRD ISO — Score PRD against ISO 29148 (0-100) |
| **SY** | Solutioning | Create SyRS — ISO 29148 Clause 8 System Requirements |
| **EE** | Solutioning | Enrich Epics — Add requirement traceability to epics |
| **RT** | Solutioning | RTM — Generate Requirements Traceability Matrix |
| **QG** | Solutioning | Quality Gate — Phase-transition gate check (QG-1/2/3) |
| **CV** | Solutioning | Cross-Doc Validation — Cross-document consistency check |
| **CM** | Implementation | Change Management — Formal change control for baselines |
| **IR** | Implementation | ISO Readiness — Comprehensive readiness assessment (0-100) |
| **CA** | Anytime | Compliance Audit — Multi-standard compliance assessment |
| **SD** | Anytime | Standards Dashboard — Compliance status across all standards |

## Configuration

ASE variables defined in `src/module.yaml`, prompted during install:

| Variable | Purpose | Default |
|----------|---------|---------|
| `audit_artifacts` | Output folder for audit artifacts | `{output_folder}/audit-artifacts` |
| `audit_active_standards` | Which standards to enforce | `iso-29148` |
| `audit_enforcement_level` | Strict (zero tolerance) or advisory (waivers allowed) | `strict` |

## Knowledge Base

- **Index**: `src/auditor/audit-index.csv`
- **Fragments**: `src/auditor/knowledge/` (18 fragments)

| Category | Fragments |
|----------|-----------|
| Core Auditing | auditor-principles, checklist-enforcement, standards-harmonization, future-standards-guide |
| ISO 29148 | iso-29148-overview, requirement-quality-criteria, vv-methods, strs-clause-7-guide, syrs-clause-8-guide, srs-clause-9-guide |
| Traceability & Governance | traceability-principles, requirement-attributes, quality-gate-framework, change-control-principles |
| Quality & Consistency | cross-document-consistency, requirement-patterns, iso-terminology, document-versioning |

## TEA Integration

When both ASE and [TEA](https://github.com/bmad-code-org/bmad-method-test-architecture-enterprise) are installed, TEA workflows automatically detect formal FR/NFR IDs and extend traceability:

- **TR (Trace)**: FR ID column in traceability matrix + FR coverage metric
- **TD (Test Design)**: FR ID column in test coverage plan
- **NR (NFR Assessment)**: NFR ID mapping in assessment reports

## Module Structure

```
src/
├── module.yaml
├── module-help.csv
├── agents/
│   └── audit.agent.yaml
├── workflows/
│   └── auditor/
│       ├── create-strs/          # 15 files (8 create + 2 enhance + 1 validate)
│       ├── create-syrs/          # 16 files (9 create + 2 enhance + 1 validate)
│       ├── enrich-prd/           # 7 files (4 steps + checklist)
│       ├── validate-prd-iso/     # 3 files (single-pass analytical)
│       ├── enrich-epics/         # 7 files (4 steps + checklist)
│       ├── rtm/                  # 4 files (workflow + checklist + template)
│       ├── quality-gate/         # 2 files (single-pass analytical)
│       ├── change-management/    # 4 files (workflow + checklist + template)
│       ├── cross-document-validation/  # 2 files
│       ├── iso-readiness/        # 3 files (single-pass + report template)
│       ├── compliance-audit/     # 2 files (single-pass analytical)
│       └── standards-dashboard/  # 3 files (single-pass + dashboard template)
├── auditor/
│   ├── audit-index.csv
│   └── knowledge/                # 18 .md fragments
└── teams/
    └── default-party.csv
```

## Standards Roadmap

| Version | Standards |
|---------|-----------|
| **v1.0** (current) | ISO/IEC/IEEE 29148:2018 |
| v1.1 | OWASP Top 10, OWASP ASVS 5.0, CWE/SANS Top 25 |
| v1.2 | ISO 27001, ISO 27002, SOC 2 Type I/II |
| v1.3 | NIST CSF 2.0, NIST SP 800-53, GDPR, CCPA |
| v1.4 | CMMI v3.0, ISO 9001, HIPAA |
| v1.5 | ISO 12207, ISO 15288, PCI DSS, WCAG 2.2 |
| v2.0 | DO-178C, IEC 62304, NIST AI RMF, ISO 42001 |

## License

MIT License — see [LICENSE](LICENSE).
