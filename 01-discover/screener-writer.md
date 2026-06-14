---
name: screener-writer
stage: Discover
activity: Recruit and screen participants
version: 1.0
tone: Analyst — precise, structured, research-ready
outputs: Recruitment screener + screener guide + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# screener-writer

A skill for producing a structured participant recruitment screener for customer validation sessions. Takes the confirmed user profile and use cases as inputs and produces a screener with qualifying criteria, disqualifying criteria, and a set of screening questions that can be used with any recruitment method or agency.

---

## Purpose

Recruiting the wrong participants is the most expensive mistake in customer validation. A session with a participant who doesn't match the target user produces findings that don't apply to the problem — and those findings get carried into Design anyway, because the team spent time with a real person who said real things.

The screener is what prevents this. It defines precisely who should be in the room, who should not, and how to tell the difference before the session starts. This skill produces that screener systematically, from the user profile and use cases that were already defined during Define — not from a blank page or a vague sense of "who the user is."

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what it is, in a line
3. **Target users** — who they are and the situation they're in
4. **Target participants** — who you need in the room for this study, and the experience or context that makes them relevant
5. **Screening criteria you already know** — any must-have or must-not-have you're already sure of

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `screener-writer--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## When to use

Use this skill when:
- The target user has been defined through `user-profile-definer` or `persona-validator`
- Customer validation sessions are being planned and participants need to be recruited
- The team needs a screener they can give directly to a recruitment agency, run themselves, or use to select from an existing customer panel

Use it before recruitment begins — not after. A screener written after participants have been selected is a rationalisation document, not a quality control tool.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `user-profile-definer` — user context, goals, behaviours, frustrations, confidence ratings (required)
- `persona-validator` — evidence confidence per profile element (helps identify which criteria are well-evidenced vs assumed)
- `user-needs-documenter` — constraints and use cases
- `concept-prototype-prompter` — the tasks the prototype supports (informs which use cases to screen for)

**2. User profile description**
Describe the target user in plain language — who they are, what their relationship with the relevant product or journey is, and what experience or context makes them relevant to this research. The skill will ask clarifying questions before writing the screener.

---

## How to use

### Step 1 — Provide your inputs
Paste upstream outputs or describe the user. The skill reads everything before responding.

### Step 2 — Answer recruitment context questions

Before writing the screener, the skill asks three questions:

> **1. How many participants do you need?**
> [e.g. 5–8 for a moderated session round. The skill will recommend a screening ratio — typically 3–4 screened per 1 confirmed, to account for drop-outs and disqualifications.]

> **2. Are there any hard demographic or geographic requirements?**
> [e.g. residents of a specific region only / a particular language required / age range / any legal or regulatory constraints on who can participate in this research]

> **3. Are there any sensitivity considerations?**
> [e.g. excluding customers who have had a recent negative experience with the product if the research is not specifically about that experience / excluding employees or anyone with industry knowledge that would make their responses unrepresentative]

### Step 3 — Confirm qualifying and disqualifying criteria

The skill derives qualifying and disqualifying criteria from the user profile and asks for confirmation before building the screener:

> **Qualifying criteria — participants must meet all of these:**
> - [Criterion 1 — e.g. "Has made at least one online purchase in the past 3 months" — derived from user profile]
> - [Criterion 2 — e.g. "Has returned an online order at least once in the past 12 months"]
> - [Criterion 3 — e.g. "Primarily uses a smartphone for digital tasks"]
>
> **Disqualifying criteria — participants must not meet any of these:**
> - [Criterion 1 — e.g. "Works in your industry, in a directly competing company, or in market research"]
> - [Criterion 2 — e.g. "Has participated in research for your organisation in the past 6 months"]
> - [Criterion 3 — e.g. "Has an open, unresolved complaint with your organisation"]
>
> Confirm, adjust, or add criteria before the screener is written.

### Step 4 — Review and confirm the screener

The skill produces a draft screener for review. You can:
- Adjust individual questions
- Add questions for criteria specific to your initiative that the skill didn't capture
- Ask for a version with simplified language for self-completion screeners

### Step 5 — Request outputs

- *"Give me the screener"* — the participant-facing screener document
- *"Give me the screener guide"* — the researcher-facing guide with qualifying logic and red flags
- *"Give me both"*
- *"Give me the AI-ready .md"* — structured output for `customer-validator`

---

## Output format

---

### Participant-facing screener

A clean, neutral screener suitable for sending directly to potential participants. Written to avoid signalling which answers are "correct." Questions are ordered to move from easy/general to specific/qualifying — avoiding front-loading with questions that reveal the research focus.

```markdown
# Research participation — quick questions
[Organisation] · [Approximate time: 3–5 minutes]

Thank you for your interest in participating in our research. We have a few quick questions to help us find the right people for this study.

Your answers are confidential and used only to assess whether you're a good fit for this particular study. There are no right or wrong answers.

---

[Q1 — General / warm-up. Does not reveal research focus.]
[Question text]

○ [Option A]
○ [Option B]
○ [Option C]
○ [Option D — prefer not to say / not applicable]

---

[Q2 — General behaviour or context question]
[Question text]

○ [Option A]
○ [Option B]
○ [Option C]

---

[Q3 — First qualifying question — phrased neutrally]
[Question text]

○ [Option A — qualifying]
○ [Option B — qualifying]
○ [Option C — disqualifying, but not obviously so]
○ [Option D — disqualifying]

---

[Q4 — Second qualifying question]
[Question text]

---

[Q5 — Industry / conflict of interest check — always near the end]
Do you or does anyone in your household work in any of the following?

