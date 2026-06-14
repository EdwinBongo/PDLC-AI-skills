---
name: validation-synthesiser
stage: Build
activity: Synthesise findings
version: 1.0
tone: Researcher — precise, evidence-grounded, constructive
outputs: Findings synthesis + concept refinement recommendations + executive PPTX (optional) + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# validation-synthesiser

A skill for synthesising findings from completed customer validation sessions into structured, actionable outputs. Produces a full findings document, concept refinement recommendations, and — optionally — a consulting-style executive presentation built on the pyramid principle. Works from session notes, debrief summaries, and observer frameworks produced by `customer-validator`.

---

## Purpose

Validation sessions produce raw material — notes, recordings, debrief summaries, observer observations. That raw material needs to become a finding before it can become a decision. The gap between "we heard some interesting things" and "here is what we learned and what it means for the concept" is where most validation work gets lost — either because synthesis never happens properly, or because it happens informally and produces conclusions that reflect what the team wanted to hear rather than what participants actually showed.

This skill structures the synthesis so that findings are grounded in evidence, themes are ranked by frequency and significance rather than memorability, and concept refinement recommendations are specific enough to act on. The executive presentation — if requested — applies the pyramid principle: starts with the governing thought, supports it with grouped arguments, and grounds each argument in evidence from the sessions. It is designed to get a decision, not just to share information.

---

## When to use

Use this skill when:
- Customer validation sessions have been completed
- Session notes, debrief summaries, or observer frameworks are available for at least two participants
- The team is ready to synthesise findings and identify what needs to change before Design begins

Use it after all sessions in a round are complete — not after each individual session. Synthesising session by session introduces recency bias and anchors interpretation to the most recent participant rather than the pattern across all of them.

---

## Accepted input formats

**1. Session notes and debrief summaries (required)**
Paste or upload notes from each session. Accepted formats:
- Debrief notes from the `customer-validator` guide (Section 6)
- Observer framework sheets
- Raw session notes — bullet points, stream-of-consciousness, partial sentences
- Transcripts or transcript excerpts

Label each set of notes with a participant ID (P1, P2, etc.) — not names. The skill will not synthesise unlabelled input.

**2. `customer-validator` AI-ready `.md` (recommended)**
If provided, the skill uses the task structure and observation framework from the session guide to organise findings by task and theme, and to distinguish between task-level findings (what happened during specific tasks) and concept-level findings (overall reactions to the concept).

**3. `screener-writer` AI-ready `.md` (optional)**
If provided, the participant profile is carried into the synthesis to help interpret findings in context — e.g. noting if a finding was consistent across all participant types or specific to a subgroup.

---

## How to use

### Step 1 — Provide your inputs
Paste or upload session notes labelled by participant ID. Include the `customer-validator` AI-ready `.md` if available. The skill reads everything before responding.

### Step 2 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Number of sessions:** [n]
> - **Participant IDs:** [P1, P2, … Pn]
> - **Concept tested:** [Inferred from notes or customer-validator output]
> - **Tasks covered:** [Task list from customer-validator, or inferred from notes]
> - **Note quality:** [High — detailed notes per participant / Medium — partial notes / Low — sparse, may limit synthesis confidence]
> - **Executive presentation requested:** [Yes / No — ask if not stated]

Correct what is wrong. Confirm what is right.

### Step 3 — Executive presentation choice

> **Would you like an executive PPTX presentation alongside the findings document?**
>
> The presentation is structured using the pyramid principle — governing thought first, grouped supporting arguments, evidence grounded in participant data. It is designed for a leadership or steering committee audience who need to make a decision, not read a research report.
>
> If yes: do you have a brand template file to upload? If you upload a `.pptx` template, the presentation will be produced using your template's colour scheme, fonts, and slide layout. If no template is provided, the presentation will be produced in a clean, professional style for you to convert to your brand.
>
> [Yes — I have a template / Yes — no template / No]

### Step 4 — Review the synthesis

The skill produces a full findings document for review before the executive presentation (if requested) is built. You can:
- Ask for a theme to be expanded with more supporting evidence
- Ask for a theme to be split or merged with another
- Add a finding the skill missed
- Ask for refinement recommendations to be more specific

### Step 5 — Request outputs

- *"Give me the full findings"* — complete synthesis document in `.md`
- *"Give me the executive presentation"* — pyramid-principle PPTX
- *"Give me the AI-ready .md"* — structured output for Design carry-forward
- *"Give me all of them"*

---

## Output format — findings synthesis

---

### Executive summary

[One paragraph. The governing thought — the single most important thing the sessions revealed, written as a complete, assertive statement. Not "we heard mixed feedback" — "The concept successfully addresses the core friction point but fails at the moment of highest anxiety for the user — the post-submission wait." This is the sentence that, if the reader remembers only one thing, should be it.]

---

### What we tested

