---
name: workshop-facilitator
stage: Discover
activity: Run a problem statement workshop (facilitation guide)
version: 1.0
tone: Analyst — precise, dry, evidence-only
outputs: Facilitator agenda + participant-facing agenda + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# workshop-facilitator

A skill for generating a tailored problem statement workshop agenda — with full facilitator notes or a lightweight run sheet, in the PM's chosen format. Works from `problem-statement-crafter` output. Recommends attendees by role before asking for names. Produces a clean participant-facing version alongside the facilitator guide.

---

## Purpose

A problem statement workshop is only as good as its preparation. Wrong attendees, no time structure, and a facilitator who hasn't thought through the hard moments — where the room will disagree, where an executive will dominate, where the energy will drop — produce workshops that generate heat without light.

This skill builds the agenda before the room convenes. It takes the problem statement candidates from `problem-statement-crafter`, recommends who should be in the room, structures the session to fit the time available, and produces two outputs: a facilitator guide the PM keeps, and a clean agenda the participants see.

---

## When to use

Use this skill when:
- You have a confirmed or near-confirmed problem statement and are ready to run a workshop to align stakeholders around it
- You need to structure a problem statement workshop agenda that fits a specific time slot and attendee group
- You want a facilitator guide that anticipates where the session will be difficult, not just what order the activities run in

Do not use this skill to generate problem statement candidates. That is `problem-statement-crafter`. This skill takes those candidates as its starting point.

---

## What to expect

This skill runs as a structured conversation across four steps before generating output:

1. Provide context — problem statement output and any workshop constraints
2. Recommend and curate attendees — by role first, then by name
3. Set workshop parameters — format, duration, and output type
4. Confirm agenda structure — default sections adjusted to fit time and attendees

Output is generated after Step 4. Two documents are produced: a facilitator guide and a participant-facing agenda.

---

## Step 1 — Provide context

Provide the following before the skill proceeds:

**a) problem-statement-crafter output (required)**
Paste or upload the AI-ready `.md` from `problem-statement-crafter`. The skill will use the candidate statements, evidence grounding, remaining assumptions, and unresolved gaps to shape the agenda — specifically the problem statement review and reaction section.

If the final confirmed statement is available, the skill will anchor the agenda around it. If only candidates are available, the skill will structure the review section to surface alignment or disagreement across the candidates.

**b) Workshop constraints (optional)**
Note any of the following if relevant:
- Hard time constraints (e.g. "we have 60 minutes maximum")
- Organisational sensitivities (e.g. "the CPO will be in the room and tends to close down debate")
- Prior workshop attempts on this problem (e.g. "we ran a similar session six months ago and didn't reach alignment")
- Desired output (e.g. "we need to leave with one agreed statement, not a shortlist")

---

## Step 2 — Recommend and curate attendees

### Recommended attendees

The skill reads the problem statement context and recommends workshop attendees by role before asking for names.

> **Recommended attendees**
>
> Core participants — essential for alignment:
> - Product Manager (facilitator)
> - Engineering Lead — technical feasibility perspective on problem scope
> - Design Lead — user experience perspective on the problem
> - Customer Success Lead — direct exposure to how the problem manifests for users
>
> Optional participants — add if available and relevant:
> - Head of Data / Analytics — to field questions about the quantitative evidence
> - Sales Lead — commercial framing of the problem
>
> Not recommended at this stage:
> - C-suite / executives — problem statement workshops benefit from operational voices. Executive presence can suppress dissenting views before the statement is ready for strategic review.
>
> Confirm this list, remove anyone who shouldn't be included, and add anyone missing.

The skill will flag if the attendee list is skewed toward a single function or seniority level and note what perspective is absent as a result. It will not block any configuration — but the gap will be named.

### Collecting names

After the attendee list is confirmed, the skill will ask for names:

> **Attendee names**
> Please provide first name and role for each confirmed attendee. The facilitator guide will assign specific parts of the agenda to named individuals where relevant (e.g. who presents context, who captures decisions).
>
> Format: [Name] — [Role]

Names are used in the facilitator guide only. The participant-facing agenda uses role labels unless the PM specifies otherwise.

