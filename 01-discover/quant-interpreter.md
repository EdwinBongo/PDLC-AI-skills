---
name: quant-interpreter
stage: Discover
activity: Review existing quantitative analysis
version: 1.0
tone: Analyst — precise, dry, evidence-only
outputs: Human-readable summary + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# quant-interpreter

A skill for interpreting raw quantitative data into structured, ranked signals to support problem identification. No hypothesis required. The numbers speak first.

---

## Purpose

PMs routinely sit on dashboards, exports, and metric readouts they haven't had time to interrogate properly. This skill does that interrogation systematically: it asks what the data is, where it came from, and what it can and cannot support — then surfaces the signals that warrant further investigation.

This skill sits at the start of the PDLC alongside `qual-synthesiser`. The PM has not yet formed a hypothesis. The job here is to read the numbers without agenda, flag what is notable, and produce a structured interpretation the PM can carry forward into hypothesis development.

---

## When to use

Use this skill when you have raw quantitative data and need to:
- Identify which metrics are behaving anomalously — up, down, or flat when they shouldn't be
- Rank signals by statistical weight and product significance before drawing conclusions
- Distinguish between metrics that describe a problem and metrics that describe a symptom
- Produce an interpretation clean enough to carry forward into stakeholder interviews and hypothesis development

Do not use this skill to validate a view you already hold. If you already know what the numbers mean, you don't need this skill — you need `hypothesis-generator`.

---

## Accepted input formats

The skill accepts any of the following:

**1. Pasted tables / raw numbers**
Paste directly into the conversation. Accepted formats: exported metric tables, funnel data, cohort tables, NPS score breakdowns, survey response distributions, A/B test result summaries.

**2. Uploaded files**
Upload one or more files. Accepted format: CSV. The skill will infer which columns are relevant from the data structure and confirm its interpretation with you before proceeding.

**3. Dashboard screenshots**
Upload a screenshot of any dashboard or metric view. The skill will read the screenshot, transcribe what it sees — metric names, values, time periods, visible trends — and present the transcription back to you for confirmation before analysis begins. Do not proceed past the confirmation step if the transcription contains errors.

---

## How to use

### Step 1 — Provide your data
Paste, upload, or share a screenshot. The skill will not begin analysis until it has seen the data.

### Step 2 — Confirm inferred context

Before interpreting, the skill reads the data and infers the following. It will present its inferences in this format for you to confirm or correct:

> **Inferred context — please confirm or correct**
>
> - **Data type:** [e.g. Funnel / conversion data — inferred from column headers]
> - **Source:** [e.g. Unknown — no source label detected. Please specify.]
> - **Time period:** [e.g. 1 Jan 2025 – 31 Mar 2025 — inferred from date column]
> - **Denominator:** [e.g. All users — inferred from metric label "% of total users"]
> - **Sample size:** [e.g. 4,312 — inferred from row count / event count in data]
> - **Prior interpretation:** [e.g. None detected. Has anyone drawn conclusions from this data already?]
>
> Confirm with *"looks right"* or correct any field before the skill proceeds.

Where the data does not contain enough information to infer a field, the skill will ask for it directly. It will not guess at denominators or sample sizes — these are required for interpretation and will not be assumed.

### Step 3 — Choose your analysis mode

Before the skill begins, you will be asked to select one of three modes:

| Mode | What it does |
|------|-------------|
| **Neutral** | Surfaces statistically notable signals exactly as the data presents them. No interpretation of cause. No prioritisation beyond magnitude and consistency. |
| **Moderate** | Surfaces signals and flags which ones appear most likely to indicate a meaningful product problem, based on size, trend direction, and consistency across segments. |
| **Opinionated** | Surfaces signals, interprets what they likely mean for the product, and makes a direct recommendation on what to investigate next. Will flag explicitly when data is too thin to support a strong view. |

You can change mode after the interpretation is complete and request a re-run under a different lens.

### Step 4 — Review the output
Review the human-readable summary first. If you want more or less editorial opinion, request a mode change. If you want the AI-ready `.md` to carry forward, request it explicitly or ask the skill to save or push it to your work tracker or workspace.

---

## Output format

### Human-readable summary

---

**Executive summary**
[One paragraph. What the data shows at the highest level. Written for a stakeholder who will not read the rest of the document. States the most significant signal first. No jargon beyond standard product metric terminology. No hedging beyond what the data warrants.]

---

**Signal inventory**

| # | Metric | Value | Benchmark / expected | Delta | Significance | Direction |
|---|--------|-------|----------------------|-------|--------------|-----------|
| 1 | [Metric name] | [Current value] | [Benchmark or prior period] | [Absolute or % change] | High / Med / Low | Problem / Watch / Healthy |
| 2 | [Metric name] | … | … | … | … | … |
| … | | | | | | |

Significance = a combined reading of: magnitude of the delta, sample size, consistency over time, and whether this metric is a leading or lagging indicator.
Direction = the skill's assessment of whether this metric signals a problem requiring investigation, a trend to watch, or a healthy result.
Signals are ranked by significance — not by the order they appear in the source data.

---

**Interpretation** *(Moderate and Opinionated modes only)*

