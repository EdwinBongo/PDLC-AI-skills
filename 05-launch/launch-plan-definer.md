---
name: launch-plan-definer
stage: Launch
activity: Define launch tiers and rollout approach
version: 1.0
tone: Analyst — precise, operational, decision-ready
outputs: Rollout plan + decision point framework + operational readiness checklist + rollback plan + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# launch-plan-definer

A skill for producing the complete rollout plan for a product or feature launch. Defines the audience tiers and gates between them, the success metrics and decision points at each gate, the operational readiness checklist that must be signed off before launch day, and a rollback plan. Connects directly to the expansion path from `launch-audience-definer` and the success metrics from `success-metric-definer`.

---

## Purpose

A launch without a rollout plan is a launch with one tier: everyone, all at once, no gates. If something goes wrong — a bug, a regulatory issue, a guardrail metric breach — the team responds reactively, without a pre-agreed protocol for what to do. Decisions get made under pressure, with incomplete information, by whoever is in the room.

This skill replaces that with a plan made in advance: which audience tiers exist, what must be true before each tier opens, who decides, and what happens if it goes wrong. The rollout plan is not bureaucracy — it is the thing that makes expanding to the next tier a decision rather than a drift.

---

## When to use

Use this skill as the final step of launch planning, after `launch-audience-definer`, `launch-channel-identifier`, `comms-plan-drafter`, and `stakeholder-briefer` have all been completed. The rollout plan is the operational document that governs how everything else unfolds after day one.

---

## Accepted input formats

**1. Upstream skill outputs (required)**
Paste the AI-ready `.md` from:
- `launch-audience-definer` — expansion path tiers and exclusions (required — the rollout tiers are built from this)
- `success-metric-definer` — primary metrics, baselines, success thresholds, go/no-go criteria (required — gate criteria are built from these)
- `time-bound-target-definer` — milestone schedule and measurement cadence (required — tier timing is aligned to this)
- `launch-channel-identifier` — channel sequencing plan (informs when tier communications activate)
- `comms-plan-drafter` — approval status and communication timing (informs operational readiness)
- `stakeholder-briefer` — leadership briefing, action required, and decision point (informs who owns tier gate decisions)
- `pov-test-analyser` — go/conditional go verdict and any conditions (informs whether any conditions remain open at launch)

**2. Description of the launch and expansion path**
If upstream outputs are not available, describe the audience tiers, the intended expansion sequence, and the success metrics. The skill will ask structured clarifying questions before producing the plan.

---

## How to use

### Step 1 — Provide inputs
Paste upstream outputs. The skill reads everything before responding.

### Step 2 — Confirm success metric targets at launch

> **Should the success metric targets from validation carry forward to the launch stage, or do they change?**
>
> The success thresholds from `success-metric-definer` were defined for the validation stage — a controlled test environment with a defined observation window. Now that the product is launching to a real audience in production, the targets may need to be reviewed.
>
> | Option | What it means |
> |--------|--------------|
> | **Carry forward as-is** | The same thresholds apply. The team measures against the same criteria in production as they did in validation. |
> | **Raise the threshold** | The production target is higher than the validation threshold — e.g. "In validation we needed ≥15% adoption; in production we are targeting ≥20%." |
> | **Lower the threshold for Tier 1** | The initial tier has a lower threshold — e.g. "We accept a lower rate in Tier 1 because the audience is a sub-segment; the full threshold applies at full rollout." |
> | **Define new targets** | The launch metrics differ from the validation metrics — provide the new targets and the skill will build the decision framework around them. |
>
> Confirm which applies, and provide updated targets if needed.

### Step 3 — Confirm decision ownership

> **Who owns the gate decision at each tier?**
>
> By default, the PM is the decision owner for all tier gates. Confirm or override per tier:
>
> | Tier | Default decision owner | Override? |
> |------|----------------------|-----------|
> | Tier 1 → Tier 2 | [PM name] | [Override if needed — e.g. "Tier 2 gate includes a localization sign-off — legal team must also confirm"] |
> | Tier 2 → Tier 3 | [PM name] | [Override if needed] |
> | Tier [n] → Full rollout | [PM name] | [Override if needed] |
>
> If a gate requires a decision from someone other than the PM, name them and their role.

