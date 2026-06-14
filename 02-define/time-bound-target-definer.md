---
name: time-bound-target-definer
stage: Define
activity: Define time-bound targets
version: 1.0
tone: Analyst — precise, dry, evidence-only
outputs: Human-readable summary + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# time-bound-target-definer

A skill for decomposing success metrics into time-bound targets aligned to the quarterly KR cycle — defining when each metric should move, by how much, along what trajectory, and at what checkpoints the team will assess whether they are on track. Runs as a single pipeline across three phases.

---

## Purpose

Defining the right metric is necessary but not sufficient. Teams routinely set a target and a deadline, then discover halfway through the quarter that they have no idea whether they are on track — because they never defined what on-track looks like at any point between now and the deadline. They treat the quarterly KR target as a single pass/fail gate rather than a trajectory with observable milestones, and they conflate the validation timeframe with the KR reporting period.

This skill fixes that. It takes the confirmed metrics, baselines, and success thresholds from `success-metric-definer` and works through target decomposition, trajectory modelling, and measurement cadence in a structured sequence. It produces a time-bound target plan that tells the PM exactly what they should see, when they should see it, and what it means if they don't — so that the team can make a go/no-go call at the right time, not after the quarter has already been spent.

---

## When to use

Use this skill when:
- `success-metric-definer` has completed and the AI-ready `.md` is available
- Primary metrics have been confirmed, baselines are established, and initial success thresholds are set
- The team needs to define the timeline, trajectory, and measurement cadence before designing a validation test or entering active validation

Do not use this skill if success metrics have not yet been defined and baselined. Without a baseline and a confirmed primary metric, there is no foundation for a time-bound target. Return to `success-metric-definer` first.

---

## Accepted input formats

**1. AI-ready `.md` from `success-metric-definer` (required)**
The skill reads the confirmed primary metrics, secondary metrics, leading indicators, baselines, OKR mapping, impact assessment, success targets, and go/no-go criteria. This is the primary input and is not optional.

**2. OKR document with quarterly calendar (required)**
Provide the team's current annual OKRs with quarterly KR targets and the quarterly start/end dates. Accepted formats: pasted text, uploaded `.md`, `.docx`, or `.pdf`. If the quarterly calendar was already provided during `success-metric-definer`, confirm it is still current.

**3. Validation timeline constraints (optional but recommended)**
If the team has external constraints on when validation must complete — sprint boundaries, business review dates, seasonal windows, regulatory deadlines, or stakeholder commitment dates — provide them. The skill will factor these into the target timeline and flag conflicts.

**4. Historical metric trajectory data (optional)**
If the team has historical trend data for the primary metrics (weekly or monthly actuals over the prior 2–4 quarters), provide it. The skill will use this to inform trajectory modelling and detect whether proposed targets are consistent with observed rates of change.

---

## How to use

### Step 1 — Provide your inputs
Paste or upload the `success-metric-definer` AI-ready `.md` and the OKR document with quarterly dates. Add any timeline constraints or historical data. The skill will not begin until the required inputs are provided.

### Step 2 — Confirm inferred context
The skill reads the inputs and presents the following for confirmation before any analysis begins:

> **Inferred context — please confirm or correct**
>
> - **Hypothesis:** [Carried forward from success-metric-definer]
> - **Primary metrics:** [List with baselines and initial success thresholds]
> - **OKR mapping:** [Which KR each metric maps to, with mapping type]
> - **Current quarterly period:** [e.g. Q2 2026 — Apr 1 to Jun 30]
> - **KR target for this quarter:** [Target value for the mapped KR]
> - **Current KR performance:** [Where the KR stands today]
> - **Known timeline constraints:** [Any deadlines, review gates, or windows provided]
> - **Historical trajectory available:** [Yes — X data points / No]

Correct what is wrong. Confirm what is right. The skill will not proceed until this is confirmed.

### Step 3 — Run the pipeline
The skill runs three phases in sequence, presenting output at each stage before proceeding. You can pause at any phase to add information, correct the direction, or ask questions before moving forward.

---

## Pipeline phases

---

### Phase 1 — Target decomposition

The skill takes each primary metric's success threshold and decomposes it into time-bound milestones within the quarterly cycle.

---

**Validation window**

Before setting milestones, the skill defines the validation window — the period during which the team expects to observe meaningful metric movement.

