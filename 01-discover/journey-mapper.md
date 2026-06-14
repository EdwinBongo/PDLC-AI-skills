---
name: journey-mapper
stage: Discover
activity: Define user journeys and flows
version: 1.0
tone: Analyst — structured, evidence-grounded, solution-oriented
outputs: Journey map + gap analysis + handoff notes + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# journey-mapper

A skill for producing a structured, solution-oriented journey map at the start of the Design stage. Maps the future-state experience the team is designing toward — not the current-state problem. Takes validated upstream outputs as its primary input and produces a journey map with explicit confidence ratings, gap identification, and handoff notes ready to carry into IA design and wireframing.

---

## Purpose

Journey maps produced early in solution design do two things badly: they describe the current state when the team needs to design the future state, or they describe an idealised future state that nobody has validated. Either way, the map becomes decoration — referenced at kick-off and ignored when design decisions get hard.

This skill produces neither. It builds the future-state journey from the confirmed hypothesis, validated concept, and user evidence — making explicit what is known, what is assumed, and where the solution as currently conceived does not yet address the user's need. The result is a map the team can actually design from: grounded in evidence, honest about gaps, and structured to carry forward into information architecture and wireframing.

---

## When to use

Use this skill at the start of the Design stage, after:
- The concept has been validated through `customer-validator` and `validation-synthesiser`
- The user and their needs are confirmed through `user-profile-definer` and `user-needs-documenter`
- The PoV test has produced a go or conditional go verdict

Do not use this skill as a current-state mapping exercise. If the team needs to understand the current-state journey before designing the solution, use `empathy-mapper` in Discover. This skill maps where the team is going, not where customers are now.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `validation-synthesiser` — concept refinement recommendations, what held up, what didn't (primary input for what the solution must address)
- `user-profile-definer` — user context, goals, use cases (shapes journey start/end and emotional state)
- `user-needs-documenter` — confirmed needs and constraints (shapes what the solution does at each stage)
- `empathy-mapper` — current-state emotional journey (baseline for future-state improvement)
- `pov-test-analyser` — go verdict and conditions (shapes which parts of the journey are confirmed vs still open)

**2. Concept description**
Describe the solution concept, the user, and the key journey being mapped. The skill will ask structured clarifying questions before building the map.

**3. Existing journey artefacts**
If the team has an existing journey map, flow diagram, or service blueprint, describe or upload it. The skill will use it as a starting point and fill gaps from upstream evidence.

At minimum, the skill needs: a confirmed solution direction, a user, and a journey to map. If upstream outputs are not available, the skill will ask the team to fill in what it needs — and will flag confidence as lower where evidence is absent.

---

## How to use

### Step 1 — Provide your inputs
Paste upstream outputs or describe the solution and journey context. The skill reads everything before responding.

### Step 2 — Confirm journey scope

Before building anything, the skill asks two questions to define what is being mapped:

**Q1 — Journey boundaries:**
> What journey are we mapping, and where does it start and end?
>
> Describe the journey in plain language — e.g. "A customer who has just added items to their cart, from the moment they decide to check out to the moment they receive confirmation that their order has been placed."
>
> Be specific about:
> - **Start:** The trigger — what just happened that brings the user into this journey?
> - **End:** The resolution — what does "done" look like from the user's perspective?

**Q2 — Journey scope:**
> Does this journey include non-digital touchpoints — phone calls, in-person interactions, physical fulfilment, third-party handoffs — or are we mapping the digital product journey only?
>
> | Scope | What it means |
> |-------|--------------|
> | **Full end-to-end** | Map every touchpoint the user experiences, including non-digital. Flag which touchpoints are in scope for this initiative vs handled by other teams or channels. |
> | **Digital product only** | Map only the touchpoints the team is designing. Non-digital touchpoints are noted as entry/exit points but not detailed. |
>
> Either is valid — the choice affects what the team needs to design for vs what they need to coordinate with other teams on.

### Step 3 — Confirm inferred context

After scope is set, the skill confirms what it will work from:

