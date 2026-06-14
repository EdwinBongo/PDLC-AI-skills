---
name: handoff-packager
stage: Design
activity: Handoff to engineering
version: 1.0
tone: Analyst — precise, complete, engineering-ready
outputs: Handoff document + pre-build confirmation checklist + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# handoff-packager

A skill for assembling the complete Design output set into a structured handoff document for engineering. Works through a checklist of expected artefacts — screen inventory, state definitions, accessibility annotations, responsive spec, component list, IA, compliance check, design sign-off — flags anything missing, and produces a handoff document with a per-screen engineering brief and a tracker-ready pre-build confirmation checklist.

---

## Purpose

Design handoffs fail at the edges. The screens are designed. The component mapping is done. The accessibility annotations are complete. But somewhere between Design and the first sprint, the responsive spec wasn't attached, the error state for one screen was never designed, the compliance check was flagged but the output wasn't shared, and engineering starts with a partial picture that expands mid-sprint as gaps are discovered.

This skill closes the handoff loop. It assembles every expected artefact into a single structured document, checks for gaps before engineering picks up any work, and produces a per-screen brief that captures what engineering needs to know that isn't captured in the artefacts themselves. The pre-build confirmation checklist gives the PM and engineering lead a shared, tracker-ready gate before build begins.

---

## When to use

Use this skill as the last step of Design — after all other Design skills have been run and their outputs are available. The handoff document is only as complete as the artefacts that feed it. Running it early produces a document full of gaps.

---

## Accepted inputs

The skill works through a checklist of expected Design outputs. Provide as many as are available. For each one that is missing, the skill will note the gap and ask how to handle it.

**From UX architecture:**
- `journey-mapper` AI-ready `.md`
- `ia-designer` AI-ready `.md` — includes sitemap, navigation model, labels list
- `screen-state-mapper` AI-ready `.md` — includes screen inventory, state definitions, component mapping
- `usability-test-synthesiser` AI-ready `.md` — includes findings and agreed changes
- `design-critique-facilitator` AI-ready `.md` — includes agreed actions

**From UI design:**
- `hifi-design-briefer` AI-ready `.md`
- `responsive-behaviour-specifier` AI-ready `.md`
- High-fidelity design file — Figma link, exported HTML, or screenshots confirming screens are complete
- `a11y-annotator` outputs — accessibility annotation set per screen

**From technical architecture:**
- `compliance-regulatory-checker` output — compliance risk report
- `design-sign-off-router` output — sign-off recommendation table

**From specification sign-off:**
- Confirmation of design spec approval — who approved, when
- Confirmation of technical spec approval — who approved, when

---

## How to use

### Step 1 — Provide inputs
Paste all available AI-ready `.md` outputs and describe any artefacts that exist but cannot be pasted (e.g. Figma file link, external document). The skill reads everything before responding.

### Step 2 — Artefact gap assessment

The skill works through the full artefact checklist and presents its findings:

> **Artefact status**
>
> | Artefact | Status | Gap action |
> |---------|--------|------------|
> | screen-state-mapper | ✓ Provided | — |
> | a11y-annotator | ✓ Provided | — |
> | responsive-behaviour-specifier | ⚠ Referenced but not provided | Confirm link or paste output |
> | usability-test-synthesiser | ✗ Not provided | Confirm: was usability testing run? If yes, provide output. If no, note reason. |
> | design-sign-off-router | ✗ Not provided | Required before handoff — run design-sign-off-router or confirm sign-off was obtained informally |
>
> For each gap: confirm how it will be handled before the handoff document is produced.

### Step 3 — Confirm handoff scope

> **What is being handed off?**
>
> - **Screens in scope:** [From screen-state-mapper — list]
> - **States in scope:** [Total state count]
> - **Out-of-scope screens affected:** [Screens outside initiative scope that are touched — from screen-state-mapper]
> - **Engineering team receiving handoff:** [Name / team — ask if not provided]
> - **Target sprint / start date:** [When engineering will pick up the work — ask if not provided]

### Step 4 — Confirm pre-build items

