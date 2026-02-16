---
title: "Knowledge Base System"
description: "How ASE's JIT knowledge fragments power consistent compliance decisions"
---

ASE's knowledge base is a collection of 18 markdown fragments that encode auditing principles, standard clauses, quality criteria, and governance patterns. Rather than loading everything at once, fragments are loaded just-in-time (JIT) when the current workflow step needs them. This page explains how the knowledge base is organized, how fragments are discovered and loaded, and how to extend it.

## JIT Loading

JIT (Just-In-Time) loading means knowledge fragments are read into agent context only when the current workflow step declares a need for them. A step that creates a Stakeholder Requirements Specification loads the StRS clause guide and requirement quality criteria. A step that runs a quality gate loads the quality gate framework and checklist enforcement rules.

This approach keeps the agent's context focused on what is relevant to the current task, rather than loading all 18 fragments at once. Focused context produces more accurate compliance decisions because the agent is not distracted by irrelevant standard clauses or governance rules.

### How Loading Works

1. Each workflow step file includes a `knowledgeIndex` field in its frontmatter that lists the fragment IDs it needs.
2. When the agent reaches that step, it reads the knowledge index CSV to resolve fragment IDs to file paths.
3. The agent loads only the resolved fragment files before processing the step instructions.
4. Once the step completes, the fragments are no longer actively referenced unless the next step also declares them.

## The Knowledge Index

The knowledge index is a CSV file at `src/auditor/audit-index.csv` that serves as the discovery mechanism for all fragments. Each row maps a fragment ID to its file, description, and tags.

| Column | Purpose |
| --- | --- |
| `id` | Unique fragment identifier used in step file frontmatter |
| `name` | Human-readable display name |
| `description` | Brief description of what the fragment covers |
| `tags` | Comma-separated tags for categorization and discovery |
| `fragment_file` | Relative path to the markdown file within the auditor directory |

The agent uses this index to resolve IDs to files. Tags enable discovery when a workflow step needs fragments matching a topic (e.g., all fragments tagged `iso-29148`) rather than specific IDs.

## Fragment Organization

The 18 fragments are organized into three categories based on their domain.

### Core Auditing

Four fragments define how ASE itself operates, independent of any specific standard.

| Fragment ID | Content |
| --- | --- |
| `auditor-principles` | Core methodology: evidence-based findings, structured reporting, zero-tolerance enforcement, audit trail requirements |
| `checklist-enforcement` | Mandatory checklist rules: enforcement levels, waiver process, severity classification, escalation procedures |
| `standards-harmonization` | Cross-standard control mapping and deduplication strategies for multi-standard environments |
| `future-standards-guide` | Step-by-step guide for adding new compliance standards to the module |

### ISO 29148

Ten fragments cover the ISO/IEC/IEEE 29148:2018 standard in depth. This is the largest category because ISO 29148 is the foundation standard in ASE v1.0.

| Fragment ID | Content |
| --- | --- |
| `iso-29148-overview` | Standard structure, clause summary (5-9), three specification types, applicability guidance |
| `requirement-quality-criteria` | The 9 quality criteria: necessary, implementation-free, unambiguous, consistent, complete, singular, feasible, traceable, verifiable |
| `vv-methods` | Verification and validation methods: Inspection, Analysis, Demonstration, Test (IADT) with selection guidance |
| `strs-clause-7-guide` | Clause 7 walkthrough: StRS mandatory sections, content expectations, quality thresholds |
| `syrs-clause-8-guide` | Clause 8 walkthrough: SyRS structure, interface specifications, quality attributes |
| `srs-clause-9-guide` | Clause 9 walkthrough and BMAD PRD mapping: which sections correspond, where ISO adds content |
| `traceability-principles` | Bidirectional traceability theory, orphan detection, coverage metrics, RTM construction, minimum thresholds |
| `requirement-attributes` | ID formats (STK-BIZ-001, SYS-FUNC-001, FR-AUTH-001), metadata fields, status lifecycle |
| `quality-gate-framework` | QG-1/QG-2/QG-3 definitions, entry and exit criteria, scoring rubrics, decision rules |
| `change-control-principles` | Baseline management, change request lifecycle, impact analysis methodology, version numbering |

### Quality and Consistency

Four fragments address cross-cutting concerns that apply across standards and documents.

