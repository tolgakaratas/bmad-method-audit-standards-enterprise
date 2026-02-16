# Document Versioning

Knowledge fragment for auditing document version management, status lifecycle, baseline controls, and change tracking. Derived from the BMAD Enterprise track document versioning guide. Auditors use this reference to verify that project documents follow proper versioning discipline.

---

## 1. Frontmatter Standard

All Enterprise track requirement documents MUST include the following frontmatter fields. Missing or malformed frontmatter is a HIGH audit finding.

```yaml
---
version: "1.0.0"
status: "draft"
baseline_version: null
track: "enterprise"
last_updated: "YYYY-MM-DD"
last_updated_by: "<agent_name or person>"
change_log:
  - version: "1.0.0"
    date: "YYYY-MM-DD"
    change: "Initial creation"
    by: "<agent_name or person>"
---
```

### Required Fields

| Field | Type | Description | Audit Check |
|-------|------|-------------|-------------|
| `version` | String (semver) | Current document version following semantic versioning | MUST be valid semver format (X.Y.Z) |
| `status` | String (enum) | Current lifecycle status | MUST be one of: draft, review, approved, baseline |
| `baseline_version` | String or null | Version at which the document was last baselined | MUST match `version` when status is "baseline"; MUST be null or a previous version otherwise |
| `track` | String | BMAD track designation | MUST be "enterprise" for Enterprise track documents |
| `last_updated` | String (date) | Date of most recent modification | MUST be ISO 8601 date format (YYYY-MM-DD) |
| `last_updated_by` | String | Identifier of who last modified the document | MUST NOT be empty |
| `change_log` | Array | Ordered list of changes | MUST contain at least one entry; most recent entry MUST match current `version` |

### Common Frontmatter Deficiencies

| Deficiency | Severity | Example |
|-----------|----------|---------|
| Missing frontmatter entirely | CRITICAL | Document has no YAML frontmatter block |
| Missing required field | HIGH | No `version` field present |
| Version not semver | HIGH | `version: "1"` instead of `version: "1.0.0"` |
| Status value not in enum | HIGH | `status: "final"` instead of `status: "approved"` |
| Empty change log | HIGH | `change_log: []` |
| `last_updated` does not match latest change log date | MEDIUM | Frontmatter says "2025-01-15" but latest change log entry is "2025-01-20" |
| `baseline_version` set but status is not "baseline" | MEDIUM | Status is "draft" but baseline_version is "1.0.0" |

---

## 2. Semantic Versioning

Document versions follow semantic versioning adapted for requirement documents. The auditor verifies that version increments match the type of change recorded.

### Version Increment Rules

| Change Type | Version Bump | Example | Audit Verification |
|------------|-------------|---------|-------------------|
| Initial creation | 1.0.0 | First draft of any document | Version MUST start at 1.0.0 |
| New requirements added | +0.1.0 (minor) | 1.0.0 --> 1.1.0 | Change log MUST describe which requirements were added |
| Requirement modifications | +0.1.0 (minor) | 1.1.0 --> 1.2.0 | Change log MUST describe which requirements were modified and why |
| Corrections and typos | +0.0.1 (patch) | 1.2.0 --> 1.2.1 | Change log MUST describe the correction; corrections MUST NOT alter requirement meaning |
| Major restructuring | +1.0.0 (major) | 1.2.1 --> 2.0.0 | Change log MUST describe the restructuring; major bumps SHOULD be rare |
| Post-baseline changes | +0.1.0 minimum | Via change request only | Change log MUST reference a CR identifier |

### Version Audit Checks

1. **Monotonicity:** Version numbers MUST only increase. A version decrement is a CRITICAL finding.
2. **Change log correspondence:** Every version in the change log MUST have a corresponding entry. Gaps (e.g., 1.0.0 then 1.2.0 with no 1.1.0 entry) are a MEDIUM finding.
3. **Bump proportionality:** A patch bump (0.0.1) for a requirement change that alters meaning is a HIGH finding (should be minor bump).
4. **Post-baseline tracking:** Any version change after the baseline version MUST reference a CR. Missing CR reference is a HIGH finding.