### Step 4 — Confirm rollback triggers

> **What would trigger a rollback?**
>
> Based on the upstream inputs, the following potential rollback triggers have been identified. Confirm, adjust, or add:
>
> | Trigger | Source | Severity |
> |---------|--------|----------|
> | [e.g. "Primary success metric falls below [n] — indicates the product is not performing as validated"] | success-metric-definer guardrail | High |
> | [e.g. "Guardrail metric breaches tolerance — e.g. support contact rate increases by more than [n]%"] | success-metric-definer | High |
> | [e.g. "Regulatory issue identified post-launch — e.g. a market receiving communications in the wrong language"] | launch-audience-definer exclusion | High |
> | [e.g. "Critical bug identified affecting [n]% of users in the launch audience"] | Engineering monitoring | High |
> | [e.g. "Partner complaints exceed [n] within first [n] days"] | Operations signal | Medium |

### Step 5 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Product / feature:** [What is launching]
> - **Launch date:** [From comms-plan-drafter]
> - **Tier count:** [From launch-audience-definer expansion path — n tiers]
> - **Primary success metric:** [From success-metric-definer]
> - **Success metric targets at launch:** [Carry forward / Adjusted — confirmed above]
> - **Decision owner (default):** [PM name]
> - **Rollback triggers confirmed:** [n triggers]

### Step 6 — Review and confirm the plan

The skill produces the complete rollout plan for review. You can:
- Adjust tier gate criteria
- Change timing for any tier
- Add an operational readiness item the skill missed
- Adjust the rollback plan

### Step 7 — Request outputs

- *"Give me the rollout plan"* — tier definitions and gate criteria
- *"Give me the decision point framework"* — gate decision structure
- *"Give me the operational readiness checklist"* — pre-launch gate
- *"Give me the rollback plan"*
- *"Give me the AI-ready .md"* — structured output for carry-forward
- *"Give me everything"*

---

## Output format

---

### Rollout plan

