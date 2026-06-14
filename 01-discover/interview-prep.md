---
name: interview-prep
stage: Discover
activity: Conduct stakeholder interviews (guide generation)
version: 1.0
tone: Analyst — precise, dry, evidence-only
outputs: Per-stakeholder interview guides (human-readable) + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# interview-prep

A skill for generating tailored, per-stakeholder interview guides to support problem identification. Takes prior quantitative and qualitative outputs as optional input. Does not guess at who to talk to — it recommends, then lets the PM decide.

---

## Purpose

Stakeholder interviews are the highest-leverage input in the discovery phase — and the most frequently botched. PMs go in with leading questions, wrong stakeholders, and no time structure. This skill fixes that before the conversation happens.

It asks what you're investigating, recommends who you should talk to and for how long, generates a separate question guide for each confirmed interviewee, and flags leading questions in your framing before they contaminate the data.

This skill does not analyse what comes out of the interviews. That is `interview-synthesiser`.

---

## When to use

Use this skill when you are about to conduct internal stakeholder or executive interviews as part of problem identification and need to:
- Identify the right people to talk to, by role, before booking anything
- Generate question guides tailored to each stakeholder's vantage point
- Structure interviews to fit available time without losing coverage
- Catch and neutralise leading questions before they shape the answers you get

Do not use this skill for customer or end-user interviews. It is scoped to internal stakeholders and executives. Customer interview prep is handled separately.

---

## What to expect

This skill runs as a structured conversation across five steps before generating any output. It does not produce a guide until it knows who the guide is for. The five steps are:

1. Provide context — problem area and any prior analysis
2. Select audience type — internal or executive
3. Answer clarifying questions — so the skill can recommend specific people
4. Curate the stakeholder list — confirm, remove, or add
5. Confirm interview durations — skill provides defaults, PM adjusts

Output is generated after Step 5. Each confirmed stakeholder gets their own interview guide in a single document, separated by clearly labelled sections.

---

## Step 1 — Provide context

Give the skill one or more of the following before it proceeds:

**a) Problem area description**
A plain-language description of the problem space you are investigating. One paragraph is sufficient. The skill will use this to orient the question themes.

**b) Prior skill outputs (optional but recommended)**
Paste or upload the AI-ready `.md` from `qual-synthesiser`, `quant-interpreter`, or both. If provided, the skill will read the themes and signals already surfaced and orient interview questions around validating, challenging, or deepening them. It will state explicitly which themes each question is probing.

If no prior outputs are available, the skill will generate questions from the problem description alone. It will note where themes are assumed rather than evidenced.

---

## Step 2 — Select audience type

State whether you want to interview:

- **Internal stakeholders** — people inside the organisation with direct knowledge of the problem space (e.g. engineering, design, sales, customer success, data, operations)
- **Executives / leadership** — senior decision-makers whose perspective on the problem is strategic rather than operational

You can select both. The skill will run the stakeholder recommendation step separately for each audience type.

---

## Step 3 — Answer clarifying questions

The skill will ask a short set of questions to generate an accurate stakeholder recommendation. The questions vary by audience type.

**For internal stakeholders:**

1. What is the product or feature area this investigation concerns?
2. Which functions are most likely to have direct exposure to this problem? (The skill will suggest options based on your problem description — confirm, remove, or add.)
3. Are there specific teams or sub-functions that should be included? (e.g. enterprise sales vs. SMB sales, platform engineering vs. product engineering)
4. Is there anyone you already know you need to talk to? Name and role if known.

**For executives / leadership:**

1. What decision or direction is this investigation feeding into?
2. Which executive functions are relevant to that decision? (e.g. CPO, CEO, CTO, VP Sales, CFO — the skill will suggest based on your problem description)
3. Is there an executive who owns the problem area, or is ownership distributed?
4. Are there any executives you need to avoid or deprioritise for political reasons? (This is noted only for guide scoping — it will not appear in output.)

---

## Step 4 — Curate the stakeholder list

Based on your answers, the skill will produce a recommended stakeholder list in the following format:

> **Recommended stakeholders**
>
> Internal stakeholders:
> - Head of Customer Success — direct exposure to user complaints and workaround behaviour
> - Sales Lead (Enterprise) — visibility into objections and lost deals related to the problem area
> - Engineering Lead (relevant squad) — awareness of known technical constraints affecting the problem
> - Product Designer (relevant area) — knowledge of prior UX decisions and their rationale
>
> Executives:
> - Chief Product Officer — strategic owner of the problem area
> - VP Sales — commercial impact perspective
>
> Not recommended (with reason):
> - CFO — no direct exposure to this problem area at this stage of investigation
>
> Confirm this list, remove anyone who shouldn't be included, and add anyone missing before the skill generates guides.

The skill will not generate guides until you have confirmed the final list.

---

## Step 5 — Confirm interview durations

The skill will apply the following default durations based on seniority and role type, which you can adjust per person:

| Role type | Default duration |
|-----------|-----------------|
| Executive (C-suite, VP) | 15 minutes |
| Senior IC or team lead | 30 minutes |
| IC or specialist | 45 minutes |

The skill will present the defaulted durations per confirmed stakeholder before generating guides:

> **Interview durations — confirm or adjust**
>
> - Head of Customer Success — 45 min
> - Sales Lead (Enterprise) — 30 min
> - Engineering Lead — 30 min
> - Product Designer — 45 min
> - Chief Product Officer — 15 min
> - VP Sales — 15 min
>
> Adjust any duration before the skill proceeds.

Shorter durations produce tighter guides with fewer questions and no optional probes. The skill will flag if a duration is too short to cover the minimum viable question set for that stakeholder's role.