> **Validation window for [Metric]**
> - **Start date:** [When validation begins — informed by test launch date or sprint boundary]
> - **End date:** [When the team needs a go/no-go signal — informed by quarterly deadline, review gate, or stakeholder commitment]
> - **Total duration:** [Weeks]
> - **Ramp period:** [Weeks before the metric is expected to begin moving — e.g. implementation lag, adoption curve, data pipeline delay]
> - **Observation period:** [Weeks of stable signal expected after ramp — the window in which the metric must reach the minimum success threshold]
> - **Decision date:** [When the go/no-go call will be made — must allow time for analysis after the observation period closes]

If the total duration minus the ramp period leaves fewer than two weeks of observation, the skill will flag this:

> ⚑ **Insufficient observation window:** After accounting for the ramp period, only [X] days remain for observation. This is unlikely to produce a stable signal for [Metric]. Options: extend the validation window, shorten the ramp period (if justified), or accept that the go/no-go call will be based on a leading indicator rather than the primary metric. Confirm which approach before proceeding.

**Milestone schedule**

For each primary metric, the skill defines interim milestones — observable checkpoints between the baseline and the target.

| Milestone | Date | Expected value | What this tells you |
|-----------|------|---------------|---------------------|
| Baseline confirmed | [Week 0] | [Baseline value] | Starting point is stable and measurement is working |
| Ramp signal | [End of ramp period] | [Value or leading indicator threshold] | The intervention is live and beginning to affect the metric |
| Midpoint check | [Midpoint of observation period] | [Interpolated value based on trajectory] | On track / behind / ahead — informs whether to adjust or hold |
| Minimum threshold | [End of observation period] | [Minimum success threshold from success-metric-definer] | The floor for a go decision — below this, the hypothesis is not supported |
| Target | [End of observation period] | [Target value from success-metric-definer] | What good looks like — above minimum, at or above this is full success |

The number of milestones scales with the observation period. For observation periods shorter than four weeks, the midpoint check may be omitted. For periods longer than eight weeks, the skill will add additional interim checkpoints.

**Guardrail monitoring schedule**

For each secondary (guardrail) metric, the skill defines when and how it will be monitored:

| Guardrail metric | Monitoring frequency | Tolerance | Escalation trigger |
|-----------------|---------------------|-----------|-------------------|
| [Metric] | [Weekly / Bi-weekly] | [Acceptable range — e.g. no more than X% decline from baseline] | [What happens if tolerance is breached — pause validation / investigate / escalate to stakeholder] |

---

### Phase 2 — Trajectory modelling

For each primary metric, the skill models the expected trajectory from baseline to target and assesses whether the proposed timeline is realistic.

---

**Trajectory type**

The skill determines which trajectory shape best fits the metric, based on the nature of the intervention and any historical data:

> **Trajectory for [Metric]**
> - **Shape:** [Linear / Front-loaded / Back-loaded / Step-change / S-curve]
> - **Rationale:** [Why this shape — e.g. "Linear: the intervention affects every session equally from launch" / "Back-loaded: adoption requires behaviour change, expect slow start and acceleration" / "Step-change: the fix is binary — either the bug is resolved or it isn't"]
> - **Historical support:** [If historical data was provided — "Consistent with prior trajectory" / "Inconsistent — historical rate of change suggests [X], proposed target implies [Y]" / "No historical data available"]

Trajectory types:
- **Linear** — steady, even movement from baseline to target. Appropriate when the intervention has a constant effect across users and time.
- **Front-loaded** — most movement occurs early, then plateaus. Appropriate when the intervention captures pent-up demand or fixes a high-frequency friction point.
- **Back-loaded** — slow start, acceleration later. Appropriate when the intervention requires user adoption, behaviour change, or network effects.
- **Step-change** — a single discrete shift. Appropriate when the intervention is binary (e.g. a bug fix, a policy change, a feature gate).
- **S-curve** — slow start, rapid middle, plateau. Appropriate when the intervention has adoption dynamics — early adopters, then mainstream, then saturation.

If historical data contradicts the proposed trajectory, the skill will flag this:

> ⚑ **Trajectory mismatch:** Historical data for [Metric] shows a [shape] pattern with an average [weekly/monthly] rate of change of [X]. The proposed target of [Y] within [Z weeks] implies a rate of change of [W], which is [N]x the historical rate. Either the target, the timeline, or the trajectory assumption needs to be revisited. Confirm which to adjust.