[Narrative interpretation of what the signals, taken together, suggest about where a problem may exist in the product or user journey. Written at the level of the pattern, not the individual metric. Does not name causes — only describes what the data is consistent with.]

---

**Recommended next actions** *(Opinionated mode only)*

[Direct recommendations on what to investigate next, based on the signals surfaced. Specific, not generic. Will state explicitly if the data is too thin to support a strong recommendation.]

---

**Contradictions and anomalies**
- [Any metric that moves in the opposite direction to what the surrounding data would predict — stated plainly]
- [Any segment where the pattern breaks — both the dominant pattern and the exception stated without resolution]
- [Any metric that has been flat for an implausibly long time — noted as a potential data quality issue]

If no contradictions or anomalies exist, the skill will state this explicitly.

---

**What this data doesn't tell you**
- [Gap 1 — what question the data cannot answer, and why]
- [Gap 2]
- [Gap 3]

Common gaps in quantitative data: it shows *what* is happening but not *why*. It shows aggregate behaviour but not segment-level intent. It shows outputs but not the user decisions that produced them. This section will name the specific gaps in your data — not generic caveats.

---

**Recommended next actions**
- [Action 1 — specific, not generic]
- [Action 2]
- [Action 3]

In Neutral mode, next actions are limited to data collection and validation suggestions. In Moderate and Opinionated modes, they may include analytical recommendations and specific questions to carry into stakeholder interviews or qual analysis.

---

### AI-ready `.md` output

A structured markdown file formatted for use as input to the next skill in the PDLC chain. Contains:
- Source metadata (data type, source, time period, denominator, sample size)
- Ranked signal list in machine-readable format
- Contradictions and anomalies as structured lists
- Gaps as structured list
- A `carry-forward` section summarising what has been established and what remains open

Request this output explicitly: *"Give me the AI-ready .md"* or *"Save it"*.

---

## Bias guards

This skill actively monitors for the following failure modes and will call them out directly if detected:

**Denominator blindness**
If a metric is presented without a clear denominator (e.g. "200 users dropped off" without knowing the base), the skill will not interpret it until the denominator is provided. Rates without bases are not interpretable.

**Sample size inflation**
If a metric is drawn from a small or unrepresentative sample, the skill will flag this before assigning significance. A 40% drop-off rate from 12 users is not the same finding as a 40% drop-off rate from 12,000 users.

**Metric proxy confusion**
If the metric being reported is a proxy for what the PM actually cares about (e.g. reporting session length as a proxy for engagement), the skill will name the proxy relationship and flag the risk of optimising for the proxy rather than the underlying behaviour.

**Anchoring to prior interpretation**
If prior conclusions have been shared and the new interpretation aligns with them entirely, the skill will flag this and ask whether the metric selection may have been influenced by the prior view.

**Recency bias**
If the data spans multiple time periods and the most recent window dominates the interpretation, the skill will ask whether older trend data is being deprioritised without justification.

**Treating correlation as cause**
If the interpretation begins to imply causation, the skill will reframe it as correlation and note what additional evidence would be required to establish cause.

**HiPPO-selected metrics**
If any metric was selected for review because a senior stakeholder flagged it, the skill will weight it as one data point among others — not as the agenda for the analysis. It will note this explicitly.

---

## Data threshold warnings

If fewer than 5 distinct metrics or data points are provided, the skill will display the following before proceeding:

> **Low data volume warning**
> You have provided [n] data points. Signals identified from this volume should be treated as directional only — not validated findings. Do not use this interpretation to make resourcing, roadmap, or prioritisation decisions without corroborating evidence from additional sources.

The interpretation will still run. The warning will be repeated in the executive summary.

If sample size is provided and falls below a statistically meaningful threshold for the metric type, a separate warning will be shown:

> **Low sample size warning**
> The data underlying [metric name] has a sample size of [n]. At this volume, the observed [value / delta] may not be stable. Treat this signal as a hypothesis prompt, not a finding.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not form a hypothesis. That happens later, after qual analysis and stakeholder interviews are complete.
- It does not recommend solutions. Problem identification comes before solution design.
- It does not establish causation. Quantitative data shows what happened — not why.
- It does not cross-reference qual findings. That synthesis happens downstream.
- It does not replace human judgement. The PM is responsible for deciding what to act on.

---

## Quality checklist

Before carrying this interpretation forward, confirm:

- [ ] Every metric has a denominator — no rates without bases
- [ ] Sample sizes have been checked and flagged where insufficient
- [ ] Signals are ranked by significance, not by the order they appeared in the data
- [ ] Proxy metrics have been named as proxies
- [ ] Correlation has not been framed as causation
- [ ] Gaps are acknowledged — you know what this data cannot tell you
- [ ] No solution language has crept into the problem framing

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `interview-synthesiser` — to cross-reference quantitative signals against stakeholder interview findings
- `hypothesis-generator` — (later in the PDLC) to form and pressure-test a problem hypothesis from the combined outputs of all discovery-phase skills

If `qual-synthesiser` output is available, bring it forward alongside this output when entering `hypothesis-generator`. The two skills are designed to be read together at that stage — but neither is a prerequisite for the other.