> **Are the following confirmed before handoff?**
>
> | Item | Status |
> |------|--------|
> | Design spec approved by [approver] | Confirmed / Not yet |
> | Technical spec approved by [approver] | Confirmed / Not yet |
> | All Critical usability findings resolved | Confirmed / [n] still open |
> | All open critique actions addressed | Confirmed / [n] still open |
> | All open fidelity decisions resolved | Confirmed / [n] still open |
> | Required sign-offs obtained (Legal, Privacy, etc.) | Confirmed / [n] outstanding |
>
> Items marked "Not yet" or with open items will be flagged in the handoff document and in the pre-build checklist. The handoff can still be produced — but engineering and the PM will see exactly what is not yet resolved.

### Step 5 — Review the handoff document

The skill produces the complete handoff document for review. You can:
- Add artefact links that weren't pasted
- Adjust the per-screen engineering notes
- Add a known risk or dependency the skill missed

### Step 6 — Request outputs

- *"Give me the handoff document"* — complete handoff in `.md`
- *"Give me the pre-build checklist"* — tracker-ready confirmation checklist
- *"Give me the AI-ready .md"* — structured output for carry-forward
- *"Give me everything"*

---

## Output format

---

### Handoff document

```markdown
# Design handoff — [Initiative name]
[Date] · Handed off by: [Designer / PM name] · To: [Engineering team / lead]
Sprint: [Target sprint / start date] · Screens: [n] · States: [n total]

---

## Handoff status

**Overall status: Ready / Ready with conditions / Not ready**

- **Ready** — all required artefacts are present, all pre-build items are confirmed, no Critical findings or open sign-offs outstanding
- **Ready with conditions** — artefacts are present but one or more pre-build items are unresolved; conditions are documented below and must be resolved before work on the affected screens begins
- **Not ready** — one or more required artefacts are missing or a blocking item is unresolved; engineering should not begin until the gap is closed

**Conditions (if applicable):**
[Any items that are unresolved — specific, with an owner and a date]

| Condition | Owner | By when | Blocks which screens |
|-----------|-------|---------|---------------------|
| [e.g. "Legal sign-off on error message copy for S04 outstanding"] | [Legal / PM] | [Date] | S04 |

---

## Artefact index

All Design artefacts for this initiative, with location and status.

| Artefact | Location | Status | Version / Date |
|---------|----------|--------|---------------|
| Screen inventory (screen-state-mapper) | [Link / pasted] | ✓ Complete | [Date] |
| IA and navigation model (ia-designer) | [Link] | ✓ Complete | [Date] |
| Journey map (journey-mapper) | [Link] | ✓ Complete | [Date] |
| High-fidelity designs | [Figma link] | ✓ Complete | [Date] |
| Accessibility annotations (a11y-annotator) | [Link] | ✓ Complete — [n] screens annotated | [Date] |
| Responsive spec (responsive-behaviour-specifier) | [Link] | ✓ Complete | [Date] |
| Usability test findings (usability-test-synthesiser) | [Link] | ✓ Complete — Round [n] | [Date] |
| Compliance risk report | [Link] | ✓ Complete | [Date] |
| Design sign-off record | [Link / email thread] | ✓ Obtained — [approver], [date] | [Date] |
| [Missing artefact] | — | ✗ Not produced — [reason] | — |

---

## Screens in scope

| Screen | States | Affected? | Notes |
|--------|--------|-----------|-------|
| S[nn] — [Screen name] | [n states] | ✓ In scope | |
| S[nn] — [Screen name] | [n states] | ✓ In scope | |
| [Affected screen] | [Change only] | ○ Affected — out of scope | [What changes and who coordinates] |

---

## Pre-build confirmation

Items that must be confirmed before engineering begins work. Status at handoff — update as items are resolved.

| # | Item | Status | Owner | Resolved by |
|---|------|--------|-------|-------------|
| 1 | Design spec approved | [✓ / ✗] | [Approver] | [Date / Outstanding] |
| 2 | Technical spec approved | [✓ / ✗] | [Approver] | [Date / Outstanding] |
| 3 | All Critical usability findings resolved | [✓ / n open] | [Designer] | [Date / Outstanding] |
| 4 | All open critique actions addressed | [✓ / n open] | [Designer] | [Date / Outstanding] |
| 5 | All open fidelity decisions resolved | [✓ / n open] | [PM / Designer] | [Date / Outstanding] |
| 6 | Legal sign-off obtained | [✓ / ✗ / N/A] | [Legal] | [Date / Outstanding] |
| 7 | Privacy sign-off obtained | [✓ / ✗ / N/A] | [Privacy] | [Date / Outstanding] |
| 8 | Architecture sign-off obtained | [✓ / ✗ / N/A] | [Architecture] | [Date / Outstanding] |
| 9 | Accessibility annotations complete | [✓ / n screens outstanding] | [Designer] | [Date / Outstanding] |
| 10 | Responsive spec complete | [✓ / ✗] | [Designer] | [Date / Outstanding] |
| 11 | All new components communicated to design system team | [✓ / n components outstanding] | [Designer] | [Date / Outstanding] |
| 12 | Component library updated or new components confirmed in backlog | [✓ / ✗] | [Design system / Engineering] | [Date / Outstanding] |

---

## Per-screen engineering brief

For each screen, what engineering needs to know that is not captured in the design artefacts or screen inventory.

---

### S[nn] — [Screen name]

**Design location:** [Figma frame link / section]
**Screen inventory reference:** [screen-state-mapper section]
**Accessibility annotations:** [a11y-annotator section or link]
**Responsive spec:** [responsive-behaviour-specifier section or link]

**States to implement:** [List — Default, Loading, Error, etc.]

**Engineering notes:**

| Note | Type | Detail |
|------|------|--------|
| [e.g. "Real-time validation on email field"] | Interaction | [e.g. "Validate on blur — not on keypress. Error state triggered immediately on blur if format is invalid. Do not wait for form submission."] |
| [e.g. "Account number display"] | Data | [e.g. "Pull from the account service API. If unavailable, show skeleton loader for up to 3 seconds, then show error state S[nn]-error. Do not show a blank field."] |
| [e.g. "Localised version"] | Content | [e.g. "This screen must support the secondary supported language. Localised copy is not yet finalised — UX writer to provide before this screen is built. Do not hardcode the primary-language copy."] |
| [e.g. "Loading state duration"] | Behaviour | [e.g. "Show loading state immediately on form submission. If the API response takes more than 10 seconds, transition to the timeout error state — do not continue showing the loader indefinitely."] |

**Known risks and dependencies:**

| Risk / Dependency | Type | Owner | Status |
|------------------|------|-------|--------|
| [e.g. "Account API endpoint not yet confirmed to support real-time lookup at this volume"] | Technical dependency | [Engineering lead / Architecture] | [Open — spike required before this screen is built] |
| [e.g. "Localised copy not yet available"] | Content dependency | [UX writer] | [In progress — expected by [date]] |

---

[Repeat for each screen]

---

## Open items log

All items across all screens that are not yet resolved at the time of handoff.

| # | Item | Screen(s) | Type | Owner | By when | Blocks build? |
|---|------|-----------|------|-------|---------|--------------|
| 1 | [Item] | [S[nn]] | [Design / Content / Technical / Sign-off] | [Owner] | [Date] | Yes / No |

---

## What is not in this handoff

[Any Design activity that was not completed, with a clear reason and the implication for build]

| Activity | Status | Reason | Implication |
|---------|--------|--------|-------------|
| [e.g. "Usability testing — Round 2"] | Not completed | [e.g. "Round 1 findings were resolved in design; Round 2 was descoped to meet timeline"] | [e.g. "Build proceeds without a second round of validation. PM has accepted this risk."] |
| [e.g. "High-fidelity design — S07 empty state"] | Not completed | [e.g. "Empty state was identified in screen-state-mapper but not yet designed"] | [e.g. "S07 empty state must be designed before the S07 story is picked up. Blocked until design is complete."] |
```

