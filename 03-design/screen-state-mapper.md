---
name: screen-state-mapper
stage: Design
activity: Wireframe key screens and states
version: 1.0
tone: Analyst — precise, structured, engineering-ready
outputs: Screen inventory + state definitions + interaction spec + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# screen-state-mapper

A skill for defining every screen and state the team needs to design before wireframing begins. Works from the IA and journey map to produce a complete screen inventory, state definitions, and a lightweight interaction spec — with optional draft story mapping for carry-forward into `story-writer`. Flags screens outside the initiative scope that will be affected by the work.

---

## Purpose

Wireframing without a screen inventory produces incomplete designs. Designers work from their own mental model of what screens exist, miss states that only emerge in edge cases, and hand off to engineering without a shared understanding of scope. Engineering discover missing states during build. The backlog expands mid-sprint.

This skill makes the screen scope explicit before a single wireframe is produced. It maps every screen the IA implies, defines every state each screen can be in, specifies the interactions that move between them, and produces an inventory that engineering can read as a scope document and designers can read as a wireframe brief. Nothing is left to inference.

---

## When to use

Use this skill after `ia-designer` has produced a confirmed IA, and before wireframing begins. The screen inventory is the wireframing brief — producing it after wireframing has started means retrofitting completeness onto work that was scoped informally.

Can also be used independently if an IA document is available in any format.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `ia-designer` — IA sections, navigation model, content inventory (primary input — drives screen identification)
- `journey-mapper` — journey stages and "what the solution does at this stage" (ensures journey moments map to screens)
- `user-needs-documenter` — confirmed needs and constraints (ensures every need is represented in at least one screen)
- `validation-synthesiser` — concept refinement recommendations (ensures validated changes are reflected in the screen inventory)

**2. IA document or sitemap**
If `ia-designer` was not used, provide the IA in any format — a sitemap image, a diagramming-tool export, a page hierarchy, or a plain description of the product structure. The skill will extract what it needs and confirm before proceeding.

**3. Design system or component library (optional but recommended)**
If a component library exists, provide it. Accepted formats:
- A design tool library link or description
- Component documentation — list of available components with names and descriptions
- Design system documentation — pasted or uploaded

If provided, the skill will map each screen element to the closest available component, flagging elements that require a new component or a modification of an existing one.

---

## How to use

### Step 1 — Provide your inputs
Paste upstream outputs or provide the IA. The skill reads everything before responding.

### Step 2 — Confirm component library availability

> **Do you have a design system or component library to map against?**
>
> If yes: provide the component list or documentation now. The skill will use it when defining screen elements in Phase 2.
>
> If no: the skill will describe screen elements by type (e.g. "text input field", "primary CTA button", "status badge") without mapping to specific components. The design team will need to resolve component mapping separately.

### Step 3 — Confirm draft story mapping preference

> **Would you like a draft story map included in the output?**
>
> The draft story map pre-maps screens to epics and stories — giving `story-writer` a head start and giving the PM a scope view before the backlog is written.
>
> | Option | What it produces |
> |--------|-----------------|
> | **Yes** | Each screen is mapped to a proposed epic and story. States with distinct acceptance criteria scenarios are flagged. A scope summary shows the estimated number of epics and stories. |
> | **No** | The screen inventory carries forward cleanly to `story-writer` without a draft story structure. |

### Step 4 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Solution:** [What is being designed]
> - **IA sections in scope:** [Top-level sections from ia-designer]
> - **Journey stages covered:** [From journey-mapper]
> - **Component library:** [Available / Not available]
> - **Draft story mapping:** [Yes / No]
> - **Estimated screen count:** [Inferred from IA — to be confirmed after Phase 1]

### Step 5 — Review the screen inventory

The skill produces the complete screen inventory for review before Phases 2 and 3. You can:
- Add screens the skill missed
- Remove screens that are out of scope
- Split a screen the skill combined, or combine screens the skill split
- Adjust the proposed epic groupings (if draft story mapping is selected)

### Step 6 — Request outputs

- *"Give me the screen inventory"* — complete list of screens and states
- *"Give me the interaction spec"* — navigation and interaction flows per screen
- *"Give me the draft story map"* — epic and story pre-mapping (if selected)
- *"Give me the AI-ready .md"* — structured output for `story-writer` and wireframing
- *"Give me everything"*

