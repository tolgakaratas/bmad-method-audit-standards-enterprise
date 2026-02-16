# Requirement Patterns

Reference guide for identifying well-formed requirements, detecting anti-patterns, and rewriting deficient requirements into compliant form. Based on ISO 29148:2018 requirement quality characteristics.

---

## 1. Good Requirement Patterns

A well-formed requirement is **unambiguous**, **testable**, **traceable**, **complete**, **consistent**, **feasible**, and **singular** (addresses one concern).

### Pattern 1: Functional Action

```
The system shall [verb] [object] [measurable condition].
```

**Examples:**

- "The system shall encrypt all data at rest using AES-256 encryption."
- "The system shall generate a PDF invoice for each completed order."
- "The system shall validate email addresses against RFC 5322 format before accepting registration."
- "The system shall log all authentication attempts with timestamp, IP address, and result."

### Pattern 2: Conditional Behavior

```
When [condition], the system shall [action] within [time constraint].
```

**Examples:**

- "When a user submits a login form with invalid credentials, the system shall display an error message within 1 second."
- "When system CPU utilization exceeds 80% for 5 consecutive minutes, the system shall trigger an auto-scaling event within 60 seconds."
- "When a payment transaction fails, the system shall retry the transaction up to 3 times with exponential backoff starting at 1 second."
- "When a session has been idle for 30 minutes, the system shall terminate the session and redirect the user to the login page."

### Pattern 3: Capacity and Scalability

```
The system shall support [N] concurrent [users/transactions/connections] [under specified conditions].
```

**Examples:**

- "The system shall support 10,000 concurrent authenticated users with response times under 500ms at p95."
- "The system shall process at least 500 payment transactions per second during peak load."
- "The system shall maintain up to 50,000 concurrent WebSocket connections per server instance."
- "The system shall store up to 10TB of document data with retrieval times under 200ms for indexed queries."

### Pattern 4: Quality Attribute with Metric

```
The system shall achieve [metric] of [value] when measured by [method] under [conditions].
```

**Examples:**

- "The system shall achieve 99.9% uptime measured monthly, excluding scheduled maintenance windows."
- "The system shall achieve a Lighthouse accessibility score of 90 or above on all public-facing pages."
- "The system shall achieve a mean time to recovery (MTTR) of less than 15 minutes for any single-component failure."
- "The system shall achieve code coverage of at least 80% as measured by branch coverage analysis."

### Pattern 5: Constraint

```
The system shall [not] [action/state] [boundary condition].
```

**Examples:**

- "The system shall not store plaintext passwords under any circumstances."
- "The system shall not exceed 2GB of memory usage per application instance under normal operating conditions."
- "The system shall not expose internal error details (stack traces, database queries) in user-facing error messages."
- "The system shall comply with GDPR Article 17 (right to erasure) for all personal data."

### Pattern 6: Interface

```
The system shall [provide/accept] [data/interface] [format/protocol] [for/from] [external system/actor].
```

**Examples:**

- "The system shall provide a RESTful API conforming to OpenAPI 3.0 specification for all client interactions."
- "The system shall accept CSV and JSON file formats for bulk data import operations."
- "The system shall transmit audit events to the SIEM system via syslog protocol (RFC 5424)."
- "The system shall expose a webhook endpoint accepting JSON payloads for third-party integration events."

---

## 2. Bad Requirement Patterns (Anti-Patterns)

### Anti-Pattern 1: Vague/Unmeasurable

**Indicator:** No quantitative measure. Uses subjective terms.

| Bad Requirement | Problem | Rewritten Requirement |
|----------------|---------|----------------------|
| "The system should be fast." | No measurable threshold. "Fast" is subjective. | "The system shall respond to search queries within 200ms at p95 under a load of 1,000 concurrent users." |
| "The system shall have high availability." | "High" is undefined. | "The system shall achieve 99.95% availability measured monthly, with no single outage exceeding 15 minutes." |
| "The system should be secure." | "Secure" against what, to what degree? | "The system shall pass OWASP Top 10 vulnerability assessment with zero critical or high findings." |
| "The system shall provide good performance." | Entirely subjective. | "The system shall render the dashboard page within 2 seconds on a 4G mobile connection." |

