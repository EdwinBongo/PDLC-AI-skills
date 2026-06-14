---
name: pov-test-analyser
stage: Design
activity: Proof of value testing
version: 1.0
tone: Analyst — precise, evidence-based, direct
outputs: Results analysis + go/no-go verdict + stakeholder summary + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# pov-test-analyser

A skill for analysing PoV test results against the blueprint's pre-agreed success criteria, producing a go/no-go verdict, and generating a stakeholder summary. Takes the `pov-test-designer` AI-ready `.md` and the test results as inputs. The verdict is determined by the criteria that were agreed before the test ran — not set after the results are in.

---

## Purpose

PoV test results are routinely misread. A small positive movement becomes confirmation. A result that missed the threshold gets reframed as "directional." Statistical noise gets treated as signal. And the team that has been working on the initiative for months is rarely the most objective reader of what the data actually shows.

This skill structures the analysis so that the results are read honestly against what was agreed before the test started. It works through each metric in sequence, applies the pass/fail conditions from the blueprint, surfaces any ambiguity explicitly rather than smoothing it over, and produces a verdict the decision owner can act on. If the result is a go, it states that and identifies what to carry forward. If it's a no-go, it states that and maps to the recommended next action. If it's ambiguous, it names the ambiguity and presents the options — it does not resolve it for the team, but it does not let the team avoid naming it either.

---

## When to use

Use this skill when:
- A PoV test designed by `pov-test-designer` has completed its observation window
- Results data is available for the primary metric(s) and guardrail metric(s)
- The decision date from `go-no-go-documenter` is approaching and the team needs a structured analysis before the go/no-go call

Do not use this skill before the observation window has closed. Analysing results mid-test and making decisions based on partial data is one of the most common causes of false positives in product testing. If the test is still running, wait.

Do not use this skill without the `pov-test-designer` AI-ready `.md`. Without the blueprint, there are no pre-agreed criteria to assess results against — and without those, analysis is just opinion.

---

## Accepted input formats

**1. `pov-test-designer` AI-ready `.md` (required)**
The blueprint the test was run against. The skill reads the mechanism, success criteria, go/no-go conditions, guardrail metrics, timeline, and what the test was designed to measure. Results are assessed against these — they cannot be modified here.

**2. Test results (required)**
The actual data from the test. Accepted formats:
- Pasted metric values — primary metric result, guardrail metric results, sample sizes, confidence intervals if available
- Uploaded analytics export — `.csv`, `.xlsx`, or `.pdf` from any analytics platform
- Screenshot of dashboard or report — the skill will transcribe what it sees and confirm before analysing
- Verbal description — describe the results for each metric; the skill will ask structured questions to capture everything it needs

At minimum, the skill needs: the primary metric result, sample size per variant, and guardrail metric results. If statistical outputs (p-value, confidence interval) are available, include them — the skill will use them. If they are not available, the skill will note the limitation.

**3. Additional context (optional)**
Any observations from the test period that are not captured in the metric data — unusual traffic patterns, external events that may have affected results, instrumentation issues that were discovered mid-test, significant news or market events in the test window. Include anything that might affect how the results should be read.

---

## How to use

### Step 1 — Provide your inputs
Paste the `pov-test-designer` AI-ready `.md` and the test results. The skill reads everything before responding.

### Step 2 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Hypothesis tested:** [Carried forward from blueprint]
> - **Mechanism:** [A/B test / prototype / smoke test / concierge / Wizard of Oz]
> - **Observation window:** [Start and end dates from blueprint]
> - **Actual test duration:** [How long the test actually ran — did it complete the full window?]
> - **Primary metric(s):** [Name, baseline, success threshold — from blueprint]
> - **Go/no-go criteria:** [From blueprint — what must be true for a go]
> - **Results provided for:** [Which metrics the skill has results for — any gaps flagged]
> - **Statistical outputs available:** [Yes / No — p-value, confidence interval]
> - **Any context provided:** [External events, instrumentation issues, anomalies noted]

Correct what is wrong. Confirm what is right. The skill will not proceed to analysis until this is confirmed.

### Step 3 — Run the analysis

The skill analyses results across three phases in sequence, presenting output at each before proceeding.

---

## Pipeline phases and output format

---

### Phase 1 — Results recording and assessment

For each metric in the blueprint, the skill records the result and assesses it against the pre-agreed pass condition.

---

**Primary metric(s)**

For each primary metric:

**[Metric name]**

