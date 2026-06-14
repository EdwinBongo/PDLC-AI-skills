---
name: pov-test-designer
stage: Design
activity: Proof of value testing
version: 1.0
tone: Analyst — precise, structured, direct
outputs: PoV test blueprint + instrumentation brief + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# pov-test-designer

A skill for designing a structured proof of value test against a confirmed hypothesis. Selects the right test mechanism, checks statistical viability, produces a complete test blueprint with go/no-go criteria carried forward from upstream, and generates an instrumentation brief for engineering. Pairs with `pov-test-analyser` which processes results once the test is complete.

---

## Purpose

Most PoV tests are designed backwards. The team decides what to build, ships it to a subset of users, and then looks at whatever metrics happen to move — treating correlation as confirmation. The hypothesis is never clearly stated. The mechanism is chosen by default. The success threshold is set after the results are in.

This skill reverses that. It starts from the hypothesis and the metrics that were agreed earlier, selects the mechanism that will actually answer the question, checks whether the available traffic and time make a statistically meaningful result possible, and produces a blueprint the whole team — PM, engineering, and data — can work from before anything is built or instrumented.

The go/no-go criteria come from `go-no-go-documenter`. This skill does not redefine them. It operationalises them into a test that can actually produce a verdict.

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what it is, in a line
3. **Target users** — who they are and the situation they're in
4. **What's being validated** — the hypothesis this test is designed to prove
5. **Who you're testing with** — the audience or cohort, and roughly how much traffic is available

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `pov-test-designer--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## When to use

Use this skill when:
- The hypothesis has been confirmed through `hypothesis-developer`
- Success metrics, baselines, and go/no-go criteria have been defined through `success-metric-definer`, `time-bound-target-definer`, and `go-no-go-documenter`
- The team is ready to design the PoV test before building or instrumenting anything
- Technical feasibility has been established (through `tech-poc-findings` if a POC was run, or through informal assessment if not)

Do not use this skill before success metrics and go/no-go criteria exist. A PoV test without pre-defined success criteria is an experiment — it produces observations, not a verdict. Return to `success-metric-definer` and `go-no-go-documenter` first.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `go-no-go-documenter` — go/no-go criteria, decision date, decision owner (required)
- `success-metric-definer` — primary metrics, baselines, success thresholds, OKR mapping (required)
- `time-bound-target-definer` — validation window, milestone schedule, measurement cadence (required)
- `tech-poc-findings` — confirmed architecture option, what was proven technically (optional but recommended if a POC was run)
- `hypothesis-developer` — confirmed hypothesis, assumption map, critical assumptions (optional)

The three required inputs — go/no-go criteria, success metrics, and time-bound targets — are the foundation of the test design. Without them, the skill cannot produce a statistically grounded blueprint.

**2. Pasted summary**
If formal upstream outputs don't exist, paste a description of the hypothesis, the metrics, the baseline, the success threshold, and the validation window. The skill will ask structured clarifying questions before designing the test.

**3. Description only**
Describe the initiative, what you're trying to prove, and what success looks like. The skill will work with what it has, flag what's missing, and note where confidence in the test design is lower as a result.

---

## How to use

### Step 1 — Provide your inputs
Paste upstream outputs or describe the situation. The skill reads everything before responding.

### Step 2 — Confirm inferred context

The skill reads the inputs and presents the following for confirmation:

> **Inferred context — please confirm or correct**
>
> - **Hypothesis:** [Carried forward from upstream]
> - **Primary metric(s):** [From success-metric-definer — name, definition, baseline, success threshold]
> - **Go/no-go criteria:** [From go-no-go-documenter — what must be true on the decision date]
> - **Validation window:** [From time-bound-target-definer — start, end, ramp, observation period, decision date]
> - **Confirmed architecture:** [From tech-poc-findings if available — which option was confirmed, any conditions]
> - **Critical assumptions still open:** [From hypothesis-developer — assumptions that haven't been validated yet]
> - **Available traffic (if known):** [Inferred from any context provided — will be asked if not]

Correct what is wrong. Confirm what is right. The skill will not proceed to mechanism selection until this is confirmed.

### Step 3 — Mechanism selection

The skill recommends a test mechanism based on four factors:

1. **Hypothesis type** — are you testing whether something is technically possible (already done via POC), whether customers want it, or whether it produces the expected metric movement?
2. **Traffic volume** — how many users are available to test with in the validation window?
3. **Architecture support** — what can actually be instrumented and measured given the confirmed technical approach?
4. **Data requirement** — does the go/no-go decision require instrumented metric movement (A/B, prototype, smoke test) or is directional demand signal sufficient (concierge, Wizard of Oz)?

The skill presents its recommendation with reasoning, then asks for confirmation or override:

> **Recommended mechanism: [Mechanism name]**
>
> **Reasoning:**
> - [Factor 1 — e.g. "Traffic volume of ~2,000 sessions/week supports an A/B test reaching statistical significance within the 6-week observation window"]
> - [Factor 2 — e.g. "Go/no-go criteria require movement in a tracked metric — mechanisms that produce demand signal only would not satisfy the decision criteria"]
> - [Factor 3 — e.g. "Confirmed architecture supports client-side event tracking via your analytics platform without additional backend instrumentation"]
>
> **Alternatives considered:**
> | Mechanism | Why not recommended |
> |-----------|-------------------|
> | [Alternative] | [Specific reason — e.g. "Traffic too low to reach significance within the validation window"] |
>
> Confirm this mechanism or select an alternative. If you select an alternative that produces demand signal only (concierge or Wizard of Oz), the skill will flag that the current go/no-go criteria may need to be reviewed — these mechanisms cannot directly satisfy metric-based criteria.

---

### Mechanism reference

**A/B test**
Split traffic randomly between a control group (current experience) and one or more variants (new experience). Measures metric movement attributable to the change. Requires sufficient traffic to reach statistical significance within the validation window. The most rigorous mechanism for attributing metric movement to a specific intervention — but requires engineering instrumentation and enough traffic to be viable.
*Data type: Instrumented metric movement. Suitable for metric-based go/no-go decisions.*

**Prototype test**
A lightweight, functional version of the solution is exposed to a defined cohort. May not be fully integrated into production systems but is real enough that users interact with it as they would the finished product. Measures actual behaviour, not stated intent. Lower engineering overhead than a full A/B test but still produces trackable signal.
*Data type: Instrumented behaviour. Suitable for metric-based go/no-go decisions with caveats on attribution.*

**Smoke test**
Ship the minimum viable surface — often just an entry point, a sign-up, or a call to action — and measure whether users engage with it before the full solution exists. Tests demand without building the solution. Fast and low-cost, but only answers "do users want to try this?" not "does it produce the expected outcome?"
*Data type: Engagement signal. Partially suitable for metric-based go/no-go decisions — depends on what the primary metric is.*

**Concierge**
Manually deliver the value proposition to a small cohort of real customers, as if the product exists, with a human doing the work the system would eventually do. No technology required. Tests whether customers want and use the value proposition before any build investment. Does not produce instrumented metric data — produces behavioural and qualitative signal.
*Data type: Demand signal only. Not suitable for metric-based go/no-go decisions. Use when the primary question is "do customers want this?" not "does it move [specific metric]?"*

**Wizard of Oz**
Customers interact with what appears to be an automated product — a UI, a form, a flow — but a human fulfils the request behind the scenes. Tests demand and UX without the backend existing. Note: this mechanism can carry disclosure considerations — customers should not be led to believe they are interacting with a fully automated system when the trust, legal, or regulatory implications of that belief are material.

> ⚑ **Disclosure note for Wizard of Oz:** In regulated or sensitive contexts, customer communications and service interactions may be subject to disclosure obligations. Before running a Wizard of Oz test on any customer-facing journey, confirm with the relevant legal, compliance, or trust-and-safety stakeholders that the test design does not create a disclosure obligation or a customer expectation that cannot be met by the eventual automated solution.

*Data type: Demand signal only. Not suitable for metric-based go/no-go decisions. Same caveats as concierge plus disclosure risk.*

---

### Step 4 — Statistical viability check

For A/B tests and prototype tests, the skill runs a viability calculation before producing the blueprint.

> **Statistical viability check**
>
> **Inputs:**
> - Baseline conversion rate: [From success-metric-definer]
> - Minimum detectable effect (MDE): [The smallest metric movement that would constitute a meaningful result — derived from the success threshold in success-metric-definer]
> - Statistical confidence: 95% (default) / [other if specified]
> - Statistical power: 80% (default) / [other if specified]
> - Available traffic per week: [From context provided or asked]
> - Observation window: [From time-bound-target-definer]
>
> **Minimum sample size required:** [n] users per variant
> **Total sample required:** [n × number of variants] users
> **Weeks to reach sample at current traffic:** [X weeks]
> **Observation window available:** [X weeks from time-bound-target-definer]
>
> **Verdict: Viable / Not viable / Marginal**

**Viable** — traffic is sufficient to reach the required sample within the observation window. Proceed.

**Not viable** — traffic is insufficient. The skill presents options:
> - Extend the observation window to [X weeks] — confirm with `time-bound-target-definer` that this fits the quarterly KR cycle
> - Lower the confidence threshold to 90% — reduces required sample to [n], viable in [X weeks]. Note: increases the risk of a false positive.
> - Switch to a prototype test with a defined cohort — removes the traffic dependency but limits attribution
> - Switch to a smoke test — answers a narrower question but viable within the current window

**Marginal** — traffic is sufficient but only just. The skill flags this:
> ⚑ **Marginal viability:** At current traffic levels, the test will reach the minimum sample size [X days] before the observation window closes. There is limited buffer if traffic drops or ramp takes longer than expected. Recommend building 10–15% buffer into the timeline or accepting a slightly wider confidence interval.

The PM confirms how to proceed before the blueprint is built.

---

### Step 5 — Build the test blueprint

Once mechanism and viability are confirmed, the skill produces the full test blueprint.

### Step 6 — Build the instrumentation brief

After the blueprint is confirmed, the skill produces a separate instrumentation brief for engineering.

### Step 7 — Request outputs

- *"Give me the full blueprint"* — complete test design in `.md`
- *"Give me the instrumentation brief"* — engineering spec for event tracking
- *"Give me both"* — both documents in sequence
- *"Give me the AI-ready .md"* — structured output for `pov-test-analyser`

---

## Output format

---

### PoV test blueprint

```markdown
# PoV test blueprint — [Initiative name]
[Date] · PM: [Name] · Decision date: [From go-no-go-documenter] · Mechanism: [Selected mechanism]