### Anti-Pattern 2: Compound Requirement

**Indicator:** Contains "and" or "or" joining distinct behaviors. Fails the singularity test.

| Bad Requirement | Problem | Rewritten Requirements |
|----------------|---------|----------------------|
| "The system shall authenticate users and log all access attempts." | Two distinct functions joined. If auth works but logging fails, what is the test result? | **FR-1:** "The system shall authenticate users via username/password or SSO." **FR-2:** "The system shall log all access attempts including timestamp, user ID, and result." |
| "The system shall validate input data and sanitize it before storage." | Validation and sanitization are separate concerns. | **FR-1:** "The system shall validate all input data against defined schema rules before processing." **FR-2:** "The system shall sanitize all input data to prevent injection attacks before storage." |
| "The system shall send email notifications or push notifications based on user preference." | Compound delivery mechanism. | **FR-1:** "The system shall send email notifications for configured events." **FR-2:** "The system shall send push notifications for configured events." **FR-3:** "The system shall deliver notifications via the channel selected in user preferences." |

### Anti-Pattern 3: Implementation-Specific

**Indicator:** Names specific technologies, libraries, or implementation approaches when the requirement should describe WHAT, not HOW.

| Bad Requirement | Problem | Rewritten Requirement |
|----------------|---------|----------------------|
| "Use Redis for caching." | Dictates technology. What if Redis is not the best choice? | "The system shall cache frequently accessed data with retrieval latency under 50ms at p99." |
| "The frontend shall be built with React 18." | Constrains technology choice without requirement justification. | "The frontend shall support server-side rendering for initial page loads under 1.5 seconds." |
| "Store user data in PostgreSQL." | Dictates database technology. | "The system shall persist user data in a relational database supporting ACID transactions." |
| "Use JWT tokens for authentication." | Dictates mechanism. | "The system shall issue stateless, cryptographically signed authentication tokens with configurable expiration." |

**Note:** Implementation-specific requirements are acceptable when the technology IS the requirement (e.g., "The system shall integrate with the existing Oracle ERP system via its published SOAP API").

### Anti-Pattern 4: Untestable

**Indicator:** No way to objectively determine if the requirement is met.

| Bad Requirement | Problem | Rewritten Requirement |
|----------------|---------|----------------------|
| "The system shall be user-friendly." | How do you test "user-friendly"? | "95% of test users shall complete the checkout flow within 3 minutes without external assistance, as measured in usability testing." |
| "The system shall be intuitive." | Subjective perception. | "New users shall achieve task completion on the primary workflow within 2 attempts, as measured during onboarding usability tests." |
| "The system shall be robust." | Undefined criteria. | "The system shall continue operating with degraded functionality when any single downstream dependency is unavailable for up to 30 minutes." |
| "The system shall be maintainable." | No measurable threshold. | "The average time to implement a new CRUD endpoint shall not exceed 4 developer-hours, as measured across the last 10 implemented endpoints." |

### Anti-Pattern 5: Incomplete

**Indicator:** Missing critical detail needed for implementation or testing.

| Bad Requirement | Problem | Rewritten Requirement |
|----------------|---------|----------------------|
| "The system shall support user roles." | Which roles? What permissions? | "The system shall support the following roles with associated permissions: Admin (full CRUD on all entities), Editor (CRUD on content), Viewer (read-only)." |
| "The system shall handle errors gracefully." | What errors? What constitutes "graceful"? | "The system shall return structured error responses (JSON with error code, message, and correlation ID) for all 4xx and 5xx HTTP responses." |
| "The system shall integrate with third-party services." | Which services? What data? What protocol? | "The system shall integrate with Stripe Payment API v2023-10 for processing credit card payments, supporting charges, refunds, and dispute webhooks." |

