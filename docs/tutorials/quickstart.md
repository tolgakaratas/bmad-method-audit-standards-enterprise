---
title: "Quickstart"
description: "Install ASE and run your first compliance workflow in 10 minutes"
---

# Quickstart: Your First Compliance Workflow in 10 Minutes

Most PRDs ship without formal requirement IDs, verification plans, or traceability. ASE fixes that by enriching your existing documents with ISO 29148 compliance sections, then scoring the result so you know exactly where you stand.

## What You'll Learn

- How to install the Audit Standards Enterprise module into an existing BMAD project
- How to load the Tolga agent and navigate the workflow menu
- How to enrich a PRD with ISO 29148 Clause 9 sections using the EP workflow
- How to validate the enriched PRD and get a compliance score using the VP workflow

:::note[Before You Start]
You need a working BMAD Method installation with at least one PRD already created. If you do not have a PRD yet, run the BMAD PM agent first to generate one. Node.js 18+ is required for the installer.
:::

:::tip[Quick Path]
Already familiar with BMAD? Here is the entire flow in four commands:

```bash
npx bmad-method install   # Select "Audit Standards Enterprise"
```

Then in your AI chat session:

```
audit                      # Load Tolga (Standards Auditor)
EP                         # Enrich PRD with ISO 29148 sections
VP                         # Validate PRD and get compliance score
```
:::

## Understanding ASE

ASE (Audit Standards Enterprise) is a BMAD module that adds formal standards compliance to your development workflow. It installs a single expert agent named **Tolga** -- a Standards Auditor with twelve specialized workflows covering everything from stakeholder requirements to compliance dashboards.

The module works by **post-processing enrichment**: it supplements your existing documents with ISO 29148 sections without overwriting original content. Your PRD stays intact; ASE adds the formal structures that standards auditors expect.

ASE installs to the `_bmad/audit/` directory alongside your existing BMAD configuration. It reads your project settings from `_bmad/bmm/config.yaml` and maintains its own configuration in `_bmad/audit/config.yaml`.

## Step 1: Install ASE

Run the BMAD installer from your project root:

```bash
npx bmad-method install
```

When the module selection menu appears, select **Audit Standards Enterprise**. The installer will prompt you for three configuration values:

| Setting | What It Controls | Default |
|---|---|---|
| `audit_artifacts` | Output folder for audit documents | `{output_folder}/audit-artifacts` |
| `audit_active_standards` | Which standards to enforce | `iso-29148` |
| `audit_enforcement_level` | Strict (zero tolerance) or advisory (waivers allowed) | `strict` |

Accept the defaults for this quickstart. You can change them later in `_bmad/audit/config.yaml`.

After installation completes, your project structure will include:

```
_bmad/
├── bmm/                    # Existing BMAD config
└── audit/                  # New ASE module
    ├── config.yaml
    ├── agents/
    │   └── audit.md        # Tolga agent definition
    ├── workflows/
    │   └── auditor/        # 12 workflow directories
    └── auditor/
        └── knowledge/      # 18 standards knowledge fragments
```

## Step 2: Load the Tolga Agent

In your AI chat session, type:

```
audit
```

Alternatively, if you are using party mode, select **Tolga** from the agent list. Either method loads the Standards Auditor agent with access to all twelve workflows.

Tolga will confirm activation and display the workflow menu. Each workflow has a two-letter trigger code:

| Trigger | Workflow | What It Does |
|---|---|---|
| EP | Enrich PRD | Adds ISO 29148 Clause 9 sections to your existing PRD |
| VP | Validate PRD ISO | Scores your PRD against ISO 29148 (0-100) |
| CS | Create StRS | Builds a Stakeholder Requirements Specification |
| SY | Create SyRS | Builds a System Requirements Specification |
| RT | RTM | Generates a Requirements Traceability Matrix |
| QG | Quality Gate | Runs a phase-transition gate check |

:::note[Workflow Triggers]
You only need to type the two-letter code (e.g., `EP`) to start a workflow. Tolga also accepts fuzzy matches like "enrich prd" or "enrich-prd".
:::

## Step 3: Enrich Your PRD (EP Workflow)

Type `EP` to start the Enrich PRD workflow. Tolga will run a four-step process:

### Step 3a: Preflight Check

Tolga loads your PRD from the configured `planning_artifacts` directory and performs a preflight analysis. He identifies what your PRD already has and what ISO 29148 Clause 9 requires. You will see a gap summary listing missing sections.

### Step 3b: Gap Analysis

Tolga performs a detailed gap analysis comparing your PRD structure against the ISO 29148 SRS template. He categorizes gaps as structural (missing sections) or content-level (sections present but incomplete).

### Step 3c: Enrichment

Tolga adds the missing ISO 29148 sections to your PRD. This is the core of the workflow. He will add:

