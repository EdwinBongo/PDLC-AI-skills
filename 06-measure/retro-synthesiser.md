---
name: retro-synthesiser
stage: Measure
activity: Synthesise a retrospective or post-launch review
version: 1.0
tone: Researcher — precise, evidence-grounded, blameless
outputs: Themes table + prioritised action list + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# retro-synthesiser

A skill for turning retrospective or post-launch review input into clustered themes, separated learnings, and specific owned actions. Distinguishes what went well from what didn't from what was lucky, separates systemic causes from one-offs, ranks by impact and recurrence, and converts learnings into trackable actions — all within a blameless frame.

---

## Purpose

Retrospectives generate a lot of input and very little change. People say what happened, the loudest voices set the agenda, a handful of action items get written down, and most of them are never owned, tracked, or done. The next retro surfaces the same problems, because nothing structural was ever fixed. Worse, a launch that succeeded by luck gets filed under "what went well" — so the team learns the wrong lesson and repeats a gamble that happened to pay off.

This skill structures the synthesis so the retro produces durable change rather than catharsis. It clusters raw input into themes, separating three things that usually get blurred: what went well, what didn't, and what went well only because the team got lucky. It separates systemic causes — the ones that will recur — from one-offs that won't. It ranks by impact and recurrence, so the team works on the thing that matters and keeps biting rather than the thing that was merely vivid. And it converts learnings into actions that are specific, owned, and trackable — the difference between a retro that changes how the team works and one that doesn't.

It holds a blameless frame throughout. The unit of analysis is the system that produced the outcome, not the person at the keyboard when it surfaced.

---

## When to use

Use this skill when:
- A retrospective, post-launch review, or post-incident review has gathered input and you need to turn it into themes and actions
- You have raw retro notes, survey responses, or an incident timeline — input exists, but it is unsynthesised
- A launch or milestone has completed and you need to capture what the team should keep doing, stop doing, and fix before the next one

Do not use this skill to run the retro session itself or to facilitate the conversation. It works on the input a retro produces, not the live discussion.

Do not use this skill to assess whether a launch hit its metrics. That reading comes from `metrics-review-writer` and `experiment-analyser` — this skill consumes those findings as input to the retrospective, but it synthesises the team's reflection, not the numbers.

---

## Accepted input formats

The skill accepts any combination of the following. Where more than one source is provided, it synthesises across them and notes where sources agree or conflict.

**1. Raw retro notes (common)**
Paste or upload notes from the retro — any format. Sticky-note dumps, what-went-well/what-didn't columns, start/stop/continue lists, stream-of-consciousness. The skill parses what is there and flags where input is too thin to cluster reliably.

**2. Survey or sentiment input**
Paste or upload structured survey responses — Likert ratings, free-text answers, a team health check. The skill reads quantitative responses for the strength of a theme and free text for its substance.

**3. Incident timelines**
For a post-incident retro, provide the timeline — what happened, when, what was done, when it resolved. The skill reads the timeline for contributing causes and separates the trigger from the underlying conditions that allowed it.

**4. Metrics and experiment findings (optional)**
If a `metrics-review-writer` or `experiment-analyser` output is available for the period or launch under review, provide it. The skill uses the metric outcomes to test the team's reflection against the numbers — flagging where the team felt good about something the metrics do not support, or vice versa.

**5. Prior retro actions (optional but recommended)**
If a previous retro produced actions, provide them. The skill checks which were done, which recurred, and which are surfacing again — a problem appearing for the second or third time is ranked higher than a fresh one.

Label each source so the skill can attribute and cross-reference. Unlabelled input is synthesised but cannot be cross-referenced by source.

---

## How to use

### Step 1 — Provide your inputs
Paste or upload the retro notes, survey input, or incident timeline, plus any metrics findings or prior retro actions. The skill reads everything before responding.

### Step 2 — Confirm retro context

> **Retro context — please confirm or correct**
>
> - **Retro type:** [Sprint retro / Post-launch review / Post-incident review / Milestone retro — inferred]
> - **Subject under review:** [What the retro is about — the launch, sprint, incident, or period]
> - **Input sources provided:** [Raw notes / Survey / Incident timeline / Metrics findings / Prior actions — list what was found]
> - **Participants / contributors:** [Number or roles, if inferable — for sourcing the strength of a theme]
> - **Prior retro actions available:** [Yes — for recurrence tracking / No]
> - **Blameless frame:** Confirmed. Themes describe systems and conditions, not individuals.
>
> Confirm with *"looks right"* or correct any field before the skill proceeds.

### Step 3 — Review candidate themes

After reading the inputs, the skill presents candidate clusters for confirmation before synthesis.

> **Candidate themes — please confirm, merge, or split**
>
> | # | Candidate theme | Category | Sources | Mentions |
> |---|----------------|----------|---------|----------|
> | T1 | [Theme description — phrased as a condition, not a person] | Went well / Didn't go well / Went well by luck | [Which sources raised it] | [n] |
> | T2 | … | | | |
>
> Merge themes that are too granular; split themes that are too broad. The quality of the synthesis depends on the quality of the themes. Confirm before the ranking runs.