---

## Hypothesis under test

[Confirmed hypothesis carried forward from hypothesis-developer or upstream context]

**What this test will prove:**
[Plain language — what a positive result would confirm about the hypothesis, and what a negative result would mean]

---

## Test design

**Mechanism:** [A/B test / Prototype test / Smoke test / Concierge / Wizard of Oz]

**Control:** [Description of the current experience — what the control group sees or does]

**Variant(s):**
| Variant | Description | What it tests |
|---------|-------------|--------------|
| Variant A | [What is different from control] | [Which part of the hypothesis this variant addresses] |
| Variant B (if applicable) | | |

**Traffic split:** [e.g. 50/50 control/variant — or cohort definition for non-A/B mechanisms]

**Audience:**
- **Inclusion criteria:** [Who is eligible for the test — segment, behaviour, device, geography]
- **Exclusion criteria:** [Who should not be included — e.g. existing users who have seen a previous variant, users mid-transaction, high-value segments where risk of a degraded experience is unacceptable]

**Targeting approach:**
[How the split or cohort will be implemented — e.g. "Random 50/50 split via your experimentation platform on the checkout page, cookied to prevent users switching variants" / "Manual cohort selection via a CRM segment export" / "Feature flag via [internal tool]"]

---

## Success and failure criteria

These criteria are carried forward from `go-no-go-documenter` and cannot be modified here. They were agreed before the test was designed.

