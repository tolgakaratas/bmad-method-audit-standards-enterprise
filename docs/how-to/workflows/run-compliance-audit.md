---
title: "Compliance Audit"
description: "Run a multi-standard compliance assessment across all active standards"
---

Use the `run-compliance-audit` workflow to assess your project artifacts against every standard listed in your `audit_active_standards` configuration, applying cross-standard harmonization to merge overlapping controls and producing a unified compliance report with per-standard scores and a consolidated remediation plan.

## When to Use This

- Your project must comply with multiple standards and you need a single unified assessment.
- You want to discover which compliance controls overlap across standards to avoid duplicate remediation work.
- A formal compliance audit is approaching and you need to prepare your evidence and identify gaps.
- You have added a new standard to your active standards list and want to assess your current posture against it.
- You need an executive-level compliance summary across all standards for stakeholder reporting.

## When to Skip This

- You only need to assess ISO 29148 compliance (use `run-iso-readiness` for a focused ISO assessment).
- No standards are configured in `audit_active_standards` (configure at least one standard first).

:::note[Prerequisites]
Before starting, ensure you have:
- At least one standard configured in `audit_active_standards` in your `_bmad/audit/config.yaml`.
- The audit knowledge base index (`_bmad/audit/kb/audit-index.csv`) populated with KB fragments for your active standards.
- Project artifacts (PRD, StRS, SyRS, epics, architecture) in your configured artifact directories.
- The ASE module installed with the Auditor persona loaded.
:::

## Steps

### Step 1: Load Active Standards and Knowledge Base

Type `CA` in chat to trigger the workflow. The auditor reads your `audit_active_standards` configuration, then loads the audit knowledge base index to discover available KB fragments for each standard.

If no active standards are configured, the workflow halts and prompts you to configure your standards list.

### Step 2: Collect Project Artifacts

The auditor scans all artifact directories and loads every available project document: StRS, SyRS, PRD, RTM, epics/stories, architecture document, and project brief.

An artifact inventory is reported so you can confirm completeness before the audit begins.

### Step 3: Run Per-Standard Audit

For each active standard, the auditor:

**Loads standard-specific KB fragments** that define the clauses, controls, and criteria for that standard.

**Evaluates project artifacts** against structural requirements (required sections), content requirements (quality and completeness), process requirements (evidence of execution), traceability requirements (required links), and V&V requirements (verification coverage).

**Calculates a per-standard compliance score (0-100)** weighted by control criticality (Critical, Major, Minor).

**Records findings** with unique IDs (`FIND-[STD]-###`), standard clause references, severity classifications, evidence citations, and remediation recommendations.

### Step 4: Harmonize Across Standards

After all per-standard audits complete, the auditor identifies:

**Shared controls** where multiple standards require the same capability (e.g., traceability requirements that appear in both ISO 29148 and other standards).

**Merged findings** where the same gap is flagged by multiple standards, consolidated into a single harmonized finding.

**Remediation efficiencies** where fixing one gap satisfies requirements across multiple standards simultaneously.

**Conflicting requirements** where standards disagree, with the auditor recommending the most stringent interpretation.

### Step 5: Generate Unified Report

The auditor produces a unified compliance report containing an executive summary, per-standard results with individual scores, harmonized findings, a detailed findings register sorted by severity, and a prioritized remediation plan that highlights cross-standard efficiency opportunities.

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| Compliance audit report | `{audit_artifacts}/compliance-audit-{date}.md` | Unified multi-standard compliance report with harmonized findings. |
| Per-standard scores | In report | 0-100 compliance score for each active standard. |
| Harmonized findings | In report | Cross-standard findings that avoid duplicate remediation. |
| Remediation plan | In report | Priority-ordered actions showing which standards each action satisfies. |

:::tip[Cross-Standard Efficiency]
The harmonization phase is the key differentiator of this workflow. Rather than auditing each standard in isolation and getting duplicate findings, the compliance audit merges overlapping controls. A single remediation action that satisfies three standards is far more efficient than three separate actions.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| KB fragments are missing for a standard | The audit skips standards without KB fragments. Add the required fragments to your `_bmad/audit/kb/` directory and update the `audit-index.csv`. |
| Conflicting requirements between standards | The auditor documents the conflict and recommends the most stringent interpretation. Review the recommendation and adjust if your project context requires a different resolution. |
| Scores vary widely across standards | This is expected when standards cover different domains. Focus remediation on the standards with the lowest scores and highest business importance. |