---

## Pipeline phases and output format

---

### Phase 1 — Screen identification

Works through every section in the IA and maps it to the screens it requires. The output is a flat list of all screens with their IA section, journey stage, and estimated state count.

```markdown
## Screen inventory

**Total screens: [n]**
**Total states: [n]** (including all variants per screen)
**Affected screens outside initiative scope: [n]** (see Affected screens section)

---

| # | Screen name | IA section | Journey stage | States | In scope? |
|---|------------|------------|---------------|--------|-----------|
| S01 | [Screen name — plain language, user-facing] | [IA section] | [Journey stage] | [n] | ✓ In scope |
| S02 | [Screen name] | [IA section] | [Journey stage] | [n] | ✓ In scope |
| S03 | [Screen name] | [IA section] | [Journey stage] | [n] | ○ Affected — out of scope |
```

**Affected screens outside initiative scope:**

| Screen | Why affected | Change required | Owner |
|--------|-------------|----------------|-------|
| [Screen name — e.g. "Shared navigation header"] | [Why this initiative touches it — e.g. "New section added to primary navigation"] | [What needs to change — e.g. "Add 'My orders' link to primary nav"] | [Team / squad responsible] |

These screens are noted here so engineering knows they are touched. They are not designed as part of this initiative — but the changes must be coordinated before build.
```

---

### Phase 2 — State definition per screen

For each screen, every state that needs to be designed.

```markdown
## Screen definitions

---

### S[nn] — [Screen name]

