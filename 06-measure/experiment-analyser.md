---
name: experiment-analyser
stage: Measure
activity: Analyse experiment results and make the call
version: 1.0
tone: Analyst — precise, quantitative, intellectually honest about uncertainty
outputs: Results analysis + ship/kill/iterate recommendation + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# experiment-analyser

A skill for analysing the results of a controlled experiment and making a clear ship, kill, or iterate call against the rule that was pre-registered before the experiment ran. Takes the `experiment-designer` AI-ready `.md` and the results. Checks the experiment was valid before it reads the outcome — because an invalid experiment has no outcome worth reading.

---

## Purpose

The hard part of an experiment is not running it. It is reading it honestly when the team has spent weeks hoping for one answer. Results get over-read in predictable ways: a difference that isn't significant gets called a win; a slice that happened to look good gets promoted to the headline; a number gets eyeballed mid-run and the experiment gets stopped the moment it crosses the line. And underneath all of that, the experiment is sometimes simply broken — the split wasn't really 50/50, it ran for three days, a guardrail was quietly bleeding the whole time — and nobody checked before celebrating.

This skill reads the result in the right order. It checks validity first: was the assignment clean, did it run long enough, did any guardrail break? Only then does it read the primary metric, with its confidence interval, against the pre-registered decision rule. It looks at segments without letting a lucky slice rewrite the verdict. And it returns a ship, kill, or iterate recommendation that matches the rule the team agreed before they saw the data — naming any genuine ambiguity rather than resolving it in favour of the outcome the team wanted.

The decision rule was fixed in `experiment-designer`. This skill applies it. It does not renegotiate the thresholds now that the data is in.

---

## When to use

Use this skill when:
- An experiment designed by `experiment-designer` has reached its scheduled end
- Results are available for the primary metric and the guardrails
- The decision date is approaching and the team needs a structured read before the ship/kill/iterate call

Do not use this skill on an experiment that is still running. Analysing partial data and deciding from it is optional stopping — the single most reliable way to manufacture a false positive. If the experiment hasn't hit its sample and its minimum run-time, wait.

Do not use this skill without the `experiment-designer` AI-ready `.md`, or at least the pre-registered decision rule. Without the rule that was agreed in advance, "analysis" is just choosing the reading you like best.

---

## Accepted input formats

**1. `experiment-designer` AI-ready `.md` (required)**
The design the experiment ran against — the primary metric, guardrails, MDE, expected assignment split, stopping rules, and the pre-registered ship/iterate/kill rule. Results are read against this and the rule is not modified here.

**2. Experiment results (required)**
The actual data. Accepted formats:
- Pasted metric values — primary metric per arm, sample sizes per arm, guardrail results, and (if available) p-value or confidence interval
- Uploaded export — `.csv`, `.xlsx`, or `.pdf` from any experimentation or analytics platform
- Dashboard screenshot — the skill transcribes what it sees and confirms before analysing
- Verbal description — the skill asks structured questions to capture what it needs

At minimum: the primary metric per arm, the sample size per arm, and the guardrail results. If significance outputs (p-value, confidence interval) are available, include them — the skill will use them. If not, it will say so and read the result more cautiously.

**3. Additional context (optional)**
Anything from the run not in the numbers — an instrumentation bug found mid-flight, an external event in the window (a promotion, an outage, a holiday), a known overlapping experiment. Include anything that affects how the result should be read.

---

## How to use

### Step 1 — Provide your inputs
Paste the `experiment-designer` AI-ready `.md` and the results. The skill reads everything before responding.

### Step 2 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Hypothesis and prediction:** [Carried forward from the design]
> - **Primary metric:** [Name, baseline, success direction, MDE — from the design]
> - **Guardrails:** [From the design, with tolerances]
> - **Pre-registered decision rule:** [The ship / iterate / kill conditions, exactly as agreed]
> - **Expected assignment split:** [e.g. 50/50 — for the sample ratio check]
> - **Planned vs actual duration:** [Did it run the full window?]
> - **Results provided for:** [Which metrics — any gaps flagged]
> - **Significance outputs available:** [Yes / No]
> - **Context noted:** [Instrumentation issues, external events, overlapping experiments]

Correct what is wrong. Confirm what is right. The skill will not analyse until this is confirmed.

### Step 3 — Run the analysis

The skill works through four phases in order, presenting each before moving on. Validity comes first — if the experiment is invalid, the metric reading is moot.

---

## Analysis phases and output

---

### Phase 1 — Validity checks (before reading the result)

The skill confirms the experiment is worth analysing at all.

| Check | Status | Detail |
|-------|--------|--------|
| **Sample ratio mismatch (SRM)** | [Pass / Fail] | Did the arms split as designed? [e.g. expected 50/50, observed 50.1/49.9 — within tolerance. A meaningful deviation signals a bug in assignment or logging and invalidates the comparison.] |
| **Duration** | [Pass / Fail] | Did it run the full window and at least one complete business cycle? [Actual vs planned.] |
| **Sample reached** | [Met / Not met / Marginal] | Actual sample per arm vs the required sample from the power calculation |
| **Guardrails intact during run** | [Yes / No] | Did any guardrail breach at any point, not just at the end? |
| **No optional stopping** | [Confirmed / Unknown] | Was the experiment stopped on schedule, or stopped early because it "looked done"? |
| **Instrumentation** | [Clean / Issue noted] | Any tracking problem during the run |
| **External confounders** | [None / Noted] | Promotions, outages, seasonality, overlapping experiments in the window |