> **Inferred context — please confirm or correct**
>
> - **User:** [From upstream or described]
> - **Journey:** [Name and boundaries as confirmed in Step 2]
> - **Scope:** [Full end-to-end / Digital product only]
> - **Solution concept:** [What the team is designing — carried from upstream]
> - **Confirmed needs:** [Key user needs the journey must address — from user-needs-documenter]
> - **Validated elements:** [What the validation round confirmed works — from validation-synthesiser]
> - **Open refinements:** [What validation flagged as needing change — from validation-synthesiser]
> - **Evidence basis:** [Strong / Moderate / Thin — overall confidence in the inputs]
>
> Correct what is wrong. Confirm what is right.

### Step 4 — Review and confirm upstream emotional state

Before building the map, the skill asks about emotional state data:

> **Emotional state evidence**
>
> The journey map includes an emotional state row — how the user feels at each stage of the journey. This is most useful when grounded in research evidence rather than assumption.
>
> Do you have upstream evidence for the user's emotional state? This could come from:
> - `empathy-mapper` outputs from Discover
> - `customer-validator` session notes or debrief summaries
> - `validation-synthesiser` findings
> - Survey verbatims or qualitative research data
>
> **If yes:** Paste or describe the evidence. The skill will extract emotional state data and flag confidence per stage.
>
> **If no:** The skill will include an emotional state row with blank fields marked "To be validated" — the team fills these in from their understanding, with a reminder that assumption-based emotional states should be validated before the Design stage is locked.

### Step 5 — Review the journey map draft

The skill produces a complete draft journey map for review. You can:
- Adjust the stage breakdown — split a stage into two, or merge stages that are too granular
- Correct emotional state entries
- Add touchpoints or actions the skill missed
- Flag in-scope items the skill marked as out of scope, or vice versa

### Step 6 — Request variant maps

After the primary journey map is confirmed, the skill offers:

> **Variant journeys**
>
> The primary journey above covers the core path. Would you like to map any of the following variants?
>
> | Variant | When to map it |
> |---------|---------------|
> | **Error path** | When the user encounters a problem — e.g. payment fails, document upload errors, system timeout. Critical for identifying recovery design requirements. |
> | **Alternative user type** | When a secondary user segment takes the same journey but with different context — e.g. a first-time customer vs a returning one. |
> | **Edge case journey** | A low-frequency but high-stakes path — e.g. a customer with an accessibility need, a customer requiring a different language, a customer acting outside standard hours. |
> | **Abbreviated journey** | A faster version of the same journey for a returning or familiar user — e.g. a customer who has done this before and knows the process. |
>
> Select any variants to map. Each produces a separate map using the same stage structure as the primary journey, with differences noted explicitly.

### Step 7 — Request outputs

- *"Give me the journey map"* — complete journey map in `.md`
- *"Give me the diagram-ready version"* — structured table format for importing into a diagramming tool or a team journey map template
- *"Give me the gap analysis"* — standalone gap and handoff document
- *"Give me the AI-ready .md"* — structured output for `ia-designer` and `screen-state-mapper`
- *"Give me all outputs"*

---

## Output format

---

### Journey map