---

## 3. Document Status Lifecycle

Documents progress through a defined lifecycle. The auditor verifies that status transitions follow the prescribed rules and that no document is used as a reference for downstream work before reaching the appropriate status.

### Status Flow

```
draft --> review --> approved --> baseline
  ^                                 |
  └──────── (change request) ───────┘
```

### Status Definitions

| Status | Definition | Permitted Activities | Audit Implication |
|--------|-----------|---------------------|-------------------|
| **draft** | Document is being created or actively modified. Content is unstable and may change without formal process. | Unrestricted editing. No formal approval required for changes. | Draft documents MUST NOT be cited as authoritative references in downstream artifacts. If they are, flag as HIGH. |
| **review** | Document is complete and ready for quality validation. No further changes should be made until review is complete. | Read-only during review. Changes require returning to draft status. | Review status MUST be set by the workflow completion step. Manual override is a MEDIUM finding. |
| **approved** | Document has passed quality validation and is accepted for use. | Minor corrections only (patch version bump). Substantive changes require returning to draft. | Approved documents may be cited as references. Approval MUST be recorded with approver identity and date. |
| **baseline** | Document is locked for reference. Changes require a formal Change Request (CR). | No direct modifications permitted. All changes go through CR process. | Baseline documents are the authoritative source of truth. Any modification without a CR is a CRITICAL finding. |

### Transition Rules

| Transition | Trigger | Authority | Audit Check |
|-----------|---------|-----------|-------------|
| draft --> review | Workflow completion step | Automated (workflow) | Verify document is structurally complete (no TBDs in required fields) |
| review --> approved | User confirms after validation passes | User/stakeholder | Verify validation workflow actually passed; verify approver is authorized |
| approved --> baseline | User explicitly baselines | User/project sponsor | Verify all quality gate criteria are met; verify baseline_version is set in frontmatter |
| baseline --> draft (new version) | Approved Change Request | CR approval authority | Verify CR exists, is approved, and is referenced in the change log |

### Invalid Transitions

The following transitions are NOT permitted and constitute audit findings:

| Invalid Transition | Severity | Reason |
|-------------------|----------|--------|
| draft --> approved (skipping review) | HIGH | Review step cannot be bypassed |
| draft --> baseline (skipping review and approval) | CRITICAL | Both review and approval steps are mandatory |
| review --> baseline (skipping approval) | HIGH | Approval is a mandatory step before baseline |
| baseline --> review (without CR) | CRITICAL | Baseline documents require CR for any status change |
| Any status --> any lower status without documentation | HIGH | Status regressions must be documented with justification |

---

## 4. Baseline Management

Baselines are the formal reference points for project artifacts. The auditor verifies that baseline procedures are followed correctly.

### When to Baseline

Documents SHOULD be baselined at these points:

- At each quality gate (QG-1, QG-2, QG-3) for documents assessed at that gate.
- Before starting the next development phase that depends on the document.
- When all stakeholders agree the document is stable and suitable as a reference.

### Baseline Rules

1. **Version recording:** The `baseline_version` field in frontmatter MUST be set to the current `version` value at the time of baselining.
2. **Requirement ID freeze:** All requirement IDs (e.g., STK-BIZ-001, FR-AUTH-003) are frozen at baseline. IDs MUST NOT be renumbered, reused, or deleted after baseline. Deprecated requirements are marked as deprecated but retain their ID.
3. **Change control:** Any modification to a baselined document requires a formal Change Request (CR). Direct edits to baselined documents without a CR are a CRITICAL finding.
4. **Previous baselines:** When a document is re-baselined (after an approved CR cycle), the change log MUST note the previous baseline version for audit trail purposes.
5. **Downstream notification:** When a baselined document is modified via CR, all downstream documents that reference it MUST be reviewed for impact. Missing impact assessment is a HIGH finding.

