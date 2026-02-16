# Future Standards Guide

Step-by-step guide for adding new compliance standards to the Audit Standards Enterprise module. Follow all eight steps in order. Each step includes the rationale, instructions, and a template for the required artifact.

---

## Prerequisites

Before adding a new standard, confirm the following:

- [ ] The standard's full text or an authoritative summary is available for reference.
- [ ] The standard has been approved for inclusion by the project governance process.
- [ ] A unique standard code has been assigned (e.g., `iso-27001`, `owasp-asvs`, `soc2`, `nist-csf`, `cmmi-dev`).
- [ ] The scope of applicability has been defined (which project types, which artifacts).

---

## Step 1: Create Knowledge Fragments

**Location:** `src/auditor/knowledge/`

Create three knowledge fragment files for the new standard. These fragments are loaded by the audit agent to understand the standard's requirements.

### Fragment 1: Standard Overview

**Filename:** `<standard-code>-overview.md`

**Template:**

```markdown
# <Standard Full Name> Overview

## Standard Identification

| Field | Value |
|-------|-------|
| **Full Title** | <e.g., ISO/IEC 27001:2022 Information Security Management Systems> |
| **Code** | <e.g., iso-27001> |
| **Version** | <e.g., 2022> |
| **Publisher** | <e.g., ISO/IEC> |
| **Domain** | <e.g., Information Security> |
| **Applicability** | <when this standard applies to a project> |

## Structure Summary

<Brief description of how the standard is organized: clauses, sections, annexes, etc.>

### Key Clauses/Sections

| Clause | Title | Description | Normative? |
|--------|-------|-------------|------------|
| <num> | <title> | <one-line description> | Yes/No |
| ... | ... | ... | ... |

## Relationship to Other Standards

<How this standard relates to other standards in the module. Reference
standards-harmonization.md for cross-standard mapping.>

## Applicability to BMAD Artifacts

| BMAD Artifact | Applicable Clauses | Assessment Type |
|--------------|-------------------|-----------------|
| <e.g., PRD> | <clause numbers> | <e.g., checklist, review, audit> |
| <e.g., Architecture> | <clause numbers> | <e.g., checklist, review, audit> |
| ... | ... | ... |

## Key Terminology

| Term | Definition (per this standard) |
|------|-------------------------------|
| <term> | <definition> |
| ... | ... |
```

### Fragment 2: Controls/Requirements Reference

**Filename:** `<standard-code>-controls.md`

**Template:**

```markdown
# <Standard Full Name> Controls Reference

## Controls Overview

Total controls/requirements: <count>
Control families/categories: <count>

## Control Families

### <Family/Category 1 Name>

| Control ID | Title | Normative Keyword | Description |
|-----------|-------|-------------------|-------------|
| <id> | <title> | SHALL/SHOULD/MAY | <brief description> |
| ... | ... | ... | ... |

### <Family/Category 2 Name>

| Control ID | Title | Normative Keyword | Description |
|-----------|-------|-------------------|-------------|
| <id> | <title> | SHALL/SHOULD/MAY | <brief description> |
| ... | ... | ... | ... |

<Repeat for all families/categories>
```

### Fragment 3: Audit Checklists

**Filename:** `<standard-code>-checklists.md`

**Template:**

```markdown
# <Standard Full Name> Audit Checklists

## Checklist Index

| Checklist ID | Scope | Items | Applicable Artifacts |
|-------------|-------|-------|---------------------|
| CKL-<code>-01 | <scope description> | <count> | <artifact types> |
| CKL-<code>-02 | <scope description> | <count> | <artifact types> |
| ... | ... | ... | ... |

---

## CKL-<code>-01: <Checklist Title>

### Scope
<What this checklist covers>

### Items

#### CHK-<code>-<clause>-001

| Field | Value |
|-------|-------|
| **Clause** | <standard> <clause>: <title> |
| **Control** | <plain language description> |
| **Keyword** | SHALL / SHOULD / MAY |
| **Evidence Required** | <what must be shown to pass> |
| **Status** | _to be filled during audit_ |
| **Severity** | CRITICAL / HIGH / MEDIUM / LOW |

#### CHK-<code>-<clause>-002

| Field | Value |
|-------|-------|
| **Clause** | <standard> <clause>: <title> |
| **Control** | <plain language description> |
| **Keyword** | SHALL / SHOULD / MAY |
| **Evidence Required** | <what must be shown to pass> |
| **Status** | _to be filled during audit_ |
| **Severity** | CRITICAL / HIGH / MEDIUM / LOW |

<Repeat for all checklist items>
```

