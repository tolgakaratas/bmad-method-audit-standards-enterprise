---
title: "Standards Dashboard"
description: "Generate a compliance status dashboard for all active standards"
---

Use the `run-standards-dashboard` workflow to generate an at-a-glance compliance status dashboard that shows the current posture across all active standards, highlights missing controls and open findings, identifies cross-standard quick wins, and produces a prioritized action plan with specific ASE workflows to execute.

## When to Use This

- You need an executive-level summary of compliance status across all active standards.
- You want to see which standards are compliant, near-compliant, or not yet assessed.
- You are planning your next sprint and need to identify the highest-priority compliance actions.
- You want to track compliance progress over time by comparing dashboard snapshots.
- A stakeholder has asked for a single-page compliance overview.

## When to Skip This

- You want detailed per-standard audit findings (use `run-compliance-audit` for full audit results).
- No prior audits or assessments have been run (the dashboard will show "Not Assessed" for everything, which is accurate but not actionable).

:::note[Prerequisites]
Before starting, ensure you have:
- At least one standard configured in `audit_active_standards` in your `_bmad/audit/config.yaml`.
- Ideally, at least one prior assessment (ISO readiness report, PRD validation, or compliance audit) in your `audit_artifacts` directory.
- The ASE module installed with the Auditor persona loaded.
:::

## Steps

### Step 1: Load Standards Configuration

Type `SD` in chat to trigger the workflow. The auditor reads your active standards list and prepares to query existing audit artifacts for status data.

### Step 2: Query Existing Audit Artifacts

The auditor scans `audit_artifacts` for all existing reports and assessments:

- ISO readiness reports (`iso-readiness-*.md`).
- PRD ISO validation reports (`prd-iso-validation-*.md`).
- Compliance audit reports (`compliance-audit-*.md`).
- RTM documents and quality gate results.
- Change management logs and change request records.

For each artifact found, the auditor extracts the assessment date, compliance score, key findings status, and assessment completeness.

### Step 3: Build Per-Standard Status Summary

For each active standard, the auditor determines:

| Field | Description |
| --- | --- |
| Current Score | Extracted from the most recent audit or readiness report. |
| Last Assessed | Date of the most recent assessment for this standard. |
| Status | COMPLIANT (90+), NEAR-COMPLIANT (70-89), IN-PROGRESS (50-69), NON-COMPLIANT (below 50), or NOT-ASSESSED. |
| Open Findings | Count of unresolved findings from the most recent audit. |
| Critical Gaps | List of critical or major open findings. |
| Trend | Improving, declining, or stable based on multiple assessments. |

### Step 4: Identify Cross-Standard Opportunities

The auditor analyzes the combined status data to identify:

**Shared gaps** that affect compliance across multiple standards simultaneously.

**Quick wins** where a single remediation action would improve scores across multiple standards.

**Blocking issues** that prevent progress on multiple compliance fronts.

**Dependency chains** showing which work must be completed before other standards can be addressed.

### Step 5: Generate Missing Controls Inventory

For each standard, the auditor lists controls that are not yet addressed (missing artifacts or sections), partially addressed (incomplete implementation), or addressed but not validated (implemented but not yet audited).

### Step 6: Build Priority Action Plan

The auditor generates a prioritized action plan ordered by:

1. **Impact** -- how many standards does this action affect?
2. **Severity** -- how critical is the gap?
3. **Effort** -- estimated remediation effort (High, Medium, Low).
4. **Dependencies** -- what must be completed first?

Each action references the specific ASE workflow to execute (e.g., `create-strs` for a missing StRS, `enrich-prd` for PRD gaps, `run-rtm` for traceability gaps).

### Step 7: Generate and Save Dashboard

The auditor populates the dashboard template with all status data and saves the completed dashboard to your audit artifacts.

## What You Get

| Artifact | Location | Description |
| --- | --- | --- |
| Standards dashboard | `{audit_artifacts}/standards-dashboard-{date}.md` | Compliance status overview across all active standards. |
| Per-standard status | In dashboard | Score, status classification, trend, and open findings for each standard. |
| Action plan | In dashboard | Prioritized remediation actions with workflow references. |

:::tip[Track Progress Over Time]
Each dashboard run creates a timestamped snapshot. Compare dashboards from different dates to visualize compliance trajectory. Scores should trend upward as you complete recommended workflows and close findings.
:::

## Common Issues

| Issue | Resolution |
| --- | --- |
| All standards show "Not Assessed" | Run the `run-iso-readiness` or `run-compliance-audit` workflow first to establish baseline scores. The dashboard synthesizes existing assessment data rather than performing new assessments. |
| Dashboard data feels stale | The dashboard reflects the most recent assessment artifacts. Re-run the relevant audit or readiness workflow to generate fresh data, then regenerate the dashboard. |
| Action plan is overwhelming | Focus on actions marked as high impact and low effort first. These are quick wins that move multiple compliance scores simultaneously. |
