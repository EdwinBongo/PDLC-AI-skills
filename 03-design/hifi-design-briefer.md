---
name: hifi-design-briefer
stage: Design
activity: Design high-fidelity screens
version: 1.0
tone: Analyst — structured, design-ready, constraint-aware
outputs: Per-screen high-fidelity design brief + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# hifi-design-briefer

A skill for producing a structured brief that takes a designer from confirmed wireframes to high-fidelity screens. Works from uploaded wireframe images or HTML alongside the screen inventory from `screen-state-mapper`. Covers screen prioritisation, design system component mapping, open fidelity decisions, and constraints — per screen, per state. Not a prompt for an AI tool — a brief for a human designer.

---

## Purpose

The gap between a confirmed wireframe and a finished high-fidelity screen is larger than it looks. The wireframe establishes structure. The high-fidelity screen requires every design system decision to be made explicitly — which component, which variant, which token, what the copy says, what the image is, how the error message reads, what the icon means. Most of these decisions are made informally, inconsistently, and without reference to the constraints that apply.

This skill makes those decisions explicit before the designer opens their design tool. It maps each screen element to the closest available design system component, flags what is missing or needs modification, identifies every fidelity decision that is still open, and surfaces the constraints — accessibility, regulatory, brand — that apply to each screen. The designer works from a brief, not from memory.

---

## When to use

Use this skill after wireframes are confirmed — after `screen-state-mapper` has produced the screen inventory and after `design-critique-facilitator` has been run and agreed actions are documented. The brief is only as good as the wireframes it is based on — if wireframes are still changing, run this skill after they stabilise.

Do not use this skill to design the screens. It briefs the designer who designs them.

---

## Accepted input formats

**1. Wireframe artefacts (required)**
Upload screenshots or an HTML export of the confirmed wireframes. The skill reads the design before producing the brief. Accepted formats:
- Screenshots — one image per screen, or composites showing multiple screens and states
- HTML export — an exported prototype or design file

If wireframes are not provided:
> **Wireframe artefacts required**
> This skill produces a design brief from confirmed wireframes. Without seeing the wireframes, the brief cannot specify component mapping, open decisions, or screen-specific constraints. Upload screenshots or an HTML export before proceeding.

**2. `screen-state-mapper` AI-ready `.md` (required)**
The screen inventory, state definitions, element specs, and component notes. This is the primary structural input — the brief is built from the screen and state definitions.

**3. Additional upstream context (optional)**
- `ia-designer` AI-ready `.md` — labels list and content inventory
- `usability-test-synthesiser` AI-ready `.md` — findings and agreed design changes
- `design-critique-facilitator` AI-ready `.md` — agreed actions from critique
- `user-needs-documenter` AI-ready `.md` — constraints per screen
- Design system or component library documentation — component names, variants, and tokens

---

## How to use

### Step 1 — Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what it is, in a line
3. **Target users** — who they are and the situation they're in
4. **Screen(s) being designed and the brand / design system** — which screens this brief covers, and which design system or brand guidelines apply

If you don't know an answer, say "skip" and I'll use neutral placeholders.

### Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `hifi-design-briefer--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 2 — Provide inputs
Upload wireframe artefacts and paste the `screen-state-mapper` AI-ready `.md`. Add any optional inputs. The skill reads everything before responding.

### Step 3 — Confirm design system availability

> **Is a design system or component library available?**
>
> If yes: provide the component documentation now — a list of available components with names and variants, or a link to design system documentation. The skill will map each screen element to the closest available component and flag gaps.
>
> If no: the skill will describe required components by type and behaviour — the design team will need to define components separately.

### Step 4 — Confirm prioritisation criteria

> **How should screens be prioritised in the brief?**
>
> | Option | What it prioritises |
> |--------|-------------------|
> | **Critical path first** | Screens on the primary user journey — the core flow a user must complete. Secondary and edge case screens follow. |
> | **Highest risk first** | Screens flagged as having Critical usability findings, accessibility requirements, or regulatory constraints. |
> | **Sprint sequence** | Screens in the order they will be picked up in the upcoming sprint — provide the sprint plan or screen sequence. |
> | **As listed in screen inventory** | No re-ordering — brief follows the screen-state-mapper sequence. |