**Concept:** [Plain-language description of what participants used]
**Participants:** [n participants — brief profile summary without identifying details]
**Tasks tested:** [Task list from session guide]
**Sessions completed:** [n of planned n — note if any were not completed and why]

---

### Findings by task

For each task from the session guide:

**Task [n]: [Task name]**

**Completion rate:** [n/total participants completed — n/total partially completed — n/total did not complete]

**What worked:**
- [Finding — specific, grounded. E.g. "All 6 participants located the primary CTA without hesitation — 4 tapped it within 5 seconds of the screen loading"]
- [Finding]

**What didn't work:**
- [Finding — specific, with evidence. E.g. "5 of 6 participants expected to be able to edit their entry after submitting — all attempted to navigate back, and 3 expressed frustration when they could not"]
- [Finding]

**Notable quotes:**
> "[Verbatim quote — attributed to participant ID only, e.g. P3]"
> "[Verbatim quote]"

**Observation:**
[1–2 sentences synthesising the task-level pattern — what this means for the concept, not just what happened]

---

### Cross-task themes

Themes that appeared across multiple tasks and multiple participants. Ranked by frequency (how many participants) and significance (how much it affected task completion or concept perception).

**Theme [n]: [Theme name]**

**Frequency:** [n/total participants — high / medium / low]
**Significance:** [High — affected task completion or overall concept perception / Medium — noticed and mentioned but did not block progress / Low — edge case or single participant]

**Evidence:**
- [Supporting observation from task data — task and participant ID]
- [Supporting observation]
- [Verbatim quote — participant ID]

**What this means:**
[Direct statement of the implication — not "further research is needed" but "the information hierarchy on the summary screen needs to be restructured — participants consistently missed the total cost because it appeared below the fold and was formatted the same as secondary information"]

---

### Concept-level reactions

Overall reactions to the concept after all tasks were complete — from Section 4 of the session guide.

**Overall sentiment:** [Positive / Mixed — lean positive / Mixed / Mixed — lean negative / Negative]

[Do not use a simple average or Net Promoter-style score. Describe the distribution — e.g. "3 participants responded positively and would use the concept as described; 2 responded positively but identified conditions on their use; 1 was sceptical about whether they would trust a fully self-service process for a high-stakes task."]

**What the concept gets right:**
- [Finding — grounded in participant language where possible]
- [Finding]

**What the concept gets wrong or misses:**
- [Finding]
- [Finding]

**Unmet needs surfaced:**
[Needs that participants expressed during sessions that the concept does not currently address — these are inputs to concept refinement]
- [Need — with supporting evidence]
- [Need]

---

### What this means for the concept

**Proceed as designed:** [Any element of the concept that tested strongly and should not be changed — be specific]

**Refine before Design:**

| Refinement | Evidence basis | Priority |
|-----------|---------------|----------|
| [Specific change — e.g. "Move the total cost to the top of the summary, formatted as a highlighted figure"] | [Which participants, which task, which observation] | High / Medium / Low |
| [Specific change] | | |

Priority:
- **High** — blocks task completion or significantly affects concept perception; must be addressed before Design
- **Medium** — affects experience quality but does not block completion; should be addressed in Design
- **Low** — minor improvement; can be addressed during Build or deferred

**Validate further before proceeding:**
[Any aspect of the concept where the sessions produced insufficient or ambiguous signal — what needs another round of research before it can be acted on]

---

### What the sessions didn't tell us

- [Gap 1 — e.g. "Sessions tested the initial sign-up flow only — we have no data on participant reactions to the ongoing status-update journey, which is the highest-frequency touchpoint after onboarding"]
- [Gap 2]
- [Gap 3]

---

### Session quality notes

[Any notes that affect confidence in the findings — e.g. "P4's session was cut short due to a technical issue and their data is treated as partial throughout", "The remote format in sessions P5 and P6 produced less rich observation data than the in-person sessions — non-verbal reactions were not observable"]

---

## Output format — executive PPTX

The presentation is structured using the pyramid principle: the governing thought is stated first, supported by grouped arguments, each grounded in evidence. It is designed to get a decision — not to present a neutral summary of findings.

---

**Slide structure:**

**Slide 1 — Title**
[Study name] · Customer validation findings · [Date] · Confidential