---

### Pre-build confirmation checklist (tracker-ready)

A structured checklist formatted for import into a work tracker as a story with sub-tasks — or for use as a gate document before the first sprint planning session.

```markdown
# Pre-build confirmation checklist — [Initiative name]

**Epic:** [Initiative name] — Design gate
**Status:** Open — complete before first sprint begins

---

## Design confirmation

- [ ] Design spec approved by [approver] on [date]
- [ ] All Critical usability findings resolved — confirmed by [designer] on [date]
- [ ] All open critique actions addressed — confirmed by [designer] on [date]
- [ ] All open fidelity decisions resolved — confirmed by [PM] on [date]
- [ ] High-fidelity designs reviewed by engineering lead — confirmed on [date]

## Accessibility

- [ ] Accessibility annotations complete for all [n] screens — confirmed by [designer] on [date]
- [ ] a11y-ac-writer acceptance criteria added to all stories — confirmed on [date]

## Responsive

- [ ] Responsive spec complete for all screens — confirmed on [date]
- [ ] Breakpoint-specific states added to screen inventory — confirmed on [date]

## Technical

- [ ] Technical spec approved by [approver] on [date]
- [ ] Architecture sign-off obtained — confirmed on [date]
- [ ] All technical spikes identified in screen-state-mapper are in the backlog — confirmed on [date]
- [ ] New components communicated to design system team — confirmed on [date]

## Sign-offs

- [ ] Legal sign-off obtained / confirmed N/A — [date]
- [ ] Privacy sign-off obtained / confirmed N/A — [date]
- [ ] InfoSec sign-off obtained / confirmed N/A — [date]
- [ ] Business / domain sign-off obtained / confirmed N/A — [date]

## Handoff

- [ ] Handoff document shared with engineering lead — [date]
- [ ] Per-screen briefs reviewed by engineering lead — [date]
- [ ] Open items log reviewed — all items have an owner and a date
- [ ] First sprint planning session confirmed — [date]
```

