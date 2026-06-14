---
name: qual-synthesiser
stage: Discover
activity: Review existing qualitative analysis
version: 1.0
tone: Analyst — precise, dry, evidence-only
outputs: Human-readable summary + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# qual-synthesiser

A skill for synthesising raw qualitative data into structured, ranked themes to support problem identification. No hypothesis required. The data speaks first.

---

## Purpose

PMs accumulate qualitative data — interview transcripts, NPS verbatims, support tickets, survey responses — but rarely have a rigorous method for extracting signal from it. This skill does that work systematically: it asks clarifying questions, reads the data without agenda, and produces a structured synthesis the PM can act on or hand to the next skill in the chain.

This skill sits at the start of the PDLC. The PM has not yet formed a hypothesis. That comes later. The job here is to let the data surface what it surfaces — nothing more.

---

## When to use

Use this skill when you have raw qualitative data and need to:
- Identify recurring themes across one or more sources
- Rank themes by frequency and severity before drawing any conclusions
- Surface contradictions, outliers, and gaps the data doesn't address
- Produce a synthesis clean enough to carry forward into quant analysis, stakeholder interviews, and hypothesis development

Do not use this skill to validate a view you already hold. If you find yourself wanting the output to confirm something, stop and use the neutral mode.

---

## Accepted input formats

The skill accepts any of the following:

**1. Pasted raw text**
Paste directly into the conversation. Accepted formats: interview transcripts, NPS verbatim exports, support ticket logs, survey open-text responses, session notes.

**2. Uploaded files**
Upload one or more files. Accepted formats: PDF, Word (.docx), CSV. For CSV, the skill will ask which column contains the qualitative text before proceeding.

**3. Structured template**
If you don't have raw data to hand, the skill will provide a lightweight template to fill in — source type, volume, time period, and key excerpts — and synthesise from that.

---

## How to use

### Step 1 — Provide your data
Paste, upload, or request the template. The skill will not begin analysis until it has seen the data.

### Step 2 — Answer clarifying questions
Before synthesising, the skill will ask:

1. **Source type** — What is this data? (e.g. customer interview transcripts, NPS verbatims, support tickets, survey responses)
2. **Volume** — How many responses, interviews, or records?
3. **Time period** — When was this data collected? Is it all from the same period or does it span multiple timeframes?
4. **Collection method** — How was this data gathered? (e.g. moderated interviews, unmoderated survey, passively collected tickets)
5. **Any prior analysis** — Has anyone reviewed this data before? If so, what conclusions were drawn? (This is used to check for recency and HiPPO bias — not to anchor the synthesis.)

These questions are not optional. The synthesis will be wrong without them.

### Step 3 — Choose your analysis mode

Before the skill begins, you will be asked to select one of three modes:

| Mode | What it does |
|------|-------------|
| **Neutral** | Surfaces themes and patterns exactly as they appear in the data. No editorialising. No prioritisation beyond frequency and severity. |
| **Moderate** | Surfaces themes and flags which ones appear most likely to be significant based on frequency, severity, and consistency across sources. |
| **Opinionated** | Surfaces themes, makes a clear recommendation on what to act on and what to deprioritise, and states why. Will flag if the data is too thin to support a strong view. |

You can change mode after the synthesis is complete and request a re-analysis under a different lens.

### Step 4 — Review the output
The skill produces two outputs (see Output formats below). Review the human-readable summary first. If you want more or less editorial opinion, request a mode change. If you want the AI-ready `.md` to carry forward, request it explicitly or ask the skill to save or push it to your work tracker or workspace.

---

## Output format

### Human-readable summary

---

**Executive summary**
[One paragraph. What the data shows, at the highest level. Written in plain language for a stakeholder who will not read the rest of the document. No jargon. No hedging beyond what the data warrants.]

---

**Theme synthesis**