---

## Step 2: Add Entries to audit-index.csv

**Location:** `src/auditor/audit-index.csv`

Add one row per knowledge fragment created in Step 1. The audit agent uses this index to discover and load relevant knowledge for each task.

### CSV Format

```
id,name,description,tags,fragment_file
```

### Template Rows

```csv
<code>-overview,<Standard Name> Overview,"<description of what the overview covers>","<code>,overview,standard,<domain>",knowledge/<code>-overview.md
<code>-controls,<Standard Name> Controls Reference,"<description of controls covered>","<code>,controls,reference,<domain>",knowledge/<code>-controls.md
<code>-checklists,<Standard Name> Audit Checklists,"<description of checklists>","<code>,checklist,audit,<domain>",knowledge/<code>-checklists.md
```

### Example (ISO 27001)

```csv
iso-27001-overview,ISO 27001 Overview,"Standard structure, clause summary (4-10), Annex A controls, ISMS scope, applicability guidance","iso-27001,overview,standard,security",knowledge/iso-27001-overview.md
iso-27001-controls,ISO 27001 Controls Reference,"Annex A controls (A.5-A.8), organizational/people/physical/technological categories, 93 controls","iso-27001,controls,reference,security",knowledge/iso-27001-controls.md
iso-27001-checklists,ISO 27001 Audit Checklists,"ISMS audit checklists, Annex A control verification, Statement of Applicability validation","iso-27001,checklist,audit,security",knowledge/iso-27001-checklists.md
```

---

## Step 3: Create Workflow(s)

**Location:** `src/workflows/auditor/<workflow-name>/workflow.yaml`

Create one or more workflow YAML files for the standard's audit activities. Follow the existing workflow pattern used by ISO 29148 workflows.

### Workflow YAML Template

```yaml
workflow:
  metadata:
    id: <standard-code>-<workflow-name>
    name: "<Display Name>"
    description: "<What this workflow does>"
    module: audit
    agent: audit
    mode: <Create Mode|Validate Mode>
    standard: <standard-code>
    version: "1.0"

  context:
    required_knowledge:
      - "<code>-overview"
      - "<code>-controls"
      - "<code>-checklists"
      - "auditor-principles"
      - "checklist-enforcement"
    required_config:
      - "audit_active_standards"
      - "audit_enforcement_level"
      - "audit_artifacts"
    input_artifacts:
      - name: "<artifact name>"
        path: "<expected path or prompt>"
        required: true|false

  steps:
    - id: step-1
      name: "<Step Name>"
      description: "<What this step does>"
      actions:
        - "<action description>"
        - "<action description>"
      output: "<what this step produces>"
      gate: "<condition to proceed to next step, if any>"

    - id: step-2
      name: "<Step Name>"
      description: "<What this step does>"
      actions:
        - "<action description>"
      output: "<what this step produces>"

    # Repeat for all steps

  outputs:
    primary:
      name: "<primary output artifact name>"
      path: "{audit_artifacts}/<filename>"
      format: markdown
    secondary:
      - name: "<additional output>"
        path: "{audit_artifacts}/<filename>"
        format: markdown

  completion:
    success_message: "<message on successful completion>"
    next_steps:
      - "<suggested follow-up action>"
      - "<suggested follow-up action>"
```

### Naming Conventions

- Workflow directory: `src/workflows/auditor/<workflow-name>/`
- Workflow file: `workflow.yaml`
- Workflow ID: `<standard-code>-<descriptive-name>` (e.g., `iso-27001-isms-audit`)
- Keep workflow names kebab-case, concise, and descriptive.