### Step 4 — Review the synthesis
The skill produces the themes table and the prioritised action list. You can:
- Reclassify a theme between went-well, didn't, and lucky
- Adjust an impact or recurrence rating with a reason
- Reassign an action owner or sharpen an action
- Add a learning or action the skill missed

### Step 5 — Request outputs
- *"Give me the themes table"*
- *"Give me the action list"*
- *"Give me the AI-ready .md"* — structured output for carry-forward
- *"Give me everything"*

---

## Output format — synthesis

---

### Executive summary

[One paragraph. The most important thing this retrospective shows, stated plainly — the systemic learning that matters most, not the most emotionally charged moment. If the headline is a recurring problem appearing again, lead with that. Written for someone who will read nothing else.]

---

### Themes

Themes are grouped into three categories and ranked within each by a combined reading of impact and recurrence.

#### What went well

Things the team should keep doing — stated specifically, with the condition that produced the good outcome named so it can be reproduced.

| # | Theme | Impact | Recurrence | Systemic or one-off | Keep doing |
|---|-------|--------|-----------|--------------------|-----------|
| 1 | [Theme — the condition, not the hero] | High / Med / Low | First time / Recurring | Systemic / One-off | [The practice to preserve] |

#### What didn't go well

Things to fix — ranked by impact and recurrence, with the systemic cause separated from the one-off.

| # | Theme | Impact | Recurrence | Systemic or one-off | Root condition |
|---|-------|--------|-----------|--------------------|----------------|
| 1 | [Theme — phrased as a condition] | High / Med / Low | First time / 2nd / 3rd+ | Systemic / One-off | [The underlying condition, not the person] |

Recurrence is tracked explicitly. A problem surfacing for the second or third time is ranked above a higher-impact problem appearing for the first time, because recurrence is itself evidence that the previous fix did not hold — and that is the more important thing to learn.

#### What went well by luck

The category most retros omit, and the most valuable. Outcomes that were good but not earned — where the team got away with something, and the same approach could easily have gone the other way.

| # | Theme | What actually happened | Why it was luck, not skill | Risk if repeated |
|---|-------|----------------------|---------------------------|------------------|
| 1 | [Theme] | [The good outcome] | [The gamble or gap that the outcome masked] | [What happens next time the luck runs out] |

Do not omit this section. A launch that succeeded despite a broken process teaches the wrong lesson if filed under "what went well". Separating luck from skill is the single highest-value thing a retro synthesis can do — it stops the team banking a method that only worked once.

---

### Systemic vs one-off

A cross-cut of the "didn't go well" themes, separating the causes that will recur from the ones that won't.

**Systemic causes** — conditions in how the team works that will produce the same problem again unless changed:
- [Cause — with the themes it underlies]

**One-offs** — genuine one-time events unlikely to recur, noted so they are not over-invested in:
- [Event — and why it is judged unlikely to recur]

The distinction sets where effort goes. A systemic cause warrants a structural fix; a one-off warrants noting and moving on. The most expensive retro mistake is building process to prevent a thing that will never happen again.

---

### Learnings

The durable lessons, stated as transferable principles rather than incident-specific notes — the things the team should carry into the next launch.

- [Learning — phrased so it applies beyond this specific instance]
- [Learning]

A learning is not an action. It is the understanding that an action is built on. Each learning below connects to one or more actions in the action list.

---

### Metrics check (if findings provided)

Where `metrics-review-writer` or `experiment-analyser` findings were provided, the team's reflection is tested against the numbers.