| | Control | Variant | Delta |
|--|---------|---------|-------|
| Result | [Value] | [Value] | [Absolute and % change] |
| Baseline (pre-test) | [Value from blueprint] | — | — |
| Success threshold | [From blueprint] | — | — |
| Sample size | [n] | [n] | — |

**Statistical assessment:**

*If statistical outputs were provided:*
- p-value: [Value] — [Significant at 95% / Not significant at 95%]
- Confidence interval: [Lower bound] to [Upper bound]
- Power achieved: [Yes — sample size met minimum / No — test was underpowered]

*If statistical outputs were not provided:*
> ⚑ **No statistical outputs available.** Results have been assessed against the success threshold only. Without a p-value or confidence interval, it is not possible to confirm that the observed delta is statistically meaningful rather than random variation. The skill will note this limitation in the verdict. If statistical outputs can be obtained from the analytics platform, add them before finalising the analysis.

**Assessment: Pass / Fail / Ambiguous**

- **Pass** — result meets or exceeds the success threshold and, where statistical outputs are available, is statistically significant
- **Fail** — result does not meet the success threshold
- **Ambiguous** — result is close to the threshold, statistical significance is uncertain, or a confounding factor makes the result difficult to interpret cleanly

For ambiguous results:
> ⚑ **Ambiguous result:** [Metric] achieved [result] against a threshold of [threshold]. [Specific reason for ambiguity — e.g. "The result is within the confidence interval of the threshold — it cannot be confidently classified as a pass or fail at 95% confidence" / "An instrumentation issue during weeks 2–3 means approximately 15% of variant events may not have been captured, making the true variant result uncertain"]. Options for resolving this are presented in Phase 3.

---

**Guardrail metric(s)**

For each guardrail metric:

**[Guardrail metric name]**

| | Baseline | Test period result | Movement | Tolerance |
|--|----------|-------------------|----------|-----------|
| Result | [Value] | [Value] | [Delta] | [From blueprint — e.g. no more than 5% decline] |

**Assessment: Within tolerance / Breached / Marginal**

- **Breached** — the guardrail metric moved beyond the tolerance defined in the blueprint. This is an automatic flag regardless of primary metric performance.

> ⚑ **Guardrail breach:** [Metric] moved [delta] from baseline during the test period, exceeding the [tolerance] defined in the blueprint. Per the blueprint's go/no-go framework, a guardrail breach is assessed before the primary metric result. Proceed to Phase 2 for the full verdict.

- **Marginal** — the guardrail metric moved close to but did not breach tolerance. Flagged for awareness; does not automatically affect the verdict.

---

**Test integrity checks**

Before the verdict, the skill checks for conditions that could undermine result validity:

| Check | Status | Detail |
|-------|--------|--------|
| Sample size — did the test reach the minimum required? | [Met / Not met / Marginal] | [Actual vs required from blueprint viability check] |
| Test duration — did the full observation window complete? | [Yes / No — ended early by X days] | [If early: reason and impact on results] |
| Instrumentation — any known issues during the test? | [None / Yes — see detail] | [Any issues provided in context] |
| External events — any significant confounders in the test window? | [None noted / Yes — see detail] | [Any events provided in context] |
| Variant assignment — was control/variant assignment stable? | [Confirmed / Unknown] | [Whether cookie/assignment integrity was verified] |

Any check that is Not met or Yes (issue) is flagged and carried into the verdict.

---

### Phase 2 — Verdict

The verdict is determined by the go/no-go criteria from the blueprint. It is one of five outcomes.

---

**Verdict: [Go / Conditional go / Extend / No-go / Abort]**

---

**Go**
All go criteria are met. No guardrail breaches. Test integrity checks are clean.

> The PoV test supports proceeding to Design. The hypothesis is validated to the standard agreed before the test began. Carry the AI-ready `.md` into Design as the evidence base for the solution's success targets.

**Conditional go**
Primary metric meets or exceeds the minimum threshold but does not reach the target. No guardrail breaches. May include marginal integrity issues.

> The primary metric reached [result] — above the minimum threshold of [threshold] but below the target of [target]. Per the go/no-go framework, this constitutes a conditional go. The conditions that apply to proceeding are stated below.

| Condition | What it means for Design |
|-----------|----------------------------------|
| [e.g. "Result is above minimum threshold but headroom is limited — production solution should be instrumented for ongoing monitoring from day one"] | [Specific implication] |
| [e.g. "Confidence interval overlaps the threshold — result should be treated as directional confirmation, not definitive proof"] | [Specific implication] |

**Extend**
Primary metric is trending toward the threshold but the observation window was insufficient to produce a stable result. No guardrail breaches. Extension is the right call when more time would produce a clear result — not when the trajectory makes it unlikely.