**Go criteria — all of the following must be true on [decision date]:**

| Criterion | Metric | Threshold | Measurement source |
|-----------|--------|-----------|-------------------|
| [Criterion 1] | [Metric name] | [≥ / ≤ threshold value] | [Data source] |
| [Criterion 2] | | | |

**Guardrail criteria — none of the following may be breached at any point during the test:**

| Guardrail metric | Tolerance | Action if breached |
|-----------------|-----------|-------------------|
| [Metric] | [e.g. No more than 5% decline from baseline] | [e.g. Pause test immediately and escalate] |

**No-go outcomes:**
[Carried forward from go-no-go-documenter — what happens if criteria are not met]

---

## Timeline

| Milestone | Date | What happens |
|-----------|------|-------------|
| Instrumentation complete | [Date] | Engineering confirms all events are firing correctly in staging |
| Baseline confirmed | [Date] | Pre-test baseline measurement locked — from time-bound-target-definer |
| Test launches | [Date] | Variant goes live to defined audience |
| Ramp signal check | [Date] | Leading indicators reviewed — are early signals consistent with trajectory? |
| Midpoint check | [Date] | Primary metric reviewed against milestone value from time-bound-target-definer |
| Observation window closes | [Date] | No further changes to the test — results captured |
| Analysis complete | [Date] | pov-test-analyser run — findings ready for decision |
| Decision date | [Date] | Go/no-go call made by [decision owner from go-no-go-documenter] |

