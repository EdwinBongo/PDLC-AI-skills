---
name: runbook-writer
stage: Build
activity: Write runbooks and guides
version: 1.0
tone: Operational — direct, step-by-step, pressure-tested
outputs: Operational runbook (.md + .docx) — incident procedures, failure modes, escalation paths, recovery steps
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# runbook-writer

A prompt for writing operational runbooks that engineers and support teams can actually follow under pressure — not a reference document, a procedure. Takes system documentation, integration specs, and known failure modes and produces step-by-step response procedures with named owners, decision points, and escalation paths.

---

## Purpose

Runbooks written in a rush before launch are written by engineers who know the system perfectly, for engineers who don't. The result is a document that assumes too much, skips the non-obvious steps, and becomes useless the first time someone other than the author needs to use it.

A runbook is only useful if it can be followed under pressure, by someone who may be unfamiliar with the system, at 2am, with a customer impact in progress. That requires a different standard of writing than normal documentation: explicit decision points, no assumed knowledge, named owners, time targets, and tested procedures.

This skill writes to that standard.

---

## When to use

Use this skill before launch. The operational readiness checklist in `launch-plan-definer` requires runbooks to be complete and reviewed by the engineering lead before the launch proceeds.

**Do not use this skill when:**
- The system is not yet built — runbooks can only be written for real failure modes of real systems
- You are documenting how the system works — use `system-doc-writer` for that

---

## Accepted input formats

1. `system-doc-writer` output — system overview, components, integration map
2. `integration-spec-writer` output — error codes, failure modes per integration
3. `dependency-mapper` AI-ready `.md` — external dependencies and their owners
4. `nfr-definer` AI-ready `.md` — SLAs and availability requirements
5. `launch-plan-definer` AI-ready `.md` — rollback triggers and escalation owners
6. Known failure modes, incident history, or engineering notes about what can go wrong
7. Description of the system and its key operational risks

**Tell the skill:**
- Who uses this runbook (on-call engineers / L1 support / both)?
- What are the most likely failure scenarios for this system?

---

## How to use

### Step 1 — Provide inputs

Paste all available inputs and describe the audience and key failure scenarios.

### Step 2 — Failure mode inventory

The skill presents the failure scenarios it will write procedures for:

> **Failure scenarios — draft inventory**
>
> Based on the inputs, the following failure scenarios are likely:
>
> | # | Scenario | Severity | System affected |
> |---|----------|----------|----------------|
> | 1 | Payments API unresponsive | High | Checkout flow — Steps 2–3 |
> | 2 | Account service read timeout | High | All authenticated screens |
> | 3 | Feature flag misconfigured — wrong audience | High | All |
> | 4 | High error rate on order submission | Medium | Step 4 |
> | 5 | Monitoring alert — success metric below threshold | Medium | Reporting |
>
> Add any scenarios that are missing, or adjust severity before procedures are written.

### Step 3 — Procedure depth

For each scenario, the skill writes a procedure at the depth appropriate for the audience. L1 support procedures include explicit decision trees and clear escalation triggers. On-call engineer procedures include diagnostic steps and system-specific commands.

### Step 4 — Review and request output

The skill produces the complete runbook for review. The engineering lead must review before sign-off.

---

## Output format