```markdown
# Rollout plan — [Product / feature name]
[Date] · Launch date: [Date] · Tiers: [n] · Full rollout target: [Date / milestone]

---

## Rollout overview

| Tier | Audience | Opens | Gate criteria | Decision owner |
|------|---------|-------|--------------|----------------|
| Tier 1 — Initial launch | [Plain language — e.g. "Returning customers on the latest app version, in the primary market, with no open support tickets"] | [Launch date] | Launch day — no gate; launches per operational readiness checklist | [PM name] |
| Tier 2 | [Who is added — e.g. "Customers in the secondary market — localized version ready"] | [Estimated date / milestone] | [Gate criteria — see below] | [PM name / override] |
| Tier 3 | [Who is added] | [Estimated date] | [Gate criteria] | [PM name] |
| Full rollout | [Remaining eligible customers] | [Estimated date] | [Gate criteria] | [PM name] |

---

## Tier definitions and gate criteria

---

### Tier 1 — Initial launch

**Opens:** [Launch date]

**Audience criteria:**
[Implementable criteria — carried from launch-audience-definer]

| Criterion | Value | Implementation |
|-----------|-------|---------------|
| [Criterion 1] | [Value] | [e.g. `account_type IN ('standard')`] |
| [Criterion 2] | [Value] | [Implementation] |

**Gate to open Tier 1:**
Tier 1 opens when the operational readiness checklist is signed off. There is no performance gate before Tier 1 — the launch proceeds per the operational readiness checklist (see below).

**Communications activated:** [From comms-plan-drafter — which communications go live on launch day]

---

### Tier 2 — [Tier name]

**Estimated opening:** [Date / milestone — e.g. "6 weeks post-launch" / "When localized version is approved"]

**What this tier adds:**
[Who joins — carried from launch-audience-definer expansion path — plain language]

**Audience criteria for this tier:**
[Additional implementable criteria — what is added to the Tier 1 criteria set]

**Gate criteria — all of the following must be true before Tier 2 opens:**

| Criterion | What it means | Source | Current status |
|-----------|--------------|--------|----------------|
| [e.g. "Primary metric ≥ [threshold] over [n] weeks since Tier 1 launch"] | [The Tier 1 performance signal that indicates readiness to expand] | [success-metric-definer] | To be assessed at [date] |
| [e.g. "No active guardrail metric breach"] | [No negative signal that would make expansion risky] | [success-metric-definer] | To be assessed at [date] |
| [e.g. "Localized version approved by native-speaker reviewer"] | [Regulatory condition for the new market] | [launch-audience-definer exclusion] | In progress — [owner] |
| [e.g. "No High severity bugs open in the launch audience"] | [Engineering quality gate] | [Engineering monitoring] | To be confirmed at [date] |

**Decision owner:** [PM name / override]
**Decision forum:** [Where the decision is made — e.g. "Weekly PM / engineering sync" / "Dedicated Tier 2 readiness review"]
**Decision date:** [When the gate will be assessed — e.g. "5 weeks post-launch, ahead of estimated Tier 2 opening"]

**If gate criteria are not met:**
[What happens — e.g. "Tier 2 is delayed by [n] weeks. PM assesses gate criteria again at [date]. If [specific criterion] remains unmet after [n] additional weeks, PM escalates to [decision owner] for a decision on whether to defer indefinitely or close the expansion permanently."]

**Communications activated at Tier 2 opening:** [From comms-plan-drafter]

---

[Repeat for each tier]

---

### Full rollout

**Estimated timing:** [Date or milestone]

**Gate criteria:**
[Criteria for opening the product to all eligible customers — typically: all tier-specific exclusions resolved, performance at scale confirmed, all known bugs resolved]

**Decision owner:** [PM name]

**Note:** Full rollout means all eligible customers within the defined long-term audience from `user-profile-definer` — not necessarily every customer the business has. The long-term audience definition carries forward from the Define stage.
```

---

### Decision point framework

```markdown
## Decision point framework

Each tier gate is a structured decision — not a calendar date. The decision owner reviews the gate criteria at the scheduled assessment date and makes one of the following calls:

| Decision | Trigger | What it means |
|----------|---------|--------------|
| **Open** | All gate criteria met | Tier opens on the scheduled date. Communications activate per comms plan. Engineering updates audience criteria. |
| **Open with conditions** | Most criteria met; one or more are marginal | Tier opens with a documented condition — specific item to be resolved within [n] weeks of opening. Decision owner reviews condition at [date]. |
| **Delay** | One or more criteria not met; progress being made | Tier opening delayed by [n] weeks. Gate criteria assessed again at [new date]. Maximum [n] delays before an Escalate decision is required. |
| **Escalate** | Gate criteria not met after [n] delays; or a High severity issue exists | Decision escalated to [senior stakeholder — from stakeholder-briefer]. Escalation includes: current gate status, options, and recommendation. |
| **Close** | Permanent condition cannot be resolved | Tier is closed permanently. Decision documented. Remaining excluded audience is noted as out of scope for this initiative. |

**Assessment cadence:**
Each tier gate is assessed at a scheduled date — not on an ongoing basis. The assessment date is set when the previous tier opens. Between assessments, the PM monitors leading indicators but does not make gate decisions based on interim data.

---

## Tier gate assessments

| Gate | Assessment date | Decision owner | Forum | Escalation owner |
|------|----------------|---------------|-------|-----------------|
| Tier 1 → Tier 2 | [Date — n weeks post-launch] | [PM name] | [Forum] | [Senior stakeholder] |
| Tier 2 → Tier 3 | [Date] | [PM name] | [Forum] | [Senior stakeholder] |
| Tier [n] → Full rollout | [Date] | [PM name] | [Forum] | [Senior stakeholder] |
```

---

### Operational readiness checklist

