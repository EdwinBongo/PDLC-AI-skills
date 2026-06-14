---
name: usability-test-synthesiser
stage: Build
activity: Conduct usability testing
version: 1.0
tone: Researcher — precise, evidence-grounded, design-actionable
outputs: Findings synthesis + design refinement recommendations + executive PPTX (optional) + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# usability-test-synthesiser

A skill for synthesising usability testing findings on in-development designs into structured, screen-level findings with severity ratings, design refinement recommendations, and iteration tracking across test rounds. Distinct from `validation-synthesiser` — this skill answers not whether to build, but whether the design is ready to build. Optionally produces an executive-style PPTX.

---

## Purpose

Usability testing findings are routinely collected and poorly synthesised. A spreadsheet of observations grows session by session. Themes are identified informally — by whoever is most vocal in the debrief — and findings get described at the wrong level: too vague to act on ("navigation was confusing") or too granular to prioritise ("the back button on screen 3 was in the wrong place").

This skill structures the synthesis so that findings are tied to specific screens and states, ranked by frequency and severity, and translated into design refinement recommendations specific enough for a designer to act on without a follow-up conversation. It also tracks whether issues from a previous round have been resolved, partially resolved, or persist — so teams running multiple test rounds have a continuous record rather than a series of disconnected reports.

---

## When to use

Use this skill when:
- Usability testing has been completed on an in-development design — wireframes, prototypes, or a staging build
- Session notes, observation logs, or recording summaries are available for at least two participants
- The design team is preparing for a design critique or a build handoff decision

Do not use this skill to assess whether a concept should proceed. That is `validation-synthesiser` during validation. This skill assesses whether a design that has already been committed to is executing correctly.

Do not use this skill before all sessions in a round are complete. Synthesising mid-round introduces recency bias and produces findings shaped by the most recent session rather than the pattern across all of them.

---

## Accepted input formats

**1. Session notes and observation logs (required)**
Paste or upload notes from each session, labelled by participant ID (P1, P2, etc.). Accepted formats:
- Structured observation notes from `customer-validator` session guide (Section 6 debrief format)
- Unstructured session notes — bullet points, stream-of-consciousness, partial sentences
- Recording summaries — written after reviewing session recordings
- Observer framework sheets from `customer-validator`

**2. `screen-state-mapper` AI-ready `.md` (optional but recommended)**
If provided, findings are linked to specific screen and state IDs (e.g. S03 — loading state). If not provided, findings reference screens by plain-language name. Providing the screen inventory makes the findings significantly more actionable for the design team and for `story-writer`.

**3. Previous round findings (optional — for iteration tracking)**
If this is not the first round of usability testing, provide the findings from the previous round. Accepted formats:
- AI-ready `.md` from a previous `usability-test-synthesiser` run
- Any findings document from a previous round — paste or upload

If provided, the skill tracks each finding against the previous round: resolved, partially resolved, or persists.

**4. `customer-validator` AI-ready `.md` (optional)**
If provided, the task structure and observation framework from the session guide are used to organise findings by task — making it easier to identify which tasks are producing the most friction and whether the issue is specific to a screen or a broader flow problem.

---

## How to use

### Step 1 — Provide your inputs
Paste or upload session notes labelled by participant ID. Include any optional inputs. The skill reads everything before responding.

### Step 2 — Confirm round context

> **Round context — please confirm**
>
> - **Round number:** [e.g. Round 1 / Round 2 / Round 3]
> - **Number of sessions:** [n]
> - **Participant IDs:** [P1, P2, … Pn]
> - **Design tested:** [What was tested — wireframes / prototype / staging build]
> - **Tasks covered:** [From customer-validator if available, or inferred from notes]
> - **Screen inventory available:** [Yes — screen-state-mapper output provided / No]
> - **Previous round findings available:** [Yes / No]
> - **Note quality:** [High — detailed per screen / Medium — partial / Low — sparse]
> - **Executive PPTX requested:** [Yes / No — ask if not stated]

### Step 3 — Executive PPTX choice

> **Would you like an executive PPTX alongside the findings document?**
>
> The presentation is structured using the pyramid principle for a leadership audience — governing thought first, grouped supporting arguments, evidence from sessions. It is designed to communicate the overall design quality verdict and the critical issues that must be resolved before build — not to walk through every finding.
>
> If yes: do you have a brand template file to upload? If you upload a `.pptx` template, the presentation will be produced using your template's colour scheme, fonts, and slide layout. If no template is provided, the presentation will be produced in a clean professional style for you to convert to your brand.

