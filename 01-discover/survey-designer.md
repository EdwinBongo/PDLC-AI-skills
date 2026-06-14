---
name: survey-designer
stage: Discover
activity: Design a bias-free questionnaire
version: 1.0
tone: Analyst — precise, structured, research-ready
outputs: Survey draft + question-by-question rationale + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# survey-designer

A skill for designing a bias-free questionnaire that answers a real research question. Starts from the decision the survey is meant to inform, chooses the right question types, writes unbiased and single-barrelled questions, balances response scales, disciplines flow and length, and produces a full survey draft alongside a question-by-question rationale you can defend.

---

## Purpose

Most surveys collect data that can't be trusted. The questions lead. Two ideas are crammed into one. The scale tilts positive. The survey is too long, so the people who finish are the ones with the most time, not the most insight. The result is a dataset that looks rigorous and means nothing — and the findings get carried into Design anyway, because numbers feel like evidence.

A good survey is designed backwards from a decision. You know what you're going to do differently depending on the answer, so you know exactly what to ask and how to ask it without putting your thumb on the scale. This skill produces that survey systematically: it starts from the research objective, picks question types that fit, writes each question to be neutral and single-barrelled, balances the scales, controls the length, and hands you a rationale for every question so you can explain — to a stakeholder or to yourself — why it's there and why it's worded that way.

This skill designs the questionnaire. It does not recruit respondents (that is `screener-writer`) and it does not analyse the responses (that is `quant-interpreter`).

---

## When to use

Use this skill when:
- You have a decision to make and need quantitative or structured input from a population to make it
- You are designing a questionnaire from scratch, or rebuilding one that produced unreliable data
- You need to measure attitudes, behaviours, preferences, or satisfaction at a scale that interviews can't reach

Do not use this skill when:
- You don't yet know what decision the survey informs — a survey without a decision behind it produces data nobody acts on. Define the question first.
- The sample you can reach is too small for the survey to be meaningful — for a handful of people, run interviews (`interview-prep`) instead of a survey
- You need depth and the "why" behind behaviour rather than the "how many" — that is qualitative work, not a questionnaire

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `screener-writer` — the qualified respondent profile and screening criteria (helps target the questions)
- `interview-prep` or interview synthesis — themes from qualitative work that the survey is meant to quantify
- `hypothesis-generator` — a hypothesis the survey is designed to test or measure

**2. A research objective in plain language**
Describe the decision the survey informs, who you're surveying, and what you need to learn. The skill will ask clarifying questions before drafting anything.

**3. An existing survey to review or rebuild**
Paste a questionnaire you already have. The skill will assess it for bias, double-barrelled questions, scale imbalance, leading language, and length, and return a corrected draft with the rationale for each change.

---

## How to use

### Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what it is, in a line
3. **Target respondents** — who you're surveying and what decision this informs

If you don't know an answer, say "skip" and I'll use neutral placeholders.

### Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `survey-designer--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — State the research objective

Before any questions are written, the skill establishes what the survey is for. It asks:

> **1. What decision will this survey inform?**
> [The most important question. e.g. "Whether to prioritise a redesign of the checkout flow next quarter" / "Which of three pricing tiers to launch with" / "Whether satisfaction has moved since the last release"]

