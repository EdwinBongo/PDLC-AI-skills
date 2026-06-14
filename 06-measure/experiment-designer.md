---
name: experiment-designer
stage: Measure
activity: Design a controlled experiment
version: 1.0
tone: Analyst — precise, quantitative, intellectually honest about uncertainty
outputs: Experiment design + pre-registered decision rule + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# experiment-designer

A skill for turning a hypothesis into a rigorous, pre-registered A/B or controlled experiment. Defines the primary metric and guardrails, the variant design, the unit of randomisation, the minimum detectable effect and sample size, the duration and stopping rules, and a decision rule written before the data arrives. Pairs with `experiment-analyser`, which reads the design and the results and makes the call.

---

## Purpose

Most experiments are decided before they run — and not in the way that word should mean. The team picks a variant they already believe in, ships it, watches a dashboard, and stops the moment the line crosses the one they were hoping for. There is no stated minimum effect, no sample-size calculation, no stopping rule, and no threshold agreed in advance. So whatever the data does, the team finds a reading of it that confirms what they wanted. That is not an experiment. It is a launch with a graph attached.

This skill builds the experiment properly, in the right order. It starts from a hypothesis and the metrics that were agreed upstream, derives the smallest effect worth detecting, works out how many units that requires and how long that takes, and writes a pre-registered decision rule — ship, kill, or iterate — before a single user is exposed. By the time the experiment launches, the only thing left to discover is the result. The verdict logic is already fixed.