○ The same industry as this study, or a directly competing company
○ Market research or user experience research
○ Advertising or marketing
○ None of the above

---

[Q6 — Prior research participation]
Have you participated in paid research or focus groups in the past 6 months?

○ Yes
○ No

---

[Q7 — Open text — optional, used for quality check]
In a sentence or two, please describe your most recent experience [relevant to the research topic — phrased neutrally].

[Open text field]

---

**Thank you.** We'll be in touch if you're a good fit for this study.
```

---

### Researcher-facing screener guide

The logic layer behind the screener. Not shared with participants. Used by the researcher or agency to apply qualifying and disqualifying criteria consistently.

```markdown
# Screener guide — [Research study name]
[Date] · Confidential — researcher use only

---

## Study overview

**What this research is about:** [Brief description — enough for the researcher to understand context without biasing their screening]
**Number of participants needed:** [n confirmed / [n×3–4] screened]
**Session format:** [Moderated / Remote / In-person — from customer-validator]
**Session length:** [From customer-validator]

---

## Qualifying criteria

All of the following must be true for a participant to qualify. If any is not met, the participant is disqualified.

| Criterion | Screener question | Qualifying response(s) |
|-----------|------------------|----------------------|
| [Criterion 1] | Q[n] | [Which answer(s) qualify] |
| [Criterion 2] | Q[n] | [Which answer(s) qualify] |
| [Criterion 3] | Q[n] | [Which answer(s) qualify] |

---

## Disqualifying criteria

Any one of the following is sufficient to disqualify a participant.

| Criterion | Screener question | Disqualifying response(s) |
|-----------|------------------|--------------------------|
| Works in the industry or in research | Q5 | Any option except "None of the above" |
| Recent research participation | Q6 | "Yes" |
| [Other disqualifier] | Q[n] | [Disqualifying response] |

---

## Quality check — open text (Q7)

Read Q7 responses carefully. Disqualify participants whose responses suggest:
- They are describing someone else's experience rather than their own
- The response is implausibly brief or clearly not genuine
- The described experience does not match their answers to the qualifying questions
- They appear to be screening strategically (giving answers they think will qualify them)

These are judgment calls — use the open text as a quality signal, not a hard rule.

---

## Diversity and balance targets

Where possible, aim for balance across:
- [Demographic dimension 1 — e.g. age range spread across 25–65]
- [Demographic dimension 2 — e.g. at least 40% of each gender]
- [Experience dimension — e.g. mix of recent and less recent experience with the relevant journey]

These are targets, not requirements. Do not disqualify a strong participant to hit a balance target.

---

## Red flags

Note the following patterns and flag to the research lead before confirming a participant:
- [Red flag 1 — e.g. "Participant has had an unresolved issue open for more than 12 months — may have heightened emotion that affects responses"]
- [Red flag 2 — e.g. "Participant's open text describes a very negative experience — flag for research lead to decide if this is in or out of scope for this round"]

---

## Confirmation message — qualifying participants

Send this to qualifying participants:

> Thank you — you're a great fit for our research study. We'd love to invite you to a [length] session on [date/time options]. [Incentive details if applicable.] We'll send you a calendar invitation and joining details once your slot is confirmed.

## Rejection message — disqualifying participants

Send this to disqualifying participants:

> Thank you for your interest. Unfortunately we're not able to include you in this particular study — we're looking for a very specific group of people and the fit isn't quite right this time. We may be in touch for future studies.
```

---

## Bias guards

**Leading questions**
Questions that signal which answer is "correct" will cause participants to self-select in ways that invalidate the screening. Every question in the participant-facing screener is reviewed for leading language before it is included. If a qualifying criterion cannot be screened for without revealing the research focus, the skill will note this and suggest an indirect approach.

**Homogeneous sample**
If the qualifying criteria as defined would produce a very narrow participant profile — e.g. all participants would be the same age, gender, and experience level — the skill will flag this and ask whether diversity targets should be added. A validation study with a homogeneous sample produces findings that may not generalise.

**Over-qualifying**
If more than five qualifying criteria are defined, the skill will ask which are essential versus preferable. Too many qualifying criteria makes recruitment slow and expensive — and may produce a sample so specific it isn't representative of the actual user population.

**Recency bias in experience criteria**
If the qualifying criteria require very recent experience (e.g. "purchased in the last 3 months"), the skill will note that this may exclude participants with relevant experience who simply haven't had a recent event. Consider whether "in the last 24 months" serves the research goal as well.

---

## What this skill does not do

- It does not recruit participants. It produces the screener used to recruit them.
- It does not define the session guide. That is `customer-validator`.
- It does not determine incentive amounts or logistics. Those are team and agency decisions.
- It does not guarantee a representative sample. The screener maximises the probability of recruiting the right participants — sample quality depends on execution.

---

## Quality checklist

Before sending the screener to participants or an agency, confirm:

- [ ] Every qualifying criterion maps to at least one screener question
- [ ] No question in the participant-facing screener signals which answer qualifies
- [ ] The industry/conflict of interest question is included and near the end
- [ ] The open text question is included for quality checking
- [ ] The screener guide is complete — qualifying logic is unambiguous for every question
- [ ] Diversity and balance targets are noted
- [ ] Red flags are defined — the researcher knows what to escalate
- [ ] Confirmation and rejection messages are ready

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `customer-validator` — qualifying criteria and participant profile inform the session guide's context-setting and observation framework
- `validation-synthesiser` — participant profile is carried into the synthesis to help interpret findings in context