**Scenario modelling**

For each primary metric, the skill models three scenarios to bracket expectations:

| Scenario | Weekly rate of change | Value at midpoint | Value at end of observation | Hits minimum threshold? | Hits target? |
|----------|----------------------|-------------------|-----------------------------|------------------------|-------------|
| Optimistic | [Rate] | [Value] | [Value] | [Yes/No — by week X] | [Yes/No — by week X] |
| Base case | [Rate] | [Value] | [Value] | [Yes/No — by week X] | [Yes/No — by week X] |
| Conservative | [Rate] | [Value] | [Value] | [Yes/No — by week X] | [Yes/No — by week X] |

The base case is the skill's best estimate. The optimistic and conservative cases bracket the plausible range. If the conservative case does not reach the minimum success threshold by the end of the observation period, the skill will flag this:

> ⚑ **Conservative case fails threshold:** Under conservative assumptions, [Metric] reaches [value] by the end of the observation period — below the minimum success threshold of [threshold]. This means a negative result in the conservative case would be ambiguous: it could mean the hypothesis is wrong, or that the timeline was too short. Options: extend the observation period, lower the minimum threshold (with justification), or accept the ambiguity and define what the team will do if the result falls in the ambiguous range.

**Leading indicator checkpoints**

For each leading indicator identified in `success-metric-definer`, the skill defines what values to look for and when:

| Leading indicator | Check date | Expected value if on track | Expected value if behind | Lag to primary metric |
|-------------------|-----------|---------------------------|--------------------------|----------------------|
| [Indicator] | [Date — typically during ramp period] | [Value or range] | [Value or range] | [X weeks] |

Leading indicators are the earliest signal that the validation is working or not. If the leading indicator check fails, the team has advance warning before the primary metric confirms it.

---

### Phase 3 — Measurement cadence and reporting

The skill defines when and how the team will look at the data, who is responsible, and what actions follow from each check.

---

**Measurement cadence**

| What | Frequency | Owner | Forum | Action if off-track |
|------|-----------|-------|-------|-------------------|
| Leading indicator check | [Daily / Weekly] | [Role — e.g. PM] | [e.g. Async in Slack / Stand-up] | [e.g. Flag in stand-up, investigate root cause within 48 hours] |
| Primary metric review | [Weekly / Bi-weekly] | [Role] | [e.g. Sprint review / Dedicated sync] | [e.g. Assess against milestone, decide whether to hold or adjust] |
| Guardrail metric check | [Weekly / Bi-weekly] | [Role] | [e.g. Async dashboard review] | [e.g. If tolerance breached, pause validation and escalate] |
| Midpoint assessment | [Once — at midpoint date] | [Role] | [e.g. Scheduled meeting with stakeholders] | [e.g. Formal on-track/off-track assessment, decide continue or pivot] |
| Go/no-go decision | [Once — at decision date] | [Role] | [e.g. validation review with leadership] | [e.g. Go → proceed to Design / No-go → return to Discovery or kill] |

**Reporting template**

At each primary metric review, the PM should be able to answer:

> 1. Where is the metric now versus the milestone for this date?
> 2. Is the trajectory consistent with the modelled scenario? If not, which scenario are we tracking closest to?
> 3. Are any guardrail metrics outside tolerance?
> 4. Are leading indicators still predicting the primary metric will reach the minimum threshold?
> 5. Is any action required before the next check?

The skill does not produce a dashboard — but this template defines what any dashboard or report should answer.

**Decision framework**

At the go/no-go decision date:

| Outcome | Criteria | Decision |
|---------|----------|----------|
| Clear go | Primary metric ≥ target, guardrails within tolerance, attribution confirmed | Proceed to design and validation |
| Conditional go | Primary metric ≥ minimum threshold but < target, guardrails within tolerance | Proceed with conditions — document what must be true for the solution to fully deliver |
| Extend | Primary metric trending toward threshold but observation period insufficient for stable signal | Extend validation by [X weeks] — define the new decision date now |
| No-go | Primary metric < minimum threshold after full observation period | Return to Discovery or deprioritise — document what was learned |
| Abort | Guardrail metric breached tolerance at any point during validation | Stop validation, investigate harm, remediate before any further work |

---

## AI-ready `.md` output