---

## Step 4: Add Workflow Entries to module-help.csv

**Location:** `src/module-help.csv`

Add one row per workflow created in Step 3.

### CSV Format

```
module,phase,name,code,sequence,workflow-file,command,required,agent,options,description,output-location,outputs
```

### Template Row

```csv
audit,<phase>,<Display Name>,<CODE>,<seq>,_bmad/audit/workflows/auditor/<workflow-name>/workflow.yaml,bmad_audit_<command>,false,audit,<Validate Mode|Create Mode>,<Short description>,audit_artifacts,<output description>
```

### Phase Values

| Phase | When to Use |
|-------|-------------|
| `2-planning` | Requirements-phase activities |
| `3-solutioning` | Architecture/design-phase activities |
| `4-implementation` | Build/deploy-phase activities |
| `anytime` | Activities applicable at any project phase |

### Example (ISO 27001)

```csv
audit,anytime,ISMS Audit,IA,30,_bmad/audit/workflows/auditor/isms-audit/workflow.yaml,bmad_audit_isms-audit,false,audit,Validate Mode,ISO 27001 ISMS compliance audit,audit_artifacts,isms audit report
audit,anytime,SoA Review,SA,40,_bmad/audit/workflows/auditor/soa-review/workflow.yaml,bmad_audit_soa-review,false,audit,Validate Mode,Statement of Applicability review,audit_artifacts,soa review report
```

---

## Step 5: Add Menu Triggers to audit.agent.yaml

**Location:** `src/agents/audit.agent.yaml`

Add menu entries in the `menu` section of the agent configuration. Each workflow needs a trigger so users can invoke it.

### Menu Entry Template

```yaml
    - trigger: <CODE> or fuzzy match on <workflow-name>
      workflow: "{project-root}/_bmad/audit/workflows/auditor/<workflow-name>/workflow.yaml"
      description: "[<CODE>] <Display Name>: <concise description of what the workflow does>"
```

### Placement Rules

- Group entries by standard under a YAML comment header.
- Universal audit workflows (compliance audit, dashboard) go under `# === Universal Audit Workflows ===`.
- Standard-specific workflows go under `# === <Standard Name> Workflows ===`.

### Example (ISO 27001)

```yaml
    # === ISO 27001 Workflows ===
    - trigger: IA or fuzzy match on isms-audit
      workflow: "{project-root}/_bmad/audit/workflows/auditor/isms-audit/workflow.yaml"
      description: "[IA] ISMS Audit: ISO 27001 Information Security Management System compliance audit"
    - trigger: SA or fuzzy match on soa-review
      workflow: "{project-root}/_bmad/audit/workflows/auditor/soa-review/workflow.yaml"
      description: "[SA] SoA Review: ISO 27001 Statement of Applicability completeness review"
```

### Trigger Code Assignment

- Use two-letter uppercase codes (e.g., CS, SY, RT, QG, CM, CV, EP, VP, EE, IR, CA, SD).
- Avoid conflicts with existing codes. Check the current menu entries before assigning.
- Choose codes that are mnemonic for the workflow (e.g., IA = ISMS Audit, SA = SoA Review).

---

## Step 6: Update module.yaml Standard Options

**Location:** `src/module.yaml`

Add the new standard to the `audit_active_standards` single-select options so users can activate it during module installation.

### Current Structure

```yaml
audit_active_standards:
  single-select:
    - value: "iso-29148"
      label: "ISO 29148 Only - Requirements Engineering (Recommended for start)"
    - value: "iso-29148,owasp"
      label: "ISO 29148 + OWASP - Requirements + Application Security"
    - value: "all-available"
      label: "All Available Standards - Maximum compliance coverage"
    - value: "custom"
      label: "Custom Selection - I'll configure manually"
```

### What to Add

1. Add a standalone option for the new standard (if it can be used independently).
2. Add combination options for common pairings.
3. The `all-available` option automatically includes the new standard (no change needed for that entry).

### Template Entry