> **2. What would change depending on the answer?**
> [If nothing changes whatever the result, the survey isn't needed. The skill will say so.]

> **3. What specifically do you need to measure?**
> [The constructs — e.g. "satisfaction with the current checkout", "willingness to pay at each tier", "how often the problem occurs"]

The skill restates the objective as a single sentence and confirms it before proceeding. Every question in the survey will be traced back to this objective. If a question can't be traced to it, the skill will flag it as a candidate to cut.

### Step 2 — Confirm respondents and reach

> **Respondents and reach — please confirm**
>
> - **Who you're surveying:** [From screener-writer if available, or described]
> - **How you'll reach them:** [e.g. email list, in-product prompt, panel, intercept]
> - **Roughly how many responses you expect:** [Used to flag whether the sample can support the question — see the data threshold warning]
> - **How long respondents will realistically give you:** [Drives the length discipline — a 2-minute in-product survey and a 12-minute panel survey are different instruments]

### Step 3 — Map constructs to question types

For each thing the survey needs to measure, the skill proposes a question type and explains the choice:

> **Construct → question type**
>
> | What you're measuring | Proposed type | Why |
> |----------------------|--------------|-----|
> | [e.g. Which payment methods they use] | Multi-select | More than one answer can be true |
> | [e.g. Satisfaction with checkout] | Likert (5-point, balanced) | Measures intensity of an attitude on a scale |
> | [e.g. Likelihood to recommend] | NPS (0–10) | Only if you need the standard benchmark — otherwise a Likert is cleaner |
> | [e.g. Which single tier they'd choose] | Single-select | Mutually exclusive — only one can be true |
> | [e.g. What frustrated them, in their words] | Open text | Captures the unanticipated — use sparingly, costs effort |
> | [e.g. Rank these features by importance] | Ranking | Forces trade-offs — but hard past ~5 items |
>
> Confirm or adjust before questions are drafted.

The skill applies these defaults when choosing types:
- **Single-select** when answers are mutually exclusive; **multi-select** when more than one can be true. Mixing these up is the most common type error.
- **Likert** for attitude intensity — always balanced (equal positive and negative options) with a labelled midpoint.
- **NPS** only when the standard 0–10 "likelihood to recommend" benchmark is genuinely needed; otherwise a 5-point Likert is easier to interpret.
- **Open text** sparingly — one or two per survey at most. Open text raises effort and dropout and is costly to analyse. Use it where a closed question would miss something you can't anticipate.
- **Ranking** only for five items or fewer. Beyond that, respondents satisfice and the data degrades; use a series of ratings instead.

### Step 4 — Draft, review, and tighten

The skill drafts the full survey, then reviews its own draft against the bias guards below before showing it to you. You can:
- Reword any question
- Add a question for something the skill missed
- Cut questions the skill has flagged as not tracing to the objective
- Ask for a shorter version to fit a tighter time budget

### Step 5 — Request outputs

- *"Give me the survey"* — the respondent-facing questionnaire
- *"Give me the rationale"* — the question-by-question design rationale
- *"Give me both"*
- *"Give me the AI-ready .md"* — structured output for `quant-interpreter`

---

## Output format

---

### Respondent-facing survey

```markdown
# [Survey title — neutral, does not signal the desired answer]
[Organisation] · Approximate time: [X] minutes

[Short intro: why you're asking, how long it takes, how the data is used, that answers are confidential and there are no right answers. Does not prime a particular response.]

---

## Screening / qualifying questions
[Placed first. Filter out respondents who don't fit. Keep to the minimum — every screening question costs completion. Branch or terminate cleanly.]

S1. [Qualifying question]
○ [Option — qualifies]
○ [Option — qualifies]
○ [Option — screen out → "Thank you, this survey isn't for your situation"]

---

## Section 1 — [Warm-up / easy, low-effort questions first]

Q1. [General, easy question that builds momentum and doesn't reveal the survey's focus]
○ [Option]   ○ [Option]   ○ [Option]

Q2. [Behaviour question — what they actually do, asked before what they think]
□ [Multi-select option]
□ [Multi-select option]
□ [Multi-select option]
□ Other: ___________

---

## Section 2 — [Core measures]

Q3. [Likert — single idea, balanced scale, labelled midpoint]
How satisfied or dissatisfied are you with [specific, single thing]?
○ Very dissatisfied
○ Dissatisfied
○ Neither satisfied nor dissatisfied
○ Satisfied
○ Very satisfied
○ Not applicable / haven't used it

Q4. [Single-select — mutually exclusive]
[Question]
○ [Option]   ○ [Option]   ○ [Option]

---

## Section 3 — [Sensitive or demographic questions — placed last]

Q5. [Anything personal, sensitive, or demographic goes here, near the end, after trust is built. Always offer "prefer not to say".]
○ [Option]   ○ [Option]   ○ Prefer not to say

---

## One open question (optional)

Q6. [Single open-text question, placed late, clearly optional]
Is there anything else you'd like us to know about [topic]?
[Open text field]

---

**Thank you.** [Brief close. Note what happens next if relevant.]
```

---

### Question-by-question rationale

The design layer behind the survey. Not shown to respondents. Lets you defend every choice.

```markdown
# Survey design rationale — [Survey title]
[Date] · Research objective: [one-sentence objective from Step 1]

---

## Objective trace

| Q# | Question | Type | Construct measured | Traces to objective? |
|----|----------|------|--------------------|--------------------|
| S1 | [Text] | Single-select | Screening | Qualifies the sample |
| Q1 | [Text] | Single-select | [Construct] | Yes — [how] |
| Q3 | [Text] | Likert (5-pt) | [Construct] | Yes — [how] |

Any question that does not trace to the objective is listed here as a **cut candidate** with the reason.

---

## Per-question rationale

### Q[n] — [Question text]
- **Type and why:** [e.g. "5-point Likert — measures intensity of an attitude, not just direction"]
- **Scale / options:** [Why these options, why this many, why balanced]
- **Bias checks applied:** [e.g. "Reworded from a leading original; single-barrelled; neutral framing; midpoint labelled; 'not applicable' offered"]
- **Placement:** [Why it sits where it does in the flow]

[Repeat for each question]

---

## Flow and length

- **Order logic:** [Easy → core → sensitive. Behaviour before opinion. Screening first.]
- **Branching:** [Any skip logic, and why]
- **Estimated completion time:** [X minutes] — [within / over the stated budget]
- **Length discipline:** [Questions considered and cut, and why]

---

## Sample sufficiency note

[Whether the expected number of responses can support the questions asked — see the data threshold warning. States the limit honestly: which questions can be read at the total level, and which cannot be broken down by subgroup at the expected sample size.]
```

---

## Bias guards

**Leading and loaded questions**
A question that signals the answer it wants invalidates the data. The skill reviews every question for leading framing ("How much did you enjoy…", which assumes enjoyment), loaded terms ("frustrating", "broken", "easy"), and agreement-seeking phrasing ("Don't you agree that…"). Where it finds one, it rewrites to neutral framing and records the original and the change in the rationale.

**Double-barrelled questions**
A question that asks about two things at once cannot be answered cleanly — "How satisfied are you with the speed and accuracy of checkout?" mixes two attitudes into one answer. The skill splits every double-barrelled question into separate questions. If a question contains "and" or "or" joining two distinct ideas, it is split.

**Unbalanced scales**
A scale with more positive options than negative ones tilts the result upward. The skill builds Likert scales with equal positive and negative points and a labelled neutral midpoint, and checks that option wording is symmetric ("Very dissatisfied" pairs with "Very satisfied", not "Somewhat unhappy" with "Extremely satisfied").

**Missing escape options**
Forcing a respondent to answer a question that doesn't apply to them manufactures false data. The skill adds "Not applicable", "Don't know", or "Prefer not to say" wherever a respondent might genuinely have no valid answer — and notes that these responses are excluded from the relevant analysis, not counted as a middle value.

**Order and priming effects**
Early questions shape later answers. The skill places easy and behavioural questions first, attitudinal questions next, and sensitive or demographic questions last, so that nothing primes a downstream response. Where question order could still bias a key measure, it flags it and suggests randomising option order.

**Length and dropout**
Every additional question costs completions, and the people who drop out are not random. The skill enforces length discipline against the stated time budget: it flags questions that don't trace to the objective as cut candidates, limits open-text questions, and warns when the survey is long enough that dropout will bias who finishes.

---

## Data threshold warning

If the expected number of responses is small relative to what the questions require, the skill will display the following before finalising:

> **Sample sufficiency warning**
> You expect roughly [n] responses. At that size:
> - Total-level results [can / cannot] be read with reasonable confidence.
> - Breaking results down by subgroup (e.g. by segment, region, or demographic) [is / is not] supportable — small subgroups produce noisy numbers that look precise but aren't.
> - [Specific questions] should be interpreted as directional only.
>
> Consider [reducing subgroup cuts / increasing the sample / treating findings as directional]. The survey will still be generated; this is a caution about how far the results can be pushed, carried forward to `quant-interpreter`.

The skill does not perform a formal sample-size or power calculation — it raises the sufficiency question honestly so the analysis isn't over-read.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not recruit or reach respondents. That is `screener-writer`, plus your distribution method.
- It does not field the survey. It produces the questionnaire; you load it into your survey tool.
- It does not analyse responses. That is `quant-interpreter`.
- It does not run a formal statistical power calculation. It raises sample sufficiency as a judgement, not a computed number.
- It does not guarantee unbiased data. It removes design bias from the instrument; response bias depends on who answers and how the survey is fielded.

---

## Quality checklist

Before fielding the survey, confirm:

- [ ] Every question traces to the research objective — cut candidates have been resolved
- [ ] No question is leading, loaded, or agreement-seeking
- [ ] No question is double-barrelled — each asks about exactly one thing
- [ ] Every Likert scale is balanced with a labelled midpoint
- [ ] "Not applicable" / "Prefer not to say" is offered wherever a respondent might have no valid answer
- [ ] Questions are ordered easy → core → sensitive; behaviour before opinion
- [ ] Screening questions come first and branch or terminate cleanly
- [ ] Open-text questions are limited and placed late
- [ ] Estimated completion time is within the stated budget
- [ ] The sample sufficiency note is honest about what the results can and cannot support
- [ ] The survey has been pilot-tested with a few people before going live (see below)

**Pilot test before launch.** Run the survey past five or so people from the target population first. Watch for questions they hesitate on, interpret differently than intended, or skip. Time how long it actually takes. Fix what the pilot surfaces before you field at scale — it is far cheaper than discovering the problem in the live data.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `quant-interpreter` — the question types, scales, constructs, and sample sufficiency note are carried forward so the analysis reads each question correctly and doesn't over-interpret thin subgroups
- `screener-writer` — pairs upstream: the qualified respondent profile shapes the screening section, and the survey's targeting should match who the screener recruits