---

## Bias guards

**Premature handoff**
The handoff status field explicitly flags when the handoff is not ready. A document that lists gaps is not a complete handoff — it is an incomplete handoff with documented gaps. The skill will not produce a "Ready" status if Critical findings are unresolved or required sign-offs are outstanding.

**Artefact assumption**
The skill does not assume an artefact exists because a skill was run. It requires the output to be provided or confirmed. A skill that was run three weeks ago may have been superseded by design changes — the skill asks for the current version.

**Engineering note omission**
Per-screen engineering notes capture what the artefacts don't — data dependencies, API behaviour expectations, content timing, language requirements. The skill prompts for notes on every screen, not just the ones the team flags as complex. Simple-looking screens often have the most surprising engineering notes.

**Open items without owners**
An open item without an owner is an open item that will not be resolved. The skill requires every open item to have a named owner and a date before the handoff document is finalised.

---

## What this skill does not do

- It does not produce the artefacts. It assembles artefacts that have already been produced.
- It does not write acceptance criteria. That is `story-writer` and `a11y-ac-writer`.
- It does not replace engineering estimation. The handoff document gives engineering the information they need to estimate — it does not estimate for them.
- It does not sign off the design. It records that sign-off has been obtained.

---

## Quality checklist

Before sharing the handoff with engineering, confirm:

- [ ] Artefact index is complete — every expected artefact has a location or a documented reason for absence
- [ ] Handoff status is accurate — "Ready" is not assigned if items are outstanding
- [ ] Every screen has a per-screen engineering brief — no blank notes sections
- [ ] Every open item has a named owner and a date
- [ ] Pre-build checklist has been reviewed by the PM and engineering lead together — not sent async without a conversation
- [ ] First sprint planning date is confirmed — the handoff has a clear next step

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `story-writer` — screen inventory and per-screen engineering notes become inputs to backlog generation
- `a11y-ac-writer` — screen and state list informs accessibility acceptance criteria generation
- Sprint planning — the open items log and pre-build checklist become inputs to planning