```markdown
# Operational runbook — [System / initiative name]
Version: [n] · Last reviewed: [Date] · Reviewed by: [Engineering lead name]
On-call contact: [Name / on-call rotation]

---

## Quick reference

| Scenario | Severity | First action | Owner |
|----------|----------|-------------|-------|
| Payments API unresponsive | High | Check [monitoring dashboard] → confirm scope → [Procedure 1] | On-call engineer |
| Account service read timeout | High | Check [monitoring dashboard] → [Procedure 2] | On-call engineer |
| Feature flag misconfigured | High | Confirm audience in [feature flag tool] → [Procedure 3] | PM + On-call engineer |

---

## Procedure 1 — Payments API unresponsive

**Severity:** High
**User impact:** Users cannot complete checkout on Steps 2–3. Checkout flow is blocked.
**SLA:** Respond within [n] minutes of alert. Resolve or escalate within [n] minutes.

### Step 1 — Confirm the issue
- [ ] Check [monitoring dashboard URL] → is the error rate on `/orders` above [n]%?
- [ ] Check [Payments API status page URL] → is the Payments API reporting an incident?
- [ ] Check [logging tool] for recent errors — look for pattern: `[error message pattern]`

**If error rate is above threshold AND Payments API is reporting an incident:**
→ Go to Step 2 (external incident — escalate to vendor)

**If error rate is above threshold AND Payments API is NOT reporting an incident:**
→ Go to Step 3 (internal issue — investigate)

**If error rate is within normal range:**
→ Alert may be a false positive. Monitor for [n] minutes. If error rate returns to normal, close the alert and log the false positive.

### Step 2 — External incident (Payments API down)
- [ ] Confirm the incident on the Payments API status page
- [ ] Notify PM: [Name] via [team channel / on-call tool]
- [ ] Activate the user-facing error state — confirm the error state is showing on Steps 2–3 (not a blank screen or incorrect content)
- [ ] Do not attempt to serve stale or estimated totals — show the error state only
- [ ] Monitor the Payments API status page every [n] minutes
- [ ] When the incident is resolved: confirm error rate returns to normal before closing
- [ ] Log the incident in [incident log location] — duration, user impact, resolution

**Escalate if:** Incident lasts longer than [n] minutes and user impact is significant → notify [Senior contact name] via [channel]

### Step 3 — Internal issue (investigate)
- [ ] Check [logging tool] for the error — what is the error message and stack trace?
- [ ] Check [integration layer logs] — is the request reaching the Payments integration layer?
- [ ] Check recent deployments — was anything deployed in the last [n] hours that could affect this integration?
- [ ] If the issue is in the integration layer: notify on-call engineer [name/rotation] and escalate to [engineering lead]
- [ ] If the issue is in the Payments integration layer configuration: [specific recovery step]

**Time target:** Diagnose and escalate within [n] minutes of alert.

---

## Procedure 2 — Account service read timeout

**Severity:** High
**User impact:** Authenticated users cannot load account data. All screens requiring account information will fail to load.
**SLA:** Respond within [n] minutes.

[Procedure steps following same format]

---

## Procedure 3 — Feature flag misconfigured

**Severity:** High
**User impact:** Wrong audience is receiving access to the product, or the intended audience is excluded.

### Step 1 — Confirm the issue
- [ ] Check [feature flag tool] — confirm current audience criteria against the intended criteria in [dependency-mapper / launch-plan-definer]
- [ ] If the audience is wider than intended (too many users have access): → Step 2 (over-exposure)
- [ ] If the audience is narrower than intended (eligible users are excluded): → Step 3 (under-exposure)

### Step 2 — Over-exposure
- [ ] This is a potential data or compliance issue. Notify PM immediately: [name] via [channel]
- [ ] PM to assess whether the over-exposed audience includes any explicitly excluded segments (excluded regions, restricted account types, ineligible products)
- [ ] If excluded segments are exposed: PM to make rollback decision within [n] minutes — see [rollback procedure in launch-plan-definer]
- [ ] Correct the feature flag criteria — confirm the fix against the intended criteria before applying
- [ ] Log the incident with: duration of over-exposure, estimated number of affected users, PM decision and rationale

### Step 3 — Under-exposure
[Procedure steps]

---

## Rollback procedure

**Decision owner:** [PM name]
**Rollback owner:** [Engineering lead name]
**Maximum time from decision to rollback complete:** [n] hours

### Steps
1. PM confirms rollback decision and notifies [engineering lead] via [channel]
2. Engineering lead disables feature flag for all audiences in [feature flag tool] — do not reduce audience, disable entirely
3. Engineering lead confirms: no users are receiving access to the product
4. PM notifies customer support team via [channel]
5. PM documents: trigger, decision, time, estimated user impact
6. PM and engineering lead agree re-launch timeline

**Do not communicate a rollback to customers** without PM and legal sign-off.

---

## Escalation contacts

| Role | Name | Contact | When to escalate |
|------|------|---------|-----------------|
| PM | [Name] | [Channel / phone] | Feature flag issues, rollback decisions, compliance exposure |
| Engineering lead | [Name] | [Channel / on-call tool] | All High severity incidents |
| [Senior contact] | [Name] | [Contact] | Incidents lasting > [n] minutes with significant user impact |
| Payments API support | [Vendor contact] | [Contact] | Payments API incidents not resolved within [n] minutes |

---

## Monitoring references

| Dashboard | What it shows | URL |
|-----------|-------------|-----|
| [Dashboard name] | Error rates, latency, throughput | [URL] |
| [Dashboard name] | Feature flag audience and activation | [URL] |
| Payments API status | Vendor incident status | [URL] |

---

## Incident log

All incidents must be logged with: date, time, duration, severity, user impact, root cause, and resolution.

Log location: [work tracker / incident tracking tool]
```

---

## Bias guards

**Author knowledge assumption**
Runbooks written by the person who built the system assume knowledge the reader doesn't have. This skill writes for someone unfamiliar with the system — explicit decision points, no skipped steps, named tools and locations.

**Happy path runbook**
A runbook that only covers the procedures for when things go wrong in expected ways is incomplete. The skill asks specifically about unexpected failure modes — the ones that are harder to anticipate but more dangerous when they happen.

**Stale escalation contacts**
Runbooks become dangerous when the escalation contacts are wrong. Every contact in this runbook should be confirmed at the time of writing and reviewed at the time of each major system change.

---

## Data threshold warning

**If no known failure modes are provided:** The skill will infer likely failure modes from the integration specs and system description. The PM or engineering lead must review the failure mode inventory before the procedures are written.

---

## Integration options

**Workspace / wiki:** Publish as the canonical operational runbook page, linked from the system documentation and the launch plan.
**On-call / alerting tool:** Link the runbook in the alert configuration so on-call engineers can access it directly from an alert.
**Team chat:** Pin the quick reference section in the on-call channel.

---

## What this skill does not do

- It does not document how the system works — use `system-doc-writer`
- It does not create monitoring or alerting — it references monitoring and alerting that already exists
- It does not define the rollback decision — that is the PM's decision, documented in `launch-plan-definer`

---

## Quality checklist

- [ ] Every High severity scenario has a procedure
- [ ] Every procedure has explicit decision points — no "investigate as appropriate"
- [ ] Every procedure has a time target for response and resolution
- [ ] Escalation contacts are named and confirmed
- [ ] Rollback procedure is consistent with `launch-plan-definer`
- [ ] Engineering lead has reviewed and confirmed procedures are accurate
- [ ] Runbook is linked from on-call tooling

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The runbook feeds directly into:
- `launch-plan-definer` operational readiness checklist — runbook review is a launch gate
- Monitoring: the monitoring references and escalation contacts in this runbook become the starting point for the monitoring framework