The pre-launch gate. Must be signed off by the PM and engineering lead before any Tier 1 audience receives the product or communications.

```markdown
## Operational readiness checklist — [Product / feature name]
Sign-off required from: [PM name] and [Engineering lead name] · Target sign-off date: [Date — ideally 2 days before launch]

---

### Product and engineering

- [ ] Feature flag confirmed: Tier 1 audience criteria implemented and verified in staging
- [ ] Feature flag confirmed: excluded segments (other markets, legacy systems, ineligible accounts) are excluded
- [ ] All Critical usability findings resolved — confirmed by [designer] on [date]
- [ ] All High severity bugs resolved — no open P1/P2 bugs in the launch scope
- [ ] Accessibility annotations implemented — confirmed by engineering lead
- [ ] Responsive behaviour confirmed across all target devices and breakpoints
- [ ] Performance targets confirmed: response time and error rate in production under expected load
- [ ] Monitoring dashboard live and accessible to PM and engineering lead
- [ ] On-call rotation confirmed for launch week — [engineering lead name] to confirm
- [ ] Rollback plan reviewed and understood by engineering lead — rollback can be executed within [n hours]

---

### Communications and marketing

- [ ] All Tier 1 communications approved — [comms-plan-drafter approval plan confirmed]
- [ ] Partner briefing sent — at least [5 business days] before launch
- [ ] Support / contact-centre team briefed — script and FAQ distributed, confirmed received
- [ ] Localized communications: [Confirmed not required for Tier 1 / Confirmed ready and reviewed]
- [ ] Email/SMS consent confirmed by legal for those communications
- [ ] All paid digital creative approved by compliance — [or: paid digital activates post-launch, not blocking]
- [ ] Website / in-app content live and tested in staging

---

### Legal and compliance

- [ ] Email/SMS consent basis confirmed — [legal team name], [date]
- [ ] Localization: confirmed excluded from Tier 1 — [or: localized version approved for launch]
- [ ] Any High severity compliance findings from compliance-regulatory-checker resolved
- [ ] Required sign-offs obtained: [Legal / Privacy / Architecture / Security — from design-sign-off-router]

---

### Operational support

- [ ] Customer support team briefed — FAQ and escalation path confirmed
- [ ] Known issue log prepared — engineering team has a documented response for the most likely post-launch issues
- [ ] Escalation path confirmed: what happens if a High severity issue is identified post-launch, who is contacted, and how fast

---

### Sign-off

| Name | Role | Sign-off date |
|------|------|--------------|
| [PM name] | Product Manager | |
| [Engineering lead name] | Engineering Lead | |
| [Optional: other sign-off required] | [Role] | |

*By signing off, I confirm that the items assigned to my area are complete and the product is ready for Tier 1 launch.*
```

---

### Rollback plan

