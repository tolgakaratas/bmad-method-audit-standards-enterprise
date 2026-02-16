# Step 02: Traceability Injection - Add Requirement References to Stories

## Objective

Inject FR, SyRS, and StRS requirement references into each story across all epics. This adds traceability metadata to stories without modifying the original story content.

---

## CRITICAL ENRICHMENT RULES

1. **NEVER delete original story content** - All original text, acceptance criteria, and metadata must be preserved
2. **ADD traceability metadata** - Add a `Traces To:` block to each story
3. **MARK enrichments** - Use `<!-- Traceability Enrichment -->` comments to distinguish added content
4. **VALIDATE references** - Every FR/SyRS/StRS ID referenced must exist in the source document

---

## 1. Story-to-Requirement Mapping Strategy

Before injecting references, establish the mapping strategy:

### Mapping Rules

- Each story should trace to at least one FR from the PRD
- A story may trace to multiple FRs if it implements parts of several requirements
- An FR may be traced from multiple stories (split across stories is acceptable)
- If SyRS exists, add SyRS trace where the FR traces upward to a system requirement
- If StRS exists, add StRS trace where the system requirement traces to a stakeholder requirement

### Mapping Process

For each story in each epic:
1. Read the story title, description, and acceptance criteria
2. Identify which PRD FRs this story implements or partially implements
3. If SyRS/StRS exist, identify the upstream chain
4. Record the mapping

## 2. Inject Traceability Metadata

For each story, add a traceability block in the following format:

```markdown
<!-- Traceability Enrichment -->
**Traces To:**
| Level | Requirement ID | Requirement Summary |
|-------|---------------|---------------------|
| PRD   | FR-AUTH-001   | User authentication via email/password |
| SyRS  | SYS-SEC-003  | System shall authenticate users |
| StRS  | STK-BIZ-012  | Secure access to business data |
```

### Injection Placement

- Place the traceability block immediately after the story title and before acceptance criteria
- If the story already has metadata fields, place after existing metadata
- Maintain consistent formatting across all stories

## 3. Process All Epics

Work through each epic document systematically:

- Process epic by epic, story by story
- For each story, present the proposed mapping to the user
- Allow the user to confirm, modify, or skip each mapping
- Track progress: "[X] of [Y] stories processed"

### Handling Ambiguous Mappings

When a story's relationship to FRs is unclear:
- Present the story content and candidate FRs
- Ask the user to confirm the mapping
- If no FR matches, mark as "Derived Story - [justification]"

## 4. Write Enriched Epics

After all stories in an epic are processed:
- Write the enriched epic document back to its original location
- Add enrichment metadata to frontmatter:
  - `traceability_enriched`: true
  - `enrichment_date`: {date}
  - `stepsCompleted`: ["step-01", "step-02"]

## 5. Injection Summary

Present a summary:

```
TRACEABILITY INJECTION SUMMARY
===============================
Epics processed:        [X] of [Y]
Stories processed:      [X] of [Y]
FR references added:    [X]
SyRS references added:  [X]
StRS references added:  [X]
Derived stories:        [X] (no FR match)
```

---

## MENU

Present the following options:

- **[A] Advanced** - Show detailed per-story mapping list
- **[P] Party** - Show simplified summary
- **[C] Continue** - Proceed to FR Coverage Map generation (Step 03)
- **[Q] Quit** - Exit the workflow (enriched epics are already saved)

Wait for user selection. On 'C', read fully and follow: `{installed_path}/steps-c/step-03-coverage-map.md`