---

## Step 3 — Set workshop parameters

The skill will ask:

1. **Format** — In-person / Remote / Hybrid
2. **Duration** — Total time available in minutes
3. **Output type** — Full facilitator guide (with facilitation notes) or lightweight run sheet (timing only)

The skill applies the following defaults based on format, which the PM can adjust:

| Parameter | In-person default | Remote default | Hybrid default |
|-----------|------------------|----------------|----------------|
| Buffer between sections | 2 min | 3 min | 4 min |
| Opening / scene-setting | 10 min | 8 min | 10 min |
| Wrap / alignment | 10 min | 10 min | 12 min |
| Max productive session length | 90 min | 60 min | 75 min |

If the requested duration exceeds the maximum productive session length for the format, the skill will flag this and ask whether to split the session into two, compress the agenda, or proceed as requested.

**Hybrid-specific note:** If the format is hybrid, the skill will add a logistics section at the top of the facilitator guide covering room setup, remote participant inclusion, and shared tooling for activities. This section is omitted from in-person and remote guides.

---

## Step 4 — Confirm agenda structure

The skill presents a default agenda structure for the PM to confirm or adjust before generating the full output.

Default sections (in order):

| Section | Default duration | Adjustable |
|---------|-----------------|------------|
| Scene-setting and context share | 10 min | Yes |
| Problem statement review and reaction | [Scaled to duration] | Yes |
| Alignment and next steps | 10 min | Yes |

Optional sections (added if duration allows or PM requests):

| Section | Default duration | When to add |
|---------|-----------------|-------------|
| Dot voting or prioritisation | 10 min | When multiple candidates are unresolved and a decision is needed in the session |
| How Might We generation | 15 min | When the goal is to move from problem alignment into early opportunity framing in the same session |

The skill will not add optional sections if they cannot fit without compressing core sections below their minimum viable duration. If optional sections are requested but cannot fit, the skill will say so and ask what to trade off.

---

## Output format

Two documents are produced. The facilitator guide is generated first. The participant-facing agenda is generated immediately after.

---

### Facilitator guide

---

**Workshop overview**

| | |
|---|---|
| **Purpose** | [One sentence — what this session is for and what it should produce] |
| **Format** | In-person / Remote / Hybrid |
| **Duration** | [Total minutes] |
| **Facilitator** | [PM name] |
| **Attendees** | [Name — Role, Name — Role, …] |
| **Problem statement status** | Final confirmed / Candidates under review |

---

**Pre-session checklist**
- [ ] [Logistics item specific to format — e.g. room booked, Zoom link sent, Miro board set up]
- [ ] Problem statement candidates or final statement shared with attendees in advance (recommended: 24 hours before)
- [ ] Evidence summary from `problem-statement-crafter` available to reference if challenged
- [ ] Decision log template open and ready to capture outcomes
- [ ] [Name] confirmed to present context in the scene-setting section

---

**Agenda**

---

**[Start time] — Scene-setting and context share** *[Duration] min*

**Purpose:** Orient the room. Establish what evidence exists, what the workshop is for, and what it needs to produce. Do not present the problem statement yet — let the room arrive at it.

**Who leads:** [Name — Role]

**Facilitator notes:**
- Open by stating the decision this workshop is feeding into — not the problem statement itself. The statement comes in the next section.
- Keep the evidence summary tight. The room does not need to re-read the full qual and quant analysis. Surface the 2–3 strongest signals only.
- If [Name — exec or senior stakeholder if present] begins to steer the framing in the opening, note it and defer: *"That's a useful direction — let's hold it until we've reviewed the statement options together."*
- Watch for: attendees who arrived without reading the pre-read. Have a one-paragraph verbal summary ready.

**Transition:** *"We've looked at what the evidence shows. Now I want to walk through how we've framed the problem — and I want your reaction to it."*

---

**[Time] — Problem statement review and reaction** *[Duration] min*

**Purpose:** Surface genuine alignment or disagreement around the problem statement candidate/s. Do not rush to consensus. Disagreement here is useful — it is the last point in the PDLC where it is cheap to surface.

**Who leads:** [Facilitator — PM name]

