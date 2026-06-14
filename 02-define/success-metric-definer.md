---
name: success-metric-definer
stage: Define
activity: Define and baseline success metrics
version: 1.0
tone: Analyst — precise, dry, evidence-only
outputs: Human-readable summary + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# success-metric-definer

A skill for defining the right metrics to validate a problem hypothesis, mapping them to OKRs, baselining current performance, and assessing whether the proposed solution can actually move the needle. Runs as a single pipeline across four phases.

---

## Purpose

Most teams pick metrics that are easy to measure rather than ones that actually tell them whether they've solved the problem. They baseline them without interrogating data quality, set targets without checking whether those targets are achievable, and discover too late that their solution — even if it works perfectly — moves a metric by 0.3% against a KR that needs 15%.

This skill fixes that before it happens. It takes the confirmed problem hypothesis and the team's OKRs, and works through metric selection, OKR mapping, baselining, target-setting, and impact assessment in a structured sequence. It does not produce a metrics table — it produces a rigorous view of whether the solution is playing in a space where success is meaningful, measurable, and attributable.

---

## When to use

Use this skill when:
- A problem hypothesis has been confirmed through `hypothesis-developer` and the team is entering validation
- OKRs for the current annual cycle are defined and quarterly KR targets are set or being set
- You need to define what success looks like before designing a proof of value test or validation study

Do not use this skill to reverse-engineer metrics for a solution that has already been scoped. If the solution is already defined, the metrics will be selected to justify it rather than to test it. Return to `hypothesis-developer` first.

---

## Accepted input formats

**1. AI-ready `.md` from `hypothesis-developer` (required)**
The skill reads the confirmed problem hypothesis, assumption map, critical assumptions, and validate entry criteria. This is the primary input and is not optional — metric selection without a confirmed hypothesis produces the wrong metrics.

**2. OKR document (required)**
Provide the team's current annual OKRs and quarterly KR targets. Accepted formats: pasted text, uploaded `.md`, `.docx`, or `.pdf`. The skill needs: Objective name, Key Result text, current quarterly target, and current performance against that target.

**3. Data source inventory (optional but recommended)**
If the team has an existing inventory of tracked metrics, dashboards, or analytics sources, provide it. The skill will use this to assess data availability and baseline confidence. If not provided, the skill will ask about data sources as part of Phase 2.

---

## How to use

### Step 1 — Provide your inputs
Paste or upload the `hypothesis-developer` AI-ready `.md` and the OKR document. The skill will not begin until both are provided.

### Step 2 — Confirm inferred context
The skill reads both inputs and presents the following for confirmation before any analysis begins:

> **Inferred context — please confirm or correct**
>
> - **Hypothesis:** [Confirmed problem hypothesis from upstream output]
> - **Affected user segment:** [Inferred from hypothesis]
> - **OKRs detected:** [List of Objectives and Key Results found in the OKR input]
> - **Current quarterly targets:** [KR targets inferred from the OKR document]
> - **Hypothesis-to-OKR initial mapping:** [Which OKRs the hypothesis most plausibly connects to — to be confirmed, not assumed]
> - **Data sources available:** [If provided — list of known sources]

Correct what is wrong. Confirm what is right. The skill will not proceed until this is confirmed.

### Step 3 — Run the pipeline
The skill runs four phases in sequence, presenting output at each stage before proceeding. You can pause at any phase to add information, correct the direction, or ask questions before moving forward.

---

## Pipeline phases

---

### Phase 1 — Metric selection

The skill identifies candidate metrics for the hypothesis across three tiers. Metrics are derived from the hypothesis, not from what's already being tracked.

---

**Primary metrics**
The metrics that would directly confirm or deny the hypothesis. A primary metric answers: *did we solve the problem?*

| # | Metric | Definition | Rationale |
|---|--------|------------|-----------|
| 1 | [Metric name] | [Precise definition — numerator, denominator, unit] | [Why this metric directly tests the hypothesis] |
| 2 | … | | |

Maximum two primary metrics. If more than two are proposed, the skill will flag this — too many primary metrics means the hypothesis is not specific enough, or the team is hedging. It will ask the PM to select the one or two that matter most.

**Secondary metrics (guardrails)**
Metrics that detect harm caused by moving the primary metric. A guardrail answers: *did solving this problem break something else?*

| # | Metric | Definition | What it guards against |
|---|--------|------------|----------------------|
| 1 | [Metric name] | [Precise definition] | [What deterioration would indicate a problem] |

**Leading indicators**
Early signals that the primary metric is likely to move, before it actually does. Useful for in-flight monitoring during validation.

| # | Indicator | Definition | Lag to primary metric |
|---|-----------|------------|----------------------|
| 1 | [Indicator name] | [Precise definition] | [Typical lag — days, weeks, sprint] |

