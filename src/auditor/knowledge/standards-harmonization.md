# Standards Harmonization

Cross-standard control mapping and deduplication strategies. When multiple standards are active simultaneously, overlapping controls should be audited once against the most stringent requirement and mapped to all applicable standards.

---

## 1. Harmonization Concept

Many compliance standards address the same fundamental concerns (access control, encryption, incident response, change management, etc.) with different terminology and structure. Auditing each standard in isolation creates:

- **Duplicate effort**: The same control is verified multiple times under different names.
- **Inconsistent findings**: Slight differences in audit approach may yield conflicting results for the same control.
- **Audit fatigue**: Stakeholders receive multiple reports about the same underlying issue.

**Harmonization** solves this by:

1. Identifying overlapping controls across active standards.
2. Auditing the **superset** (most stringent) control requirement once.
3. Mapping the single audit result to all applicable standard clauses.
4. Reporting results per-standard while noting the shared control assessment.

---

## 2. Active Standards in v1.0

| Standard | Status | Notes |
|----------|--------|-------|
| **ISO/IEC/IEEE 29148:2018** | Active | Requirements engineering. Full checklist enforcement. |
| OWASP ASVS | Planned | Application security verification. |
| ISO 27001:2022 | Planned | Information security management system. |
| SOC 2 Type II | Planned | Service organization controls (Trust Services Criteria). |
| NIST CSF 2.0 | Planned | Cybersecurity framework. |
| NIST SP 800-53 Rev 5 | Planned | Security and privacy controls. |
| CMMI-DEV v2.0 | Planned | Capability maturity model for development. |
| PCI DSS v4.0 | Planned | Payment card industry data security. |

> **Note:** In v1.0, only ISO 29148 is fully implemented. The mapping tables below are provided as a reference framework for future standard integration. They should be validated and expanded when each standard is activated.

---

## 3. Cross-Standard Mapping Tables

### 3.1 Access Control

| Control Concern | ISO 27001:2022 | SOC 2 (TSC) | NIST CSF 2.0 | NIST 800-53 Rev 5 |
|----------------|----------------|-------------|---------------|-------------------|
| Access policy definition | A.5.15 Access control | CC6.1 Logical and physical access | PR.AA-01 | AC-1 Policy and Procedures |
| User authentication | A.8.5 Secure authentication | CC6.1 Logical access controls | PR.AA-03 | IA-2 Identification and Authentication |
| Least privilege | A.8.2 Privileged access rights | CC6.3 Role-based access | PR.AA-05 | AC-6 Least Privilege |
| Access review | A.5.18 Access rights | CC6.2 Access provisioning/removal | PR.AA-06 | AC-2 Account Management |
| Remote access | A.6.7 Remote working | CC6.1 Logical access controls | PR.AA-03 | AC-17 Remote Access |
| Separation of duties | A.5.3 Segregation of duties | CC6.3 Role-based access | PR.AA-05 | AC-5 Separation of Duties |

**Superset Control:** NIST 800-53 AC family (most granular). Audit AC controls and map results to all four standards.

### 3.2 Encryption and Data Protection

| Control Concern | ISO 27001:2022 | SOC 2 (TSC) | NIST CSF 2.0 | NIST 800-53 Rev 5 |
|----------------|----------------|-------------|---------------|-------------------|
| Encryption at rest | A.8.24 Use of cryptography | CC6.1 Encryption controls | PR.DS-01 | SC-28 Protection of Information at Rest |
| Encryption in transit | A.8.24 Use of cryptography | CC6.1 Encryption controls | PR.DS-02 | SC-8 Transmission Confidentiality |
| Key management | A.8.24 Use of cryptography | CC6.1 Key management | PR.DS-01 | SC-12 Cryptographic Key Management |
| Data classification | A.5.12 Classification of information | CC6.5 Data classification | ID.AM-07 | RA-2 Security Categorization |
| Data retention/disposal | A.8.10 Information deletion | CC6.5 Data retention | PR.DS-10 | MP-6 Media Sanitization |