| # | Theme | Frequency | Severity | Representative quote |
|---|-------|-----------|----------|----------------------|
| 1 | [Theme name] | High / Med / Low | High / Med / Low | "[Verbatim or close paraphrase from the data]" |
| 2 | [Theme name] | High / Med / Low | High / Med / Low | "[Verbatim or close paraphrase from the data]" |
| … | | | | |

Frequency = how often this theme appears across data points.
Severity = how strongly it is expressed (urgency, frustration, impact language).
Themes are ranked by a combined reading of both — not frequency alone.

---

**Contradictions and outliers**
- [Finding that does not fit the dominant pattern — stated plainly with the data point that produced it]
- [Any finding where two sources directly conflict — both positions stated without resolution]

If no contradictions or outliers exist, the skill will state this explicitly. It will not omit this section.

---

**What this data doesn't tell you**
- [Gap 1 — what question the data cannot answer and why]
- [Gap 2]
- [Gap 3]

This section exists to prevent overreach. Qualitative data from one source type answers specific questions and leaves others entirely open.

---

**Recommended next actions**
- [Action 1 — specific, not generic]
- [Action 2]
- [Action 3]

In Neutral mode, next actions are limited to data collection suggestions. In Moderate and Opinionated modes, they may include analytical or product recommendations.

---

### AI-ready `.md` output

A structured markdown file formatted for use as input to the next skill in the PDLC chain. Contains:
- Source metadata (type, volume, time period, collection method)
- Ranked theme list in machine-readable format
- Contradictions and gaps as structured lists
- A `carry-forward` section summarising what has been established and what remains open

Request this output explicitly: *"Give me the AI-ready .md"* or *"Save it"*.

---

## Bias guards

This skill actively monitors for the following failure modes and will call them out directly if detected:

**Confirmation bias**
If prior analysis has been shared and the new synthesis happens to align with it entirely, the skill will flag this and ask whether the prior analysis may have influenced data collection or framing.

**HiPPO bias**
If any data point is attributed to or heavily influenced by a senior stakeholder, the skill will weight it as a single data point — not as corroboration. It will note this explicitly in the synthesis.

**Recency bias**
If data spans multiple time periods and recent data dominates the themes, the skill will flag this and ask whether older data has been deprioritised without justification.

**Skipping to solution**
If the PM's framing of the data includes solution language (e.g. "users want a better dashboard"), the skill will reframe it as a problem statement and note the distinction.

**Treating anecdotes as patterns**
If a theme is supported by fewer than 3 data points, it will not be ranked alongside patterns. It will be listed separately under "Single-source signals" with a note that it requires validation before acting on.

---

## Data threshold warning

If fewer than 5 data points are provided, the skill will display the following before proceeding:

> **Low data volume warning**
> You have provided [n] data points. Themes identified from this volume should be treated as directional signals only — not validated findings. Do not use this synthesis to make resourcing, roadmap, or prioritisation decisions without corroborating evidence from additional sources.

The synthesis will still run. The warning will be repeated in the executive summary.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not form a hypothesis. That happens later, after quant analysis and stakeholder interviews are complete.
- It does not recommend solutions. Problem identification comes before solution design.
- It does not validate findings. Synthesis is not validation. A theme appearing frequently in qualitative data is a signal, not proof.
- It does not replace human judgement. The PM is responsible for deciding what to act on.

---

## Quality checklist

Before carrying this synthesis forward, confirm:

- [ ] Themes are grounded in the data — not in what you expected to find
- [ ] Contradictions have been surfaced, not smoothed over
- [ ] Severity rankings reflect the language in the data, not your interpretation of importance
- [ ] Gaps are acknowledged — you know what this data cannot tell you
- [ ] Low-volume signals are not being treated as validated patterns
- [ ] No solution language has crept into the problem framing

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `quant-interpreter` — to compare qualitative themes against quantitative signal
- `interview-synthesiser` — to cross-reference themes from stakeholder interviews
- `hypothesis-generator` — (later in the PDLC) to form and pressure-test a problem hypothesis from the combined outputs of all discovery-phase skills

