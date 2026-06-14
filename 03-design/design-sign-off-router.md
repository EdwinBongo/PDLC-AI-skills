---
name: design-sign-off-router
stage: Design
activity: Route design for required reviews and sign-offs
version: 1.0
tone: Advisor — clear, direct, action-oriented
outputs: Sign-off recommendation table + next steps summary, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# design-sign-off-router

A prompt for identifying which specialist teams need to be involved in reviewing a feature or design before build begins — and whether each team's involvement is a required sign-off or an advisory input. Covers the specialist review functions you configure for your organization — commonly Legal, Privacy, Security, Architecture, and Risk/Compliance.

---

## Purpose

Features go into build without the right reviews for one of two reasons: the team didn't know a review was needed, or they assumed it could happen in parallel with build. Both produce the same outcome — design changes mid-sprint, or post-launch remediation that costs more than the review would have.

This prompt surfaces who needs to be involved, at what level, and when — before the design is locked and the cost of change is high.

---

## When to use

Use this prompt during the Design stage — earlier is better. It can be run at the end of the Define stage once the concept direction is clear, or at the start of Design before the full spec is developed.

Run it again if the scope of the feature changes materially.

---

## Accepted input formats

**1. Upstream prompt outputs**
Paste carry-forward from:
- `product-one-pager` — feature scope and behaviour change framing
- `compliance-regulatory-checker` — regulatory risks already identified
- `concept-pressure-tester` — risks and open questions from concept review

**2. Feature description**
Describe what is being built. The prompt will ask eight targeted questions before making any recommendation — you do not need a detailed spec to run this.

---

## How to use

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, logistics, public sector
2. **Product or service** — what it is, in a line
3. **Target users / customers** — who they are
4. **Regulatory environment** — what regulation, if any, applies to you
5. **Which internal functions can gate a design before build** — list them (e.g. Legal, Privacy/Data Protection, Security/InfoSec, Architecture, Risk, Finance, Compliance, Clinical, Trust & Safety, Brand, Accessibility). I'll use YOUR list as the columns.
6. **Tooling** — what you use for tickets/docs
7. **Any domain-specific triggers** — e.g. "anything touching patient data routes to Clinical"

If you don't know an answer, say "skip" and I'll use neutral placeholders or research it.

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and reference specialized to your industry — and save it as a personalized copy (e.g. `design-sign-off-router--[industry].md`) so you never re-answer these questions. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — Provide your input

Describe the feature or paste upstream prompt outputs. The prompt will read everything before asking questions.

### Step 2 — Answer the diagnostic questions

The prompt asks eight yes / no questions. Answer based on your current understanding — "unsure" is a valid answer and will result in a provisional recommendation with flagged caveats.

> **1.** Does this feature collect, store, display, or process customer personal data in a new or changed way?
>
> **2.** Does this feature affect how products are priced, sold, or risk-assessed (e.g. pricing logic, eligibility, automated decisioning)?
>
> **3.** Does this feature introduce a new system component, change the architecture, or add a major new dependency?
>
> **4.** Does this feature affect customer-facing communications, disclosures, or policy terms?
>
> **5.** Does this feature add or change authentication, authorisation, or data access controls?
>
> **6.** Does this feature operate in a regulated area of your business and touch a regulatory requirement or constraint?
>
> **7.** Does this feature change how the business handles or processes sensitive data — such as financial, health, biometric, or other regulated personal data?
>
> **8.** Does this feature involve third-party vendors, external APIs, or external data sources not previously reviewed by the team?

### Step 3 — Review the recommendation

The prompt produces a sign-off recommendation for your review. You can:
- Escalate any Advisory recommendation to Required
- Remove any recommendation you believe is not applicable, with a note explaining why
- Ask why a specific team has been included or excluded

### Step 4 — Request output

> **Default output:** Both `.md` and `.docx` are produced. See **Saving & integrations** below for pushing the output to a work tracker or workspace.


- *"Give me the full recommendation"*
- *"Give me required sign-offs only"*
- *"Give me both, formatted for a work-tracker ticket or design review document"*

---

## Output format