### Step 5 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Screens in brief:** [List from screen-state-mapper — n screens, n total states]
> - **Design system:** [Available / Not available]
> - **Prioritisation:** [Method confirmed above]
> - **Open usability findings:** [From usability-test-synthesiser — Critical and Significant items not yet resolved]
> - **Open critique actions:** [From design-critique-facilitator — agreed changes not yet implemented]
> - **Constraints flagged:** [Accessibility, regulatory, brand — from upstream outputs]

### Step 6 — Review the brief

The skill produces the complete brief for review. You can:
- Adjust prioritisation of specific screens
- Add design direction the skill couldn't infer from the wireframes
- Flag a component mapping as incorrect
- Add a constraint the skill missed

### Step 7 — Request outputs

- *"Give me the full brief"* — complete per-screen design brief in `.md`
- *"Give me the component gap list"* — all components flagged as new or modified, consolidated
- *"Give me the AI-ready .md"* — structured output for carry-forward
- *"Give me everything"*

---

## Output format

---

### Per-screen design brief

```markdown
# High-fidelity design brief — [Design name]
[Date] · Designer: [Name / TBC] · Screens: [n] · States: [n]
Based on: [screen-state-mapper version / date]

---

## Prioritised screen order

| Priority | Screen | States | Rationale |
|----------|--------|--------|-----------|
| 1 | [Screen name / ID] | [n] | [Why first — e.g. "Critical path — primary task entry point" / "Critical usability finding unresolved"] |
| 2 | … | | |

---

## Per-screen brief

---

### S[nn] — [Screen name]

**Priority:** [n]
**States to design:** [List — Default, Loading, Error, etc.]
**Wireframe reference:** [Screenshot / frame reference]

---

#### Design system component mapping

| Screen element | Current wireframe treatment | Mapped component | Component variant | Status |
|---------------|---------------------------|-----------------|-------------------|--------|
| [Element name] | [What the wireframe shows — e.g. "Text input field with placeholder"] | [Component name from library] | [Variant — e.g. "Text input / Default"] | ✓ Exists / ⚠ Needs modification / ✗ New component required |

**Component gap summary for this screen:**
- **New components required:** [List — name and brief description of what is needed]
- **Modified components:** [List — which component, what needs to change, and why]

---

#### Open fidelity decisions

Decisions that must be made before this screen can be designed at high fidelity. Unresolved decisions produce inconsistent design or require rework after handoff.

| Decision | What needs to be confirmed | Owner | Dependency |
|----------|---------------------------|-------|------------|
| [e.g. "Final copy for primary CTA"] | [e.g. "Wireframe shows 'Continue' — UX writer to confirm final label per plain-language review"] | [UX writer / PM] | [plain-language-reviewer] |
| [e.g. "Hero image — success state"] | [e.g. "Image not sourced — brand team to provide or confirm use of illustration system"] | [Brand / Design] | [Brand team] |
| [e.g. "Error message copy — system error state"] | [e.g. "Tone and content of system error message not confirmed"] | [UX writer] | [plain-language-reviewer] |

---

#### Constraints for this screen

**Accessibility:**
- [Constraint 1 — from a11y-annotator or user-needs-documenter — e.g. "All interactive elements must meet WCAG 2.2 AA contrast. Focus state must be visible against both light and dark backgrounds."]
- [Constraint 2 — e.g. "Error messages must not use colour alone — icon and text required alongside colour indicator"]

**Regulatory:**
- [Constraint — from compliance-regulatory-checker or user-needs-documenter — e.g. "A required disclosure must appear on this screen and must not be pre-filled or hidden"]
- [If none: "No regulatory constraints specific to this screen"]

**Brand:**
- [Constraint — e.g. "No decorative imagery on transactional screens. Use functional illustration only."]
- [If none: "Standard brand guidelines apply — no screen-specific constraints"]

**Responsive:**
- [Note from responsive-behaviour-specifier if available — e.g. "This screen reflows at mobile breakpoint — the two-column layout collapses to single column. See responsive spec for detail."]
- [If not yet produced: "Responsive spec not yet produced — run responsive-behaviour-specifier before handoff"]

---

#### Usability findings to address

[From usability-test-synthesiser — findings affecting this screen that are not yet resolved in the wireframe]

| Finding | Severity | Current wireframe treatment | Required change |
|---------|----------|-----------------------------|----------------|
| [Finding name] | Critical / Significant | [What the wireframe currently shows] | [What the high-fidelity design must do differently] |

[If no open findings: "No unresolved usability findings for this screen."]

---

#### Critique actions to implement

[From design-critique-facilitator — agreed actions affecting this screen]

| Agreed action | From critique | Status |
|--------------|---------------|--------|
| [Action] | [Head of Design / Head of Product] | Open — must be addressed in high-fidelity |

[If no open actions: "No open critique actions for this screen."]

---

#### Design direction notes

[Any design direction that can be inferred from the wireframe, upstream evidence, or constraints — notes to the designer that are not captured elsewhere]

- [Note 1 — e.g. "User is anxious at this point in the journey (from journey-mapper emotional state rating). Design tone should be reassuring — warm typography weight, low visual complexity, prominent reassurance copy above the fold."]
- [Note 2 — e.g. "This is a high-frequency screen — users will return to it multiple times. Design for scannability over linear reading."]

---

[Repeat for each screen]

---

## Consolidated component gap list

All new and modified components across all screens, consolidated for the design system team.

| Component | Type | Required for screen(s) | Description | Priority |
|-----------|------|----------------------|-------------|----------|
| [Component name] | New / Modified | [S[nn], S[nn]] | [What it needs to do and why it doesn't exist or need changing] | High / Medium / Low |

---

## Consolidated open decisions log

All open fidelity decisions across all screens, consolidated for the PM.

| Decision | Screen(s) | Owner | Blocking high-fidelity? | By when |
|----------|-----------|-------|------------------------|---------|
| [Decision] | [S[nn]] | [Owner] | Yes / No | [Date] |
```