**Slide 2 — Governing thought (the "so what")**
[The single most important finding, stated as an assertive, complete sentence. This is the pyramid's apex — everything else supports it. E.g. "The concept is technically understood but emotionally unconvincing — participants follow the flow but don't trust it enough to use it for a high-stakes task without a human fallback."]

Supporting points (grouped under the governing thought — typically 3):
- [Supporting point 1]
- [Supporting point 2]
- [Supporting point 3]

**Slide 3 — What we tested**
Concept / participants / tasks / methodology — one slide, brief.

**Slide 4 — Supporting argument 1**
[Title = the argument, stated as a conclusion, not a topic. E.g. "Participants complete the flow easily — the structure and navigation present no significant barriers."]

Evidence:
- [Specific finding with participant data]
- [Specific finding]
- [Verbatim quote — P[n]]

**Slide 5 — Supporting argument 2**
[Title = the argument. E.g. "Trust breaks down at the submission confirmation — participants do not believe the request has been received without a follow-up message or confirmation email."]

Evidence:
- [Specific finding]
- [Verbatim quote]

**Slide 6 — Supporting argument 3**
[Title = the argument. E.g. "One high-priority refinement is needed before Design can begin — the status communication model requires redesign."]

Evidence:
- [Specific finding]
- [Refinement table — priority items only]

**Slide 7 — Recommendation**
[What the team recommends, stated directly. E.g. "Proceed to Design with one high-priority refinement: redesign the post-submission confirmation and status communication model. Two medium-priority refinements to address during Design are noted in the appendix."]

**Slide 8 — Next steps**

| Action | Owner | By when |
|--------|-------|---------|
| [High-priority refinement] | [Name] | [Date] |
| [Design kick-off] | [Name] | [Date] |
| [Any follow-up research if needed] | [Name] | [Date] |

**Appendix slides (as needed):**
- Full refinement table (all priorities)
- Participant profile summary
- Session quality notes
- Detailed task completion data

---

**If a brand template is provided:**
The presentation is produced using the template's master slides, colour palette, fonts, and layout. Slide titles, body text, and data are mapped to the closest matching template layout for each slide type.

**If no template is provided:**
The presentation is produced in a clean, minimal professional style — dark navy header slides, white content slides, consistent typography. Formatted for conversion to your brand template.

---

## Bias guards

**Recency bias**
The most recent sessions tend to be remembered most vividly and disproportionately influence informal synthesis. The skill synthesises across all sessions simultaneously, not in the order they were run, to counteract this.

**Memorable moments vs patterns**
A single dramatic participant quote is not a finding — it is a data point. The skill distinguishes between patterns (consistent across multiple participants) and notable exceptions (significant but not representative), and ranks themes by frequency before significance.

**Confirmation bias**
If the team already has a preferred direction, there is a tendency to weight findings that support it more heavily. The skill presents "what didn't work" with the same structural weight as "what worked" — the findings document does not lead with the positive.

**Solution-jumping in refinement recommendations**
Refinement recommendations should describe what needs to change, not how to change it. If a recommendation specifies a design solution rather than a design problem, the skill will reframe it. "Move the total cost to the top of the summary" is too specific at this stage — "participants consistently missed the total cost due to its position and formatting" is the finding; the design solution is Design's job.

**Sparse data treated as pattern**
If a theme is supported by only one or two participants, it is noted separately as a signal worth monitoring — not ranked alongside themes supported by four or five. Single-participant findings are not patterns.

---

## Data threshold warning

If notes are provided for fewer than three participants, the skill will display the following before proceeding:

> **Low participant volume**
> Notes have been provided for [n] participants. Themes identified from fewer than 3 participants should be treated as directional signals — not validated findings. Patterns across 2 participants may reflect individual preference rather than a consistent user experience issue. The synthesis will proceed and confidence levels will be noted throughout. Consider running additional sessions before carrying findings into Design if the themes are being used to make significant design decisions.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not run or observe sessions. That is `customer-validator`.
- It does not recruit participants. That is `screener-writer`.
- It does not make the concept refinement decisions. It identifies what needs to change and at what priority — the PM and design lead decide how to address it.
- It does not replace a research debrief or cross-functional synthesis workshop. For complex or high-stakes research, this skill produces structured inputs to that conversation — not a substitute for it.
- It does not validate the refined concept. If high-priority refinements are significant, a further round of validation may be needed before Design.

---

## Quality checklist

Before sharing findings with the team and stakeholders, confirm:

- [ ] Notes from all sessions are included — no session omitted because the findings were inconvenient
- [ ] Themes are ranked by frequency and significance — not by how memorable the associated quote was
- [ ] "What didn't work" is given equal structural weight to "what worked"
- [ ] Every refinement recommendation describes a problem, not a design solution
- [ ] High-priority refinements are specific enough to act on — not "improve the navigation"
- [ ] The executive presentation (if produced) leads with the governing thought, not the methodology
- [ ] Session quality notes are included — the reader knows which sessions have caveats
- [ ] The "what the sessions didn't tell us" section is complete — gaps are named

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- Design — findings, refinement recommendations, and priority ratings become inputs to the Design brief and kick-off
- `hypothesis-developer` — if the sessions produced significant negative findings about the hypothesis itself (not just the concept execution), the hypothesis may need to be revisited before Design begins
- `pov-test-analyser` — if a PoV test is running in parallel, validation synthesis findings provide qualitative context for interpreting quantitative results
