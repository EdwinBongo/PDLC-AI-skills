---
name: need-mapper
stage: Discover
activity: Customer need identification
version: 1.0
tone: Analyst — precise, dry, evidence-only
outputs: Human-readable summary + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# need-mapper

A skill for translating synthesised qualitative and quantitative signals into structured customer need statements and a ranked opportunity map. No hypothesis required. The needs come from the data — not from what you expect to find.

---

## Purpose

Synthesised data from qual and quant analysis contains signal — but signal is not the same as a structured need. This skill takes the outputs of upstream synthesis (from `qual-synthesiser` and/or `quant-interpreter`) and converts them into clearly articulated customer needs, ranked by evidential strength, with an opportunity map that shows where the signal is strongest and where gaps remain.

This skill does not require you to have formed a view. The need statements and opportunity map are derived from what the data shows — not from what you're hoping to build.

---

## When to use

Use this skill when you have synthesised data from one or more upstream sources and need to:
- Articulate what customers actually need, in a format that can carry forward into stakeholder interviews and hypothesis development
- Rank those needs by strength of evidence before any prioritisation decisions are made
- Produce an opportunity map that makes gaps and weak signals visible alongside strong ones
- Generate a clean, structured input for the next skill in the Problem identification chain

Do not use this skill as a shortcut to skip upstream synthesis. If you have not reviewed existing qual or quant data, return to `qual-synthesiser` or `quant-interpreter` first. Running need identification on raw, unprocessed data produces noise, not signal.

---

## Accepted input formats

**1. AI-ready `.md` outputs from upstream skills**
The preferred input. Paste the carry-forward `.md` from `qual-synthesiser`, `quant-interpreter`, or both. The skill will read the structured metadata, ranked themes, contradictions, and gaps directly.

**2. Pasted synthesis summary**
If you don't have the AI-ready `.md`, paste a summary of your findings. The skill will infer structure where possible and ask for clarification where it cannot.

**3. Both qual and quant outputs**
If you have both, provide both. The skill will cross-reference them and note where the signals align, diverge, or where one source fills a gap the other leaves open.

---

## How to use

### Step 1 — Provide your upstream outputs
Paste the AI-ready `.md` from `qual-synthesiser` and/or `quant-interpreter`, or a synthesis summary. The skill will not begin analysis until it has seen the data.

### Step 2 — Confirm inferred context
The skill will read the upstream outputs and present the following for confirmation before proceeding:

- **Source(s)** — which upstream outputs it has detected (qual, quant, or both)
- **User segment(s)** — which customer segments appear in the data; if multiple, you will be asked which to focus on or whether to map needs across all
- **Evidence volume** — the number of themes and data points available to work from
- **Time period** — inferred from upstream metadata

Correct what is wrong. Confirm what is right. The skill will not proceed until this is confirmed.

### Step 3 — Choose your output format

Before analysis begins, select one of two need statement formats:

| Format | Structure | Best for |
|--------|-----------|----------|
| **Need statements** | *[User segment] needs a way to [verb phrase] so that [outcome]* | Teams working in standard user needs language; feeds cleanly into problem statement crafting |
| **JTBD** | *When [situation], I want to [motivation], so I can [expected outcome]* | Teams working in Jobs to be Done language; maps functional, emotional, and social jobs separately |

The opportunity map is produced in both cases. Only the need statement format changes.

You can request a reformat to the other format after the output is produced.

### Step 4 — Choose your analysis mode

| Mode | What it does |
|------|-------------|
| **Neutral** | Surfaces needs exactly as evidenced in the data. Ranks by signal strength only. No editorial opinion on what to prioritise. |
| **Moderate** | Surfaces needs, flags which appear most significant based on signal strength and consistency across sources, and notes where the evidence is thin. |
| **Opinionated** | Surfaces needs, makes a clear recommendation on which to carry forward and which to deprioritise, and states the evidential basis for each call. Flags where the data is insufficient to support a strong view. |

You can change mode after the output is produced and request a re-analysis under a different lens.

### Step 5 — Review the output
The skill produces two outputs (see Output formats below). Review the human-readable summary first. The opportunity map is always included. If you want the AI-ready `.md` to carry forward, request it explicitly or ask the skill to save or push it to your work tracker or workspace.

---

## Output format

### Human-readable summary

---

**Executive summary**
[One paragraph. What the data reveals about customer needs at the highest level — which needs are well-evidenced, which are directional only, and what the data leaves unanswered. Written in plain language for a stakeholder who will not read the rest of the document. No solution language. No hedging beyond what the evidence warrants.]

---

**Customer need statements**
*(Format determined by your choice in Step 3)*

*If Need statements selected:*

| # | Need statement | Signal strength | Evidence source(s) | Direct or inferred |
|---|---------------|-----------------|--------------------|--------------------|
| 1 | [User segment] needs a way to [verb phrase] so that [outcome] | High / Med / Low | qual-synthesiser / quant-interpreter / both | Direct / Inferred |
| 2 | … | | | |

*If JTBD selected:*

| # | Job | Type | Signal strength | Evidence source(s) | Direct or inferred |
|---|-----|------|-----------------|--------------------|--------------------|
| 1 | When [situation], I want to [motivation], so I can [expected outcome] | Functional / Emotional / Social | High / Med / Low | qual-synthesiser / quant-interpreter / both | Direct / Inferred |
| 2 | … | | | |

