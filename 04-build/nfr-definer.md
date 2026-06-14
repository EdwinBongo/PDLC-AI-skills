---
name: nfr-definer
stage: Build
activity: Review non-functional requirements
version: 1.0
tone: Analyst — precise, engineering-ready, constraint-aware
outputs: NFR document + tracker-ready NFR stories (story-writer format) + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# nfr-definer

A skill for producing a structured non-functional requirements document covering all NFR categories — performance, scalability, availability, reliability, security, accessibility, maintainability, and observability. Asks for organisational baselines upfront, works through each category systematically, flags targets that need to be agreed before build, and produces tracker-ready NFR stories in `story-writer` format with Gherkin acceptance criteria.

---

## Purpose

Non-functional requirements are the requirements that make a product work in production — and the ones most consistently underdefined before build begins. Teams define what the system does. They leave implicit how fast it must respond, how many concurrent users it must support, what happens when it fails, how it must recover, and who can access what. Engineering discovers these requirements mid-sprint when they become constraints on a design decision — or post-launch when they become incidents.

This skill defines them explicitly before build. It works through each NFR category, applies the organisation's standard baselines where they exist, asks for targets where they don't, and flags every target that still needs to be agreed so there are no surprises during planning. The output is a document engineering can implement from and a set of tracker stories that make NFR requirements testable.

---

## When to use

Use this skill during the technical architecture work of solution design — after `system-context-mapper` has established the system boundary and containers, and ideally after key architecture decisions have been recorded in `architecture-decision-recorder`. The NFR document informs sprint planning and the pre-build confirmation checklist in `handoff-packager`.

---

## Accepted input formats

**1. `system-context-mapper` AI-ready `.md` (recommended)**
The container list and external dependencies inform which NFR categories are most relevant and what the performance, availability, and security requirements apply to.

**2. `architecture-decision-recorder` outputs (optional)**
Architecture decisions often constrain NFRs — an async event pattern constrains reliability requirements; a chosen database affects scalability targets. Providing ADRs helps the skill identify where NFR targets are already shaped by technical decisions.

**3. `user-needs-documenter` AI-ready `.md` (optional)**
Accessibility requirements and regulatory constraints inform the security and accessibility NFR categories.

**4. Proof-of-concept findings (optional)**
POC results — particularly any conditions on the confirmed architecture option — inform performance and reliability targets.

**5. Description of the solution**
If upstream outputs are not available, describe the solution, its expected user volume, and any known performance or reliability requirements. The skill will ask structured clarifying questions before producing the NFR document.

---

## How to use

### Step 1 — Provide inputs
Paste upstream outputs or describe the solution. The skill reads everything before responding.

### Step 2 — Confirm organisational baselines

Before working through the NFR categories, the skill asks for the organisation's standard baselines. These are the minimum requirements that apply to all solutions unless explicitly overridden.

> **What are your organisation's standard NFR baselines?**
>
> Provide your standard baselines for any or all of the following. The skill will apply them as defaults and ask you to confirm or override per category.
>
> | Category | Baseline to provide |
> |----------|-------------------|
> | Availability | [e.g. "99.5% uptime SLA, excluding planned maintenance windows of up to 4 hours per month"] |
> | Performance | [e.g. "Page response time ≤ 3 seconds at P95 under normal load"] |
> | Security | [e.g. "All APIs must be authenticated. No PII in logs. OWASP Top 10 compliance required."] |
> | Accessibility | [e.g. "WCAG 2.2 AA minimum for all customer-facing digital products"] |
> | Data retention | [e.g. "Customer data retained for the period required by applicable regulation"] |
> | Disaster recovery | [e.g. "RTO ≤ 4 hours, RPO ≤ 1 hour for all production systems"] |
>
> Leave blank any category where no organisational baseline exists — the skill will ask for targets for that category specifically.

### Step 3 — Confirm solution context

> **Solution context — please confirm**
>
> - **Solution:** [What is being built]
> - **Expected user volume:** [Inferred or asked — e.g. "Peak concurrent users", "Requests per day"]
> - **Criticality:** [Low / Medium / High / Mission-critical — affects reliability and recovery targets]
> - **Data sensitivity:** [Low / Medium — personal data / High — financial or health data]
> - **Regulatory context:** [From user-needs-documenter — jurisdiction, domain, applicable regulations]
> - **Containers in scope:** [From system-context-mapper — what NFRs apply to]

### Step 4 — Work through NFR categories

The skill works through each category in sequence, presenting the proposed target for confirmation before moving to the next. For each category:

> **[Category name]**
>
> **Organisational baseline:** [Applied / None — targets to be defined]
>
> **Proposed target for this solution:**
> [Target — derived from baseline, solution context, and upstream outputs]
>
> **Rationale:**
> [Why this target — e.g. "Peak concurrent users of ~500 at end-of-month billing peak, based on historical traffic data. P95 at 500 users requires [n] API response time target to stay within the 3-second page load baseline."]
>
> **Open items:**
> [Any aspect of this category where a target cannot yet be defined — e.g. "Peak volume during a promotional sale event is not yet estimated. This affects the scalability ceiling. Confirm with the business before sprint planning."]
>
> Confirm this target, adjust it, or flag it as "To be agreed" before the skill moves to the next category.

### Step 5 — Review the NFR document and stories

The skill produces the complete NFR document and tracker-ready stories for review. You can:
- Adjust individual targets
- Add a requirement the skill missed
- Mark additional items as "To be agreed"
- Ask for a story's acceptance criteria to be strengthened

### Step 6 — Request outputs

- *"Give me the NFR document"* — complete NFR document in `.md`
- *"Give me the stories"* — NFR stories in story-writer format
- *"Give me the AI-ready .md"* — structured output for carry-forward
- *"Give me everything"*

---

## Output format — NFR document

