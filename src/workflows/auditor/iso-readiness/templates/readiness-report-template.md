---
title: "ISO 29148 Readiness Assessment Report"
date: "{{date}}"
project: "{{project_name}}"
overall_score: "{{overall_score}}"
readiness_level: "{{readiness_level}}"
workflow: "auditor-iso-readiness"
---

# ISO 29148 Readiness Assessment Report

**Date:** {{date}}
**Project:** {{project_name}}
**Auditor Workflow:** auditor-iso-readiness
**Overall Readiness Score:** {{overall_score}} / 100
**Readiness Level:** {{readiness_level}}

---

## Executive Summary

{{executive_summary}}

---

## 1. Artifact Discovery

### Documents Found

| Artifact | Status | Location | Completeness |
|----------|--------|----------|-------------|
| StRS | {{status}} | {{location}} | {{completeness}} |
| SyRS | {{status}} | {{location}} | {{completeness}} |
| PRD/SRS | {{status}} | {{location}} | {{completeness}} |
| RTM | {{status}} | {{location}} | {{completeness}} |
| Epics/Stories | {{status}} | {{location}} | {{completeness}} |
| Architecture | {{status}} | {{location}} | {{completeness}} |
| Project Brief | {{status}} | {{location}} | {{completeness}} |

### Discovery Notes

{{discovery_notes}}

---

## 2. Clause 7 Assessment (StRS - Stakeholder Requirements)

**Score:** {{clause7_score}} / 100 (Weight: 20%)

### Section Assessment

| Clause 7 Section | Status | Score | Findings |
|-------------------|--------|-------|----------|
| Business Purpose & Scope | {{status}} | {{score}} | {{findings}} |
| Stakeholder Identification | {{status}} | {{score}} | {{findings}} |
| Business Management Requirements | {{status}} | {{score}} | {{findings}} |
| Operational Requirements | {{status}} | {{score}} | {{findings}} |
| User Requirements | {{status}} | {{score}} | {{findings}} |
| System Concept & Scenarios | {{status}} | {{score}} | {{findings}} |
| Project Constraints | {{status}} | {{score}} | {{findings}} |

### Clause 7 Findings

{{clause7_findings}}

---

## 3. Clause 8 Assessment (SyRS - System Requirements)

**Score:** {{clause8_score}} / 100 (Weight: 20%)

### Section Assessment

| Clause 8 Section | Status | Score | Findings |
|-------------------|--------|-------|----------|
| System Purpose & Scope | {{status}} | {{score}} | {{findings}} |
| System Functions | {{status}} | {{score}} | {{findings}} |
| Usability Requirements | {{status}} | {{score}} | {{findings}} |
| Performance Requirements | {{status}} | {{score}} | {{findings}} |
| System Interfaces | {{status}} | {{score}} | {{findings}} |
| System Operations | {{status}} | {{score}} | {{findings}} |
| Modes and States | {{status}} | {{score}} | {{findings}} |
| Physical Characteristics | {{status}} | {{score}} | {{findings}} |
| Security Requirements | {{status}} | {{score}} | {{findings}} |
| Design Constraints | {{status}} | {{score}} | {{findings}} |
| Qualification Requirements | {{status}} | {{score}} | {{findings}} |
| Traceability to StRS | {{status}} | {{score}} | {{findings}} |

### Clause 8 Findings

{{clause8_findings}}

---

## 4. Clause 9 Assessment (SRS/PRD - Software Requirements)

**Score:** {{clause9_score}} / 100 (Weight: 25%)

### Section Assessment

| Clause 9 Section | Status | Score | Findings |
|-------------------|--------|-------|----------|
| Functional Requirements | {{status}} | {{score}} | {{findings}} |
| Non-Functional Requirements | {{status}} | {{score}} | {{findings}} |
| Interface Requirements | {{status}} | {{score}} | {{findings}} |
| Design Constraints | {{status}} | {{score}} | {{findings}} |
| Requirement Quality (9 criteria) | {{status}} | {{score}} | {{findings}} |
| V&V Method Assignment | {{status}} | {{score}} | {{findings}} |
| Traceability to SyRS | {{status}} | {{score}} | {{findings}} |

### Clause 9 Findings

{{clause9_findings}}

---

## 5. Cross-Document Consistency

**Score:** {{consistency_score}} / 100 (Weight: 15%)

### Consistency Assessment

| Check | Status | Findings |
|-------|--------|----------|
| Terminology Consistency | {{status}} | {{findings}} |
| Requirement ID Consistency | {{status}} | {{findings}} |
| Traceability Chain Integrity | {{status}} | {{findings}} |
| Scope Alignment | {{status}} | {{findings}} |
| Constraint Propagation | {{status}} | {{findings}} |
| Stakeholder Coverage | {{status}} | {{findings}} |

### Consistency Findings

{{consistency_findings}}

---

## 6. Traceability Infrastructure

**Score:** {{traceability_score}} / 100 (Weight: 20%)

### Traceability Assessment

| Check | Status | Findings |
|-------|--------|----------|
| RTM Existence & Completeness | {{status}} | {{findings}} |
| RTM Accuracy (spot check) | {{status}} | {{findings}} |
| Epic FR Coverage | {{status}} | {{findings}} |
| Orphan Detection | {{status}} | {{findings}} |
| Coverage Gaps | {{status}} | {{findings}} |

### Traceability Findings

{{traceability_findings}}

---

## 7. Overall Readiness Score

| Category | Score | Weight | Weighted Score |
|----------|-------|--------|---------------|
| Clause 7 (StRS) | {{clause7_score}} | 20% | {{clause7_weighted}} |
| Clause 8 (SyRS) | {{clause8_score}} | 20% | {{clause8_weighted}} |
| Clause 9 (SRS/PRD) | {{clause9_score}} | 25% | {{clause9_weighted}} |
| Cross-Document Consistency | {{consistency_score}} | 15% | {{consistency_weighted}} |
| Traceability Infrastructure | {{traceability_score}} | 20% | {{traceability_weighted}} |
| **Overall** | | **100%** | **{{overall_score}}** |

### Readiness Level

| Level | Range | Description |
|-------|-------|-------------|
| Audit-Ready | 90-100 | Minor polishing only |
| Near-Ready | 70-89 | Targeted remediation needed |
| In Progress | 50-69 | Significant work remaining |
| Early Stage | 30-49 | Major gaps to address |
| Not Started | 0-29 | Foundational work required |

**Current Level: {{readiness_level}}**

---

## 8. Remediation Plan

### Critical Priority (Immediate Action Required)

{{critical_remediations}}

### High Priority (Address Within Current Sprint)

{{high_remediations}}

### Medium Priority (Address Within Current Phase)

{{medium_remediations}}

### Low Priority (Future Improvement)

{{low_remediations}}

---

## 9. Recommended Workflow Sequence

Based on the assessment findings, the following workflow sequence is recommended for remediation:

{{recommended_workflow_sequence}}

---

*Report generated by ASE Audit Module - auditor-iso-readiness workflow*
