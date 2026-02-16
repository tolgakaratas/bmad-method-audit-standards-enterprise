# Epics Enrichment Validation Checklist (Requirement Traceability)

Use this checklist to validate that epic traceability enrichment is complete and correct.

## Content Preservation

- [ ] Original epic content fully preserved (no deletions)
- [ ] Original story definitions unmodified
- [ ] Original acceptance criteria preserved
- [ ] Original epic structure and ordering intact

## Traceability Injection

- [ ] Every story has at least one FR reference (FR-[AREA]-###)
- [ ] FR references are valid (match IDs in the PRD)
- [ ] SyRS references added where applicable (SYS-[AREA]-###)
- [ ] StRS references added where applicable (STK-[AREA]-###)
- [ ] Traceability metadata is consistently formatted across all stories
- [ ] Each traceability reference includes the requirement summary text

## FR Coverage Map

- [ ] FR Coverage Map section added to epic document(s)
- [ ] Every FR from the PRD appears in the coverage map
- [ ] Each FR maps to at least one story
- [ ] Stories are identified by epic and story number
- [ ] Coverage percentage is calculated and displayed
- [ ] Uncovered FRs are explicitly listed with status (Planned/Deferred/Out-of-Scope)

## Coverage Completeness

- [ ] No orphan FRs (FRs with no story coverage)
- [ ] No orphan stories (stories with no FR reference)
- [ ] Coverage meets minimum threshold (> 95% for Must-Have FRs)
- [ ] All Must-Have priority FRs are covered
- [ ] Should-Have FRs coverage is documented
- [ ] Could-Have/Won't-Have FRs are explicitly acknowledged

## Cross-Document Consistency

- [ ] FR IDs in epics match exactly with PRD FR IDs
- [ ] SyRS IDs in epics match exactly with SyRS document IDs
- [ ] StRS IDs in epics match exactly with StRS document IDs
- [ ] No typos or mismatched IDs in traceability references
- [ ] Requirement priorities in epics align with PRD priorities

## RTM Alignment

- [ ] Epic traceability data is consistent with RTM (if RTM exists)
- [ ] Any new traceability links are flagged for RTM update
- [ ] Coverage statistics align between epics and RTM