| Fragment ID | Content |
| --- | --- |
| `cross-document-consistency` | Terminology alignment, scope validation, priority consistency, document-pair validation patterns |
| `requirement-patterns` | Good and bad requirement patterns, ambiguity indicators, anti-patterns, rewriting techniques |
| `iso-terminology` | Authoritative glossary of ISO 29148 and related standards terms |
| `document-versioning` | Semantic versioning for requirement documents, status lifecycle (draft, review, approved, baseline), change log format |

:::note[Category Boundaries]
Some fragments serve multiple categories. For example, `traceability-principles` is categorized under ISO 29148 because traceability is a core ISO 29148 concept, but it also supports the RTM workflow and quality gate checks. Tags in the index CSV reflect these cross-category uses.
:::

## How Fragments Are Used in Practice

A typical workflow step uses fragments in three ways.

**Evaluation criteria**: Fragments like `requirement-quality-criteria` and `checklist-enforcement` provide the rules the agent applies when evaluating artifacts. The agent reads the criteria, then applies them to the user's documents.

**Content guidance**: Fragments like `strs-clause-7-guide` and `syrs-clause-8-guide` tell the agent what sections a specification document must contain, what content goes in each section, and what quality thresholds apply. The agent uses this guidance when creating or enhancing documents.

**Reference material**: Fragments like `iso-terminology` and `requirement-patterns` provide lookup data that the agent consults when it encounters ambiguous terms or needs to suggest requirement rewrites.

## Extensibility

The knowledge base is designed for growth. When a new compliance standard is added to ASE, new fragments are created following the established patterns.

### Adding Fragments for a New Standard

The `future-standards-guide` fragment documents the complete process. In summary, adding a new standard requires three knowledge artifacts.

| Artifact | Filename Pattern | Content |
| --- | --- | --- |
| Standard overview | `<code>-overview.md` | Structure summary, key clauses, applicability guidance |
| Controls reference | `<code>-controls.md` | Control families, IDs, normative keywords, descriptions |
| Audit checklists | `<code>-checklists.md` | Checklist items with clause references, evidence requirements, severity ratings |

Each new fragment gets a row in `audit-index.csv` with appropriate tags, making it immediately discoverable by workflow steps that reference those tags.

:::tip[Fragment Design Principle]
Each fragment should be self-contained and focused on a single topic. A fragment should provide enough context for the agent to make compliance decisions about that topic without needing to load other fragments. Cross-references between fragments are acceptable but should not create hard dependencies.
:::

## Standards Harmonization

The `standards-harmonization` fragment deserves special attention because it enables ASE's multi-standard auditing capability.

When multiple standards are active simultaneously, many controls overlap. Access control appears in ISO 27001, SOC 2, NIST 800-53, and NIST CSF under different clause numbers and terminology. Without harmonization, the same control would be audited multiple times under different names, creating duplicate effort and inconsistent findings.

The harmonization fragment provides cross-standard mapping tables that identify overlapping controls and designate a "superset" control for each group. The superset is the most stringent version, which, when satisfied, automatically satisfies the overlapping controls in other standards. This means the control is audited once against the most demanding requirement and the result is mapped to all applicable standards.

### Example Mapping

Access control is mapped across four planned standards.

| Concern | ISO 27001 | SOC 2 | NIST CSF | NIST 800-53 |
| --- | --- | --- | --- | --- |
| Least privilege | A.8.2 | CC6.3 | PR.AA-05 | AC-6 |
| Access review | A.5.18 | CC6.2 | PR.AA-06 | AC-2 |

NIST 800-53 AC family is the superset (most granular). Audit AC controls once, map results to all four standards.

## Fragment Lifecycle

Fragments are versioned alongside the module. When a fragment is updated (for example, to correct a clause reference or add a new quality criterion), the change follows the same changelog and version-tracking conventions as the rest of ASE.

Fragments should not be deleted once they are in use by published workflows. If a fragment becomes obsolete (for example, when a standard is superseded by a newer version), it is marked as deprecated in the index CSV and a replacement fragment is created. Workflow steps that reference the deprecated fragment are updated to point to the replacement.

## When to Customize Fragments

The shipped fragments cover the standard's requirements comprehensively, but organizations may need to customize them for their specific compliance context. Common customization scenarios include adding organization-specific compliance policies to the enforcement rules, extending quality criteria with domain-specific checks, and adding industry-specific terminology to the glossary fragment.

Customizations should be made by creating new fragments rather than editing the shipped ones. This preserves the ability to update ASE without overwriting local changes.

:::caution[v1.0 Scope]
In ASE v1.0, only ISO 29148 is fully implemented with active fragments and workflows. The harmonization mapping tables are provided as a reference framework for future standard integration. They will be validated and expanded when each standard is activated.
:::