```markdown
# Journey map — [Journey name]
[Date] · User: [User name/type] · Scope: [Full end-to-end / Digital product only]
Solution: [Concept name] · Evidence basis: [Strong / Moderate / Thin]

---

## Journey overview

**User:** [Who is taking this journey]
**Trigger:** [What brings them into the journey]
**End state:** [What "done" looks like from their perspective]
**Stages:** [n stages — listed]

---

## Journey stages

---

### Stage [n] — [Stage name]

**User goal at this stage:**
[What the user is trying to accomplish at this point in the journey — stated from their perspective, not the product's]

**Steps and actions:**

| Step | User action | Channel / touchpoint | In scope? |
|------|------------|---------------------|-----------|
| [n] | [What the user does] | [Where — e.g. mobile app / phone / email / in-person] | ✓ In scope / ○ Out of scope — [team/channel responsible] |

**What the solution does here:**
[How the product or service responds to the user at this stage — what it shows, does, or communicates. If the solution does not yet address this stage, state this explicitly.]

**Emotional state:**
[How the user feels at this stage — e.g. anxious / uncertain / relieved / frustrated]
Confidence: [High — from research / Medium — from session observation / Low — team assumption ⚠]

**Pain points and friction:**
- [Pain point 1 — from upstream evidence, with source noted]
- [Pain point 2]

**What the solution must do at this stage:**
[The specific design or content requirements implied by the user's goal, emotional state, and pain points. Written as requirements, not solutions — the IA and wireframing skills translate these into design decisions.]

---

[Repeat for each stage]

---

## Gap analysis

Stages or moments where the solution as currently conceived does not address the user's need, or where the design team has not yet made a decision.

| Stage | Gap | Type | Priority |
|-------|-----|------|----------|
| [Stage name] | [Description of the gap — what the user needs that the solution doesn't yet address] | Design gap / Content gap / Technical gap / Coordination gap | High / Medium / Low |

**Gap types:**
- **Design gap** — the team hasn't yet designed this moment; it needs to be addressed in wireframing
- **Content gap** — the solution needs content or copy at this point that hasn't been defined
- **Technical gap** — the solution requires a technical capability at this point that hasn't been confirmed
- **Coordination gap** — this touchpoint is handled by another team or channel; a handoff needs to be designed

---

## Handoff notes

Moments where the journey crosses a boundary — between channels, between teams, or between in-scope and out-of-scope touchpoints.

| Stage | Handoff type | From | To | Design requirement |
|-------|-------------|------|----|--------------------|
| [Stage name] | [Channel handoff / Team handoff / In-scope boundary] | [Where the user is coming from] | [Where they go next] | [What needs to be true at this handoff for the user to transition smoothly] |

---

## Open questions

Questions the design team needs to resolve before IA and wireframing can be completed.

| Question | Stage | Why it matters | Suggested owner |
|----------|-------|---------------|-----------------|
| [Question] | [Stage name] | [What design decision depends on the answer] | [PM / Design / Engineering / Legal] |

---

## What this journey does not cover

[Explicit list of what is out of scope — stages, user types, or touchpoints not included in this map and why]

- [Out-of-scope item 1 — and which team or skill covers it]
- [Out-of-scope item 2]
```

---

### Diagram-ready version

A clean table version of the journey map, structured for pasting into a diagramming tool or a team journey map template. Each stage is a column; each row is a journey map row (user goal, steps, touchpoints, emotional state, pain points, solution requirements). Formatted for direct copy-paste — no markdown, no headers that would break table formatting.

```
Stage | [Stage 1 name] | [Stage 2 name] | [Stage 3 name] | ...
User goal | [Goal] | [Goal] | [Goal] | ...
Steps | [Steps] | [Steps] | [Steps] | ...
Touchpoints | [Touchpoints] | [Touchpoints] | [Touchpoints] | ...
Emotional state | [State + confidence] | [State + confidence] | [State + confidence] | ...
Pain points | [Pain points] | [Pain points] | [Pain points] | ...
Solution does | [What the solution does] | [What the solution does] | [What the solution does] | ...
Gaps | [Gaps] | [Gaps] | [Gaps] | ...
```

---

### AI-ready `.md` output

A structured markdown file for input into `ia-designer` and `screen-state-mapper`. Contains:
- Journey stages with user goals and solution requirements
- In-scope touchpoints and channels
- Gap analysis with priorities
- Handoff moments and design requirements
- Open questions with suggested owners

Request this output with: *"Give me the AI-ready .md"*

---

## Confidence rating system

Every emotionally-grounded and need-grounded element in the journey map is rated by evidence confidence:

- **High** — directly evidenced in upstream research outputs (`empathy-mapper`, `customer-validator`, `validation-synthesiser`)
- **Medium** — inferred from adjacent evidence or session observation — plausible but not directly stated by participants
- **Low ⚠** — team assumption without research basis — should be treated as a hypothesis until validated