**Excluded metrics**
Metrics considered and rejected, with reasons. This section prevents the same conversation happening again in refinement.

| Metric | Reason excluded |
|--------|----------------|
| [Metric] | [e.g. Vanity metric — does not indicate problem resolution / Attribution too noisy / Already moving for unrelated reasons] |

---

### Phase 2 — OKR mapping and impact assessment

For each primary metric, the skill maps to the relevant OKR and assesses whether the proposed solution can move it meaningfully.

---

**OKR mapping**

| Metric | Maps to Objective | Maps to Key Result | Mapping type |
|--------|------------------|--------------------|-------------|
| [Metric] | [Objective name] | [KR text] | Direct / Contributory / Guardrail only |

Mapping types:
- **Direct** — moving this metric is itself the KR, or a precise component of it
- **Contributory** — moving this metric contributes to the KR alongside other initiatives
- **Guardrail only** — this metric doesn't map to any KR; it exists to prevent regression

If a primary metric does not map to any OKR, the skill will flag this explicitly. Either the metric is wrong, or there is a gap in the OKR structure. The PM will be asked to resolve this before the skill proceeds.

---

**Impact assessment**

For each primary metric mapped to a KR:

**Materiality**
> If this solution performs as intended, what is a realistic range of movement for this metric?
> - Optimistic case: [+X% or +X pp]
> - Conservative case: [+Y% or +Y pp]
> - Basis: [How this range was estimated — comparable initiatives, funnel math, PM's working assumption]

**KR gap analysis**
> Current KR performance: [X]
> Quarterly target: [Y]
> Gap to close: [Z]
> Solution's contribution to closing that gap: [Optimistic: X% of gap / Conservative: Y% of gap]
> Verdict: [Sufficient to matter / Contributory but not sufficient alone / Insufficient — see note]

If the conservative case contributes less than 20% of the gap to the quarterly KR target, the skill will flag this:

> ⚑ **Materiality concern:** Even in the optimistic case, this solution is unlikely to move [KR] by enough to be the primary driver of hitting the quarterly target. This does not mean the work is wrong — but it does mean the team should be clear that this is a contributory initiative, not the primary lever. Confirm this framing before proceeding.

**Confidence**
> How certain are we that solving this problem is what's blocking this metric?
> - High — the hypothesis directly explains the metric underperformance and is supported by strong evidence
> - Medium — the hypothesis is plausible but there are competing explanations for the metric behaviour
> - Low — the connection between the problem and the metric requires several assumptions to hold simultaneously

**Attribution**
> Will we be able to tell that our solution moved it?
> - [Yes / Partial / No]
> - [Explanation — e.g. "Yes, if we isolate via A/B test" / "Partial — metric is influenced by seasonal factors that will be present during validation" / "No — too many concurrent initiatives touching this metric"]

If attribution is No, the skill will ask the PM how they plan to handle this before proceeding. Attribution problems caught here are cheaper than attribution problems caught after launch.

---

### Phase 3 — Baselining

For each metric, the skill works through data availability and baseline confidence.

---

**Baseline inventory**

| Metric | Current value | Time period | Source | Refresh frequency | Confidence |
|--------|--------------|-------------|--------|-------------------|------------|
| [Metric] | [Value] | [e.g. Q1 2025 average] | [Source name] | [Daily / Weekly / Monthly] | High / Medium / Low |

Confidence ratings:
- **High** — clean, consistent data from a single trusted source, no known sampling issues
- **Medium** — data exists but has known gaps, inconsistencies, or methodological questions
- **Low** — data is partial, inferred, or drawn from a source with known reliability issues

**Baseline gaps**
Any metric where a baseline cannot be established from existing data:

> ⚑ **Baseline gap:** [Metric] cannot be baselined from current data. [Reason — e.g. not currently tracked / tracking exists but data is unreliable / tracked but not segmented by the relevant user cohort]. Before this metric can be used in validation, the following must be true: [What needs to happen — instrument the event / run a baseline measurement study / agree a proxy metric].

A metric without a reliable baseline cannot be used as a success criterion in validation. The skill will flag this explicitly and ask the PM how they want to proceed: fix the baseline gap, select an alternative metric, or proceed with a proxy and note the limitation.

---

### Phase 4 — Target and go/no-go definition

For each primary metric, the skill defines the success threshold for validation and the go/no-go criteria.

---

**Success targets**

| Metric | Baseline | Minimum success threshold | Target | Timeframe |
|--------|----------|--------------------------|--------|-----------|
| [Metric] | [Current value] | [The floor — below this, the hypothesis is not supported] | [The aim — what good looks like] | [How long validation needs to run to produce a stable signal] |

The minimum success threshold is not the same as the target. It is the lowest result that would still support a decision to proceed. The PM sets both — the skill will ask if either is missing.

**Go/no-go criteria**

| Criterion | Met when | Source |
|-----------|----------|--------|
| Primary metric meets minimum threshold | [Metric] ≥ [minimum success threshold] over [timeframe] | [Data source] |
| No guardrail metric deteriorates beyond tolerance | [Guardrail metric] does not fall below [tolerance level] | [Data source] |
| Baseline data is available and stable | [Confirmation that baseline is established] | [Data source] |
| Attribution is established | [Method confirmed — A/B test / holdout / pre-post with controls] | [Test design] |

These go/no-go criteria feed directly into the validation entry criteria from `hypothesis-developer` and into the test design for `proof-of-value-tester`.

---

## AI-ready `.md` output

A structured markdown file formatted for use as input to downstream validation skills. Contains:
- Confirmed hypothesis (carried forward from `hypothesis-developer`)
- Primary, secondary, and leading indicator metrics with precise definitions
- OKR mapping table with mapping type
- Impact assessment per primary metric — materiality, KR gap analysis, confidence, attribution
- Baseline inventory with confidence ratings and gap flags
- Success targets and go/no-go criteria

Request this output explicitly: *"Give me the AI-ready .md"* or *"Save it"*.

---

## Bias guards

**Metric laundering**
If a metric is framed as a success indicator but would move regardless of whether the hypothesis is correct (e.g. a metric already trending up for seasonal or unrelated reasons), the skill will flag this and ask for an alternative or a control.

**Vanity metrics**
If a proposed metric measures activity rather than outcome (e.g. page views, feature adoption rate without a quality signal, number of support tickets opened), the skill will flag it and ask what underlying customer or business outcome it is a proxy for.

**OKR reverse-engineering**
If the metric selection appears to have been shaped by what maps neatly to OKRs rather than by what tests the hypothesis, the skill will flag this. Metrics should be selected from the hypothesis, then mapped to OKRs — not selected from the OKRs and retrofitted to the hypothesis.

**Overstated materiality**
If the optimistic case for metric movement is based on an assumption the skill cannot trace to evidence in the upstream inputs, it will flag this and ask for the basis. PMs are not blocked from proceeding — but unfounded optimism is named before it becomes a missed target.

**Attribution confidence inflation**
If the PM asserts attribution will be clean without a defined method (A/B test, holdout group, pre-post with controls), the skill will ask for the method before rating attribution as High. "We'll be able to tell" is not an attribution plan.

**Single-metric dependency**
If only one primary metric is defined and it has a Low confidence baseline or a No attribution rating, the skill will ask whether a secondary measurable signal exists as a corroborating data point. A single fragile metric is not a foundation for a go/no-go decision.

---

## Data threshold warning

If the OKR document does not include current performance against quarterly KR targets, the skill will display the following before proceeding to Phase 2:

> **Incomplete OKR data**
> Current performance against quarterly KR targets is required for the impact assessment. Without it, the skill cannot assess whether the solution's expected metric movement is sufficient to matter against the KR. Please provide current KR performance before the skill proceeds to Phase 2.

The skill will complete Phase 1 (metric selection) and pause at Phase 2 until this is resolved.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not design the validation test. That is `proof-of-value-tester`.
- It does not set OKRs or KR targets. Those are owned by the PM and inputted, not generated.
- It does not guarantee that the selected metrics are trackable. It assesses data availability and flags gaps — resolving those gaps is the PM's responsibility.
- It does not replace stakeholder alignment on success criteria. The output of this skill is the input to that conversation, not a substitute for it.
- It does not replace human judgement on materiality. The impact assessment provides a structured view — the PM decides whether the opportunity is worth pursuing.

---

## Quality checklist

Before carrying this output into validation, confirm:

- [ ] Primary metrics are limited to two — if more exist, the hypothesis needs sharpening
- [ ] Every primary metric has a precise definition — numerator, denominator, unit
- [ ] Every primary metric maps to a specific KR, not just an Objective
- [ ] The impact assessment has been read honestly — materiality concerns have not been explained away
- [ ] Baseline data exists and is reliable for every primary metric — gaps are resolved, not noted and ignored
- [ ] Attribution is defined — not assumed
- [ ] Go/no-go criteria are specific, measurable, and agreed with stakeholders before validation begins
- [ ] Guardrail metrics are defined — you know what you would break if you move the primary metric too hard

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `time-bound-target-definer` — to set the timeframe and trajectory for each metric against the quarterly KR cycle
- `proof-of-value-tester` — to design a validation test around the confirmed success metrics and go/no-go criteria
- `customer-validator` — to ensure customer validation sessions are structured to surface signal against the defined metrics