> ⚑ **Sample ratio mismatch is a stop sign.** If the observed split differs meaningfully from the designed split, something is wrong with assignment, eligibility, or logging — and whatever is wrong is almost certainly correlated with the metric. A failed SRM check means the result cannot be trusted regardless of how good the primary number looks. The skill will flag this and recommend diagnosing the cause before reading anything else.

If any validity check fails, the skill states plainly that the result is compromised and explains what that does to the verdict. A clean primary metric on a broken experiment is not a win.

### Phase 2 — Read the primary metric

**[Primary metric name]**

| | Control | Treatment | Difference |
|--|---------|-----------|-----------|
| Result | [Value] | [Value] | [Absolute and relative] |
| Sample | [n] | [n] | — |
| Baseline (from design) | [Value] | — | — |
| MDE (from design) | [Value] | — | — |

**Statistical read:**

*If significance outputs were provided:*
- Observed effect: [Value]
- 95% confidence interval: [Lower] to [Upper]
- p-value: [Value] — [significant / not significant at the pre-registered level]
- Where the interval sits relative to the MDE: [entirely above the MDE / straddles the MDE / includes zero / entirely negative]

The skill reads the **confidence interval**, not just the point estimate. The interval is the honest statement of what the experiment learned: a point estimate above the MDE means little if the interval also includes zero. It will say, in words, what the interval implies — "the effect is positive and we can be confident it clears the MDE," or "the effect is probably positive but could plausibly be nothing," or "we cannot distinguish this from no effect."

*If significance outputs were not provided:*
> ⚑ **No significance outputs.** Without a confidence interval or p-value, the observed difference cannot be separated from random variation. The point estimate alone cannot support a ship decision under the pre-registered rule. Obtain the interval from the experimentation platform before finalising, or the verdict will be downgraded accordingly.

### Phase 3 — Guardrails and segments

**Guardrails**

| Guardrail | Baseline | Treatment | Movement | Tolerance | Status |
|-----------|----------|-----------|----------|-----------|--------|
| [Metric] | [Value] | [Value] | [Delta] | [From design] | [Within / Marginal / Breached] |

A breach is decisive: under the pre-registered rule, a breached guardrail blocks ship regardless of how strong the primary metric looks.

**Segments and heterogeneous effects**

The skill looks for whether the effect differs across meaningful slices — device, source, new vs returning, geography, cohort:

| Segment | Effect | Note |
|---------|--------|------|
| [Segment] | [Direction / size] | [Whether this was pre-specified or exploratory] |

> ⚑ **Segments are for understanding, not for rescuing the verdict.** If the overall result is flat but one slice looks good, that slice is a hypothesis for the next experiment — not evidence the change worked. Slicing the data enough ways will always surface a winner by chance (multiple comparisons). The skill will report segment effects, mark which were pre-specified versus found by digging, and refuse to let a post-hoc slice override the pre-registered primary read.

### Phase 4 — Recommendation

The skill applies the **pre-registered decision rule** to the validated result and returns one verdict.

