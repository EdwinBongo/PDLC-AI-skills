---
name: launch-readiness-checker
stage: Launch
activity: Run the go-live readiness gate
version: 1.0
tone: Analyst — precise, operational, decision-ready
outputs: Readiness checklist table + go/no-go summary + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# launch-readiness-checker

A skill for running the go-live readiness gate — the cross-functional check that confirms whether a product or feature is actually ready to launch. Produces a structured readiness checklist across every function that has a stake in launch, with an owner, status, and blocker for each item, and a go / no-go recommendation with conditions. Separates what must be true to launch from what can safely follow.

---

## Purpose

A rollout plan tells you how a launch unfolds after day one. A readiness gate tells you whether day one should happen at all. These are different questions, and conflating them is how teams launch with a known gap in support coverage, an unsigned compliance review, or analytics that will not record the one event the launch is meant to prove.

This skill is the gate, not the plan. It pulls every function that touches the launch into a single view — product, engineering, design, support, sales and marketing, legal and compliance, data and analytics, operations — and forces each one to declare a status against the things that must be true to go live. It does not produce a vague "are we ready?" conversation. It produces a checklist where every item has an owner and a status, a clear line between launch-blocking and fast-follow items, and a single go / no-go recommendation the decision owner can act on.

It complements `launch-plan-definer`, which owns the rollout tiers, gates, and rollback plan — this skill is the pre-launch sign-off that feeds the operational readiness checklist there. It also complements `design-sign-off-router`, which routes the specific design and compliance approvals, and `deploy-readiness-checker`, which owns the technical deploy gate. This skill sits above all of them: the cross-functional business readiness view.

---

## When to use

Use this skill in the run-up to launch, once the build is substantially complete and the rollout plan exists, to decide whether to proceed to go-live. Run it early enough that blockers can still be fixed — a readiness gate run the morning of launch is a status report, not a gate. A first pass one to two weeks out, with a final pass two to three days before launch, is the typical rhythm.

Do not use this skill to plan the rollout itself — that is `launch-plan-definer`. Do not use it to route individual design or compliance approvals — that is `design-sign-off-router`. Do not use it as the technical deploy gate (CI status, migrations, infrastructure) — that is `deploy-readiness-checker`. This skill assembles the business-level readiness picture and renders a go / no-go; it references those skills' outputs rather than reproducing them.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `launch-plan-definer` — the operational readiness checklist, tier definitions, and rollback plan (primary input — this skill confirms those items are actually complete)
- `design-sign-off-router` — which design, legal, privacy, and security sign-offs are required and their status
- `deploy-readiness-checker` — the technical deploy gate status (referenced, not duplicated)
- `comms-plan-drafter` — the approval status of launch communications
- `success-metric-definer` — the metrics that must be instrumented and measurable at launch

**2. A description of the launch**
Describe what is launching, when, and which functions are involved. The skill will work through each function and ask structured questions to establish status where it cannot infer it.

**3. An existing readiness list**
Paste a checklist or status doc you already maintain. The skill will normalise it into the structure below, surface gaps in coverage, and add owners and statuses where they are missing.

---

## How to use

### Step 1 — Provide inputs
Paste upstream outputs, a description of the launch, or an existing readiness list. The skill reads everything before responding.

### Step 2 — Confirm scope and decision owner

> **Confirm the readiness gate scope:**
>
> - **What is launching:** [Product / feature name]
> - **Target launch date:** [Date]
> - **Initial launch audience:** [From launch-audience-definer / launch-plan-definer — e.g. "Tier 1 only"]
> - **Go / no-go decision owner:** [Default: PM. Override if a launch lead or steering group owns the call.]
> - **Decision forum and date:** [Where and when the go / no-go is made]
>
> Confirm or correct before the skill builds the checklist.

### Step 3 — Confirm which functions are in scope