**Superset Control:** NIST 800-53 SC family for encryption; RA-2 and MP-6 for classification/retention. ISO 27001 A.8.24 provides the broadest single-control coverage for cryptography.

### 3.3 Incident Response

| Control Concern | ISO 27001:2022 | SOC 2 (TSC) | NIST CSF 2.0 | NIST 800-53 Rev 5 |
|----------------|----------------|-------------|---------------|-------------------|
| IR plan | A.5.24 IR planning and preparation | CC7.3 Incident detection | RS.MA-01 | IR-1 IR Policy and Procedures |
| IR detection | A.5.25 Assessment of information security events | CC7.2 Monitoring | DE.CM-01 | IR-4 Incident Handling |
| IR containment | A.5.26 Response to incidents | CC7.4 Incident response | RS.MI-01 | IR-4 Incident Handling |
| IR communication | A.5.26 Response to incidents | CC7.4 External communication | RS.CO-02 | IR-6 Incident Reporting |
| Post-incident review | A.5.27 Learning from incidents | CC7.5 Remediation | RC.RP-01 | IR-4 Incident Handling |
| IR testing | A.5.24 IR testing | CC7.3 Incident procedures | RS.MA-03 | IR-3 IR Testing |

**Superset Control:** NIST CSF RS (Respond) function provides the most structured lifecycle. NIST 800-53 IR family provides the most granular controls.

### 3.4 Change Management

| Control Concern | ISO 27001:2022 | SOC 2 (TSC) | NIST CSF 2.0 | NIST 800-53 Rev 5 |
|----------------|----------------|-------------|---------------|-------------------|
| Change control process | A.8.32 Change management | CC8.1 Change management | PR.IP-04 (implied) | CM-3 Configuration Change Control |
| Change authorization | A.8.32 Change management | CC8.1 Authorization | PR.IP-04 (implied) | CM-3 Configuration Change Control |
| Change testing | A.8.29 Security testing in dev | CC8.1 Testing and approval | PR.IP-04 (implied) | CM-4 Impact Analyses |
| Emergency changes | A.8.32 Change management | CC8.1 Emergency changes | RS.MA-02 | CM-3 Configuration Change Control |
| Configuration baseline | A.8.9 Configuration management | CC8.1 Baseline configuration | PR.IP-01 (implied) | CM-2 Baseline Configuration |

**Superset Control:** NIST 800-53 CM family. ISO 27001 A.8.32 covers broadly. ISO 29148 Change Control (when active) adds requirements-specific change management on top.

### 3.5 Risk Management

| Control Concern | ISO 27001:2022 | SOC 2 (TSC) | NIST CSF 2.0 | NIST 800-53 Rev 5 |
|----------------|----------------|-------------|---------------|-------------------|
| Risk assessment | A.5.1 (Clause 6.1) Risk assessment | CC3.2 Risk assessment | ID.RA-03 | RA-3 Risk Assessment |
| Risk treatment | Clause 6.1.3 Risk treatment | CC3.2 Risk mitigation | ID.RA-06 | RA-7 Risk Response |
| Risk monitoring | Clause 9.1 Monitoring | CC4.1 Monitoring activities | GV.SC-09 | CA-7 Continuous Monitoring |
| Risk register | Clause 6.1.2 Risk register | CC3.2 Risk documentation | ID.RA-04 | RA-3 Risk Assessment |

**Superset Control:** ISO 27001 Clause 6.1 provides the most comprehensive risk framework. NIST CSF GV/ID functions provide category-level mapping.

---

## 4. Deduplication Strategy

### Step 1: Identify Control Overlap

For each pair of active standards, use the mapping tables above to find controls that address the same concern.

### Step 2: Determine the Superset Control

The superset control is the one that, when fully satisfied, automatically satisfies the overlapping controls in other standards. Selection criteria:

| Criterion | Description |
|-----------|-------------|
| **Granularity** | Prefer the most granular control (covers more specific sub-requirements). |
| **Normative strength** | Prefer SHALL over SHOULD over MAY. |
| **Evidence requirements** | Prefer the control that demands the most rigorous evidence. |
| **Scope** | Prefer the control with the broadest scope. |

### Step 3: Audit the Superset Control