```markdown
## Rollback plan — [Product / feature name]
[Date] · Rollback owner: [Engineering lead name] · Decision owner: [PM name]

---

## What rollback means

Rollback means reverting the product to its pre-launch state for the affected audience — disabling the feature flag so the Tier 1 (or expanded) audience no longer has access to the new product, and reverting any communications channels that can be recalled.

Rollback does not mean the product is cancelled. It means a significant issue has been identified that makes continued access harmful or inappropriate until the issue is resolved.

---

## Rollback triggers

Any of the following triggers an immediate rollback assessment by the PM. The PM makes the rollback decision within [n hours] of the trigger being identified.

| # | Trigger | Severity | Time to assess |
|---|---------|----------|---------------|
| 1 | [e.g. "Primary success metric falls below [guardrail threshold] sustained over [n hours/days]"] | High — automatic escalation to PM | [n hours] |
| 2 | [e.g. "Guardrail metric breaches tolerance — support contact rate increases by more than [n]% above baseline"] | High — automatic escalation to PM | [n hours] |
| 3 | [e.g. "Regulatory issue identified — e.g. a market receiving access or communications in the wrong language"] | High — immediate PM decision | [n hours] |
| 4 | [e.g. "P1 bug identified affecting [n]% or more of the launch audience"] | High — engineering lead escalates immediately | [n hours] |
| 5 | [e.g. "Partner complaints exceeding [n] within first [n] days"] | Medium — PM reviews within [n hours], escalates if threshold continues] | [n hours] |

---

## Rollback decision

The PM makes the rollback decision. If the PM is unavailable, the rollback decision passes to [named backup — e.g. "Head of Product / engineering lead"].

The PM does not need to consult leadership before making a rollback decision if a High severity trigger has been met. Leadership is notified after the decision is made.

---

## Rollback execution

| Step | Owner | Time to complete |
|------|-------|-----------------|
| 1. PM confirms rollback decision | PM | — |
| 2. Engineering lead disables feature flag for affected audience | Engineering lead | [n minutes] |
| 3. Engineering lead confirms feature flag is disabled — no audience has access | Engineering lead | [n minutes after step 2] |
| 4. PM notifies leadership and customer support | PM | Within [n hours] of rollback |
| 5. Communications team assesses whether any live communications need to be recalled or updated | Comms lead | Within [n hours] of rollback |
| 6. PM documents the trigger, the decision, and the timeline | PM | Within [n hours] of rollback |
| 7. PM and engineering lead agree a fix timeline and re-launch plan | PM + engineering lead | Within [n business days] |

**Maximum time from trigger identification to feature disabled:** [n hours — set this explicitly. Default recommendation: 2 hours for High severity triggers.]

---

## Communications during rollback

If the product has been rolled back, affected customers who have already received communications will need to be informed. The following guidance applies:

- Do not communicate a rollback to customers unless they have actively used the product and will be materially affected by its removal
- If communication is required, the PM drafts the message in coordination with the comms lead and legal before it is sent
- No customer communication about a rollback is sent without PM and legal sign-off
- Partners are notified if the rollback affects partner-originated customers
```

---

## Bias guards

**Tier gates as calendar dates**
A tier gate set to "6 weeks post-launch" without performance criteria is not a gate — it is a calendar date. Every tier gate in this skill has explicit criteria that must be met in addition to timing. The skill will flag any gate that relies on timing alone.

**Optimistic gate criteria**
Gate criteria that are almost certain to be met regardless of product performance are not meaningful gates. The skill checks gate criteria against the success thresholds from `success-metric-definer` and flags any criterion that does not require actual metric performance to be confirmed.

**Rollback plan without a time target**
A rollback plan that does not specify how fast rollback can be executed is not operational — it is a wish. The skill requires the engineering lead to confirm a maximum rollback time before the plan is finalised. "We can roll back" is not the same as "we can roll back within 2 hours."

**Single-tier thinking**
A rollout plan with only one tier (everyone at launch) is not a rollout plan — it is a launch with no gates. If the expansion path from `launch-audience-definer` has multiple tiers, the rollout plan must reflect that. The skill will flag if it receives a single-tier audience definition and ask whether additional tiers should be defined.

---

## What this skill does not do

- It does not monitor the launch. It defines what to monitor and at what thresholds — monitoring is an engineering and PM operational responsibility.
- It does not produce the communications for each tier. That is `comms-plan-drafter`.
- It does not brief leadership. That is `stakeholder-briefer`.
- It does not make tier gate decisions. It defines the framework the PM uses to make them.

---

## Quality checklist

Before the launch proceeds, confirm:

- [ ] Every tier has explicit, observable gate criteria — not just a timing target
- [ ] Every gate has a named decision owner and a decision forum
- [ ] Every gate has a stated outcome for when criteria are not met — delay, escalate, or close
- [ ] The operational readiness checklist is signed off by both the PM and the engineering lead
- [ ] The rollback plan specifies a maximum time from trigger to feature disabled
- [ ] The rollback decision owner and backup are named
- [ ] Rollback execution steps have been reviewed by the engineering lead — they know exactly what to do

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- Delivery / build: the tier definitions and feature flag criteria are engineering implementation inputs
- Monitoring: the success metrics, decision points, and measurement cadence from this skill become the monitoring framework