A structured markdown file formatted for use as input to downstream validation skills. Contains:
- Confirmed hypothesis (carried forward from `success-metric-definer`)
- Primary metrics with baselines, thresholds, and targets (carried forward)
- Validation window per metric — start, end, ramp, observation, decision date
- Milestone schedule per metric with dates and expected values
- Guardrail monitoring schedule with tolerances and escalation triggers
- Trajectory model per metric — shape, rationale, historical support
- Scenario table per metric — optimistic, base, conservative with weekly rates
- Leading indicator checkpoints with dates and expected values
- Measurement cadence table with owners, forums, and off-track actions
- Go/no-go decision framework

Request this output explicitly: *"Give me the AI-ready .md"* or *"Save it"*.

---

## Bias guards

**Optimistic timelines**
If the proposed validation window is shorter than the ramp period plus four weeks of observation, the skill will flag this. Teams under delivery pressure compress timelines to fit review cycles rather than to fit the time the metric actually needs to move. A compressed timeline does not produce faster learning — it produces ambiguous results.

**Linear assumption default**
If no trajectory type is explicitly justified, the skill will not default to linear. It will ask the PM what the intervention looks like and select the trajectory type from the answer. Linear is the most common assumption and the least often correct.

**Milestone cherry-picking**
If the PM proposes to evaluate at a date where the modelled trajectory happens to look favourable rather than at a natural midpoint or cadence boundary, the skill will flag this. Milestones are for honest assessment, not for staging favourable reviews.

**Threshold erosion**
If the minimum success threshold proposed for this skill is lower than the one established in `success-metric-definer`, the skill will flag the discrepancy. Thresholds set during metric definition should not quietly decrease during target-setting. If a reduction is justified, the PM must state why and the change must be carried back to the `success-metric-definer` output.

**Cadence theatre**
If a measurement cadence is defined but no owner, forum, or off-track action is specified, the skill will flag this. A cadence without accountability is a reporting ritual, not a management practice.

**Ignoring the conservative case**
If the PM acknowledges the conservative scenario but does not address what the team will do if the result falls between the conservative case and the minimum threshold, the skill will ask. The ambiguous zone between "clearly failed" and "clearly succeeded" is where most validation results actually land — and teams that have not pre-committed to a response will default to continuing regardless.

---

## Data threshold warning

If the `success-metric-definer` output does not include baselines with confidence ratings of Medium or High for all primary metrics, the skill will display the following before proceeding to Phase 1:

> **Unstable baseline**
> One or more primary metrics has a Low confidence baseline. Time-bound targets require a stable starting point — without one, milestones are meaningless because the team cannot distinguish metric movement from baseline noise. Resolve baseline confidence in `success-metric-definer` before proceeding with target decomposition.

The skill will not proceed until baseline confidence is Medium or High for all primary metrics.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not define which metrics to track. That is `success-metric-definer`.
- It does not design the validation test or experiment. That is `proof-of-value-tester`.
- It does not produce a dashboard or automated reporting. It defines what the dashboard should show and when it should be checked.
- It does not set OKRs or quarterly KR targets. Those are PM-owned inputs, not outputs.
- It does not make the go/no-go decision. It defines the criteria, timeline, and decision framework — the PM and stakeholders make the call.
- It does not adjust targets based on in-flight results. If targets need to change mid-validation, the PM re-runs this skill with updated inputs.

---

## Quality checklist

Before carrying this output into validation test design, confirm:

- [ ] Every primary metric has a defined validation window with start, end, ramp, observation, and decision dates
- [ ] The observation period is long enough to produce a stable signal — not compressed to fit a review cycle
- [ ] Milestones are set at natural cadence points, not at dates where the trajectory looks favourable
- [ ] The trajectory type is justified, not defaulted to linear
- [ ] The conservative scenario has been addressed — the team knows what they will do if the result is ambiguous
- [ ] Guardrail metrics have defined tolerances and escalation triggers, not just monitoring frequency
- [ ] Measurement cadence has owners, forums, and off-track actions — not just a frequency
- [ ] The go/no-go decision framework covers all five outcomes, not just go and no-go
- [ ] The minimum success threshold matches `success-metric-definer` — no quiet erosion
- [ ] Leading indicator checkpoints are defined with dates and expected values, not just "we'll watch the leading indicator"

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `proof-of-value-tester` — to design a validation test that fits within the defined validation window, with measurement cadence and milestones built into the test plan
- `customer-validator` — to ensure customer validation sessions are scheduled within the observation window and structured to surface signal at milestone checkpoints