```yaml
    - value: "<new-code>"
      label: "<New Standard Name> Only - <domain> (<context note>)"
    - value: "iso-29148,<new-code>"
      label: "ISO 29148 + <New Standard> - Requirements + <domain>"
```

### Example (ISO 27001)

```yaml
    - value: "iso-27001"
      label: "ISO 27001 Only - Information Security Management"
    - value: "iso-29148,iso-27001"
      label: "ISO 29148 + ISO 27001 - Requirements + Information Security"
```

---

## Step 7: Update standards-harmonization.md

**Location:** `src/auditor/knowledge/standards-harmonization.md`

Update the harmonization document with cross-standard mappings for the new standard.

### Required Updates

1. **Section 2 (Active Standards table):** Change the new standard's status from "Planned" to "Active".
2. **Section 3 (Mapping Tables):** Add the new standard as a column in each applicable mapping table, or add new mapping tables if the standard covers domains not yet represented.
3. **Section 6 (Placeholder Structure):** Remove the standard from the "Standards Pending Integration" table.

### Mapping Methodology

For each control in the new standard:

1. Identify the control concern (e.g., "access control", "encryption").
2. Find the matching row in the existing mapping tables.
3. Add the new standard's clause/control reference in the appropriate column.
4. If no matching row exists, create a new row in the most relevant table.
5. If the control concern is entirely new, create a new mapping table section.
6. Identify the superset control for each mapping group. Update if the new standard is more stringent.

---

## Step 8: Update CHANGELOG.md

**Location:** `CHANGELOG.md` (project root)

Add an entry documenting the new standard addition.

### Changelog Entry Template

```markdown
## [<version>] - <YYYY-MM-DD>

### Added

- <Standard Full Name> compliance support
  - <Workflow 1 name> workflow (<trigger code>)
  - <Workflow 2 name> workflow (<trigger code>)
  - Knowledge base: overview, controls reference, audit checklists
  - Cross-standard harmonization mappings
  - <count> checklist items across <count> checklists
```

### Example (ISO 27001)

```markdown
## [1.1.0] - 2026-03-15

### Added

- ISO/IEC 27001:2022 compliance support
  - ISMS Audit workflow (IA) - full ISMS compliance assessment
  - SoA Review workflow (SA) - Statement of Applicability validation
  - Knowledge base: overview, 93 Annex A controls, 4 audit checklists
  - Cross-standard harmonization with NIST 800-53, SOC 2, NIST CSF
  - 147 checklist items across 4 checklists
```

---

## Quick Reference Checklist

Use this checklist when adding a new standard to verify all steps are complete.

| Step | Artifact | Location | Done |
|------|----------|----------|------|
| 1a | Standard overview fragment | `src/auditor/knowledge/<code>-overview.md` | [ ] |
| 1b | Controls reference fragment | `src/auditor/knowledge/<code>-controls.md` | [ ] |
| 1c | Audit checklists fragment | `src/auditor/knowledge/<code>-checklists.md` | [ ] |
| 2 | Audit index entries | `src/auditor/audit-index.csv` | [ ] |
| 3 | Workflow YAML file(s) | `src/workflows/auditor/<name>/workflow.yaml` | [ ] |
| 4 | Module help CSV entries | `src/module-help.csv` | [ ] |
| 5 | Agent menu triggers | `src/agents/audit.agent.yaml` | [ ] |
| 6 | Module standard options | `src/module.yaml` | [ ] |
| 7 | Harmonization mappings | `src/auditor/knowledge/standards-harmonization.md` | [ ] |
| 8 | Changelog entry | `CHANGELOG.md` | [ ] |

---

## Versioning Convention

- Adding a single new standard with full support: **minor version bump** (e.g., 1.0.0 -> 1.1.0).
- Adding partial support or knowledge-only (no workflows): **patch version bump** (e.g., 1.0.0 -> 1.0.1).
- Adding multiple standards in a single release: **minor version bump** with all standards listed.
- Breaking changes to existing standard support: **major version bump** (e.g., 1.x.x -> 2.0.0).