**Facilitator notes:**
- Present each candidate statement one at a time. Give the room 60 seconds of silence to read before inviting reaction.
- Use this prompt to open each reaction: *"What does this statement get right? What does it miss or overstate?"* Do not ask *"Do you like this?"*
- Track reactions in real time against three columns: Agree / Disagree / Missing. Name a note-taker before this section starts — [Name] suggested.
- If the room converges quickly on one candidate, slow down deliberately. Quick consensus in a mixed-seniority room is often politeness, not alignment. Ask: *"Is there anything this statement doesn't account for that we'd regret not surfacing now?"*
- If [exec name, if present] strongly advocates for a candidate, acknowledge it and explicitly invite the operational voices: *"[Name], [Name] — from where you sit, does this framing hold?"*
- If the room cannot converge: do not force a decision. Move to dot voting (if included in agenda) or close with the two strongest candidates and note that alignment will be reached offline.

**Activity — reaction round (if more than one candidate):**
Each attendee gets 2 votes (dot votes or emoji reactions in remote tools). Vote on: *which candidate best describes the problem we need to solve.* Votes are visible — not anonymous. The result informs but does not determine the final statement.

**Transition:** *"We've heard the room. Let me reflect back what I'm hearing as the areas of agreement and the open questions."* [Facilitator summarises — 2 minutes. Do not move to next steps until the summary has been confirmed or corrected by the room.]

---

**[Time] — Dot voting or prioritisation** *[Duration] min* *(optional — included only if multiple candidates remain unresolved)*

**Purpose:** Force a preference signal from the room without forcing false consensus. A vote is not a decision — it is a data point.

**Who leads:** [Facilitator — PM name]

**Facilitator notes:**
- State this clearly before the vote: *"This vote tells us where the room leans. It does not bind us to an outcome. The PM will make the final call after today."*
- In remote or hybrid sessions: use a shared tool (Miro, FigJam, or a simple emoji reaction in Zoom). Avoid verbal voting — it anchors to whoever speaks first.
- If the vote is split evenly: do not run it again. Note the split, capture both positions, and close.

---

**[Time] — How Might We generation** *[Duration] min* *(optional — included only if early opportunity framing is the session goal)*

**Purpose:** Move from problem alignment into generative opportunity framing. Only appropriate if the problem statement is sufficiently settled to support it.

**Who leads:** [Facilitator — PM name]

**Facilitator notes:**
- Do not run this section if the problem statement is still contested. A HMW exercise on a disputed problem produces solutions to the wrong thing.
- Give each attendee 5 minutes to write HMW statements independently before sharing. Independent generation before group discussion reduces anchoring.
- Cluster and label outputs as a group. Do not evaluate in this section — generation and evaluation are separate activities.

---

**[Time] — Alignment and next steps** *[Duration] min*

**Purpose:** Close with a clear record of what was agreed, what was not, and what happens next. No ambiguity about ownership or timeline.

**Who leads:** [Facilitator — PM name]

**Facilitator notes:**
- Read the decision log back to the room before closing. Ask for explicit confirmation — not a nod.
- State the next step in one sentence: who does what by when. Do not leave this implicit.
- If the room did not reach full alignment on the problem statement: name this explicitly. *"We leave today without a final agreed statement. [Name] will circulate a revised candidate by [date] for async review."* Do not dress unresolved disagreement as partial progress.
- Close with the problem statement as it stands — confirmed, provisional, or still open — read aloud. The room should leave knowing exactly where things stand.

**Decision log template:**

| Decision | Owner | By when |
|----------|-------|---------|
| [e.g. Final problem statement confirmed as Candidate 2] | [PM name] | [Date] |
| [e.g. Candidate 1 to be revised and recirculated] | [PM name] | [Date] |
| [Open item] | [Name] | [Date] |

---

### Participant-facing agenda

A clean version of the agenda with no facilitator notes, decision frameworks, or bias annotations. Suitable for sharing with attendees before or during the session.

---

**Problem statement workshop**
[Date] · [Time] · [Location / link] · [Duration]

**Attendees:** [Name — Role, Name — Role, …]