### Step 4 — Review candidate themes

After reading the inputs, the skill presents candidate themes for confirmation before synthesis begins:

> **Candidate themes — please confirm, adjust, or merge**
>
> The following themes have been identified from the session notes. Review before synthesis begins — themes that are too granular should be merged; themes that are too broad should be split.
>
> | # | Candidate theme | Screen(s) affected | Participants | Theme type |
> |---|----------------|-------------------|-------------|------------|
> | T1 | [Theme description] | [Screen name / ID] | [n/total] | Usability friction / Comprehension failure / Navigation confusion / Content problem / Accessibility barrier |
> | T2 | … | | | |
>
> Confirm, merge, split, or add themes before the synthesis runs. The quality of the synthesis depends on the quality of the themes.

### Step 5 — Review the findings

The skill produces the full findings document for review before the executive PPTX (if requested) is built. You can:
- Ask for a finding to be supported with more specific evidence
- Adjust a severity rating with a reason
- Add a finding the skill missed
- Ask for a refinement recommendation to be more specific

### Step 6 — Request outputs

- *"Give me the findings document"* — complete synthesis in `.md`
- *"Give me the executive presentation"* — executive-style PPTX
- *"Give me the AI-ready .md"* — structured output for carry-forward
- *"Give me everything"*

---

## Output format — findings synthesis

---

### Executive summary

[The governing thought — the single most important thing the usability testing revealed about the design, stated as an assertive, complete sentence. Not "there were some usability issues" — "The core task flow is navigable but three critical issues on the submission and confirmation screens will block a material proportion of users if not resolved before build." This is the sentence that, if the design team reads only one thing, should be it.]

---

### Round summary

**Design tested:** [What was tested]
**Sessions completed:** [n]
**Participants:** [Brief profile — no identifying details]
**Tasks tested:** [Task list]
**Round:** [Round n of n planned]

**Overall design quality: [Strong / Adequate / Needs work / Not ready for build]**

[A short paragraph expanding on the rating — what the design gets right, what the critical issues are, and the implication for build readiness. Plain language. No per-finding detail — that is in the findings below.]

---

### Previous round comparison (if applicable)

A summary of how this round's findings compare to the previous round.

| Issue from Round [n-1] | Status | Notes |
|------------------------|--------|-------|
| [Issue from previous round] | ✓ Resolved / ⚠ Partially resolved / ✗ Persists | [What changed, or why it persists] |

**New issues introduced:**
[Any issues that did not exist in the previous round — introduced by changes made between rounds. If none: state explicitly.]

---

### Findings

Findings are ordered: Critical first, then Significant, then Minor. Within each severity level, ordered by frequency (most participants affected first).

---

#### Finding [n] — [Finding name]

**Severity: Critical / Significant / Minor**

Severity definitions:
- **Critical** — blocks task completion or creates a significant risk of user error with material consequences. Must be resolved before build begins.
- **Significant** — creates friction, confusion, or extra effort that meaningfully degrades the experience. Should be resolved before build; can be deferred with a documented reason.
- **Minor** — polish-level issue. Does not block completion or cause confusion but reduces quality. Can be addressed during build or deferred to a future iteration.

Severity is a design quality rating — it does not map directly to sprint priority. The PM sets delivery priority independently.

**Frequency:** [n/total participants]

**Screen(s) affected:**
- [Screen name / ID from screen-state-mapper if available — e.g. "S03 — form submission screen, error state"]

**What happened:**
[Specific, observable description of what participants did or failed to do. Not "participants found the navigation confusing" — "5 of 6 participants navigated to the account summary screen instead of the orders section when asked to start a new order. All 5 returned to the home screen and attempted a different path before finding the correct entry point. None found it within 2 minutes without prompting."]

**Supporting evidence:**
- [Participant ID]: [Specific observation or verbatim quote]
- [Participant ID]: [Specific observation or verbatim quote]
- [Participant ID]: [Specific observation or verbatim quote]

**Root cause:**
[What in the design is causing this — e.g. "The 'Start an order' CTA is labelled 'Create a request' — language that does not match how participants think about the task. Three participants said verbatim they were looking for 'order' or 'orders'."]