---

## Bias guards

**Treating wireframes as final**
Wireframes confirmed for structure are not confirmed for content, copy, or component selection. The brief explicitly flags what is still open — the designer should not assume that because a wireframe was approved, every element in it is finalised.

**Component assumption**
The skill maps screen elements to the closest available component — but "closest available" is not the same as "correct." Every component mapping is marked with a status (Exists / Needs modification / New required) and the designer is responsible for confirming the mapping before implementing it. The skill will not silently assume a component fits when it is marked as needing modification.

**Constraint invisibility**
Regulatory and accessibility constraints that were documented upstream but not visible in the wireframe are surfaced here — per screen — so they cannot be missed at the high-fidelity stage. A constraint that appears only in a document from definition is a constraint the designer may never see unless it is repeated here.

**Skipping open decisions**
Open fidelity decisions that are not resolved before high-fidelity design begins produce inconsistency — different designers making different calls on the same decision. The consolidated open decisions log ensures the PM knows what needs to be confirmed before design starts, not discovered mid-sprint.

---

## What this skill does not do

- It does not design the screens. It briefs the designer who designs them.
- It does not produce the design system. It maps to the design system and flags gaps.
- It does not write the copy. It flags where copy decisions are open and directs to `plain-language-reviewer`.
- It does not define responsive behaviour. That is `responsive-behaviour-specifier`.
- It does not produce the handoff document. That is `handoff-packager`.

---

## Quality checklist

Before the designer begins high-fidelity work, confirm:

- [ ] All open fidelity decisions are assigned to an owner with a date — no screen is designed with unresolved decisions
- [ ] All Critical usability findings are addressed in the brief — the high-fidelity design resolves them, not defers them
- [ ] All open critique actions are captured — the designer knows what was agreed before starting
- [ ] Component gaps are communicated to the design system team — new and modified components do not surprise engineering at handoff
- [ ] Constraints per screen have been read — accessibility, regulatory, and brand constraints are known before design begins

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `responsive-behaviour-specifier` — screen list and element mapping inform responsive spec
- `handoff-packager` — the per-screen brief becomes part of the engineering handoff
- `plain-language-reviewer` — open copy decisions are flagged for review
- `a11y-annotator` — accessibility constraints per screen inform annotation requirements