**Purpose:** To review the evidence gathered during the discovery phase, align on how we are framing the problem we are solving, and agree on next steps.

**Agenda:**

| Time | Section | Who |
|------|---------|-----|
| [Time] | Scene-setting and context share | [Name] |
| [Time] | Problem statement review and reaction | [Facilitator name] |
| [Time] | Dot voting *(if applicable)* | All |
| [Time] | How Might We generation *(if applicable)* | All |
| [Time] | Alignment and next steps | [Facilitator name] |

**Pre-read:** [Link to problem statement candidates or final statement — to be shared 24 hours before the session]

**What we need from you:** Your honest reaction to the problem framing — including disagreement. The point of this session is to surface tension before it becomes expensive, not to confirm a decision that has already been made.

---

### AI-ready `.md` output

A structured markdown file formatted for use as input to `hypothesis-generator` and for workshop documentation. Contains:
- Workshop metadata (format, duration, attendees, date)
- Final or provisional problem statement as confirmed in the session
- Decision log
- Open items and owners
- A `carry-forward` section summarising the full discovery phase output and what remains open before hypothesis development

Request this output explicitly: *"Give me the AI-ready .md"* or *"Save it"*.

---

## Bias guards

**Seniority suppression**
If an executive or senior stakeholder is on the attendee list, the skill will include explicit facilitator notes for managing their presence — prompting operational voices after senior ones, and flagging if quick consensus should be treated with suspicion.

**Facilitated confirmation**
If the workshop context notes that a preferred statement already exists (from the PM or a senior stakeholder), the skill will include a facilitator note explicitly prompting the PM to present alternative candidates with equal weight — not to lead the room toward the preferred option.

**False consensus**
The skill will include at least one explicit prompt per agenda section to check whether apparent agreement is genuine. Quick alignment in mixed-seniority rooms is treated as a signal to probe, not a signal to move on.

**Unresolved disagreement dressed as progress**
The closing section includes an explicit facilitator note requiring the PM to name any unresolved disagreement directly — not to frame it as partial progress or a matter for offline follow-up without a named owner and deadline.

---

## Data threshold warning

If no `problem-statement-crafter` output is provided and the PM describes the problem statement from memory or in brief, the skill will display the following before proceeding:

> **Thin input warning**
> No `problem-statement-crafter` output has been provided. The agenda will be built from your description of the problem statement, which may not reflect the full evidence base. The workshop risks relitigating evidence that should already be settled. Consider running `problem-statement-crafter` first and returning to this skill with its output.

The agenda will still be generated. The warning will appear in the facilitator guide's pre-session checklist.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not generate problem statement candidates. That is `problem-statement-crafter`.
- It does not facilitate the workshop in real time. It prepares the PM to facilitate it.
- It does not make decisions on behalf of the room. It structures the conditions for the room to make decisions.
- It does not replace human judgement about attendee dynamics, organisational politics, or when to push and when to hold.

---

## Quality checklist

Before running the workshop, confirm:

- [ ] Problem statement candidates or final statement shared with attendees at least 24 hours in advance
- [ ] Note-taker confirmed and briefed
- [ ] Decision log template open and ready
- [ ] Facilitator has read the full facilitator guide — not just the agenda timing
- [ ] Format-specific logistics confirmed (room, link, shared tool)
- [ ] A plan exists for if the room does not reach alignment

---

## Carry-forward

The AI-ready `.md` from this skill, combined with the decision log from the workshop, feeds directly into:
- `hypothesis-generator` — (later in the PDLC) to form and pressure-test a problem hypothesis from the combined outputs of all discovery-phase skills

When entering `hypothesis-generator`, bring all available discovery-phase outputs together:
- `qual-synthesiser` AI-ready `.md` (if complete)
- `quant-interpreter` AI-ready `.md` (if complete)
- `interview-synthesiser` AI-ready `.md` (if complete)
- `problem-statement-crafter` AI-ready `.md` (if complete)
- `workshop-facilitator` AI-ready `.md` and decision log (this output)

The hypothesis generator is designed to read across all five. A completed workshop with a confirmed or near-confirmed problem statement is the strongest possible input to hypothesis development.