### Baseline Audit Checklist

- [ ] `baseline_version` matches `version` in frontmatter.
- [ ] `status` is set to "baseline".
- [ ] All requirement IDs are present and properly formatted.
- [ ] No TBDs remain in the document.
- [ ] Change log reflects the complete history from 1.0.0 to current version.
- [ ] Approval history includes the baseline approval entry.
- [ ] All downstream documents reference the correct baseline version.

---

## 5. Change Log Format

The change log provides a complete audit trail of document evolution. Every version increment MUST have a corresponding change log entry.

### Required Change Log Fields

```yaml
change_log:
  - version: "1.2.0"
    date: "2025-01-15"
    change: "Added FR-AUTH-005 per CR-003; modified FR-AUTH-002 acceptance criteria"
    by: "Jane (BA)"
    cr_ref: "CR-003"  # Required for post-baseline changes; optional otherwise
```

| Field | Required | Description |
|-------|----------|-------------|
| `version` | Yes | The version number this entry corresponds to |
| `date` | Yes | Date of the change in YYYY-MM-DD format |
| `change` | Yes | Human-readable description of what changed; MUST be specific enough to understand the change without reading the diff |
| `by` | Yes | Identifier of the person or agent who made the change |
| `cr_ref` | Conditional | Reference to the Change Request that authorized this change; REQUIRED for any change to a previously baselined document |

### Change Log Audit Checks

1. **Completeness:** Every version listed in the document history MUST have a change log entry. Missing entries are a HIGH finding.
2. **Chronological order:** Entries MUST be in chronological order (oldest first or newest first, but consistent). Out-of-order entries are a MEDIUM finding.
3. **Specificity:** Change descriptions like "various updates" or "minor changes" are insufficient. The change description MUST identify what was added, modified, or removed. Vague descriptions are a MEDIUM finding.
4. **CR reference:** Post-baseline changes MUST include a `cr_ref`. Missing CR reference is a HIGH finding.
5. **Author attribution:** Every entry MUST have a `by` field. Missing attribution is a MEDIUM finding.

---

## 6. Approval History

Approval history provides a formal record of who approved the document at each stage. While optional for draft documents, approval history is REQUIRED for approved and baselined documents.

### Approval History Format

```yaml
approval_history:
  - version: "1.0.0"
    date: "2025-01-10"
    approved_by: "Mary (Analyst)"
    status: "approved"
    notes: "Initial StRS approved after QG-1 validation"
  - version: "1.0.0"
    date: "2025-01-12"
    approved_by: "John (PM)"
    status: "baseline"
    notes: "Baselined for Phase 1 development"
  - version: "1.1.0"
    date: "2025-02-01"
    approved_by: "Mary (Analyst)"
    status: "approved"
    notes: "CR-001 changes approved; added STK-BIZ-010"
```

| Field | Required | Description |
|-------|----------|-------------|
| `version` | Yes | The document version being approved |
| `date` | Yes | Date of approval in YYYY-MM-DD format |
| `approved_by` | Yes | Identifier and role of the approver |
| `status` | Yes | The status being granted: "approved" or "baseline" |
| `notes` | Recommended | Context for the approval decision; SHOULD reference quality gate or CR |

### Approval History Audit Checks

1. **Presence:** Documents with status "approved" or "baseline" MUST have at least one approval history entry. Missing approval history is a HIGH finding.
2. **Consistency:** The approval history status transitions MUST match the document's actual status. An approval history showing "baseline" while the document status is "draft" is a CRITICAL finding (indicates tampering or process failure).
3. **Authority:** The approver MUST be an authorized party for the approval type. Verify against project RACI or governance model.
4. **Sequence:** Approval entries MUST follow the valid transition rules (approved before baseline, never skipping steps).
5. **Version match:** At least one approval entry MUST correspond to the current document version. If the current version has no approval entry and the status is "approved" or "baseline," this is a HIGH finding.
