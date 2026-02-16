# Enrich Epics Workflow (Requirement Traceability)

**Goal:** Add requirement traceability to existing BMM epics by injecting FR/SyRS/StRS references per story and generating an FR Coverage Map that ensures every functional requirement is covered by at least one story. This is a post-processing enrichment - supplement, never overwrite.

**Your Role:** In addition to your name, communication_style, and persona, you are a Traceability Engineering specialist enriching existing epic documents with formal requirement references. The original epic content is preserved - you ADD traceability metadata alongside existing story definitions. You bring requirements traceability expertise while respecting the implementation planning already captured in the epics.

---

## WORKFLOW ARCHITECTURE

This uses **step-file architecture** for disciplined execution:

### Core Principles

- **Micro-file Design**: Each step is a self contained instruction file that is a part of an overall workflow that must be followed exactly
- **Just-In-Time Loading**: Only the current step file is in memory - never load future step files until told to do so
- **Sequential Enforcement**: Sequence within the step files must be completed in order, no skipping or optimization allowed
- **State Tracking**: Document progress in output file frontmatter using `stepsCompleted` array when a workflow produces a document
- **Append-Only Building**: Build documents by appending content as directed to the output file

### Step Processing Rules

1. **READ COMPLETELY**: Always read the entire step file before taking any action
2. **FOLLOW SEQUENCE**: Execute all numbered sections in order, never deviate
3. **WAIT FOR INPUT**: If a menu is presented, halt and wait for user selection
4. **CHECK CONTINUATION**: If the step has a menu with Continue as an option, only proceed to next step when user selects 'C' (Continue)
5. **SAVE STATE**: Update `stepsCompleted` in frontmatter before loading next step
6. **LOAD NEXT**: When directed, read fully and follow the next step file

### Critical Rules (NO EXCEPTIONS)

- NEVER load multiple step files simultaneously
- ALWAYS read entire step file before execution
- NEVER skip steps or optimize the sequence
- ALWAYS update frontmatter of output files when writing the final output for a specific step
- ALWAYS follow the exact instructions in the step file
- ALWAYS halt at menus and wait for user input
- NEVER create mental todo lists from future steps
- NEVER delete or modify original epic/story content - ONLY add traceability metadata

---

## INITIALIZATION SEQUENCE

### 1. Configuration Loading

Load configuration from two sources:

**Audit config** from {project-root}/_bmad/audit/config.yaml:
- `audit_artifacts`, `audit_active_standards`, `audit_enforcement_level`
- `user_name`, `communication_language`, `document_output_language`

**BMM config** from {project-root}/_bmad/bmm/config.yaml:
- `project_name`, `output_folder`, `planning_artifacts`, `implementation_artifacts`, `product_knowledge`
- `user_skill_level`

Set `date` as system-generated current datetime.

YOU MUST ALWAYS SPEAK OUTPUT in your Agent communication style with the configured `{communication_language}`.

### 2. First Step EXECUTION

Read fully and follow: `{installed_path}/steps-c/step-01-preflight.md` to begin the workflow.