**Purpose:** [What the user can do on this screen — one sentence from the user's perspective]
**IA section:** [Which IA section this screen belongs to]
**Journey stage:** [Which journey stage this screen addresses]
**Entry points:** [How the user arrives at this screen — e.g. "From the account dashboard via 'Start checkout' CTA" / "Direct link from confirmation email"]

---

#### States

**State 1 — Default**

*Trigger:* [What causes this state — e.g. "User arrives at this screen for the first time with no prior data"]

**Screen elements:**

| Element | Type | Component | Required? | Content / behaviour |
|---------|------|-----------|-----------|---------------------|
| [Element name] | [Heading / Body text / Form field / CTA / Status indicator / Image / Data display / Error message / Navigation] | [Component name from library / "New component required" / "No library — describe type"] | Required / Optional / Conditional | [What it shows or does — e.g. "Displays the user's account number pulled from the account system. If unavailable, shows placeholder with error state."] |

**What the user can do from this state:**
- [Action 1 — e.g. "Complete all required form fields and tap 'Continue' → navigates to S03"]
- [Action 2 — e.g. "Tap 'Save and exit' → saves progress and navigates to account dashboard"]
- [Action 3 — e.g. "Tap 'Back' → navigates to S01 with previously entered data preserved"]

---

**State 2 — Loading**

*Trigger:* [What causes this state — e.g. "User submits the form and the system is processing"]
*Duration:* [Expected — e.g. "Typically <2 seconds. Show loading state immediately on submit; do not delay."]

**Screen elements:**

| Element | Type | Component | Content / behaviour |
|---------|------|-----------|---------------------|
| [Element] | [Loading indicator / Skeleton screen / Overlay] | [Component] | [What it shows — e.g. "Full-screen loading overlay with spinner. Form fields are disabled. 'Continue' button shows loading state."] |

**What the user can do from this state:**
- [e.g. "No user actions available while loading. If loading exceeds 10 seconds, system displays timeout error state."]

---

**State 3 — Error**

*Trigger:* [What causes this state — e.g. "System returns an error on form submission" / "Required field left empty on submission attempt"]
*Error type:* [Validation error / System error / Network error / Timeout]

**Screen elements:**

| Element | Type | Component | Content / behaviour |
|---------|------|-----------|---------------------|
| [Error message] | [Inline / Toast / Full-screen] | [Component] | [Exact error message pattern — e.g. "Plain language: 'Something went wrong. Your progress has been saved — try again or contact us if the problem continues.' Do not use technical error codes in the user-facing message."] |

**What the user can do from this state:**
- [e.g. "Tap 'Try again' → retries submission"]
- [e.g. "Tap 'Contact us' → navigates to support screen"]
- [e.g. "Correct the flagged field and resubmit → returns to loading state"]

**Regulatory note (if applicable):**
[Any regulatory constraint on error handling — e.g. "Error messages on this screen must use neutral language and must not imply a decision has been made on the user's request."]

---

**State 4 — [Additional state name]**

*Trigger:* [What causes this state]

[Repeat element table and user actions structure]

---

**State count for this screen: [n]**

**Component notes:**
- [Any component that requires a new component to be built — flagged for engineering and design system team]
- [Any component that requires modification of an existing component]
- [Any component reused from an existing screen — note which screen for consistency]

---

[Repeat for each screen]
```

---

### Phase 3 — Interaction and navigation spec

For each screen, the interactions that move the user between states and between screens. Written at the level of "what triggers what" — not animation timing or micro-interaction detail.

```markdown
## Interaction and navigation spec

---

### S[nn] — [Screen name]

**Navigation flows:**

| From | Action | To | Condition |
|------|--------|----|-----------|
| S[nn] default | Tap 'Continue' (all required fields complete) | S[nn+1] default | All required fields validated |
| S[nn] default | Tap 'Continue' (required field empty) | S[nn] validation error state | One or more required fields empty |
| S[nn] default | Tap 'Back' | S[nn-1] default | — |
| S[nn] loading | System returns success | S[nn+1] default | — |
| S[nn] loading | System returns error | S[nn] system error state | — |
| S[nn] loading | Timeout (>10 seconds) | S[nn] timeout error state | — |

**Interaction decisions required before wireframing:**

| Decision | Options | Recommended | Reason |
|----------|---------|-------------|--------|
| [e.g. "Form validation — inline or on-submit?"] | [Inline: validates each field as the user completes it / On-submit: validates all fields when the user taps Continue] | [e.g. "Inline — reduces error recovery effort for the user, particularly important on mobile where correcting earlier fields requires scrolling"] | [Evidence basis — e.g. "From validation-synthesiser: participants in session P3 and P4 expressed frustration at discovering errors only after attempting to submit"] |

These decisions must be made before wireframing begins — they affect the screen element count and the state definitions above. If a decision is left open, the wireframe will be built on an assumption that may need to be redesigned.

---

[Repeat for each screen]

---

### Cross-screen navigation summary

A complete map of all navigation paths across the initiative.

```
[Screen flow diagram — Mermaid]

graph LR
  S01["[Screen 1 name]"]
  S02["[Screen 2 name]"]
  S03["[Screen 3 name]"]
  S01 -->|"[Action]"| S02
  S02 -->|"[Action]"| S03
  S02 -->|"[Error]"| S02E["[Screen 2 — error state]"]
  S02E -->|"[Retry]"| S02
  S03 -->|"[Complete]"| S04["[Confirmation]"]
```

---

### Interaction decisions log

All open interaction decisions across the initiative, consolidated for team review.

| # | Screen | Decision | Options | Recommended | Owner | Status |
|---|--------|----------|---------|-------------|-------|--------|
| 1 | S[nn] | [Decision] | [Options] | [Recommendation] | [PM / Design / Engineering] | Open / Resolved |
```

---

### Draft story map (optional)

If selected, the skill produces a proposed epic and story structure from the screen inventory. This is a starting point for `story-writer` — not a final backlog.

```markdown
## Draft story map

**Proposed epics: [n]**
**Proposed stories: [n]**
**Note:** States with substantially different acceptance criteria scenarios may warrant separate stories — these are flagged below.

---

### Epic [n] — [Epic name]

*Proposed scope:* [Which screens this epic covers and why they belong together]

| Story | Screen(s) | States covered | Flagged for split? |
|-------|-----------|---------------|-------------------|
| [Story title — e.g. "View order status"] | S[nn] | Default, loading, error | No |
| [Story title — e.g. "Submit order details"] | S[nn] | Default, validation error, system error, success | ⚠ Consider splitting — system error state has distinct acceptance criteria that may warrant its own story |

---

[Repeat for each epic]

---

**Scope summary**

| | Count |
|--|-------|
| Screens in scope | [n] |
| Total states | [n] |
| Affected screens out of scope | [n] |
| Proposed epics | [n] |
| Proposed stories | [n] |
| Open interaction decisions | [n] |
| New components required | [n] |
| Modified existing components | [n] |
```

---

## Bias guards

**Missing states**
The most common gap is designing only the happy path. The skill requires at least five state categories to be considered for every screen — default, empty, loading, error, and success/completion — and will flag if any are missing without a documented reason. A screen that only has a default state almost certainly has undesigned error and loading states.

**Screen inflation**
Not every variation in content is a new screen — sometimes it is a state, sometimes it is a component variant. The skill distinguishes between screens (a distinct view the user lands on) and states (variations of the same view). If the inventory appears to be treating content variations as separate screens, it will flag this and ask whether they should be consolidated.

**Assumption-based interaction decisions**
Interaction decisions that affect the number of states or the design of a screen cannot be left open. If the wireframe is built on an assumption about validation timing, navigation behaviour, or error handling, that assumption will be designed in and expensive to change. The skill flags every open interaction decision and requires it to be resolved or explicitly deferred with a reason.

**Orphaned states**
A state with no trigger and no exit path is an orphaned state — it exists in the inventory but cannot be reached by the user or escaped from. The skill checks for this in the navigation spec and flags any orphaned states before the output is finalised.

**Component gap blindness**
Teams that have a design system often assume it covers everything they need. The component mapping in Phase 2 explicitly flags elements that require a new component or a modification of an existing one. These are build dependencies that engineering needs to know about before sprint planning.

---

## Data threshold warning

If the IA provided does not include a navigation model — only a sitemap — the skill will display:

> **No navigation model provided**
> The IA provided includes a sitemap but no navigation model — entry points, exit points, and back navigation are not defined. Without a navigation model, the interaction spec in Phase 3 will be based on inferred navigation rather than confirmed decisions. Provide the navigation model from `ia-designer`, or confirm the navigation decisions before the interaction spec is finalised.

The inventory will still be produced. Interaction decisions will be flagged as open.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

If draft story mapping is selected, I can format the proposed epics and stories for your tracker — one epic per proposed epic and one story per proposed story, with screen references in each story.

The Mermaid navigation diagram can be added to most wikis and workspaces natively — paste the diagram code into a Mermaid macro or code block.

---

## What this skill does not do

- It does not produce wireframes. It produces the brief designers use to wireframe from.
- It does not write acceptance criteria. That is `story-writer` and `a11y-ac-writer`.
- It does not make interaction design decisions. It identifies decisions that must be made and recommends based on upstream evidence — the design team makes the call.
- It does not specify animation, timing, or micro-interactions. Those live in the design system and the designer's own work.
- It does not validate the screens with users. That is `customer-validator` for concept validation and usability testing synthesis for design validation.
- It does not produce final copy. Screen element content is described by purpose and constraint — `plain-language-reviewer` reviews copy once it is written.

---

## Quality checklist

Before wireframing begins, confirm:

- [ ] Every IA section has at least one screen — no sections are undesigned
- [ ] Every screen has at least: a default state, a loading state (if async), and an error state — or a documented reason why one is not needed
- [ ] Every state has a defined trigger and at least one exit path — no orphaned states
- [ ] Every interaction decision is either resolved or explicitly deferred with a reason and an owner
- [ ] Affected screens outside initiative scope are documented and have a named coordination owner
- [ ] Component gaps (new and modified components) are flagged — engineering knows before sprint planning
- [ ] The cross-screen navigation map is reviewed — every screen can be reached and every screen can be exited
- [ ] If draft story mapping is selected: the PM has reviewed the proposed epic and story structure before `story-writer` is run

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `story-writer` — screen inventory, state definitions, and draft story map (if produced) become the primary input for backlog generation
- `a11y-annotator` — screen elements and states inform which components need accessibility annotation, and which states require specific ARIA behaviour
- `a11y-ac-writer` — state definitions and interaction spec inform accessibility acceptance criteria scenarios
- `design-critique-facilitator` — the screen inventory and interaction decisions are primary references for the design critique
- `plain-language-reviewer` — screen element content descriptions flag where copy review is needed
