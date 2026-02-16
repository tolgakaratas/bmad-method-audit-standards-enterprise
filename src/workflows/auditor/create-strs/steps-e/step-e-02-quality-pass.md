# Enhancement Step: Quality Criteria Pass

**Purpose:** Apply the 9 ISO 29148 quality criteria to every requirement in the StRS and flag non-compliant items.

## Sequence

### 1. Load StRS and Quality Criteria KB
- Load StRS from {audit_artifacts}/strs-{{project_name}}.md
- Load knowledge fragment: requirement-quality-criteria

### 2. Per-Requirement Quality Assessment
For each identifiable requirement in the StRS:
1. Apply all 9 criteria (necessary, implementation-free, unambiguous, consistent, complete, singular, feasible, traceable, verifiable)
2. Score: PASS / FAIL per criterion
3. If FAIL: Suggest specific rewrite

### 3. Generate Quality Report
Summarize findings with:
- Total requirements assessed
- Pass rate per criterion
- Requirements needing attention (sorted by severity)
- Suggested rewrites for failed items

### 4. Present to User
Show report and offer to apply suggested fixes.