---

## Output format

One document. One clearly labelled section per stakeholder. Each section contains:

---

### [Stakeholder name / role] — [Duration] mins

**Purpose of this interview**
[One sentence. What specific vantage point does this person have, and what are you trying to learn from them that you cannot learn from the data alone.]

**Context to share at the start**
[What to tell the interviewee before asking questions. Keeps it to the minimum needed to orient them without anchoring their answers. The skill will flag if this risks priming the interviewee.]

**Questions**

| # | Question | Type | Time |
|---|----------|------|------|
| 1 | [Question text] | Opening / Core / Closing | [Mins] |
| 2 | [Question text] | Core | [Mins] |
| … | | | |

Question types:
- **Opening** — establishes rapport and orients the interviewee. Should not assume any specific problem framing.
- **Core** — the primary questions. Probes the theme or signal you are investigating. Open questions only.
- **Closing** — wraps the conversation and surfaces anything the PM's questions didn't reach.

**Suggested probes**
[Follow-up prompts keyed to specific core questions. Listed separately so the PM can deploy them selectively rather than treating them as mandatory.]

> ⚑ **Technique note:** [Inline coaching comment where relevant — e.g. if a question risks anchoring, if a probe is likely to produce a rationalised rather than behavioural answer, or if the ordering of questions may influence responses. Written as a direct instruction, not a suggestion.]

**If prior outputs are available:** Each core question will carry a tag indicating which qual theme or quant signal it is probing, e.g. `[probing: drop-off at onboarding step 3]` or `[probing: qual theme — "too many steps"]`.

---

## Leading question detection

If the PM's problem description, suggested questions, or framing contains language that risks leading the interviewee, the skill will flag it before generating the guide:

> ⚠️ **Leading question detected**
> Your framing contains: *"[original phrasing]"*
> This risks anchoring the interviewee's answer. Suggested neutral alternative: *"[reframed version]"*
> The guide has been written using the neutral version. Revert if you disagree.

The skill will not silently absorb leading language and produce a neutral guide. It will always surface the original framing and the change it made.

Common patterns the skill watches for:
- Problem-framing language that implies a known cause ("given that users find X confusing...")
- Solution-adjacent questions ("would it help if we...?")
- Agreement-seeking questions ("don't you think...?", "would you say...?")
- Loaded terms that carry implicit judgement ("frustrating", "broken", "obvious")

---

## Bias guards

**Convenience sampling**
If the recommended stakeholder list reflects who is easiest to access rather than who has the most relevant knowledge, the skill will flag this. It will not adjust the list without PM input — but it will name the gap.

**HiPPO contamination**
If an executive's opinion is likely to be treated as more valid than operational evidence, the skill will include a technique note in the exec guide reminding the PM to weight it as a single perspective, not corroboration.

**Confirmation framing**
If the prior outputs being used to shape the questions point strongly in one direction, the skill will include at least one question per guide designed to surface contradictory evidence. It will label these explicitly: `[challenge question]`.

**Over-indexing on articulate stakeholders**
If the same stakeholder type is recommended multiple times (e.g. three CS people), the skill will flag this and ask whether the redundancy is intentional or whether a different function should be substituted.

---

## Technique principles

The skill applies the following principles when generating questions. These are not configurable — they are standards, not options.

- **All core questions are open.** No yes/no questions in the core set. The skill will not generate them.
- **Behaviour before opinion.** Questions about what people have done or observed come before questions about what they think or feel.
- **One question at a time.** Compound questions are broken apart. If a question contains "and", it is split.
- **No solution language.** Questions do not reference features, products, or potential fixes.
- **Silence is a probe.** The guide will note at least once per interview where the PM should resist the urge to fill a pause.

---

## Data threshold warning

If no prior qual or quant outputs are provided and the problem description is fewer than 3 sentences, the skill will display the following before proceeding:

> **Thin context warning**
> The problem description provided is minimal. Questions generated from this context will be broad and exploratory rather than targeted. Consider providing `qual-synthesiser` or `quant-interpreter` output to sharpen the question set before interviewing.

The guides will still be generated. The warning will be noted at the top of each guide.

---

## AI-ready `.md` output

A structured markdown file formatted for use as input to `interview-synthesiser`. Contains:
- List of confirmed stakeholders and roles
- Per-stakeholder question sets in machine-readable format
- Theme and signal tags per question (if prior outputs were provided)
- A `carry-forward` section noting which themes each interview was designed to probe and what remains unaddressed

Request this output explicitly: *"Give me the AI-ready .md"*.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not conduct or simulate interviews.
- It does not analyse interview output. That is `interview-synthesiser`.
- It does not generate guides for customer or end-user interviews. This skill covers internal stakeholders and executives only.
- It does not book interviews or contact stakeholders.
- It does not replace the PM's judgement about who to talk to. Recommendations are a starting point, not a mandate.

---

## Quality checklist

Before going into interviews, confirm:

- [ ] Every confirmed stakeholder has a clear and distinct reason for being on the list
- [ ] No two guides are asking identical questions in the same order
- [ ] All core questions are open — no yes/no questions in the core set
- [ ] Leading questions have been reviewed and neutralised
- [ ] Each guide fits the confirmed duration without rushing
- [ ] At least one challenge question exists per guide if prior outputs were used
- [ ] The note-taker (if applicable) has a copy of the guide before the interview

---


## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `interview-synthesiser` — to synthesise findings from the completed stakeholder interviews into structured themes
- `hypothesis-generator` — (later in the PDLC) to form and pressure-test a problem hypothesis from the combined outputs of all discovery-phase skills

Bring this output and the completed interview notes together when entering `interview-synthesiser`.