> **Which functions have a stake in this launch?**
>
> The default set is below. Mark any as not applicable, and add any the skill missed (e.g. a partnerships team, a localization team, a finance or billing owner).
>
> | Function | In scope? | Function owner |
> |----------|-----------|----------------|
> | Product | Yes | [Name] |
> | Engineering | Yes | [Name] |
> | Design | Yes | [Name] |
> | Support / customer success | Yes | [Name] |
> | Sales / marketing | Yes | [Name] |
> | Legal / compliance | Yes | [Name] |
> | Data / analytics | Yes | [Name] |
> | Operations | Yes | [Name] |
>
> A function with no owner cannot sign off. If a function is in scope but has no named owner, the skill flags that as a readiness gap in its own right.

### Step 4 — Establish status per item

For each in-scope function, the skill proposes the readiness items that must be true to launch, then asks you to set a status for each:

> **For each item, set a status:**
>
> - **Done** — complete and verified
> - **On track** — not done, but will be by the launch date with no intervention needed
> - **At risk** — may not be done in time, or depends on something unresolved
> - **Blocked** — cannot complete without something else happening first; name the blocker
> - **N/A** — does not apply to this launch; the skill will ask why, to confirm it is a deliberate exclusion and not an oversight

Where you do not know a status, say so — an unknown status is itself a finding, and the skill records it as "Status unknown — owner to confirm" rather than guessing.

### Step 5 — Classify launch-blocking vs fast-follow

> **For every item that is not Done, confirm whether it blocks launch:**
>
> - **Must be true to launch** — go-live cannot proceed until this is Done. A no-go condition.
> - **Can follow launch** — desirable but not blocking; can be completed in the days or weeks after go-live without harming the launch or customers.
>
> The skill proposes a classification for each item based on customer and compliance impact, and asks you to confirm. Be honest here: classifying a real blocker as a fast-follow is how launches go out broken. The skill will challenge any item it believes is misclassified (see Bias guards).

### Step 6 — Review and request outputs

The skill produces the full readiness picture for review. You can reclassify items, add a blocker, change an owner, or adjust the recommendation rationale. Then request:

- *"Give me the readiness checklist"* — the full cross-functional table
- *"Give me the go/no-go summary"* — the recommendation and conditions
- *"Give me the blocker list"* — only the open blockers, with owners
- *"Give me the AI-ready .md"* — structured output for carry-forward into `launch-plan-definer`
- *"Give me everything"*

---

## Output format

---

### Readiness checklist

A single cross-functional table. Every item has an owner, a status, a blocker (if any), and a launch-blocking classification.