---

## Measurement cadence

[Carried forward from time-bound-target-definer]

| What | Frequency | Owner | Forum |
|------|-----------|-------|-------|
| Leading indicator check | [Daily / Weekly] | [Role] | [e.g. Async update] |
| Primary metric review | [Weekly] | [Role] | [e.g. Sprint review] |
| Guardrail check | [Weekly] | [Role] | [e.g. Async dashboard] |
| Midpoint assessment | [Once] | [Role] | [e.g. Dedicated sync] |

---

## What this test does not measure

[Explicit list of what is out of scope — prevents the test being used to answer questions it wasn't designed for]

- [e.g. "Long-term retention impact — the observation window is too short to measure retention effects"]
- [e.g. "Customer satisfaction — NPS and CSAT are not primary metrics for this test"]
- [e.g. "Performance at production-scale load — the prototype runs on separate infrastructure"]
```

---

### Instrumentation brief

A separate document for the engineering team. Defines every event that needs to be tracked, what it measures, when it fires, what properties it must carry, and how to implement it in the team's analytics tooling.

```markdown
# Instrumentation brief — [Initiative name]
[Date] · For: Engineering · Test mechanism: [Mechanism] · Decision date: [Date]

---

## Overview

This brief defines the tracking required to measure the PoV test for [initiative name]. All events listed below must be firing correctly in staging before the test launches. The PM and data lead will sign off on instrumentation before go-live.

---

## Tooling

**Primary analytics platform:**
[Specify the analytics platform your team uses — e.g. a product analytics tool, an experimentation platform, or a CDP]

- Product analytics tool: Events are implemented as custom events with associated properties. Confirm the event names and property assignments with the data/analytics team before implementation — do not assume available slots or naming conventions.
- Experimentation platform: Used for A/B test delivery and audience splitting. Requires an activity to be configured with the correct audience rules, traffic allocation, and success metrics before launch.
- Content/personalisation platform: If the variant is delivered through a managed page or component, the variant content should be implemented as a component or personalisation rule targeting the defined audience. Coordinate with the platform team on deployment approach.
- The event names, properties, and trigger conditions defined below apply regardless of tooling — only the implementation syntax changes.

---

## Events to track

### Primary metric events

These events directly measure the primary metric(s) from `success-metric-definer`. They are the minimum required for a go/no-go decision.

**Event: [Event name]**

| Property | Value |
|----------|-------|
| **What it measures** | [Which primary metric this event contributes to] |
| **When it fires** | [Exact user action or system event that triggers this — be precise. E.g. "When the user clicks the 'Confirm order' button on the checkout summary screen, after all required fields are completed"] |
| **Where it fires** | [Page, screen, or component — include URL pattern or page name] |
| **Required properties** | [Data that must be sent with the event — e.g. order ID, user segment, variant assignment, timestamp] |
| **Tool-agnostic implementation** | [e.g. `analytics.track('order_confirmed', { order_id, variant, user_segment })`] |
| **Validation check** | [How to confirm this event is firing correctly in staging — e.g. "Use your analytics debugger or the browser console to confirm the event fires on button click with the correct property values"] |

[Repeat for each primary metric event]

---

### Guardrail metric events

These events measure the guardrail metrics. They must fire throughout the test — not just during the primary measurement period.

**Event: [Event name]**

[Same structure as primary metric events]

---

### Leading indicator events

These events measure the leading indicators from `time-bound-target-definer`. They should be checked at the ramp signal milestone to confirm the test is tracking toward the primary metric.

**Event: [Event name]**

[Same structure]

---

### Variant assignment event

Regardless of mechanism, the system must record which variant each user was assigned to. Without this, results cannot be split by control vs variant.

**Event: Variant assignment**

| Property | Value |
|----------|-------|
| **When it fires** | On first exposure to the test — before any interaction with the variant |
| **Required properties** | User identifier (anonymised), variant assignment (control / variant-a / variant-b), timestamp, test ID |
| **Experimentation platform** | Most A/B platforms record this automatically for A/B activities — confirm reporting is configured to segment by experience |
| **Tool-agnostic** | `analytics.track('experiment_viewed', { experiment_id, variant, user_id_hash })` |

---

## Pre-launch instrumentation checklist

Before the test goes live, confirm all of the following with the PM and data lead:

- [ ] All primary metric events are firing in staging with the correct properties
- [ ] All guardrail events are firing
- [ ] Variant assignment is being recorded correctly — control and variant users are being distinguished
- [ ] The experimentation platform activity is configured with the correct audience, traffic split, and success metrics (if using one)
- [ ] The analytics report or dashboard is capturing the events — validate before launch
- [ ] The variant page, component, or personalisation rule is deployed to the correct surface (if applicable)
- [ ] Baseline measurement has been taken and locked — pre-test values recorded
- [ ] Dashboard or report is set up and accessible to PM and data lead before launch
- [ ] A plan exists to catch and fix instrumentation errors in the first 48 hours after launch — who monitors, how quickly they can respond

---

## Known instrumentation risks

[Any risks specific to this test's instrumentation — e.g. "The experimentation platform requires cookie consent — users who decline cookies will not be assigned to a variant and will see the control experience by default. Confirm this is acceptable for the test design."]
```

---

## Ethical flags

**Wizard of Oz — disclosure**
If this mechanism is selected, the skill displays the following before the blueprint is produced:

> ⚑ **Disclosure review required:** A Wizard of Oz test involves customers interacting with what appears to be an automated system while a human fulfils requests behind the scenes. In regulated or sensitive contexts, this may create expectations about system behaviour, data handling, or decision-making that differ from the eventual automated solution. Before proceeding, confirm with the relevant legal, compliance, or trust-and-safety stakeholders that: (1) the test design does not create a disclosure obligation, (2) any data collected during the test is handled consistently with the eventual production approach, and (3) customers are not disadvantaged by the manual process in ways the automated system would prevent.

**A/B tests on sensitive journeys**
If the test is on a high-stakes customer journey — payments, account recovery, health, financial, or any moment where a degraded experience could materially harm the user — the skill flags:

> ⚑ **Sensitive journey flag:** This test runs on a high-stakes journey. If the variant produces a worse experience than the control for the cohort assigned to it, those customers may be materially disadvantaged during a critical moment. Confirm that: (1) the variant has been reviewed for any ways it could actively harm the customer experience, (2) a guardrail is in place to detect and stop the test if customer outcomes deteriorate, and (3) the exclusion criteria remove any cohorts where a degraded experience would be unacceptable (e.g. users mid-transaction who cannot be disrupted).

---

## Bias guards

**Mechanism chosen by default**
A/B testing is often chosen because it's familiar, not because it's the right mechanism. The skill will flag if the recommended mechanism is A/B but traffic viability is marginal, an alternative would answer the same question with less risk, or the hypothesis doesn't require metric attribution — only demand signal.

**Success criteria set to match expected results**
If the success threshold from `go-no-go-documenter` appears to have been set at a level that is almost certain to be reached regardless of the variant's effect (e.g. a 1% lift threshold when the metric fluctuates ±5% naturally), the skill will flag this. A threshold that can always be cleared is not a threshold.

**Instrumentation gaps**
If any primary metric event does not have a clear trigger, location, and required properties, the skill will not produce the instrumentation brief until these are defined. An event without a precise trigger is an event that will not be implemented correctly.

**Testing the wrong thing**
If the selected mechanism and primary events measure something adjacent to the hypothesis rather than the hypothesis itself, the skill will flag the gap. E.g. if the hypothesis is about whether customers trust the checkout process more, but the primary event is a page view, the event does not test the hypothesis.

**Ignoring the ramp period**
If the observation window from `time-bound-target-definer` is set to start immediately after launch, the skill will flag that most tests have a ramp period during which data is noisy and early results should not be used for go/no-go decisions. The ramp period should be explicitly excluded from the primary metric measurement.

---

## Data threshold warning

If the statistical viability check produces a Not viable verdict and the PM chooses to proceed anyway without adjusting mechanism, window, or threshold, the skill will display:

> **Proceeding without statistical viability**
> The test as designed cannot reach statistical significance within the observation window at current traffic levels. Results will be directional only — not statistically meaningful. A go decision based on these results carries significant risk of acting on a false positive. This has been noted. Confirm to proceed.

The blueprint will be produced. The warning will appear prominently in the blueprint and in the AI-ready `.md`.

---

## What this skill does not do

- It does not run the test. It designs the blueprint the team uses to run it.
- It does not implement the instrumentation. It produces the brief engineering uses to implement it.
- It does not analyse results. That is `pov-test-analyser`.
- It does not set or modify go/no-go criteria. Those come from `go-no-go-documenter` and are carried forward unchanged.
- It does not replace a data analyst or statistician for complex multi-variant tests. T-shirt level sample size calculations are provided — for tests with multiple variants, non-standard distributions, or sequential testing designs, involve the data team before finalising the blueprint.
- It does not guarantee your analytics or experimentation tooling will support the instrumentation as described. Confirm with the platform and analytics teams before committing to a mechanism that depends on specific tooling capabilities.

---

## Quality checklist

Before instrumentation begins, confirm:

- [ ] Mechanism is confirmed and viability has been checked — marginal verdicts have been acknowledged
- [ ] Control and all variants are precisely defined — no ambiguity about what each group sees
- [ ] Inclusion and exclusion criteria are complete — no cohort that should be excluded has been missed
- [ ] Every primary metric event has a precise trigger, location, and required properties
- [ ] Guardrail events are defined and will be monitored throughout — not just at the decision date
- [ ] The variant assignment event is specified — results cannot be split without it
- [ ] The timeline matches `time-bound-target-definer` — no dates have been changed without a reason
- [ ] Ethical flags have been reviewed and signed off where applicable
- [ ] The instrumentation brief has been reviewed by an engineer before implementation begins — not handed over and assumed to be clear
- [ ] A pre-launch validation checklist has been agreed — instrumentation errors in the first 48 hours will be caught

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

When pushing to a work tracker, I can create a story or task for each instrumentation event with the implementation spec as the acceptance criteria, plus a separate item for dashboard/report setup — ready to drop into the engineering backlog.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `pov-test-analyser` — the blueprint's success criteria, mechanism, events, and timeline are the reference document for analysing results
- `customer-validator` — if customer validation is running in parallel, the test design informs what the validation sessions should probe
- Design — the test design and instrumentation brief inform the technical requirements for the production solution
