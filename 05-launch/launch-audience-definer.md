---
name: launch-audience-definer
stage: Launch
activity: Define target audience for launch
version: 1.0
tone: Analyst — precise, implementable, constraint-aware
outputs: Launch audience definition + expansion path + implementation notes + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# launch-audience-definer

A skill for defining the launch audience for a product or feature — who gets access first, who is explicitly excluded and why, and the expansion path to full availability. Produces audience criteria precise enough for engineering to implement directly as feature flags, segment rules, or access controls. Proactively checks for market-readiness constraints (localisation, regulatory, operational) that affect who can be served on day one.

---

## Purpose

The launch audience is not the same as the long-term target audience. The long-term target was defined in `user-profile-definer` — that is who the product is ultimately for. The launch audience is a deliberately narrower subset: the group the team can confidently serve at launch, with the technical, regulatory, and operational readiness that exists on day one.

Getting this wrong in either direction is costly. Too broad — launching to customers the product isn't ready for — produces support failures, regulatory exposure, and customer harm. Too narrow — excluding customers who would benefit and are ready — delays value and creates inequity in access.

This skill defines the launch audience with the precision needed to implement it: segment criteria engineering can filter on, exclusions with stated reasons and inclusion timelines, and an expansion path with explicit gates between tiers.

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what you're launching, in a line
3. **Target market / audience** — who the launch is aimed at
4. **Existing segments / data** — what customer segments or user data you already have to filter on (account type, region, plan tier, tenure, usage, etc.)

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, market, and terminology — and save it as a personalized copy (e.g. `launch-audience-definer--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## When to use

Use this skill during launch planning, after the concept has been validated and the product one-pager is confirmed. The launch audience definition feeds directly into `launch-plan-definer` (which defines the rollout tiers and gates), `comms-plan-drafter` (which tailors communications to the initial audience), and engineering (which implements the access controls).

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `user-profile-definer` — confirmed target user, use cases, and context (primary input for who the product is for)
- `product-one-pager` — solution scope, behaviour change framing, and what is explicitly out of scope
- `validation-synthesiser` — what the validation round confirmed, what was refined, and any participant profile notes
- `user-needs-documenter` — regulatory constraints and market context

**2. Description of the product and intended audience**
Describe what is being launched, who it is for, and any known constraints on the initial rollout. The skill will ask structured clarifying questions before producing the definition.

---

## How to use

### Step 1 — Provide inputs
Paste upstream outputs or describe the product and audience. The skill reads everything before responding.

### Step 2 — Confirm scope and market

> **Which market(s), regions, or product lines does this launch apply to?**
>
> Different markets and segments carry different constraints. For example:
>
> | Scope dimension | Why it matters |
> |-----------------|----------------|
> | **Geography / region** | Each region may carry distinct regulatory, language, tax, or data-residency constraints. |
> | **Product line / plan tier** | Some tiers may not be ready, or may have different terms or capabilities. |
> | **Customer type** | Consumer vs business buyers often differ in complexity, contract, and support needs. |
>
> The scope you confirm here determines which constraints the skill surfaces and which exclusions it proactively flags.

### Step 3 — Confirm localisation and regulatory readiness

Based on the scope confirmed, the skill asks:

> **Is this product ready for every market in scope?**
>
> Some markets require localisation (language, currency, formats) or carry regulatory obligations (data privacy, consumer protection, accessibility, sector-specific rules) that must be met before launch there.
>
> | Status | What it means for the launch audience |
> |--------|--------------------------------------|
> | **Yes — fully ready in all in-scope markets** | All in-scope customers can be included in the initial launch audience. |
> | **No — some markets are not yet ready** | Customers in those markets must be excluded from the initial launch. The skill will document this as a regulatory/localisation exclusion with a required inclusion plan. |
> | **Partial — some of the experience is ready, some is not** | Affected customers must be excluded until the full experience meets the requirement. Partial coverage does not satisfy the requirement. |
>
> If any in-scope market has a localisation requirement (e.g. a legally required language), note that partial coverage does not satisfy it — the full customer-facing experience must be available in that language before launch there.

### Step 4 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Product / feature:** [What is being launched]
> - **Scope:** [Markets / regions / product lines confirmed above]
> - **Long-term target audience:** [From user-profile-definer]
> - **Localisation / regulatory status:** [Confirmed above]
> - **Known constraints on initial launch:** [From upstream outputs — technical, regulatory, operational]
> - **Account/data scope:** [Inferred — which account types / systems are in scope for day one]

### Step 5 — Define audience criteria

The skill works through the audience definition category by category, presenting proposed criteria for confirmation:

> **Proposed launch audience criteria — please confirm, adjust, or add**
>
> Each criterion must be filterable — expressible as a rule engineering can implement. The skill will flag any criterion that is not implementable and ask for a more precise version.
>
> | Criterion | Proposed value | Implementable as |
> |-----------|---------------|-----------------|
> | Account type | [e.g. Standard individual account] | [e.g. account_type IN ('STD')] |
> | Region | [e.g. Region A, Region B] | [e.g. region IN ('A', 'B')] |
> | Account status | [e.g. Active accounts only] | [e.g. account_status = 'ACTIVE'] |
> | Open case status | [e.g. No open cases at launch date] | [e.g. open_case_count = 0] |
> | Channel | [e.g. Direct sign-up — not partner-originated] | [e.g. acquisition_channel = 'DIRECT'] |
> | Tenure | [e.g. Account active for ≥ 30 days] | [e.g. account_created_date ≤ launch_date - 30] |
> | [Additional criterion] | | |

### Step 6 — Review and confirm the full definition

The skill produces the complete audience definition for review. You can:
- Adjust individual criteria
- Add criteria the skill missed
- Add or remove exclusions
- Adjust the expansion path timing

### Step 7 — Request outputs

- *"Give me the launch audience definition"* — complete definition in `.md`
- *"Give me the implementation notes"* — engineering-ready criterion mapping
- *"Give me the AI-ready .md"* — structured output for launch-plan-definer and comms-plan-drafter
- *"Give me everything"*

---

## Output format

---

### Launch audience definition

```markdown
# Launch audience definition — [Product / feature name]
[Date] · Scope: [Markets / product lines] · Initial launch: [Target date / TBC]

---

## Summary

**Who gets access at launch:** [One-sentence plain-language description of the initial audience]
**Who is excluded at launch:** [One-sentence plain-language description of exclusions]
**Expansion:** [Brief description of the path to full availability]
**Estimated initial audience size:** [n customers / accounts — if data is available; flag as estimated]

---

## Primary launch audience

The following criteria define who receives access at launch. All criteria must be met — this is an AND condition, not OR.

| # | Criterion | Value | Implementable as | Data source |
|---|-----------|-------|-----------------|-------------|
| 1 | Account type | [e.g. Standard individual account] | [e.g. `account_type IN ('STD', 'STD_PLUS')`] | [e.g. Account management system] |
| 2 | Region | [e.g. Region A, Region B] | [e.g. `region IN ('A', 'B')`] | [e.g. Account management system] |
| 3 | Account status | [e.g. Active] | [e.g. `account_status = 'ACTIVE'`] | [e.g. Account management system] |
| 4 | Open case status | [e.g. No open cases] | [e.g. `open_case_count = 0`] | [e.g. Support / case platform] |
| 5 | [Criterion] | [Value] | [Implementation] | [Source] |

**Estimated audience size:** [n customers / accounts meeting all criteria — if available. If not available, note: "Audience size not yet estimated — confirm with data team before launch planning."]

**Implementation note:** The above criteria should be implemented as a feature flag or access control rule applied at [authentication / session / account load — specify]. Customers not meeting all criteria should [not see the feature / see a 'coming soon' message / be redirected — specify the intended behaviour].

---

## Exclusions

Customers or account types explicitly excluded from the initial launch, with the reason for each exclusion and the plan for inclusion.

### Regulatory / localisation exclusions

**Market not yet ready**
[Status: Excluded / Included — based on readiness confirmed in Step 3]

[If excluded:]
> **Exclusion:** Customers in [market] are excluded from the initial launch because the full product experience is not yet ready there (e.g. required localisation, regulatory, or data-residency obligations not yet met). Partial coverage does not satisfy the requirement.
>
> **Inclusion plan:** These customers will be included when [specific condition — e.g. "the localised version of all screens is complete, reviewed, and confirmed to meet the market's requirements"]. Target inclusion: [date or milestone].
>
> **Implementation:** `region != '[X]'` — or equivalently, `region IN (...)` with the excluded market explicitly omitted.

[If a market has a sector-specific regulatory constraint:]
> **Regulatory note:** If this product touches a regulated function in [market] (e.g. a function reserved to a licensed provider, or subject to sector-specific disclosure rules), confirm with legal whether those customers should be included or excluded before launch.

---

### Technical exclusions

| Exclusion | Reason | Implementation | Inclusion plan |
|-----------|--------|----------------|----------------|
| [e.g. Customers on legacy system (pre-2018 accounts)] | [e.g. Legacy system API does not support real-time data lookup required by this feature] | [e.g. `system_version != 'LEGACY'` or `account_created_year >= 2018`] | [e.g. Include when legacy system migration is complete — planned next quarter. Owner: [Platform team].] |
| [e.g. Business accounts] | [e.g. Product designed and validated for individual accounts only — business complexity not in scope] | [e.g. `customer_type = 'INDIVIDUAL'`] | [e.g. Business version to be scoped separately — no current timeline.] |

---

### Operational exclusions

| Exclusion | Reason | Implementation | Inclusion plan |
|-----------|--------|----------------|----------------|
| [e.g. Customers with an active complaint] | [e.g. Risk of escalation during a sensitive customer relationship] | [e.g. `active_complaint_count = 0` — confirm data availability with support team] | [e.g. Include once complaint is resolved — no exclusion after closure.] |

---

## Expansion path

The sequence for expanding access beyond the initial launch audience. Each tier adds a new group. Gates between tiers are defined in `launch-plan-definer`.

| Tier | Audience added | Condition for inclusion | Estimated timing |
|------|---------------|------------------------|-----------------|
| Tier 1 — Initial launch | [Primary audience as defined above] | Launch criteria met | [Launch date] |
| Tier 2 | [e.g. Additional market] | [e.g. Localised version complete and reviewed] | [e.g. 6 weeks post-launch] |
| Tier 3 | [e.g. Additional segment] | [e.g. Segment-specific legal/operational review complete] | [e.g. 10 weeks post-launch] |
| Full availability | [All eligible customers] | [e.g. All exclusions resolved, performance at scale confirmed] | [e.g. 16 weeks post-launch] |

Gates and criteria for moving between tiers are defined in `launch-plan-definer`.

---

## Open items

| Item | Owner | By when | Blocks |
|------|-------|---------|--------|
| [e.g. Audience size estimate — confirm with data team] | [Data analyst] | [Date before launch planning] | Launch planning |
| [e.g. Legacy system exclusion — confirm implementation approach] | [Platform engineering] | [Date] | Engineering |
| [e.g. Localisation timeline for additional market] | [PM / UX writer] | [Date] | Tier 2 expansion |
```

---

## Bias guards

**Unimplementable criteria**
A launch audience defined by characteristics that cannot be queried from a data system is not a launch audience — it is an aspiration. Every criterion must have an implementable form. The skill will flag any criterion that cannot be expressed as a data rule and ask for a more precise version before including it.

**Localisation / regulatory blind spots**
Market-readiness gaps (a required language, a regulatory obligation, a data-residency rule) are a common and costly oversight. The skill proactively asks about readiness in every in-scope market rather than waiting for the user to raise it — because the cost of discovering the exclusion after launch is significantly higher than confirming it before.

**Audience conflation**
The launch audience is not the long-term target audience. The skill explicitly distinguishes between the two — the long-term target is carried forward from `user-profile-definer` and used as a reference, not as the launch definition. A narrower launch audience is not a failure of ambition; it is a risk management decision.

**Missing inclusion plans**
An exclusion without an inclusion plan is a permanent exclusion. The skill requires every exclusion to have an inclusion plan — even if the plan is "no current timeline — to be scoped separately." Acknowledging that an exclusion has no current plan is better than leaving it implicit.

---

## What this skill does not do

- It does not define the rollout gates and tier criteria. That is `launch-plan-definer`.
- It does not produce customer communications. That is `comms-plan-drafter`.
- It does not implement the feature flag or access control. It produces the specification engineering implements.
- It does not provide legal advice on regulatory exclusions. It flags the constraints — legal confirmation is required before finalising exclusions for regulated markets.

---

## Quality checklist

Before carrying the launch audience definition into launch planning, confirm:

- [ ] Every criterion is implementable — expressed as a data rule with a named source
- [ ] Market readiness is confirmed for every in-scope market — either included with the experience ready, or excluded with a documented inclusion plan
- [ ] Every exclusion has a stated reason and an inclusion plan — no exclusions without a path to inclusion
- [ ] Audience size has been estimated — or the gap is documented as an open item with an owner
- [ ] Implementation note specifies the behaviour for excluded customers — they do not encounter a blank or broken experience
- [ ] The expansion path tiers are documented — even if dates are TBC

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `launch-plan-definer` — the expansion path tiers and exclusions become the input for rollout gate definition
- `comms-plan-drafter` — the initial audience definition shapes what communications are sent, to whom, and when
- `positioning-crafter` — the launch audience informs which segment the positioning must resonate with first
- Engineering — the implementation notes are the specification for feature flag or access control implementation