Perform the audit against the superset control's requirements. Document all evidence per the requirements of the most stringent standard.

### Step 4: Map Results

```markdown
## Harmonized Finding

**Primary Control:** NIST 800-53 AC-6 (Least Privilege)
**Mapped Controls:**
  - ISO 27001:2022 A.8.2 (Privileged access rights) --> PASS
  - SOC 2 CC6.3 (Role-based access) --> PASS
  - NIST CSF PR.AA-05 (Least privilege) --> PASS
  - NIST 800-53 AC-6 (Least privilege) --> PASS

**Assessment:** Single audit of AC-6 satisfies all four mapped controls.
**Evidence:** <shared evidence reference>
```

### Step 5: Report Per-Standard

Even though the audit was performed once, results are reported in each standard's section of the compliance report so stakeholders reviewing a specific standard see complete coverage.

---

## 5. Conflict Resolution

When standards disagree on the same topic, apply these resolution rules in order.

### Resolution Priority

1. **Regulatory mandate takes precedence.** If one standard is legally required (e.g., PCI DSS for payment processing), its requirements override advisory standards on the same topic.

2. **More stringent requirement wins.** If both standards are advisory or both are mandatory, apply the more stringent control. The less stringent control is automatically satisfied.

3. **Domain-specific standard wins in its domain.** ISO 29148 governs requirements engineering. ISO 27001 governs information security. When a control falls squarely in one domain, that domain's standard is authoritative.

4. **Document the conflict.** Record the conflict in the harmonization log:

```markdown
## Conflict Record

- **Conflict ID:** CONF-<seq>
- **Standards:** <standard A> vs <standard B>
- **Control Concern:** <description>
- **Standard A Requires:** <requirement>
- **Standard B Requires:** <requirement>
- **Resolution:** <which requirement is applied and why>
- **Risk:** <risk of not satisfying the overridden requirement>
```

### Common Conflict Patterns

| Conflict | Example | Resolution |
|----------|---------|------------|
| Encryption strength | Standard A requires AES-128, Standard B requires AES-256 | Apply AES-256 (more stringent). |
| Password length | Standard A requires 8 characters, Standard B requires 12 | Apply 12 characters (more stringent). |
| Review frequency | Standard A requires annual review, Standard B requires quarterly | Apply quarterly (more frequent). |
| Data retention | Standard A requires 1 year retention, Standard B requires 7 years | Apply 7 years, unless regulatory conflict exists. Document. |
| Scoping | Standard A includes all systems, Standard B includes only production | Apply all systems (broader scope). |

---

## 6. Placeholder Structure for Future Standards

When a new standard is added to the module, its harmonization mappings should be added to this document following this template.

### Template: New Standard Mapping Section

```markdown
### X.X <Control Domain Name>

| Control Concern | <New Standard> | ISO 27001:2022 | SOC 2 (TSC) | NIST CSF 2.0 | NIST 800-53 Rev 5 |
|----------------|----------------|----------------|-------------|---------------|-------------------|
| <concern 1> | <clause/control> | <mapped control> | <mapped TSC> | <mapped function> | <mapped control> |
| <concern 2> | <clause/control> | <mapped control> | <mapped TSC> | <mapped function> | <mapped control> |

**Superset Control:** <identified superset with rationale>
```

### Standards Pending Integration

The following standards have been identified for future integration. Their harmonization mappings should be created when they are activated.

| Standard | Primary Domain | Expected Overlap Areas |
|----------|---------------|----------------------|
| OWASP ASVS 4.x | Application security | Authentication, session management, input validation, cryptography |
| CMMI-DEV v2.0 | Process maturity | Requirements management, verification, validation, configuration management |
| PCI DSS v4.0 | Payment security | Access control, encryption, logging, vulnerability management, network security |
| HIPAA Security Rule | Healthcare data | Access control, audit controls, integrity controls, transmission security |
| FedRAMP | US government cloud | Inherits NIST 800-53 -- near-complete overlap with existing NIST mappings |
| ISO 25010:2023 | Software quality | Quality characteristics overlap with ISO 29148 quality criteria |