```markdown
# Design sign-off recommendation — [Feature / design name]
[Date] · Based on [X of 8] diagnostic questions answered

---

## Recommendation summary

[1–2 sentences. Number of required sign-offs, number of advisory reviews, and any flag requiring immediate action before the design progresses further.]

---

## Sign-off requirements

*The rows below are placeholders, regenerated from the function list you confirmed at intake. If you gave no list, the prompt uses this generic default set: Legal, Privacy/Data Protection, Security (InfoSec), Architecture, Risk/Compliance, Accessibility.*

| Function | Involvement | Reason | Suggested action | Timing |
|----------|-------------|--------|-----------------|--------|
| [Your function 1 — e.g. Legal] | Required / Advisory / Not required | [Why — tied to specific diagnostic answer] | [Concrete next step] | [Before spec lock / Before build / Can run in parallel] |
| [Your function 2 — e.g. Privacy/Data Protection] | Required / Advisory / Not required | | | |
| [Your function 3 — e.g. Security (InfoSec)] | Required / Advisory / Not required | | | |
| [Your function 4 — e.g. Architecture] | Required / Advisory / Not required | | | |
| [Your function 5 — e.g. Risk/Compliance] | Required / Advisory / Not required | | | |
| [Your function 6 — e.g. Accessibility] | Required / Advisory / Not required | | | |

**Required** — this team must review and sign off before build begins. Do not proceed without their sign-off.
**Advisory** — this team should be informed and given the opportunity to raise concerns. Strongly recommended but not a blocker.
**Not required** — based on the information provided, this team does not need to be involved. This may change if scope changes.

---

## Flagged as "unsure"

[Any diagnostic question answered as "unsure", with the implication for the recommendation.]

| Question | Why unsure | Implication |
|----------|-----------|-------------|
| [Question text] | [What is not yet known] | [Which team's involvement is provisional pending clarification] |

---

## Recommended next steps

[Ordered list of concrete actions. Prioritised by timing — what needs to happen before the spec is locked vs what can run in parallel.]

1. [Action] — [Owner] — [By when / before which milestone]
2. …

---

## Scope note

This recommendation is based on the diagnostic answers provided at the time of this run. If the feature scope changes materially — new data types, new regulatory scope, new architecture decisions — re-run the router before the next design review.
```

---

## Routing logic

The routing logic the prompt applies to each diagnostic answer. **The columns are placeholders, regenerated from the function list you confirmed at intake.** The columns below show the generic default set used when you give no list: Legal, Risk/Compliance, Architecture, Privacy/Data Protection, Security (InfoSec), Accessibility. If you name functions specific to your domain (e.g. Clinical, Trust & Safety, Finance, Brand), the prompt maps each diagnostic to your functions and regenerates this table accordingly.

| Diagnostic | Legal | Risk/Compliance | Architecture | Privacy | Security (InfoSec) | Accessibility |
|------------|-------|------|-------------|---------|-------------|---------|
| Q1 — new/changed personal data handling | Advisory | Advisory | — | **Required** | Advisory | — |
| Q2 — pricing / selling / risk assessment | Advisory | **Required** | — | — | — | — |
| Q3 — new component / architecture / dependency | — | Advisory | **Required** | — | Advisory | — |
| Q4 — customer comms / disclosures / terms | **Required** | — | — | Advisory | — | Advisory |
| Q5 — auth / authorisation / data access | Advisory | — | Advisory | Advisory | **Required** | — |
| Q6 — regulated area + regulatory requirement | **Required** | Advisory | — | — | — | — |
| Q7 — sensitive data (financial, health, biometric) | Advisory | **Required** | — | **Required** | Advisory | — |
| Q8 — third-party vendor / external API / data source | Advisory | Advisory | **Required** | Advisory | **Required** | — |

If a team appears as Required on any qualifying question, their overall involvement is **Required**.
If a team appears as Advisory on one or more questions but never Required, their overall involvement is **Advisory**.
If a team does not appear on any qualifying question, their involvement is **Not required**.

---

## Bias guards

**Under-answering**
If all eight questions are answered No, the prompt will ask one follow-up: *"Is there anything about this feature that involves customer data, regulated processes, external dependencies, or architectural change that the questions above did not capture?"* A fully Not required outcome should be confirmed, not assumed.

**Scope narrowing**
If the feature description is very high-level, the prompt will flag that the routing is based on limited information and that some questions may warrant revisiting once the spec is more detailed.

**"Unsure" accumulation**
If three or more questions are answered "unsure", the prompt will recommend pausing and getting more spec clarity before relying on the routing output. A recommendation built on multiple unknowns is a starting point, not a plan.

---

## What this prompt does not do

- It does not replace the sign-off process itself — it identifies who needs to be involved and when.
- It does not assess whether a specific team will approve the design — only that they need to review it.
- It does not provide legal, compliance, or architectural advice.
- For highly novel or complex features, escalate to the PM lead or delivery lead for a manual review of sign-off requirements in addition to running this prompt.

---


## Saving & integrations

By default I output a Markdown file (and a .docx) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

## Carry-forward

This recommendation feeds directly into:
- Design review documentation — include the sign-off table as a required section
- Sprint and delivery planning — Required sign-offs are build dependencies; they should be scheduled before the design is locked, not in parallel with build
- `compliance-regulatory-checker` — if Q6 triggers a Legal requirement, run the full compliance check to give legal a structured risk report rather than a raw design spec
- `go-no-go-documenter` — Required sign-offs become non-metric criteria in the go/no-go document; they must be confirmed before the stage gate