The hypothesis comes from `hypothesis-developer`. The metrics, baselines, and thresholds come from `success-metric-definer`. This skill does not invent them. It operationalises them into an experiment that can produce an honest answer.

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what it is, in a line
3. **Target users** — who they are and the situation they're in
4. **What change you're testing** — the variant or intervention, and the metric system you measure it in (what your primary metric is and where it lives)

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `experiment-designer--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## When to use

Use this skill when:
- You have a hypothesis worth testing experimentally — ideally confirmed through `hypothesis-developer`
- Success metrics and baselines have been defined, ideally through `success-metric-definer`
- You can randomise exposure — you control who sees the change, and assignment can be made roughly at random
- You want a decision rule fixed before the experiment runs, so the result can't be re-interpreted after the fact

Do not use this skill when you cannot randomise. If everyone gets the change at once, you have a before/after comparison, not a controlled experiment — and before/after comparisons confound your change with everything else that moved in the same window (seasonality, marketing, a competitor's outage). In that case, design a quasi-experiment with an explicit control (a holdout region, a matched cohort, a synthetic control) and treat the result as weaker evidence. This skill will flag the limitation rather than pretend the comparison is clean.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `hypothesis-developer` — the hypothesis under test, assumption map, and what must be true to proceed (recommended)
- `success-metric-definer` — primary metric, baseline, guardrails, minimum success threshold, OKR mapping (strongly recommended — these are the foundation of the power calculation)

**2. Pasted summary**
If formal upstream outputs don't exist, paste the hypothesis, the metric you'll measure, its current baseline value, and the smallest movement you'd consider a real win. The skill will ask structured questions before designing the experiment.

**3. Description only**
Describe the change, who sees it, and what you hope it does. The skill will work with what it has, flag what's missing, and note where the design is weaker as a result — particularly if no baseline or threshold is available to power the test.

---

## How to use

### Step 1 — Provide your inputs
Paste upstream outputs or describe the situation. The skill reads everything before responding.

### Step 2 — Confirm inferred context

The skill reads the inputs and presents the following for confirmation:

> **Inferred context — please confirm or correct**
>
> - **Hypothesis under test:** [Carried forward from hypothesis-developer or pasted]
> - **The change being tested:** [The variant or intervention, stated as a single sentence]
> - **Primary metric:** [From success-metric-definer — name, precise definition, baseline value]
> - **Guardrail metrics:** [From success-metric-definer — what must not break]
> - **Minimum movement that would count as a win:** [From the success threshold, if available]
> - **Available exposure:** [Traffic, users, or units per week that can enter the experiment]
> - **Constraints:** [Any limits on duration, audience, or risk tolerance noted in the inputs]

Correct what is wrong. Confirm what is right. The skill will not proceed to the design until this is confirmed.

### Step 3 — Turn the hypothesis into a testable prediction

A hypothesis is a belief. An experiment tests a prediction. The skill restates the hypothesis as a falsifiable prediction with a direction and a metric attached:

> **Hypothesis:** [The belief — e.g. "New users abandon account opening because the identity-verification step feels risky."]
>
> **Testable prediction:** Showing [the variant — e.g. "an up-front 'your details are encrypted and never shared' reassurance on the verification step"] will **increase** [primary metric — e.g. "account-opening completion rate"] for [population — e.g. "new users entering the sign-up flow"] relative to the current experience.
>
> **What a null result would mean:** [If the metric does not move, what we learn — e.g. "the verification step is not the binding constraint on completion; the drop-off has another cause."]

If the prediction has no direction, or names no single primary metric, or could be confirmed by a result that wouldn't actually validate the hypothesis, the skill flags it before continuing. An experiment that can't fail isn't testing anything.

### Step 4 — Define the metrics

The skill confirms the metric structure for the experiment. There is exactly one primary metric — the one the decision turns on — plus guardrails.

**Primary metric**

| | Detail |
|--|--------|
| Metric | [Name] |
| Definition | [Numerator, denominator, unit — precise enough to implement] |
| Baseline | [Current value, time period, source] |
| Direction of success | [Increase / decrease] |
| Why this one | [Why it directly tests the prediction, not something adjacent to it] |

If more than one metric is proposed as primary, the skill pushes back. Two primary metrics is two experiments wearing one coat — and it doubles the chance of a false positive. Pick the one the ship decision actually depends on; the rest become secondary or guardrails.

**Guardrail metrics**

Metrics that must not deteriorate, even if the primary metric improves. A guardrail catches the win that quietly broke something else.

| Guardrail | Definition | Tolerance — must not breach | Why it matters |
|-----------|-----------|----------------------------|----------------|
| [Metric] | [Definition] | [e.g. no more than 2% relative decline] | [What harm this protects against — e.g. average order value, refund rate, page latency, support contact rate, unsubscribe rate] |

### Step 5 — Design the variants

> **Control:** [The current experience, described precisely — what the control group sees or does. The control is the existing experience, not "nothing."]
>
> **Treatment(s):**
>
> | Variant | What changes from control | Which part of the prediction it tests |
> |---------|--------------------------|--------------------------------------|
> | Treatment A | [The single, isolated change] | [The mechanism it probes] |
> | Treatment B (optional) | [If testing more than one variant] | [Note: each extra variant raises the sample needed and the false-positive risk] |

The skill enforces one discipline here: **change one thing.** If the treatment bundles several changes together, a positive result tells you the bundle worked but not which part — and a flat result tells you nothing, because one change may have helped while another hurt. If multiple changes must ship together for product reasons, the skill notes that the experiment measures the bundle and the design cannot attribute the effect to any single element.

### Step 6 — Choose the unit of randomisation

The unit of randomisation is what gets independently assigned to control or treatment. Getting this wrong is the most common silent flaw in an experiment.

The skill recommends a unit and explains why:

> **Recommended unit: [user / session / device / account / cohort / cluster — e.g. cluster by clinic, by store, by team]**
>
> **Reasoning:**
> - **Consistency of experience** — [If a user could otherwise see control on one visit and treatment on the next, randomise by user, not session, so each person has one consistent experience.]
> - **Interference between units** — [If units affect each other — users who share a workspace, drivers in the same city, members of the same household — randomising at the individual level leaks the treatment across the boundary. Randomise at the level where the interaction happens, e.g. by workspace or by region.]
> - **What the metric is measured on** — [The unit of randomisation should match or contain the unit the metric is counted on, or the analysis will be biased.]

The skill flags the two classic traps explicitly:
- **Randomising too granularly** — assigning by session when behaviour carries across sessions inflates your apparent sample and breaks independence.
- **Network/spillover effects** — if treated users change the experience of control users (marketplaces, social features, shared resources), individual-level randomisation contaminates the control. Cluster randomisation is the fix, at the cost of a larger required sample.

### Step 7 — Minimum detectable effect, sample size, and power

The skill works out how much exposure the experiment needs to detect a real effect.

> **Power calculation**
>
> **Inputs:**
> - Baseline rate (or mean and standard deviation for a continuous metric): [From success-metric-definer]
> - **Minimum detectable effect (MDE):** [The smallest true effect worth detecting — anchored to the minimum success threshold. Not the effect you hope for; the smallest one that would change the decision. A smaller MDE costs dramatically more sample.]
> - Significance level (alpha): 0.05 (default) — the false-positive rate you'll accept
> - Power (1 − beta): 0.80 (default) — the chance of detecting the MDE if it's real
> - Number of variants: [Including control]
> - Tails: [Two-tailed (default — safer; detects a move in either direction) / one-tailed (only if a move in the wrong direction is genuinely irrelevant)]
>
> **Required sample per variant:** [n]
> **Total required sample:** [n × variants]
> **At available exposure of [X units/week]: [Y] weeks to reach sample**
>
> **Verdict: Adequately powered / Underpowered / Marginal**

The skill is explicit about the trade-off the PM is making:
- A **smaller MDE** (detecting subtler effects) requires a **larger sample** — roughly quadrupling sample to halve the detectable effect.
- **More variants** split the traffic and raise the multiple-comparison risk, demanding correction and more sample.
- **Lower power** finds fewer real effects; **higher significance** (lower alpha) demands more sample.

If the experiment is **underpowered** at the available exposure, the skill presents honest options rather than waving it through:
> - Increase the MDE — only test for effects large enough to matter and reach within the window
> - Extend the duration — confirm it fits the decision timeline
> - Reduce the number of variants — concentrate traffic on one treatment
> - Accept a quasi-experiment or a directional read, clearly labelled as weaker evidence
> - Don't run it — an underpowered experiment that returns "no significant effect" tells you almost nothing, because it couldn't have detected the effect even if it were there

> ⚑ **T-shirt-sizing note:** These sample-size figures are planning estimates using standard formulas. For experiments with skewed metrics (revenue, time-on-task), clustered randomisation, multiple variants, or sequential analysis, the true required sample differs — involve a data analyst or statistician to confirm before committing.

### Step 8 — Duration and stopping rules

> **Planned duration:** [From the power calculation — weeks to reach the required sample, plus any ramp]
>
> **Minimum run-time — regardless of sample:** at least one full business cycle (typically one to two complete weeks) so weekday/weekend and within-week patterns are represented. A test that hits its sample in three days has still only seen three days of behaviour.
>
> **Ramp:** [If the change is risky, ramp exposure — e.g. 5% → 25% → 50% — to limit blast radius. The primary measurement window starts after ramp completes; ramp-period data is excluded.]
>
> **Stopping rules — agreed before launch:**
>
> | Stop trigger | Condition | Action |
> |--------------|-----------|--------|
> | Scheduled end | Sample reached **and** minimum run-time elapsed | Proceed to analysis |
> | Guardrail breach | Any guardrail crosses its tolerance | Stop immediately, ship control, investigate |
> | Serious harm | [Any safety, trust, legal, or severe UX failure] | Stop immediately, escalate |
> | Pre-planned interim look (optional) | [Only with a corrected significance boundary — see below] | Stop for success/futility only at the planned look |

> ⚑ **No peeking.** The single most common way experiments produce false positives is stopping the moment the result looks significant. Every time you check an in-progress experiment and decide whether to stop based on what you see, you inflate the false-positive rate. The rule: do not make stop/ship decisions from interim significance. If interim looks are operationally necessary, plan them in advance and apply a sequential-testing correction (e.g. an alpha-spending boundary) so the overall false-positive rate stays at 0.05. Monitoring guardrails for harm is always allowed — that is a safety check, not a success check.

### Step 9 — Write the pre-registered decision rule

This is the heart of the skill. Before the experiment runs, the skill writes the rule that turns the result into a decision — so nobody has to negotiate the meaning of the data after they've seen it.

> **Pre-registered decision rule** — agreed on [date], before exposure begins
>
> At the close of the experiment, given the observed effect on **[primary metric]** with its 95% confidence interval, and the guardrail results:
>
> | Outcome | Condition | Decision |
> |---------|-----------|----------|
> | **Ship** | Primary metric improves by ≥ [MDE], statistically significant at the agreed level, **and** no guardrail breached | Roll out the treatment to 100% |
> | **Iterate** | Effect is positive but below the MDE, or significant but a guardrail moved toward its tolerance, or the confidence interval straddles the MDE | Refine the variant and re-test; the mechanism shows promise but isn't proven |
> | **Kill** | No significant effect, **or** the effect is negative, **or** a guardrail was breached | Do not ship; return to `hypothesis-developer` to reframe |
>
> **Decision owner:** [Who makes the call] · **Decision date:** [When]
>
> This rule is fixed. If the result is genuinely ambiguous in a way the rule didn't anticipate, that is escalated to the decision owner as a named ambiguity — it is not resolved by quietly relaxing the thresholds.

### Step 10 — Validity threats review

Before producing the design, the skill walks the threats that could make the result a lie even when the statistics are clean:

| Threat | What it is | Mitigation in this design |
|--------|-----------|--------------------------|
| **Novelty effect** | Users react to the change because it's new, not because it's better; the effect fades | Run long enough to see the effect stabilise; watch for a strong early spike that decays |
| **Primacy / change aversion** | Existing users dislike any change at first, masking a real improvement | Segment new vs returning users; give returning users time to adapt |
| **Seasonality** | A holiday, pay-cycle, or event in the window inflates or depresses the metric for both arms | Run across a full cycle; randomisation protects the comparison, but interpret absolute levels with care |
| **Interaction with other experiments** | Another live experiment touches the same users or metric | Check for overlapping experiments; isolate or coordinate |
| **Peeking / optional stopping** | Stopping when the result first looks significant | Fixed sample and run-time; no interim success decisions (Step 8) |
| **Sample ratio mismatch (SRM)** | Assignment doesn't actually split as designed (e.g. not really 50/50), signalling a bug | Pre-register the expected split; `experiment-analyser` checks it first |
| **Selection / triggering bias** | Only some users are eligible to be exposed, and eligibility correlates with the metric | Define the trigger point precisely; randomise at or before the trigger, count only triggered users in both arms |

### Step 11 — Request outputs

- *"Give me the full experiment design"* — complete design in `.md`
- *"Give me the decision rule"* — just the pre-registered decision rule, for sign-off
- *"Give me the AI-ready .md"* — structured output for `experiment-analyser`

---

## Output format

```markdown
# Experiment design — [Experiment name]
[Date] · Owner: [Name] · Decision date: [Date] · Status: Pre-registered