Low-confidence items are marked with ⚠ throughout the map. If more than a third of emotional state entries are Low confidence, the skill will note this:

> **Low emotional state confidence**
> The majority of emotional state entries in this journey map are based on team assumptions rather than research evidence. Emotional state shapes design decisions — particularly around tone, reassurance, and information hierarchy. Consider running a validation round specifically targeting emotional state before locking the IA.

---

## Bias guards

**Solution-first mapping**
The most common journey mapping failure is describing what the product does rather than what the user experiences. Every step in the journey map is written from the user's perspective — what they do, feel, and need — not from the product's perspective. The skill will reframe any step that describes a product action without grounding it in the user's experience.

**Happy path only**
A journey map that only shows the happy path produces an IA and wireframe set that only handles the happy path. The gap analysis explicitly surfaces moments the solution doesn't yet address, and variant maps are offered for error paths and edge cases. Teams that skip variants discover them during usability testing.

**Assumption laundering**
Low-confidence emotional states and pain points should not be treated as confirmed findings. The confidence rating system and ⚠ markers make assumptions visible throughout. The skill will flag if Low-confidence items are being carried into design decisions as if they were confirmed evidence.

**Scope creep**
If the journey map begins covering touchpoints or stages that are clearly outside the team's remit, the skill will flag this and ask whether the scope decision was intentional. Out-of-scope items are noted in the map — they are not silently removed.

**Granularity mismatch**
Journey maps that are too granular (one step per screen) produce maps that are really wireframe flows. Maps that are too high-level (three stages for a 20-screen journey) don't support IA design. The skill targets the right level of granularity — meaningful moments in the user's experience, not product interactions. It will flag if the step breakdown appears to be at screen level and suggest reframing.

---

## Data threshold warning

If the inputs do not include any upstream research evidence — no `empathy-mapper`, no `customer-validator` notes, no `validation-synthesiser` output — and the team is working from description only, the skill will display:

> **No research evidence provided**
> This journey map is being built from team description only, with no upstream research evidence. Journey maps built without evidence describe what the team believes the user experiences — which may or may not reflect what users actually do and feel. All emotional state entries will be marked Low confidence ⚠. Before locking the IA based on this map, validate the emotional state and pain point entries through at least one round of user contact.

The map will still be produced. The warning will appear in the gap analysis and in the AI-ready `.md`.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not map the current-state journey. That is `empathy-mapper` in Discover.
- It does not produce wireframes or screen designs. That is `screen-state-mapper`.
- It does not produce the information architecture. That is `ia-designer`.
- It does not replace a facilitated journey mapping workshop. For journeys involving multiple teams, channel owners, or service design complexity, a cross-functional workshop should precede or follow this skill.
- It does not validate the journey with customers. Customer validation of the future-state journey happens through `customer-validator` — this skill produces the map the team designs from, not the thing that gets validated.

---

## Quality checklist

Before carrying the journey map into IA design, confirm:

- [ ] Every stage is written from the user's perspective — not the product's
- [ ] The journey start and end are specific — not "user opens app" and "user is done"
- [ ] Emotional state entries are either evidenced (High/Medium confidence) or marked ⚠ and flagged for validation
- [ ] Every in-scope touchpoint has a clear "what the solution does here" entry — no stages left blank
- [ ] The gap analysis is complete — gaps are named, not left as blank rows
- [ ] Handoff moments are identified — every boundary crossing has a design requirement
- [ ] Out-of-scope items are listed and ownership noted — the team knows who is responsible for them
- [ ] Open questions have suggested owners — not left as a list for someone else to resolve

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `ia-designer` — journey stages, in-scope touchpoints, and solution requirements become the foundation of the information architecture
- `screen-state-mapper` — the gap analysis and "what the solution must do at this stage" entries become the input for screen and state definition
- `a11y-annotator` — handoff notes and in-scope touchpoints inform which screens need accessibility annotation priority
- Design critique preparation — the journey map is a primary reference for `design-critique-facilitator`