**Design refinement recommendation:**
[Specific, actionable recommendation — not "improve the navigation" but "Relabel the primary CTA from 'Create a request' to 'Start an order' and move it above the fold on the home screen. Consider adding a secondary entry point from the account summary screen for users who navigate there first."]

**Screen-state mapper reference:** [S[nn] — [screen name] — [state] / Not applicable if screen inventory not provided]

**Previous round status:** [New finding / Persists from Round [n-1] / Partially resolved — [what changed]]

---

[Repeat for each finding]

---

### Findings by screen

A cross-reference of findings organised by screen — for the design team to work from during refinement.

| Screen | Finding(s) | Severity | Status |
|--------|-----------|----------|--------|
| [Screen name / ID] | [Finding n, Finding n] | [Highest severity for this screen] | New / Persists / Partially resolved |

---

### What tested well

Design elements that worked consistently across participants — stated specifically, not generically.

- [Element or pattern that worked — with evidence. E.g. "The progress indicator on the multi-step form was understood correctly by all 6 participants — 4 referred to it unprompted when describing where they were in the process."]
- [Element or pattern]

Do not omit this section. A synthesis that only surfaces problems gives the design team an incomplete picture and can create unnecessary doubt about elements that are working correctly.

---

### What the sessions didn't tell us

- [Gap 1 — e.g. "The error recovery flow on S05 was not reached by any participant in this round — the happy path was completed by all. Error state usability is untested."]
- [Gap 2]

---

### Session quality notes

[Any notes that affect confidence in the findings — e.g. "P3's session was conducted on desktop; all other sessions were mobile. P3's findings are noted separately where device-specific." / "Low traffic to the staging environment in P5 and P6's sessions produced slower load times than expected in production — loading state observations may not reflect the production experience."]

---

## Output format — executive PPTX

Structured using the pyramid principle for a leadership audience. Leads with the governing thought — not the methodology.

**Slide 1 — Title**
Usability testing findings · [Design name] · Round [n] · [Date] · Confidential

**Slide 2 — Governing thought**
[The governing thought from the executive summary — stated as a single, assertive sentence. Sub-bullets: the three supporting arguments that back it up.]

**Slide 3 — What we tested**
Design / participants / tasks / round — one slide, brief.

**Slide 4 — Supporting argument 1: Overall design quality**
[Title = the argument. E.g. "The core task flow is navigable — most participants completed primary tasks without significant difficulty."]
Evidence: specific findings with participant data.

**Slide 5 — Supporting argument 2: Critical issues**
[Title = the argument. E.g. "Three critical issues on the submission and confirmation screens must be resolved before build."]
Evidence: critical findings table — finding name, screen, frequency, one-line recommendation.

**Slide 6 — Supporting argument 3: Round comparison (if applicable)**
[Title = the argument. E.g. "Round 2 has resolved four of six issues from Round 1 — two persist and require escalation."]
Evidence: previous round comparison table.

**Slide 7 — Recommendation**
[What the team recommends — stated directly. E.g. "Resolve the three critical findings before build begins. The design team will implement changes by [date] and confirm with a targeted retest of the affected screens."]

**Slide 8 — Next steps**

| Action | Owner | By when |
|--------|-------|---------|
| [Critical finding resolution] | [Designer name / role] | [Date] |
| [Design sign-off] | [PM / Head of Design] | [Date] |
| [Build start] | [Engineering lead] | [Date] |

**Appendix:**
- Full findings table (all severities)
- Findings by screen cross-reference
- Participant profile summary
- Session quality notes
- Previous round full comparison (if applicable)

---

**If a brand template is provided:**
The presentation is produced using the template's master slides, colour palette, fonts, and layout.

**If no template is provided:**
The presentation is produced in a clean, minimal professional style — formatted for conversion to your brand template.

---

## Iteration tracking

When previous round findings are provided, the skill produces a complete iteration log alongside the synthesis.

```markdown
## Iteration log — Round [n] vs Round [n-1]

| Finding | Round [n-1] severity | Round [n] status | Round [n] severity | Notes |
|---------|---------------------|-----------------|-------------------|-------|
| [Finding name] | Critical / Significant / Minor | ✓ Resolved / ⚠ Partially resolved / ✗ Persists | — / Significant / Minor | [What changed between rounds] |
```