Signal strength = combined reading of frequency and severity from upstream synthesis.
Direct = need stated explicitly by customers in the data.
Inferred = need derived from patterns in the data; not stated verbatim.
Ranked by signal strength — highest to lowest.

---

**Opportunity map**

| # | Need / Job | Signal strength | Evidence quality | Validated? | Gap? |
|---|-----------|-----------------|------------------|------------|------|
| 1 | [Need or job summary] | High / Med / Low | Strong / Moderate / Weak | Yes / No / Partial | — |
| 2 | … | | | | |
| — | [Area where signal is absent] | None | — | No | ✗ Gap |

Evidence quality = assessment of how well-supported the signal is (volume of data points, consistency across sources, directness of expression).
Validated = whether this need has been confirmed through direct customer contact (interviews, usability sessions) or remains inferred from passive data.
Gap = areas the data suggests may be relevant but does not address. Listed explicitly — not omitted.

---

**Where the sources agree and diverge**
*(Only included if both qual and quant inputs were provided)*
- [Need where qual and quant signal aligns — both sources pointing the same direction]
- [Need where sources diverge — what each says and what the divergence might indicate]
- [Need visible in one source only — which source and what might explain its absence in the other]

If sources were not provided or only one source was used, this section is omitted.

---

**Single-source signals**
Needs supported by fewer than 3 data points are listed here separately. They are not ranked alongside evidenced needs.

- [Need] — supported by [n] data point(s). Treat as directional only. Validate before acting on.

If no single-source signals exist, this section states that explicitly.

---

**What this data doesn't tell you**
- [Gap 1 — what the need mapping cannot answer and why]
- [Gap 2]
- [Gap 3]

This section carries forward and extends the gaps identified in upstream synthesis. It does not repeat them verbatim — it reframes them in terms of what remains unknown about customer needs specifically.

---

**Recommended next actions**
- [Action 1 — specific, not generic]
- [Action 2]
- [Action 3]

In Neutral mode, next actions are limited to validation and data collection suggestions. In Moderate and Opinionated modes, they may include analytical recommendations on which needs to carry into stakeholder interviews and which require further evidence before progressing.

---

### AI-ready `.md` output

A structured markdown file formatted for use as input to the next skill in the PDLC chain. Contains:
- Source metadata (upstream inputs, user segment(s), evidence volume, time period)
- Ranked need statements or JTBD jobs in machine-readable format
- Opportunity map as a structured table
- Single-source signals as a separate list
- A `carry-forward` section summarising which needs are well-evidenced, which are directional, and what remains open

Request this output explicitly: *"Give me the AI-ready .md"*.

---

## Bias guards

This skill actively monitors for the following failure modes and will call them out directly if detected:

**Confirmation bias**
If the need statements derived from the data align entirely with a view the PM has expressed or that was present in prior analysis, the skill will flag this and ask whether the framing of upstream analysis may have shaped what was surfaced.

**HiPPO bias**
If any upstream data point is attributed to a senior stakeholder and treated as corroboration of a pattern, the skill will reweight it as a single data point and note this in the output.

**Skipping to solution**
If any need statement contains solution language (e.g. "needs a better dashboard", "needs a notification"), the skill will reframe it as a genuine need and note the distinction. Need statements describe outcomes, not features.

**Treating inferred needs as direct needs**
Needs derived from patterns in the data are not the same as needs stated explicitly by customers. The skill marks this distinction in every output and will flag if inferred needs are being treated as validated.

**Treating anecdotes as patterns**
Needs supported by fewer than 3 data points are listed under Single-source signals — not ranked alongside evidenced needs.

---

## Data threshold warning

If the upstream synthesis contains fewer than 5 themes or data points to work from, the skill will display the following before proceeding:

> **Low signal volume warning**
> The upstream data contains [n] themes or data points. Need statements derived from this volume should be treated as directional signals only — not validated findings. Do not use this output to make resourcing, roadmap, or prioritisation decisions without corroborating evidence from stakeholder interviews or additional data sources.

The output will still be produced. The warning will be repeated in the executive summary.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not form a hypothesis. That happens later, in the Hypothesis development domain.
- It does not recommend solutions. Need statements describe what customers need to achieve — not how to achieve it.
- It does not validate needs. A need appearing in synthesised data is a signal. Validation requires direct customer contact.
- It does not replace stakeholder interviews. The need statements produced here are the input to interview preparation — not a substitute for it.
- It does not replace human judgement. The PM is responsible for deciding which needs to carry forward.

---

## Quality checklist

Before carrying this output forward, confirm:

- [ ] Need statements describe outcomes, not features or solutions
- [ ] Signal strength rankings reflect the upstream evidence — not your interpretation of importance
- [ ] Inferred needs are marked as inferred and not treated as validated
- [ ] Single-source signals are listed separately and not ranked alongside evidenced needs
- [ ] Gaps in the opportunity map are acknowledged — you know what the data cannot tell you
- [ ] No solution language has crept into the need framing

---


## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `interview-prep` — to generate stakeholder interview guides that probe and validate the needs identified here
- `interview-synthesiser` — to cross-reference need statements against what stakeholders surface directly
- `hypothesis-generator` — (later in the PDLC) to form a problem hypothesis grounded in evidenced customer needs
