# Step 03: Enrich Sections - Add ISO 29148 Content to PRD

## Objective

Perform the actual enrichment of the PRD by adding formal requirement IDs, attributes, and missing ISO 29148 Clause 9 sections. The cardinal rule: PRESERVE all original content - supplement only, never overwrite.

---

## CRITICAL ENRICHMENT RULES

1. **NEVER delete original content** - Every word of the original PRD must be preserved
2. **ADD alongside** - New sections are added after or alongside existing content
3. **SUPPLEMENT attributes** - Add requirement attributes as metadata blocks near each requirement
4. **MARK enrichments** - Use `<!-- ISO 29148 Enrichment -->` comments to distinguish added content
5. **PRESERVE structure** - Keep original section hierarchy; add new sections at the end or in appropriate positions

---

## 1. Assign Formal Requirement IDs

For each functional requirement in the PRD:
- Assign ID format: `FR-[AREA]-###` where AREA is a short code for the feature area
- Start numbering at 001 within each area
- Add the ID as a prefix to the requirement text or as a metadata annotation
- Example areas: AUTH, UI, DATA, API, PERF, SEC

For each non-functional requirement:
- Assign ID format: `NFR-[AREA]-###`
- Example areas: PERF, SEC, REL, USA, MAINT, PORT

Present the proposed ID scheme to the user for confirmation before applying.

## 2. Add Source Attributes

For each requirement, add a Source attribute:

- If StRS exists: trace to the relevant StRS requirement ID (STK-[AREA]-###)
- If SyRS exists: trace to the relevant SyRS requirement ID (SYS-[AREA]-###)
- If neither exists: trace to stakeholder role or business objective
- Mark derived requirements (requirements not traced to upstream sources) with Source: "Derived - [justification]"

## 3. Add Priority Attributes

For each requirement, assign priority using MoSCoW classification:

- **Must Have** - Essential for minimum viable product
- **Should Have** - Important but not critical for launch
- **Could Have** - Desirable if time and resources permit
- **Won't Have** - Explicitly excluded from current scope

Base priority on context from the original PRD text. If unclear, ask the user for guidance on ambiguous cases.

## 4. Add V&V Method Assignments

For each requirement, assign a verification method:

- **Inspection** - Visual examination or document review
- **Analysis** - Mathematical or logical reasoning, modeling, simulation
- **Demonstration** - Operation of the system to show capability
- **Test** - Execution under controlled conditions with specific inputs and expected outputs

Guidelines:
- UI/UX requirements typically use Demonstration
- Performance requirements typically use Test
- Security requirements typically use Test + Analysis
- Documentation requirements typically use Inspection
- Algorithm requirements typically use Analysis + Test

## 5. Add Interface Requirements Section

If not already present, add an Interface Requirements section covering:

- **External System Interfaces** - APIs, data feeds, third-party services
- **User Interfaces** - UI patterns, accessibility, responsive design
- **Hardware Interfaces** - Device requirements, sensors, peripherals
- **Software Interfaces** - OS, database, framework dependencies
- **Communication Interfaces** - Protocols, data formats, encryption

Derive interface requirements from the existing PRD content. Each interface requirement gets a formal ID: `IR-[TYPE]-###`

## 6. Add Design Constraints Section

If not already present, add a Design Constraints section covering:

- **Standards Compliance** - Coding standards, accessibility standards (WCAG), etc.
- **Platform Constraints** - Target platforms, browsers, OS versions
- **Technology Constraints** - Required frameworks, languages, tools
- **Regulatory Constraints** - Data protection (GDPR), industry regulations
- **Legacy Constraints** - Backward compatibility, migration requirements

Each constraint gets a formal ID: `DC-[TYPE]-###`

## 7. Add Verification Plan Section

Add a verification plan summary section that includes:

- V&V method distribution table (count of requirements per method)
- Verification responsibility assignments (who verifies what)
- Verification phase mapping (when each requirement will be verified)
- Verification dependencies and prerequisites

## 8. Build Requirement Attribute Table

Create a summary attribute table for all requirements:

| Req ID | Title | Source | Priority | V&V Method | Status |
|--------|-------|--------|----------|------------|--------|
| FR-AUTH-001 | User login | STK-BIZ-003 | Must | Test | Draft |
| ... | ... | ... | ... | ... | ... |

## 9. Write Enriched PRD

Write the enriched PRD back to `{planning_artifacts}`, preserving the original filename.

Add enrichment metadata to the frontmatter:
- `enriched_date`: current date
- `enrichment_version`: "1.0"
- `iso_29148_clause`: "Clause 9"
- `stepsCompleted`: ["step-01", "step-02", "step-03"]

---

## MENU

Present the following options:

- **[A] Advanced** - Show detailed enrichment changes with before/after comparison
- **[P] Party** - Show enrichment summary in simplified format
- **[C] Continue** - Proceed to validation (Step 04)
- **[Q] Quit** - Exit the workflow (enriched PRD is already saved)

Wait for user selection. On 'C', read fully and follow: `{installed_path}/steps-c/step-04-validate-complete.md`