**Iteration velocity:**
- Resolved: [n] of [total from previous round]
- Partially resolved: [n]
- Persists: [n]
- New issues introduced: [n]

A finding is marked **Resolved** when no participant in the current round encountered the same issue. **Partially resolved** when the issue was encountered less frequently or with lower severity than the previous round. **Persists** when the frequency and severity are unchanged.

New issues introduced between rounds are flagged prominently — changes that fix one problem sometimes create another.

---

## Bias guards

**Memorable moments over patterns**
A dramatic participant moment is not a finding — it is a data point. The skill ranks findings by frequency before severity. A Critical issue encountered by one participant is noted; a Significant issue encountered by five participants takes priority. Single-participant findings are flagged separately.

**Confirmation bias in root cause**
If the root cause attributed to a finding aligns with a design decision the team has already questioned internally, the skill will note this and ask whether the root cause diagnosis is evidence-based or assumption-based. A root cause that was assumed before the sessions ran is not a synthesis finding.

**Severity inflation**
Not every usability issue is Critical. The skill applies the severity definitions strictly — a finding is Critical only if it blocks task completion or creates risk of material user error. Friction and confusion that participants work through are Significant. The skill will flag if more than a third of findings are rated Critical, as this is likely to indicate severity inflation rather than a genuinely broken design.

**Recency bias**
The most recent sessions tend to be most vivid. The skill synthesises across all sessions simultaneously, weighted by frequency rather than recency.

**Treating "what tested well" as optional**
Teams under pressure to fix things skip documenting what works. The skill requires the "what tested well" section to be populated before the synthesis is finalised. A complete picture includes both.

**Design-level vs system-level issues**
Some usability issues are not design problems — they are content problems, data problems, or system behaviour problems. The skill distinguishes between these and directs the refinement recommendation to the correct owner: designer, UX writer, PM, or engineering.

---

## Data threshold warning

If notes are provided for fewer than two participants, the skill will display:

> **Single-participant synthesis**
> Notes have been provided for [n] participant(s). Findings synthesised from a single session should be treated as directional observations — not validated usability findings. A single participant's experience may reflect individual preference rather than a systematic design problem. Run additional sessions before treating findings as the basis for design changes, or treat this synthesis as input to a wider review rather than as a standalone findings document.

The synthesis will proceed. Confidence levels will be noted throughout.

---

## What this skill does not do

- It does not run or observe sessions. That is `customer-validator`.
- It does not assess whether a concept should be built. That is `validation-synthesiser` during validation.
- It does not set delivery priority. Severity is a design quality rating — the PM decides what gets fixed in which sprint.
- It does not make the build-readiness decision. It produces the evidence the design lead and PM use to make that decision.
- It does not replace a design critique. The findings are inputs to the critique — `design-critique-facilitator` structures the critique conversation.
- It does not write the revised copy. Content problems are flagged and directed to `plain-language-reviewer`.

---

## Quality checklist

Before sharing findings with the design team and stakeholders, confirm:

- [ ] Notes from all sessions are included — no session omitted
- [ ] Findings are ordered Critical → Significant → Minor, then by frequency within each level
- [ ] Every Critical finding has a specific, actionable refinement recommendation — not "improve this screen"
- [ ] "What tested well" is populated — not left blank
- [ ] "What the sessions didn't tell us" is complete — known gaps are named
- [ ] Root causes are evidence-based — not assumptions dressed as findings
- [ ] Session quality notes are included — the reader knows which sessions have caveats
- [ ] If iteration tracking is included: resolved/persists/partially resolved status is confirmed for every previous finding
- [ ] Severity ratings have been reviewed honestly — Critical is not the default

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

If you use a collaborative whiteboard (Figma, FigJam, or similar), I can also organise the findings by screen as a structured board — a finding card per screen with severity and recommendation — suitable for a design refinement session or for annotating wireframes directly.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `design-critique-facilitator` — findings and severity ratings are primary inputs to the critique preparation
- `story-writer` — Critical and Significant findings that require design changes before build become stories or story refinements in the backlog
- `plain-language-reviewer` — content problems identified in findings are flagged for copy review
- Next round of `usability-test-synthesiser` — the AI-ready `.md` becomes the previous round input for iteration tracking