> **Recommendation: Ship / Iterate / Kill**
>
> **Basis:** [Which condition of the pre-registered rule was met — quoted from the design. E.g. "Primary metric improved +4.1% (95% CI: +2.2% to +6.0%), entirely above the +2% MDE and significant; no guardrail breached. This meets the pre-registered ship condition."]
>
> **Caveats:** [Anything the decision owner should carry forward even though it doesn't change the verdict — e.g. "the effect was concentrated in new users; returning users showed no significant movement," or "the win is real but the interval's lower bound is close to the MDE, so monitor in production."]
>
> **Decision owner:** [From the design] · **Decision date:** [From the design]

If the validated result lands in genuine ambiguity the rule didn't anticipate, the skill names it and presents the options rather than picking one:

> **Ambiguous — the pre-registered rule does not cleanly resolve this.**
> [The specific ambiguity — e.g. "the effect is significant but the confidence interval straddles the MDE: the change is probably real but might be smaller than the threshold we said would justify shipping."]
> Options: (1) treat as iterate — refine and re-test to tighten the estimate; (2) ship with production monitoring, accepting the smaller-than-MDE risk; (3) escalate to the decision owner. The skill does not choose. The decision owner does.

---

## Output format

```markdown
# Experiment results — [Experiment name]
[Date] · For: [PM and stakeholders] · Decision owner: [From design]

---

## Recommendation: Ship / Iterate / Kill

[One paragraph in plain language — what was tested, what happened, and what the recommendation is. No jargon. Readable by someone who never saw the design.]

---

## Was the experiment valid?

[One or two sentences — did it pass the validity checks? Flag any failure prominently.]

| Check | Status |
|-------|--------|
| Sample ratio | [Pass/Fail] |
| Duration | [Pass/Fail] |
| Sample reached | [Met/Not met] |
| Guardrails during run | [Yes/No] |
| Stopped on schedule | [Yes/No] |

---

## What the data showed

**[Primary metric]:** [Treatment] vs [control] — [effect] (95% CI: [low] to [high]) — [clears MDE / doesn't]
**Guardrails:** [Within tolerance / Breached — which]
**Segments of note:** [Any pre-specified heterogeneous effect worth carrying forward]

---

## The call

[Which pre-registered condition was met, quoted, and the resulting decision — with owner and date. Plus any caveats to carry into rollout or the next experiment.]

---

## Open items

| Item | Owner | By when |
|------|-------|---------|
| [Anything to resolve before acting] | [Name] | [Date] |
```

Request the AI-ready `.md` with: *"Give me the AI-ready .md"* — for carry-forward into a metrics review, a retro, or the next experiment.

---

## Bias guards

**Reading a non-significant result as a win**
If the point estimate is positive but the confidence interval includes zero, the skill will not call it a ship under the pre-registered rule. "Trending positive" is not a result; it's a hope with a graph.

**Post-hoc threshold relaxation**
If the result lands below the MDE and there is pressure to lower the bar now that the data is in, the skill holds the pre-registered threshold. If the threshold was set wrong, that's a lesson for the next design — it doesn't change what this experiment showed.

**Segment-mining (multiple comparisons)**
If a flat overall result is being rescued by a favourable slice, the skill flags that slicing many ways guarantees a chance winner, marks the slice as exploratory, and keeps the verdict anchored to the pre-specified primary metric.

**Peeking after the fact**
If the experiment was stopped early because it "looked done," the skill flags that optional stopping inflates the false-positive rate and that the reported significance is overstated as a result.

**Simpson's paradox**
If the aggregate effect points one way but every meaningful subgroup points the other (or vice versa), the skill flags it — an unbalanced mix between arms can reverse the sign of the true effect. The aggregate and the segments must be read together, not in isolation.

**Selective metric reporting**
If the primary metric is provided but guardrails aren't, the skill asks for the guardrails before issuing a verdict. A ship call without guardrail confirmation is incomplete — the win may have broken something the primary metric can't see.

**Novelty and confounders**
If the window was short, or showed a strong early effect that decayed, the skill flags possible novelty. If an external event was noted in the window, it assesses whether it plausibly moved the result and tells the decision owner — without automatically invalidating the experiment, since randomisation protects the comparison even when absolute levels shift.

---

## Data threshold warning

If the experiment did not reach the required sample, the skill will display this before the recommendation:

> **Underpowered result**
> The experiment reached [n] per arm against a required [n] from the design. It is underpowered — its chance of detecting the MDE if real is below the planned level. This means a non-significant result may be a false negative (the effect exists but couldn't be seen), and a significant result carries a higher-than-planned false-positive risk. The recommendation will note this; treat it as weaker evidence.

If a validity check failed (SRM, broken instrumentation, early stop), the skill will display:

> **Compromised experiment**
> [Which check failed and why it matters.] The primary metric reading cannot be trusted in this state. The recommendation is to diagnose and, where possible, re-run — not to ship on a result the experiment wasn't able to produce cleanly.

---

## What this skill does not do

- It does not run the experiment. Results must come from real data.
- It does not change the decision rule, the metrics, or the thresholds. Those were fixed in `experiment-designer` and are applied here unchanged.
- It does not make the final decision. It issues a recommendation; the decision owner named in the design makes the call.
- It does not perform advanced statistics. It reports the significance outputs it's given and reads them honestly. For Bayesian analysis, sequential designs, or complex multi-arm corrections, involve a data analyst.
- It does not design the follow-up. If the verdict is iterate or kill, return to `experiment-designer` or `hypothesis-developer` for the next round.

---

## Quality checklist

Before sharing the recommendation, confirm:

- [ ] Validity was checked first — SRM, duration, sample, guardrails, stopping — and failures are flagged, not skipped
- [ ] The primary metric was read with its confidence interval, not just the point estimate
- [ ] The verdict matches the pre-registered decision rule, quoted from the design
- [ ] Guardrails were confirmed before any ship recommendation
- [ ] Segment effects are reported but did not override the pre-specified primary read
- [ ] Any underpowered or compromised status is stated plainly
- [ ] Genuine ambiguity is named and escalated, not resolved toward the hoped-for answer
- [ ] The summary is readable by someone who never saw the experiment design
- [ ] Open items have owners and dates

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `metrics-review-writer` — a ship result and its effect size become a line in the next metrics review, tracked into production
- `retro-synthesiser` — what the experiment taught, and how the process held up (was it powered, did it run clean), becomes input to the retrospective
- `experiment-designer` — if the verdict is iterate, the refined variant and the tightened estimate seed the next design
- `hypothesis-developer` — if the verdict is kill, what the experiment ruled out reframes the next hypothesis