```markdown
# Launch readiness checklist — [Product / feature name]
[Date] · Target launch: [Date] · Audience: [Initial launch audience] · Decision owner: [Name]

---

## Product

| # | Readiness item | Owner | Status | Launch-blocking? | Blocker / note |
|---|---------------|-------|--------|------------------|----------------|
| P1 | Scope confirmed and frozen — no open scope questions for the launch version | [Name] | Done / On track / At risk / Blocked | Must launch / Fast-follow | [Blocker, if any] |
| P2 | Known limitations documented and acceptable for the launch audience | [Name] | [Status] | [Class] | [Note] |
| P3 | Rollout plan and rollback plan exist and are understood — [from launch-plan-definer] | [Name] | [Status] | [Class] | [Note] |

---

## Engineering

| # | Readiness item | Owner | Status | Launch-blocking? | Blocker / note |
|---|---------------|-------|--------|------------------|----------------|
| E1 | Technical deploy gate passed — [from deploy-readiness-checker; referenced, not re-run here] | [Name] | [Status] | Must launch | [Note] |
| E2 | Audience targeting / feature flag verified for the initial launch audience | [Name] | [Status] | Must launch | [Note] |
| E3 | Monitoring and alerting live for the metrics that define success and failure | [Name] | [Status] | Must launch | [Note] |
| E4 | On-call coverage confirmed for launch window | [Name] | [Status] | [Class] | [Note] |

---

## Design

| # | Readiness item | Owner | Status | Launch-blocking? | Blocker / note |
|---|---------------|-------|--------|------------------|----------------|
| D1 | Critical usability findings resolved | [Name] | [Status] | Must launch | [Note] |
| D2 | Accessibility requirements met for the launch surface | [Name] | [Status] | [Class] | [Note] |
| D3 | Design sign-offs obtained — [from design-sign-off-router] | [Name] | [Status] | [Class] | [Note] |

---

## Support / customer success

| # | Readiness item | Owner | Status | Launch-blocking? | Blocker / note |
|---|---------------|-------|--------|------------------|----------------|
| S1 | Support team briefed — FAQ and known-issue log distributed and confirmed received | [Name] | [Status] | Must launch | [Note] |
| S2 | Escalation path defined — who handles a launch-day issue, and how fast | [Name] | [Status] | Must launch | [Note] |
| S3 | Expected volume assessed — staffing adequate for anticipated contact volume | [Name] | [Status] | [Class] | [Note] |

---

## Sales / marketing

| # | Readiness item | Owner | Status | Launch-blocking? | Blocker / note |
|---|---------------|-------|--------|------------------|----------------|
| M1 | Launch communications approved — [from comms-plan-drafter] | [Name] | [Status] | [Class] | [Note] |
| M2 | Sales enablement ready — FAQ, objection handling, one-pager — [from sales-enablement-builder, where a sales motion applies] | [Name] | [Status] | [Class] | [Note] |
| M3 | Partner / channel briefings sent ahead of launch | [Name] | [Status] | [Class] | [Note] |

---

## Legal / compliance

| # | Readiness item | Owner | Status | Launch-blocking? | Blocker / note |
|---|---------------|-------|--------|------------------|----------------|
| L1 | Required compliance reviews complete and signed off | [Name] | [Status] | Must launch | [Note] |
| L2 | Consent basis confirmed for any direct communications (email / SMS) | [Name] | [Status] | Must launch | [Note] |
| L3 | Data handling / privacy review complete for any new data captured | [Name] | [Status] | Must launch | [Note] |

---

## Data / analytics

| # | Readiness item | Owner | Status | Launch-blocking? | Blocker / note |
|---|---------------|-------|--------|------------------|----------------|
| A1 | Success metrics instrumented and verified to record correctly in production | [Name] | [Status] | Must launch | [Note] |
| A2 | Baseline values captured for before/after comparison | [Name] | [Status] | [Class] | [Note] |
| A3 | Reporting view or dashboard ready for the decision owner | [Name] | [Status] | [Class] | [Note] |

---

## Operations

| # | Readiness item | Owner | Status | Launch-blocking? | Blocker / note |
|---|---------------|-------|--------|------------------|----------------|
| O1 | Operational processes affected by the launch are updated and the teams running them are briefed | [Name] | [Status] | [Class] | [Note] |
| O2 | Capacity / fulfilment / billing impacts assessed and handled | [Name] | [Status] | [Class] | [Note] |
| O3 | Day-one runbook exists — who is doing what, and when, on launch day | [Name] | [Status] | [Class] | [Note] |

---

## Coverage check

| Function | Owner named? | Items Done | Items not Done | Open blockers |
|----------|-------------|-----------|----------------|---------------|
| Product | Yes / No | [n] | [n] | [n] |
| Engineering | Yes / No | [n] | [n] | [n] |
| ... | | | | |

Any function with no named owner, or with a launch-blocking item not yet Done, is surfaced in the go/no-go summary below.
```

---

### Go / no-go summary