### Anti-Pattern 6: Aspirational / Non-Committal

**Indicator:** Uses weak language that avoids commitment.

| Bad Requirement | Problem | Rewritten Requirement |
|----------------|---------|----------------------|
| "The system should try to minimize latency." | "Try to" removes obligation. | "The system shall achieve API response latency under 300ms at p95." |
| "The system could potentially support mobile." | "Could potentially" is non-committal. | "The system shall provide a responsive web interface that functions on viewports 320px and wider." |
| "Ideally, the system would support offline mode." | "Ideally" means it is not a requirement. | Either make it a requirement: "The system shall support offline read access to cached data" or remove it. |

---

## 3. Ambiguity Indicators

The following words and phrases are flags for ambiguous requirements. When encountered during an audit, each instance MUST be evaluated and either rewritten or explicitly justified.

### Category 1: Subjective Qualifiers (Always Flag)

These words have no objective, measurable meaning:

- "appropriate"
- "adequate"
- "reasonable"
- "good"
- "fast"
- "easy"
- "intuitive"
- "robust"
- "flexible"
- "scalable" (without metrics)
- "user-friendly"
- "seamless"
- "modern"
- "state-of-the-art"
- "best-in-class"
- "enterprise-grade"

### Category 2: Open-Ended Qualifiers (Always Flag)

These phrases create unbounded scope or undefined conditions:

- "etc."
- "and so on"
- "such as" (when used as the only specification)
- "and/or"
- "as needed"
- "if possible"
- "as appropriate"
- "when required"
- "if applicable"
- "including but not limited to"
- "among others"
- "for example" (when used as the only specification)

### Category 3: Vague Verbs (Flag When Unqualified)

These verbs are acceptable only when followed by specific, measurable details:

- "support" -- support what, how, to what degree?
- "handle" -- handle what conditions, with what outcome?
- "manage" -- manage what, with what capabilities?
- "process" -- process what input, producing what output, under what constraints?
- "provide" -- provide what, to whom, in what format?
- "enable" -- enable what capability, for whom?
- "facilitate" -- too vague in almost all contexts; replace with specific action
- "leverage" -- replace with the actual action being performed
- "utilize" -- replace with "use" and specify what is being used and how
- "ensure" -- replace with the specific verification mechanism

### Category 4: Temporal Ambiguity (Flag When Unqualified)

- "quickly"
- "promptly"
- "in a timely manner"
- "real-time" (define: <100ms? <1s? <5s?)
- "near real-time" (define the actual acceptable delay)
- "immediately" (define: synchronous? <100ms? before response returns?)
- "periodically" (define the period)

---

## 4. Rewriting Techniques

### Technique 1: Quantification

Replace subjective terms with measurable thresholds.

```
Before: "The system shall respond quickly."
After:  "The system shall respond to API requests within 200ms at p95
         under a load of 5,000 concurrent users."
```

**Steps:**
1. Identify the quality being described ("quickly" = response time).
2. Determine the appropriate metric (milliseconds at a percentile).
3. Define the conditions under which the metric applies (load level).
4. Set a specific threshold based on user needs or industry benchmarks.

### Technique 2: Decomposition

Split compound requirements into singular, independently testable requirements.

```
Before: "The system shall authenticate users, authorize access, and log
         all security events."
After:  FR-SEC-001: "The system shall authenticate users via [mechanism]."
        FR-SEC-002: "The system shall authorize access based on role-based
                     access control (RBAC) with [defined roles]."
        FR-SEC-003: "The system shall log all authentication and
                     authorization events with [specified fields]."
```

**Steps:**
1. Identify all distinct behaviors joined by "and"/"or".
2. Create a separate requirement for each behavior.
3. Assign each its own unique identifier.
4. Verify each can be independently tested.

### Technique 3: Contextualization

Add missing context (who, what, when, where, how much).