---

## Hypothesis and prediction

**Hypothesis:** [Belief under test, carried forward]
**Testable prediction:** [Directional prediction with metric]
**What a null result means:** [The learning if the metric doesn't move]

---

## Metrics

**Primary metric:** [Name] — [definition], baseline [value], success = [direction]
**Guardrails:**
| Guardrail | Tolerance | Protects against |
|-----------|-----------|-----------------|
| [Metric] | [Tolerance] | [Harm] |

---

## Design

**Control:** [Current experience]
**Treatment(s):**
| Variant | Change from control | Tests |
|---------|--------------------|-------|
| A | [Single change] | [Mechanism] |

**Unit of randomisation:** [Unit] — [why]
**Assignment:** [How the split is implemented — e.g. feature flag, experimentation platform]
**Traffic allocation:** [e.g. 50/50]

---

## Power and duration

| | Value |
|--|-------|
| Baseline | [Value] |
| Minimum detectable effect (MDE) | [Value] |
| Significance (alpha) | [0.05] |
| Power | [0.80] |
| Required sample per variant | [n] |
| Available exposure | [X / week] |
| Planned duration | [Y weeks] (min run-time [Z]) |
| Power verdict | [Adequately powered / Underpowered / Marginal] |

---

## Stopping rules

| Trigger | Condition | Action |
|---------|-----------|--------|
| Scheduled end | Sample + min run-time | Analyse |
| Guardrail breach | Any guardrail tolerance crossed | Stop, ship control |
| Serious harm | [Condition] | Stop, escalate |

No interim success decisions unless a corrected sequential look is pre-planned.

---

## Pre-registered decision rule

| Outcome | Condition | Decision |
|---------|-----------|----------|
| Ship | [Condition] | Roll out |
| Iterate | [Condition] | Refine and re-test |
| Kill | [Condition] | Do not ship |

Decision owner: [Name] · Decision date: [Date]

---

## Validity threats and mitigations

| Threat | Mitigation |
|--------|-----------|
| [Threat] | [Mitigation] |

---

## What this experiment does not measure

- [Explicit out-of-scope effects — e.g. long-term retention beyond the window, effects on segments excluded from the trigger]
```

---

## Bias guards

**The MDE set to whatever the experiment can detect**
If the minimum detectable effect appears to have been chosen to make the sample size feasible rather than to reflect the smallest effect that would actually matter, the skill flags it. The MDE should come from the decision — "below this, we wouldn't ship" — not from the traffic you happen to have.

**Confirmation-shaped success criteria**
If the ship condition is set so loosely that almost any positive wobble would clear it (e.g. "any improvement"), the skill flags it. A threshold the metric's natural noise can clear on its own is not a threshold.

**One change, dressed as one variant**
If the treatment bundles several distinct changes, the skill notes that a positive result cannot be attributed to any single element and asks whether the bundle is intentional or whether the changes should be tested separately.

**Multiple primary metrics**
If more than one metric is named as primary, the skill pushes back — each additional primary metric is another independent test and another chance at a false positive. The decision should turn on one.

**Wrong unit of randomisation**
If the proposed unit allows the same user to experience both arms, or if treated and control units can interfere with each other, the skill will not finalise the design until the unit is corrected or the contamination is acknowledged.

**Peeking baked into the plan**
If the team intends to "watch it and call it when it's clearly winning," the skill flags this as optional stopping and refuses to treat it as a valid stopping rule without a sequential correction.

---

## Data threshold warning

If no reliable baseline is available for the primary metric, the skill will display the following before producing the design:

> **No baseline — power cannot be calculated**
> A sample-size and power calculation requires the metric's current baseline (a rate, or a mean and standard deviation). Without it, the required sample and duration are guesses. Establish a baseline first — through `success-metric-definer` or a short measurement period — or proceed with the explicit understanding that the duration and power figures are placeholders, not commitments.

If the available exposure cannot reach the required sample within any reasonable window, the skill will display:

> **Structurally underpowered**
> At the available exposure, this experiment cannot detect the minimum effect that matters within a sensible timeframe. Running it anyway risks a "no significant effect" result that is uninformative — it would have missed a real effect even if one existed. Reconsider the MDE, the variant count, or whether a controlled experiment is the right instrument here.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

When pushing to a work tracker, I can create the experiment as an epic with the instrumentation, launch, and analysis steps as linked tasks, and attach the pre-registered decision rule so it's locked in the record before launch.

---

## What this skill does not do

- It does not run the experiment. It produces the design the team runs.
- It does not analyse the results. That is `experiment-analyser`.
- It does not invent the hypothesis or the metrics. Those come from `hypothesis-developer` and `success-metric-definer` and are carried forward.
- It does not replace a statistician for complex designs. The sample-size figures are planning estimates; multi-variant, clustered, sequential, or skewed-metric designs need a data professional to confirm.
- It does not guarantee your platform can implement the randomisation or instrumentation as described. Confirm with the experimentation and analytics teams before committing.

---

## Quality checklist

Before the experiment launches, confirm:

- [ ] The hypothesis is stated as a directional, falsifiable prediction
- [ ] There is exactly one primary metric, precisely defined, with a baseline
- [ ] Guardrails are defined with tolerances and will be monitored throughout
- [ ] Each treatment changes one thing — or the bundle is acknowledged as a bundle
- [ ] The unit of randomisation gives each unit one consistent experience and accounts for interference
- [ ] The MDE reflects the smallest effect that would change the decision, not the sample available
- [ ] Sample size and power are calculated; an underpowered design has been flagged, not ignored
- [ ] The minimum run-time covers a full business cycle
- [ ] Stopping rules are agreed in advance; no interim success decisions without a sequential correction
- [ ] The decision rule — ship / iterate / kill — is pre-registered with an owner and a date
- [ ] Validity threats have been reviewed and mitigated where possible

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `experiment-analyser` — the design's primary metric, guardrails, MDE, expected split, stopping rules, and pre-registered decision rule are the reference document the analysis is read against
- `success-metric-definer` — if the experiment surfaces a metric or baseline problem, that learning returns upstream for the next cycle
- `hypothesis-developer` — if the decision rule resolves to kill, the next hypothesis is reframed from what the experiment ruled out