```markdown
# Non-functional requirements — [Solution name]
[Date] · Criticality: [Low / Medium / High / Mission-critical] · Data sensitivity: [Low / Medium / High]
Organisational baselines applied: [Yes — list / No — all targets defined from scratch]

---

## NFR summary

| Category | Target | Status | Story |
|----------|--------|--------|-----------|
| Performance | [Summary target] | ✓ Agreed / ⚠ To be agreed | NFR-[n] |
| Scalability | [Summary target] | ✓ / ⚠ | NFR-[n] |
| Availability | [Summary target] | ✓ / ⚠ | NFR-[n] |
| Reliability | [Summary target] | ✓ / ⚠ | NFR-[n] |
| Security | [Summary target] | ✓ / ⚠ | NFR-[n] |
| Accessibility | [Summary target] | ✓ / ⚠ | NFR-[n] |
| Maintainability | [Summary target] | ✓ / ⚠ | NFR-[n] |
| Observability | [Summary target] | ✓ / ⚠ | NFR-[n] |

**Items to agree before build:** [n — list categories with ⚠ status]

---

## Performance

**Target:** [Specific, measurable — e.g. "API response time ≤ 500ms at P95 under normal load (up to 200 concurrent users). Page load time ≤ 3 seconds at P95 on a 4G mobile connection."]

**Applies to:** [Which containers — from system-context-mapper]

**Measurement method:** [How this will be verified — e.g. "Load test with k6 against staging environment at 200 concurrent virtual users. Baseline measurement before and after each major release."]

**Baseline applied:** [Organisational baseline / Solution-specific — reason]

**Open items:**
- [e.g. "Peak volume during a promotional sale event not yet estimated — target may need upward revision. Owner: [PM]. By: [date before sprint planning]."]

---

## Scalability

**Target:** [e.g. "System must support up to [n] concurrent users at peak without degradation beyond the performance targets above. Must scale horizontally without architectural changes up to [n × 3] concurrent users."]

**Applies to:** [Which containers]

**Scaling approach:** [e.g. "Horizontal auto-scaling via the cloud platform's managed app service — confirmed viable in POC. Scaling triggers: CPU > 70% for 2 minutes, or request queue depth > 100."]

**Peak load estimate:** [e.g. "Normal: ~200 concurrent users. Peak (end-of-month): ~500 concurrent users. Ceiling: 1,500 concurrent users before architectural changes are needed."]

**Baseline applied:** [Organisational baseline / Solution-specific]

**Open items:**
- [Any unresolved scalability question]

---

## Availability

**Target:** [e.g. "99.5% uptime measured monthly, excluding planned maintenance. Maximum unplanned downtime: 3.6 hours per month."]

**Planned maintenance window:** [e.g. "Sundays 02:00–04:00 local time. Customer-facing notice required 48 hours in advance."]

**Applies to:** [Which containers — note if different targets apply to different containers]

**Baseline applied:** [Organisational baseline — [baseline text] / Solution-specific — reason]

**Open items:**
- [Any unresolved availability question — e.g. "Order submission during maintenance window: can customers start an order that completes after the window opens? Confirm with PM."]

---

## Reliability

**Recovery targets:**

| Target | Value | Applies to |
|--------|-------|------------|
| RTO (Recovery Time Objective) | [e.g. ≤ 4 hours] | [All production containers] |
| RPO (Recovery Point Objective) | [e.g. ≤ 1 hour] | [Database — order submissions] |
| MTTR (Mean Time to Recover) | [e.g. ≤ 2 hours target] | [All production containers] |

**Error rate target:** [e.g. "API error rate ≤ 0.1% under normal load. Errors exceeding this threshold trigger an alert within 5 minutes."]

**Failure mode handling:** [How the system behaves when components fail — e.g. "If the fulfilment service is unavailable, order submissions are queued in the managed message queue. Queue processing resumes automatically when the fulfilment service recovers. Customer receives confirmation that the order is received and being processed."]

**Baseline applied:** [Organisational baseline / Solution-specific]

---

## Security

**Authentication:** [e.g. "All customer-facing API endpoints require authentication via [identity provider]. Internal API-to-API calls use mutual TLS. No unauthenticated endpoints in production."]

**Authorisation:** [e.g. "Role-based access control. Customers can only access their own account and order data. Support agents can access only the records assigned to them. No cross-customer data access."]

**Data in transit:** [e.g. "All data in transit encrypted via TLS 1.2 minimum. TLS 1.0 and 1.1 disabled."]

**Data at rest:** [e.g. "All PII encrypted at rest using AES-256. Database encryption enabled. Backup encryption required."]

**PII handling:** [e.g. "PII must not appear in application logs. Log masking required for account numbers, names, and contact details. Confirmed as a regulatory requirement under applicable data-protection law."]

**OWASP compliance:** [e.g. "OWASP Top 10 compliance required. Security testing (DAST) required before production deployment."]

**Regulatory constraints:** [From user-needs-documenter — jurisdiction and domain specific — e.g. "Applicable data-protection law requires data residency in [region] for personal information. All data stores must be hosted in [region] cloud regions."]

**InfoSec sign-off:** [Required — per design-sign-off-router / Not required — rationale]

**Baseline applied:** [Organisational baseline / Solution-specific]

---

## Accessibility

**Standard:** [e.g. "WCAG 2.2 AA minimum for all customer-facing screens. Applies to web application and any email communications."]

**Assistive technology support:** [e.g. "Screen readers: NVDA + Chrome (Windows), VoiceOver + Safari (iOS). Keyboard navigation: full keyboard access required for all interactive elements. Minimum touch target: 44×44px."]

**Testing requirement:** [e.g. "Automated accessibility testing (axe-core) integrated into CI pipeline. Manual screen reader testing required before production deployment of each major screen."]

**Regulatory:** [e.g. "Where local accessibility legislation applies to the deployment region, compliance is required. Broader accessibility standards apply as a team baseline across all regions."]

**Baseline applied:** [Organisational baseline — WCAG 2.2 AA / Solution-specific additions noted above]

---

## Maintainability

**Code standards:** [e.g. "All code must meet the team's defined linting and formatting standards. Code review required before merge. No direct commits to main."]

**Test coverage:** [e.g. "Unit test coverage ≥ 80% for API layer. Integration tests required for all external system integrations. End-to-end tests required for the primary order submission flow."]

**Documentation:** [e.g. "All public API endpoints must have OpenAPI documentation. Architecture decisions documented in ADRs. README maintained for all repositories."]

**Dependency management:** [e.g. "No dependencies with known critical CVEs. Dependency scanning integrated into CI pipeline. All dependencies reviewed for licence compliance before adoption."]

**Baseline applied:** [Organisational baseline / Solution-specific]

---

## Observability

**Logging:** [e.g. "Structured JSON logging for all containers. Log levels: ERROR for production failures, WARN for degraded performance, INFO for significant events. No PII in logs."]

**Metrics:** [e.g. "API response time (P50, P95, P99), error rate, request volume, queue depth (for async pattern). Emitted to [monitoring platform]."]

**Tracing:** [e.g. "Distributed tracing across all containers using [tracing library]. Trace IDs propagated through async event payloads for end-to-end order tracking."]

**Alerting:** [e.g. "Alert on: error rate > 0.5% for 5 minutes / API P95 > 1 second for 5 minutes / queue depth > 500 for 10 minutes. On-call rotation confirmed with engineering lead before go-live."]

**Dashboard:** [e.g. "Operational dashboard required before go-live — showing real-time error rate, response time, and queue depth. Accessible to engineering and PM."]

**Baseline applied:** [Organisational baseline / Solution-specific]

---

## Open items — must be agreed before sprint planning

| # | Item | Category | Owner | By when |
|---|------|----------|-------|---------|
| 1 | [Open item] | [Category] | [Owner] | [Date] |
```