```
Before: "The system shall handle errors."
After:  "When a downstream service returns a 5xx error, the system shall
         retry the request up to 3 times with exponential backoff (1s, 2s, 4s),
         then return a structured error response to the caller with error code
         503 and a correlation ID for debugging."
```

**Steps:**
1. Ask: Who triggers it? What triggers it? What are the inputs?
2. Ask: What is the expected output/behavior?
3. Ask: Under what conditions? What are the boundary cases?
4. Ask: What are the failure modes and how should each be handled?

### Technique 4: Boundary Definition

Replace open-ended qualifiers with explicit boundaries.

```
Before: "The system shall support various file formats including PDF, etc."
After:  "The system shall accept the following file formats for document
         upload: PDF, DOCX, XLSX, PNG, and JPG. Maximum file size: 50MB.
         All other formats shall be rejected with error code FILE_FORMAT_UNSUPPORTED."
```

**Steps:**
1. Enumerate all items instead of using "etc." or "including but not limited to".
2. Define explicit boundaries (maximum, minimum, allowed set).
3. Define behavior for items outside the boundary.

### Technique 5: Abstraction (for Implementation-Specific)

Replace technology names with the capability they provide.

```
Before: "The system shall use Kafka for message processing."
After:  "The system shall process asynchronous events via a durable message
         broker supporting at-least-once delivery, message ordering within
         partitions, and throughput of 10,000 messages per second."
```

**Steps:**
1. Identify the technology named.
2. Determine what capability that technology provides.
3. Express the requirement in terms of the capability and its measurable characteristics.
4. Exception: Keep technology names when integration with that specific technology IS the requirement.

---

## 5. Quantification Strategies for Quality Attributes

### Performance

| Attribute | Metric | Example Threshold |
|-----------|--------|------------------|
| Response time | Milliseconds at percentile | < 200ms at p95 |
| Throughput | Transactions per second | > 1,000 TPS |
| Latency | End-to-end milliseconds | < 500ms e2e |
| Page load | Seconds (e.g., Largest Contentful Paint) | < 2.5s LCP |

### Availability

| Attribute | Metric | Example Threshold |
|-----------|--------|------------------|
| Uptime | Percentage per period | 99.95% monthly |
| Max outage duration | Minutes | < 15 min single outage |
| Recovery time | Minutes (MTTR) | < 30 min MTTR |
| Recovery point | Minutes of data loss (RPO) | < 5 min RPO |

### Scalability

| Attribute | Metric | Example Threshold |
|-----------|--------|------------------|
| Concurrent users | Count | 10,000 concurrent |
| Data volume | Bytes / records | 10TB / 1B records |
| Growth rate | Percentage per period | 20% monthly growth |
| Horizontal scaling | Instance count | Auto-scale to 50 instances |

### Security

| Attribute | Metric | Example Threshold |
|-----------|--------|------------------|
| Vulnerability scan | Finding count by severity | Zero critical/high findings |
| Encryption | Algorithm and key size | AES-256 at rest, TLS 1.3 in transit |
| Authentication | Method and factor count | Multi-factor authentication required |
| Audit logging | Retention period | 90 days online, 7 years archive |

### Usability

| Attribute | Metric | Example Threshold |
|-----------|--------|------------------|
| Task completion | Percentage of users | 95% complete within 3 min |
| Error rate | Errors per task | < 0.5 errors per task |
| Learnability | Attempts to proficiency | Proficient within 2 attempts |
| Accessibility | WCAG level | WCAG 2.1 AA compliant |

### Maintainability

| Attribute | Metric | Example Threshold |
|-----------|--------|------------------|
| Code complexity | Cyclomatic complexity | < 15 per function |
| Test coverage | Branch coverage percentage | > 80% branch coverage |
| Deployment frequency | Deployments per period | Daily deployments capable |
| Mean time to implement | Hours per standard change | < 4 hours per CRUD endpoint |
