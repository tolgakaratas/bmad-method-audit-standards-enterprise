---
title: "Configuration"
description: "ASE configuration variables and settings"
---

# Configuration

ASE maintains its own configuration in `_bmad/audit/config.yaml` and reads shared settings from the parent BMM configuration. This reference covers all configurable variables, their defaults, and valid options.

## ASE Configuration Variables

These variables are set during installation and can be modified in `_bmad/audit/config.yaml`.

| Variable | Purpose | Default | Location |
|---|---|---|---|
| `audit_artifacts` | Output folder for audit artifacts | `{output_folder}/audit-artifacts` | `config.yaml` |
| `audit_active_standards` | Which standards to enforce | `iso-29148` | `config.yaml` |
| `audit_enforcement_level` | Strict or advisory enforcement | `strict` | `config.yaml` |

## audit_active_standards

Controls which standards ASE enforces during workflows and audits. Multiple standards can be combined.

| Value | Description |
|---|---|
| `iso-29148` | ISO 29148 only. Recommended starting point for most projects. |
| `iso-29148,owasp` | ISO 29148 combined with OWASP security standards. |
| `all-available` | Enables all standards currently installed in the ASE knowledge base. |
| `custom` | Custom selection defined by an explicit list of standard identifiers in the config file. |

### Changing Active Standards

Edit `_bmad/audit/config.yaml` and set the `audit_active_standards` value. Changes take effect the next time a workflow is triggered. No agent reload is required.

### Multi-Standard Behavior

When multiple standards are active, ASE applies cross-standard harmonization to deduplicate overlapping controls. Findings reference the most specific applicable standard.

## audit_enforcement_level

Determines how ASE handles checklist failures and non-conformities.

| Value | Behavior |
|---|---|
| `strict` | Zero tolerance. Every checklist item is mandatory with no exceptions. Recommended for production projects. |
| `advisory` | Reports all findings but allows proceeding with documented waivers. Each waiver requires a justification and approver. |

### Strict Mode

In strict mode, a failed checklist item blocks workflow completion. The workflow pauses at the finding and requires remediation before proceeding. Quality gate evaluations use strict pass/fail thresholds.

### Advisory Mode

In advisory mode, findings are reported but do not block workflow completion. A waiver document is generated for each non-conformity that is accepted. Waivers are tracked in the audit trail and appear in compliance reports.

## BMM Integration Settings

ASE reads these variables from the parent BMM configuration (`_bmad/bmm/config.yaml`). They are read-only from ASE's perspective.

| Variable | Purpose | Source |
|---|---|---|
| `planning_artifacts` | Directory containing PRD, StRS, and other planning documents | BMM config |
| `implementation_artifacts` | Directory containing architecture docs, epics, and implementation files | BMM config |
| `user_name` | Name used in audit report headers and agent personalization | BMM config |
| `communication_language` | Language for agent interaction and prompts | BMM config |
| `document_output_language` | Language for generated audit documents and reports | BMM config |

:::note[Read-Only Values]
BMM integration settings cannot be changed from ASE configuration. Modify them in `_bmad/bmm/config.yaml` and they will be inherited automatically by ASE workflows.
:::

### Artifact Resolution

ASE resolves input documents by checking `planning_artifacts` and `implementation_artifacts` paths from BMM config. Output documents are written to the `audit_artifacts` path from ASE config. If `audit_artifacts` uses the `{output_folder}` placeholder, it resolves against the BMM output folder.

## File Locations

All ASE module files reside under the `_bmad/audit/` directory.

| Path | Contents |
|---|---|
| `_bmad/audit/config.yaml` | ASE configuration file with the three configurable variables |
| `_bmad/audit/agents/audit.md` | Tolga agent definition with persona, knowledge bindings, and workflow routing |
| `_bmad/audit/workflows/auditor/` | Twelve workflow directories, each containing step files for the Tolga agent |
| `_bmad/audit/auditor/knowledge/` | Eighteen knowledge fragments organized by category |

### Directory Structure

```
_bmad/
├── bmm/                         # BMM configuration (read by ASE)
│   └── config.yaml
└── audit/                       # ASE module root
    ├── config.yaml              # ASE-specific settings
    ├── agents/
    │   └── audit.md             # Tolga agent definition
    ├── workflows/
    │   └── auditor/             # Workflow step files
    │       ├── create-strs/
    │       ├── enrich-prd/
    │       ├── validate-prd-iso/
    │       ├── create-syrs/
    │       ├── enrich-epics/
    │       ├── rtm/
    │       ├── quality-gate/
    │       ├── cross-doc-validation/
    │       ├── change-management/
    │       ├── iso-readiness/
    │       ├── compliance-audit/
    │       └── standards-dashboard/
    └── auditor/
        └── knowledge/           # 18 knowledge fragments
```

## Configuration Precedence

When the same setting could come from multiple sources, ASE applies this precedence order.

| Priority | Source | Scope |
|---|---|---|
| 1 (highest) | Inline workflow override | Single workflow execution |
| 2 | `_bmad/audit/config.yaml` | All ASE workflows |
| 3 | `_bmad/bmm/config.yaml` | Project-wide defaults inherited by ASE |

:::tip[Verifying Configuration]
Run the `SD` (Standards Dashboard) command to see the currently active configuration reflected in the dashboard header. It displays the active standards, enforcement level, and resolved artifact paths.
:::

## Example Configuration

A minimal `_bmad/audit/config.yaml`:

```yaml
audit_artifacts: "{output_folder}/audit-artifacts"
audit_active_standards: "iso-29148"
audit_enforcement_level: "strict"
```

A multi-standard configuration:

```yaml
audit_artifacts: "{output_folder}/audit-artifacts"
audit_active_standards: "iso-29148,owasp"
audit_enforcement_level: "advisory"
```