- [Where the team felt positive about something the metrics support — corroborated]
- [Where the team felt positive about something the metrics do not support — flagged. The team's perception and the measured outcome diverge; the divergence is named, not resolved.]
- [Where the metrics show a problem the retro did not surface — flagged as a blind spot]

---

## Output format — prioritised action list

Learnings become actions only when they are specific, owned, and trackable. A learning with no owner is not an action — it is a hope.

| # | Action | From theme | Owner | Type | Priority | Trackable as |
|---|--------|-----------|-------|------|----------|-------------|
| 1 | [Specific action — not "improve communication" but "introduce a written launch-readiness checklist, reviewed at the go/no-go meeting"] | [Theme ref] | [Named owner or role] | Systemic fix / One-off remediation / Experiment | P1 / P2 / P3 | [How it will be tracked — a ticket, a process change, a checklist item] |

Action rules the skill enforces:
- **Specific** — an action names what will change, not a direction of travel. "Be more careful with estimates" is rejected; "size stories against capacity using the prior sprint's actual velocity" is accepted.
- **Owned** — every action has a named owner or a clearly designated role. An action with no owner is flagged and held back from the list until one is assigned, because ownerless actions are the ones that never happen.
- **Trackable** — every action states how it will be tracked to done. If it cannot be tracked, it is not yet an action.
- **Prioritised** — actions are ranked. A retro that produces fifteen equally weighted actions produces zero, because the team cannot do fifteen. The skill ranks by the impact and recurrence of the theme the action addresses, and flags if the list is too long to be credible.

Priority reflects the theme's impact and recurrence — it is not a delivery schedule. The PM sets delivery order independently against the team's other commitments.

---

## Bias guards

**Blame leakage**
A retro that names a person instead of a condition stops being blameless and stops being useful — people defend rather than learn. The skill phrases every theme and root condition as a system or a circumstance, not an individual. Where input names a person, the skill reframes to the condition that allowed the outcome. If a theme cannot be stated without blame, that is a sign the analysis has not reached the real cause yet.

**Luck filed as skill**
The most damaging retro error is recording a lucky outcome as a repeatable success. The skill requires the "went well by luck" category to be examined before "what went well" is finalised — any positive outcome is tested for whether it was earned or got away with. A success the team could not reliably reproduce does not belong in "what went well".

**Vivid over frequent**
The most dramatic moment of a launch is not necessarily the most important learning. The skill ranks by impact and recurrence, not by how memorable or emotionally charged a theme was in the room. A quiet, recurring problem outranks a loud, one-time one.

**Recurrence blindness**
A problem appearing for the second or third time is more important than its raw impact suggests, because its recurrence proves the last fix failed. The skill checks new themes against prior retro actions and ranks recurring problems up — and flags when an action from a previous retro was never done, since an undone action is the usual reason a problem recurs.

**Systemic dressed as one-off (and vice versa)**
Teams under pressure call systemic problems one-offs to avoid the structural work, and occasionally over-engineer a fix for something genuinely one-time. The skill tests each "didn't go well" theme for whether the cause is in how the team works (systemic) or genuinely external and unrepeatable (one-off), and challenges a classification that looks convenient rather than evidenced.

**Action inflation**
A long action list is an unowned action list. The skill caps the credible action count to what the team can realistically carry, ranks ruthlessly, and flags when the list has grown past the point where the team can do it. Five owned, tracked actions beat fifteen aspirational ones.

**Perception over evidence**
Where metrics findings are provided and the team's reflection contradicts them, the skill surfaces the divergence rather than siding with the louder source. Feeling good about a launch the numbers do not support is itself a finding worth naming.

---

## Data threshold warning

If input from fewer than two contributors or a single thin source is provided, the skill will display:

> **Low-input synthesis**
> The retro input provided comes from [a single source / fewer than two contributors]. Themes synthesised from this much input should be treated as one perspective, not a team view. A retro reflects the people who contributed to it — a thin input set risks recording the loudest or only voice as the team's experience. Gather input from more of the team, or treat this synthesis as a starting point for a fuller retro rather than a finished record.

The synthesis will proceed. The limitation will be repeated in the executive summary, and theme strength will be marked as low-confidence throughout.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

The prioritised actions are formatted as tickets — title, owner, priority, and the theme they trace back to — ready to push into your tracker so they are owned and trackable from the moment the retro ends, rather than living in a document nobody reopens.

---

## What this skill does not do

- It does not run or facilitate the retro session. It synthesises the input a retro produces.
- It does not assess whether a launch hit its metrics. That is `metrics-review-writer` and `experiment-analyser` — this skill consumes their findings.
- It does not assign blame. The frame is blameless by design — the unit of analysis is the system, not the person.
- It does not deliver the actions. It produces specific, owned, trackable actions; the team does them.
- It does not set delivery priority. Action priority reflects theme impact and recurrence; the PM schedules delivery against other commitments.
- It does not replace human judgement on what to change. The synthesis structures the reflection; the team owns the decisions.

---

## Quality checklist

Before sharing the synthesis, confirm:

- [ ] Every theme is phrased as a condition or system — no person is named or implied as the cause
- [ ] "Went well by luck" has been examined — lucky outcomes are not filed under "what went well"
- [ ] Themes are ranked by impact and recurrence — not by how vivid they were in the room
- [ ] Recurring problems are flagged and ranked up — and undone prior actions are surfaced as the reason
- [ ] Systemic causes are separated from one-offs — effort is directed at what will recur
- [ ] Every action is specific, owned, and trackable — ownerless or vague actions are held back, not listed
- [ ] The action list is short enough to be credible — not inflated past what the team can do
- [ ] Where metrics findings exist, perception-vs-evidence divergences are named, not smoothed over

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- A connected work tracker — the prioritised actions become owned, tracked tickets so the retro produces change rather than a document
- The next `retro-synthesiser` run — this retro's actions become the prior-actions input for recurrence tracking, so the team can see which problems keep returning and which fixes held
- `metrics-review-writer` — systemic themes that should be watched in the numbers feed the metric set or watch list for the coming period