> The primary metric reached [result] at the close of the observation window, trending [direction] at [weekly rate]. Based on the trajectory, extending the window by [X weeks] would [likely / possibly / unlikely] produce a result above the minimum threshold.
>
> Extending validation is recommended only if:
> - The current trajectory makes a pass plausible within the extended window
> - The extended window fits within the quarterly KR cycle
> - A new decision date can be confirmed with the decision owner before the extension begins
>
> If extension is chosen, confirm the new decision date with `go-no-go-documenter` before proceeding.

**No-go**
Primary metric did not meet the minimum threshold after the full observation window. No guardrail breach (if there was, verdict is Abort).

> The primary metric reached [result] — below the minimum threshold of [threshold] after the full [X-week] observation window. Per the go/no-go framework agreed before the test began, this is a no-go.

Mapping to blueprint failure definitions:

| Failure condition from blueprint | Triggered | Recommended next action |
|----------------------------------|-----------|------------------------|
| [Failure condition 1] | Yes / No | [Recommended next action from blueprint] |

> The recommended next action is [specific action from blueprint — return to Define / reframe the solution / stop and document / explore alternative approach]. This was agreed before the test began.

**Abort**
A guardrail metric was breached during the test period. The abort condition takes precedence over primary metric performance.

> A guardrail breach occurred during the test period: [metric] moved [delta] beyond the [tolerance] defined in the blueprint. Per the go/no-go framework, this is an automatic abort — the primary metric result does not affect this determination.
>
> Immediate next steps:
> 1. Confirm the test has been stopped or that the variant is no longer live
> 2. Investigate the cause of the guardrail breach before any further work on this initiative
> 3. [Recommended next action from blueprint for guardrail breach]

---

**Ambiguous verdict resolution**

If one or more results were flagged as Ambiguous in Phase 1, the verdict cannot be cleanly assigned. The skill presents the ambiguity explicitly and the options available:

> **Ambiguous result — verdict cannot be automatically determined**
>
> [Specific ambiguity — e.g. "The primary metric result of [X] is within the confidence interval of the [threshold] threshold. At 95% confidence, this result cannot be classified as a clean pass or fail."]
>
> Options:
> 1. **Treat as conditional go** — accept the result as directional confirmation and proceed with the conditions noted. Risk: acting on a result that may reflect random variation.
> 2. **Extend the observation window** — run the test for [X] more weeks to accumulate more data and narrow the confidence interval. Risk: [fits / does not fit] within the quarterly KR cycle.
> 3. **Treat as no-go** — apply the minimum threshold strictly. Risk: potentially rejecting a hypothesis that is correct but was tested with insufficient statistical power.
> 4. **Escalate to the decision owner** — present the ambiguity and options to [decision owner from go-no-go-documenter] and ask them to make the call.
>
> The decision owner is [name from go-no-go-documenter]. The escalation path was defined in the go/no-go framework before the test began.

The skill does not make this decision. It presents the options and the tradeoffs — the decision owner makes the call.

---

### Phase 3 — Stakeholder summary

A short, plain-language document for the PM, leadership, and any stakeholders who need to act on the result but will not read the full analysis.

---

```markdown
# PoV test results — [Initiative name]
[Date] · For: [PM name and stakeholders] · Decision owner: [From go-no-go-documenter]

---

## Verdict: Go / Conditional go / Extend / No-go / Abort

[One paragraph. What was tested, what the result was, and what the verdict means for the initiative. No statistics, no technical detail. Written for someone who has not read the blueprint.]

---

## What we tested

[2–3 sentences. What the PoV test was designed to prove, in plain language.]

---

## What the data showed

**[Primary metric name]:** [Result] vs [threshold] — [Pass / Fail / Close]
**[Guardrail metric name]:** [Result] — [Within tolerance / Breached]

[One sentence on the overall picture — did the data support the hypothesis or not?]

---

## What happens next

[Direct statement of the next action — specific, with owner and date. E.g. "We proceed to Design. The engineering team will begin architecture design in the next sprint, with a kick-off on [date]." / "We are returning to Define to reframe the solution direction. [PM name] will circulate a revised hypothesis by [date]."]

---

## Open items

| Item | Owner | By when |
|------|-------|---------|
| [Any item that needs to be resolved before the next stage can begin] | [Name] | [Date] |

If no open items: state that the next stage can begin as planned.
```

---

## AI-ready `.md` output