- **Formal requirement IDs** in `FR-[AREA]-###` and `NFR-[AREA]-###` format for every functional and non-functional requirement
- **Interface requirements** section covering external, user, hardware, software, and communication interfaces
- **Design constraints** section consolidating constraints scattered across the PRD
- **Verification plan** assigning a V&V method (Test, Inspection, Analysis, or Demonstration) to every requirement
- **Traceability attributes** linking each requirement to its source

:::caution[Original Content Is Preserved]
The EP workflow never deletes or modifies your original PRD content. It only adds new sections alongside existing ones. If your PRD already has a section that maps to an ISO 29148 requirement, Tolga enhances it rather than replacing it.
:::

### Step 3d: Validation and Completion

Tolga runs a final validation pass against the enrichment checklist, confirms all mandatory sections are present, and saves the enriched PRD.

## Step 4: Validate Your PRD (VP Workflow)

With your PRD now enriched, type `VP` to run the Validate PRD ISO workflow. This is a single-pass analytical workflow that reads your PRD without modifying it and produces a scored compliance report.

### What the Validation Checks

Tolga evaluates your PRD across four dimensions:

| Dimension | Weight | What It Measures |
|---|---|---|
| Structural Compliance | 25% | Are all ISO 29148 Clause 9 sections present? |
| Requirement Quality | 35% | Do requirements meet the 9 quality criteria? |
| Traceability Coverage | 20% | Do requirements have formal IDs and source links? |
| V&V Coverage | 20% | Does every requirement have a verification method? |

### Understanding the Score

The VP workflow produces a composite compliance score from 0 to 100. After running EP first, you should expect a score in the 70-90 range depending on the quality of your original PRD content.

The validation report is saved to your `audit_artifacts` directory as `prd-iso-validation-{date}.md`. It includes:

- Per-section structural compliance scores
- Per-requirement quality scores against all 9 ISO 29148 quality criteria
- A traceability coverage percentage
- A V&V coverage percentage
- The top 5 critical findings with specific requirement IDs
- Recommended remediation priorities

:::tip[Improving Your Score]
If your score is below 70, Tolga will recommend running the EP workflow again to address specific gaps. Common issues include requirements that are ambiguous (multiple interpretations possible) or requirements that lack a verification method assignment.
:::

## What You've Accomplished

In roughly 10 minutes, you have:

- Installed the ASE module into your BMAD project
- Loaded the Tolga agent and navigated the workflow menu
- Enriched your PRD with formal requirement IDs, interface requirements, design constraints, and a verification plan
- Validated your PRD against ISO 29148 Clause 9 and received a quantified compliance score

Your project now has a compliance-ready PRD with formal ISO 29148 sections that did not exist before.

## Quick Reference

| Action | Command | Output |
|---|---|---|
| Install ASE | `npx bmad-method install` | `_bmad/audit/` directory |
| Load agent | `audit` | Tolga agent activated with 12 workflows |
| Enrich PRD | `EP` | PRD with ISO 29148 Clause 9 sections added |
| Validate PRD | `VP` | Compliance report with 0-100 score |
| View config | Open `_bmad/audit/config.yaml` | Current standards and enforcement settings |

## Common Questions

**Can I run VP without running EP first?**
Yes. VP is a read-only workflow that scores whatever PRD content exists. Running it before EP gives you a baseline score so you can measure improvement after enrichment.

**What if I do not have a PRD yet?**
You need a PRD to run EP or VP. Use the BMAD PM agent to create one first, then return to ASE for compliance enrichment.

**Does ASE modify my original PRD content?**
Never. The EP workflow only adds new sections. Your original text, user stories, and requirements remain untouched.

**What does "strict" enforcement mean?**
In strict mode, every checklist item is mandatory with zero tolerance. Advisory mode allows documented waivers for specific items. Strict is the default and recommended setting.

**Where are the audit artifacts saved?**
By default, audit outputs go to `{output_folder}/audit-artifacts/`. You can change this path in `_bmad/audit/config.yaml`.

## Getting Help

- **GitHub Issues**: [bmad-method-audit-standards-enterprise/issues](https://github.com/bmad-code-org/bmad-method-audit-standards-enterprise/issues)
- **Workflow menu**: Type `audit` to reload the agent and see all available workflows
- **Full walkthrough**: Follow the [First ISO 29148 Audit](/tutorials/first-iso-audit) tutorial for the complete compliance journey

:::tip[Key Takeaways]
ASE enriches your existing documents rather than replacing them. Start with EP to add ISO 29148 sections, then VP to measure compliance. The two-letter trigger codes (EP, VP, CS, SY, RT, QG) are all you need to navigate the workflows. Strict enforcement is the default because when a standard says SHALL, it means SHALL.
:::