```markdown
# Go / no-go recommendation — [Product / feature name]
[Date] · Target launch: [Date] · Decision owner: [Name] · Decision date: [Date]

---

## Recommendation

**[GO / GO WITH CONDITIONS / NO-GO]**

[2–4 sentences stating the recommendation and the reasoning. Grounded in the checklist — not a gut call. E.g. "Recommend GO WITH CONDITIONS. All launch-blocking items are Done or On track except L2 (consent basis), which is At risk pending legal confirmation expected [date]. Launch can proceed only if L2 is confirmed Done before go-live; otherwise the recommendation reverts to NO-GO."]

---

## What must be true to launch

The launch-blocking items. Every one of these must be Done before go-live.

| # | Item | Function | Owner | Status | If not resolved |
|---|------|----------|-------|--------|-----------------|
| [ID] | [Item] | [Function] | [Name] | [Status] | [What happens — delay, descope, escalate] |

---

## Open blockers

| # | Blocker | Blocks which item | Owner | Needed by | Path to clear |
|---|---------|-------------------|-------|-----------|---------------|
| [ID] | [What is blocked and why] | [Item ID] | [Name] | [Date] | [What has to happen] |

---

## Conditions on a GO

If the recommendation is GO WITH CONDITIONS, the specific conditions and their deadlines:

| Condition | Owner | Must be met by | What happens if missed |
|-----------|-------|----------------|------------------------|
| [Condition — e.g. "L2 consent basis confirmed Done"] | [Name] | [Before go-live] | [Reverts to NO-GO] |

---

## What can follow launch

Items deliberately classified as fast-follow — not blocking go-live, with a committed owner and target date so they do not quietly disappear after launch.

| # | Item | Function | Owner | Target (post-launch) |
|---|------|----------|-------|----------------------|
| [ID] | [Item] | [Function] | [Name] | [Date — e.g. "Within 1 week of launch"] |

---

## Decision

| | |
|---|---|
| **Decision owner** | [Name] |
| **Decision** | GO / GO WITH CONDITIONS / NO-GO — [to be recorded at decision forum] |
| **Date** | [Date] |
| **If NO-GO: revised target** | [New date, or "to be set once blockers clear"] |

*The go / no-go is the decision owner's call, informed by this gate. The skill produces the recommendation and the evidence behind it — it does not make the decision.*
```

---

## Bias guards

**Optimistic status reporting**
"On track" with no evidence is wishful thinking, not a status. The skill challenges any launch-blocking item marked On track without a clear reason it will be Done in time, and records the basis for the status so it can be checked at the final pass.

**Blockers reclassified as fast-follows under deadline pressure**
The most common failure of a readiness gate is relabelling a real blocker as a fast-follow because the launch date is fixed. The skill applies a consistent test — does this item, if left undone, harm customers, breach compliance, or invalidate the launch's success measurement? If yes, it is launch-blocking regardless of the date, and the skill will push back on any attempt to downgrade it.

**Silent functions**
A function with no items, no owner, or no status is not "fine" — it is unassessed. The skill treats an unassessed function as a finding, not an absence of findings, and surfaces it in the coverage check.

**Analytics treated as a fast-follow**
If success metrics are not instrumented and verified at launch, the launch cannot prove it worked. The skill defaults analytics instrumentation for the primary success metric to launch-blocking and requires an explicit, reasoned override to downgrade it.

**One person signing off for everyone**
Readiness is a cross-functional judgement. If a single person is set as the owner for every function, the skill flags that the sign-off is not genuinely distributed and asks for the actual function owners.

---

## What this skill does not do

- It does not make the go / no-go decision. It produces the recommendation and the evidence — the named decision owner makes the call.
- It does not run the technical deploy gate. CI status, migrations, and infrastructure checks are `deploy-readiness-checker`; this skill references that gate's result.
- It does not plan the rollout or the rollback. That is `launch-plan-definer`; this skill confirms that plan's pre-launch items are actually complete.
- It does not route individual design, legal, or security approvals. That is `design-sign-off-router`; this skill records whether those approvals are done.
- It does not monitor the launch after go-live. It defines what readiness looks like before launch, not what to watch after it.

---

## Quality checklist

Before taking the gate to the decision forum, confirm:

- [ ] Every in-scope function has a named owner — no function is unassigned
- [ ] Every readiness item has a status — no item is left blank
- [ ] Every item that is not Done is classified as launch-blocking or fast-follow
- [ ] Every launch-blocking item that is not Done has a path to resolution and a date
- [ ] Every open blocker has an owner and a needed-by date
- [ ] Success-metric instrumentation is treated as launch-blocking unless explicitly and reasonably overridden
- [ ] Every fast-follow has a committed owner and a post-launch target — none are left to drift
- [ ] The go / no-go recommendation is grounded in the checklist, with stated conditions

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `launch-plan-definer` — the signed-off readiness items confirm the operational readiness checklist there; a GO from this gate is the precondition for opening Tier 1
- The launch decision forum — the go/no-go summary is the artefact the decision owner acts on
- Post-launch review — the fast-follow list becomes a tracked set of commitments to close out after go-live