A structured markdown file for carry-forward into Design or back to Define. Contains:
- Hypothesis tested (carried forward)
- Results per metric with assessments
- Test integrity check results
- Verdict with evidence basis
- Conditions on the verdict (if conditional go)
- Ambiguity flags and resolution (if applicable)
- Failure mapping and recommended next action (if no-go or abort)
- Open items with owners

Request this output with: *"Give me the AI-ready .md"*

---

## Bias guards

**Post-hoc threshold adjustment**
If the results are close to but below the success threshold, there will be pressure to adjust the threshold to fit the results. The skill will not accept a Pass determination for a result that does not meet the threshold as defined in the blueprint. If the threshold was set wrong, that is a learning for the next cycle — it does not change what the data shows about this test.

**Selective metric reporting**
If results are provided for the primary metric but not for guardrail metrics, the skill will ask for the guardrail results before producing a verdict. A go verdict without guardrail confirmation is incomplete — something may have broken that the primary metric doesn't capture.

**Treating directional signal as proof**
For concierge and Wizard of Oz tests, results are demand signal — not metric movement. The skill will not produce a go verdict for a metric-based go/no-go criterion from a mechanism that was not designed to satisfy it. If a concierge test showed strong demand but the go/no-go criterion required metric movement, the verdict is that the criterion was not tested — not that it was passed.

**Ignoring the ramp period**
If results include data from the ramp period (the first X days of the test, excluded in the blueprint), the skill will ask whether the metric values provided include or exclude ramp-period data. Including ramp data typically understates the variant's effect — and overstates it during periods of novelty bias.

**Novelty bias**
For A/B tests, results measured in the first week or two may reflect novelty — users engaging with a new experience simply because it is different, not because it is better. The skill will flag this if the observation window was short or if the result shows a strong early effect that tapers. This is noted, not used to override the verdict — but it is information the decision owner should have.

**Survivorship bias in cohort tests**
For prototype and concierge tests run with a selected cohort, the skill will note that results may not generalise to the full population. If the cohort was selected because they were likely to engage, the result may overstate the effect for the broader audience.

**External confounders**
If any external events were noted in the context — seasonal patterns, competitor actions, news events, platform outages — the skill will assess whether these are likely to have materially affected the results and flag accordingly. It will not automatically invalidate results due to confounders, but it will ensure the decision owner knows what was happening during the test window.

---

## Data threshold warning

If the test ended before the minimum sample size was reached, the skill will display the following before proceeding to Phase 2:

> **Underpowered test**
> The test reached [n] users per variant against a minimum of [n required] from the blueprint's viability check. The test is underpowered — the probability of detecting a true effect of the expected size is lower than the 80% power assumed in the design. This means:
> - A result above the threshold may still be a false positive at higher than expected rate
> - A result below the threshold may be a false negative — the effect may be real but undetectable at this sample size
>
> The analysis will proceed. The underpowered status will be noted in the verdict and the stakeholder summary.

---

## What this skill does not do

- It does not run the test. Results must come from actual data.
- It does not change the success criteria or go/no-go conditions. Those were set in `go-no-go-documenter` and carried forward by `pov-test-designer`.
- It does not make the go/no-go decision. The verdict is the engineering lead's and PM's to act on — the decision owner named in `go-no-go-documenter` makes the call.
- It does not perform advanced statistical analysis. It applies the pre-agreed threshold and, where statistical outputs are available, reports them. For complex multi-variant tests or Bayesian analysis, involve the data team.
- It does not design the next test. If the verdict is no-go and a new hypothesis needs to be tested, return to `hypothesis-developer` and work through the chain again.

---

## Quality checklist

Before sharing the verdict with the decision owner, confirm:

- [ ] Results have been provided for every primary metric and every guardrail metric from the blueprint — nothing has been left out
- [ ] The observation window is confirmed as complete — no mid-test analysis
- [ ] Ramp period data has been excluded from the primary metric results
- [ ] Sample sizes have been checked — underpowered tests are flagged
- [ ] Any instrumentation issues or external events from the test period are documented
- [ ] Every ambiguous result has been named explicitly — nothing has been quietly resolved in favour of a go
- [ ] The stakeholder summary is readable by someone without a data or product background
- [ ] Open items have named owners and dates
- [ ] The go/no-go decision has not been made before this analysis was shared with the decision owner

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- Design — if the verdict is go or conditional go, the analysis and any conditions become inputs to the Design kick-off
- `hypothesis-developer` — if the verdict is no-go, the failure findings and what was learned become inputs to reframing the hypothesis for the next cycle
- `customer-validator` — if customer validation is still open, the PoV test results inform what the validation sessions should focus on or confirm