---

## Output format — NFR stories (story-writer format)

One story per NFR category, in `story-writer` format with Gherkin acceptance criteria. Each story can be imported directly via `story-writer` or added to the backlog manually.

```markdown
---

## NFR-[n] — Performance

**Story statement:** As an engineering lead, I want the system to meet defined performance targets so that customers experience acceptable response times under normal and peak load.

**Prioritised requirements**

| ID | Actor | Action (shall) | Object | Condition / Context |
|----|-------|---------------|--------|---------------------|
| REQ-001 | The API | shall respond | to all authenticated requests | within 500ms at P95 under normal load (≤ 200 concurrent users) |
| REQ-002 | The web application | shall load | the initial page | within 3 seconds at P95 on a 4G mobile connection |
| REQ-003 | The engineering team | shall validate | performance targets | via load test with [n] concurrent virtual users before each production deployment |

**Acceptance criteria**

```
Scenario: API response time under normal load
  Given the system is running under normal load (≤ 200 concurrent users)
  When an authenticated request is made to any API endpoint
  Then the response time at P95 is ≤ 500ms

Scenario: API response time under peak load
  Given the system is running under peak load (≤ 500 concurrent users)
  When an authenticated request is made to any API endpoint
  Then the response time at P95 is ≤ 1,000ms
  And the error rate does not exceed 0.5%

Scenario: Load test gate before production deployment
  Given a load test has been run against the staging environment
  When the test simulates [n] concurrent virtual users for [duration]
  Then the P95 response time is ≤ 500ms
  And the error rate is ≤ 0.1%
  And the test results are documented before deployment proceeds
```

**Definition of done**

| Activity | Y/N |
|----------|-----|
| Load test run against staging with confirmed results | |
| Performance targets confirmed with engineering lead | |
| Results documented and linked from this story | |

---

[Repeat for each NFR category]
```

---

## Bias guards

**Aspirational targets**
An NFR target that cannot be verified is not a requirement — it is a wish. The skill requires every target to have a measurement method before it is marked Agreed. "The system must be fast" is not an NFR. "API response time ≤ 500ms at P95 under 200 concurrent users, verified by load test" is.

**Baseline over-reliance**
Organisational baselines are a floor, not a ceiling. If the solution context requires a stricter target than the baseline — for example, a high-criticality payment flow that requires higher availability than the standard SLA — the skill will flag this and ask for the appropriate target. Blindly applying baselines to all solutions produces targets that are wrong for high-criticality or high-volume systems.

**Missing open items**
An NFR document with no open items is either exceptionally complete or hasn't been examined honestly. The skill will flag if common open items — peak volume during extraordinary events, data residency confirmation, alert on-call rotation — are not addressed.

**Untestable acceptance criteria**
Every story acceptance criterion must be testable — observable, measurable, and something QA can verify. "The system is secure" is not testable. "No endpoints accept unauthenticated requests, verified by automated security scan" is. The skill reviews every acceptance criterion before producing the story and will push back on untestable scenarios.

---

## What this skill does not do

- It does not define SLOs and SLAs in detail. That is technical design detail. This skill establishes the targets; technical design detail specifies the measurement and error budget framework.
- It does not configure monitoring or alerting. It specifies what must be monitored and at what thresholds — implementation is an engineering activity.
- It does not conduct a security review. InfoSec sign-off is a separate process routed via `design-sign-off-router`.
- It does not replace an architecture review for complex NFR decisions — for example, if the availability target requires active-active multi-region deployment, that is an architecture decision for `architecture-decision-recorder`.

---

## Quality checklist

Before carrying the NFR document into sprint planning, confirm:

- [ ] Every NFR category has a target — no blank sections
- [ ] Every target has a measurement method — no unverifiable requirements
- [ ] All open items have a named owner and a date — nothing is left as "TBD"
- [ ] Organisational baselines have been applied or explicitly overridden with a reason
- [ ] Every story acceptance criterion is testable — observable and measurable
- [ ] The NFR document has been reviewed by the engineering lead — not just the PM
- [ ] Open items are resolved before sprint planning begins — or their impact on the sprint is documented

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `story-writer` — NFR stories carry forward as backlog items
- `handoff-packager` — NFR document is a required handoff artefact; open items appear in the pre-build checklist
- `architecture-decision-recorder` — NFR targets that require an architecture decision (e.g. active-active deployment for high availability) become ADR inputs
- Technical design detail — SLO/SLA definitions and error budget framework build on the targets established here
