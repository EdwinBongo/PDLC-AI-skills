---
name: responsive-behaviour-specifier
stage: Design
activity: Define responsive behaviour
version: 1.0
tone: Analyst — precise, engineering-ready, constraint-aware
outputs: Per-screen responsive spec + breakpoint layout diagrams (Mermaid) + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# responsive-behaviour-specifier

A skill for defining how each screen and state behaves across breakpoints. Takes the screen inventory from `screen-state-mapper`, asks for the team's breakpoints, and produces a per-screen responsive spec covering layout reflow, content priority changes, interaction pattern changes, and breakpoint-specific states. Output includes Mermaid layout diagrams per breakpoint showing reflow structure.

---

## Purpose

Responsive behaviour is almost always underdefined at handoff. The designer produces a mobile and a desktop frame. Engineering interpolates everything in between. What gets interpolated is inconsistent — elements move unexpectedly, content priority shifts arbitrarily, touch targets that work on mobile become too small on tablet.

This skill closes that gap before handoff. For each screen, it defines precisely what happens at each breakpoint — what reflows, what collapses, what disappears, what changes interaction pattern, and whether any breakpoint requires a state that doesn't exist in the primary screen design. Engineering implements from a spec, not from inference.

---

## When to use

Use this skill after the screen inventory from `screen-state-mapper` is confirmed and before high-fidelity design begins — the responsive spec informs the high-fidelity design, not the other way around. If the `hifi-design-briefer` is being used, run this skill first so the responsive constraints appear in the design brief.

Can also be run after high-fidelity design if the team has designed mobile-first and needs to spec behaviour for larger breakpoints — but the earlier it runs, the less rework is produced.

---

## Accepted input formats

**1. `screen-state-mapper` AI-ready `.md` (required)**
The screen inventory, state definitions, and element specs. This is the primary input — the responsive spec is produced per screen and per state from the inventory.

**2. Wireframe or design artefacts (optional but recommended)**
Screenshots or HTML export of the wireframes or high-fidelity designs. If provided, the skill reads the layout structure visible in the artefact to inform the reflow spec. If not provided, the spec is based on the screen element list from `screen-state-mapper`.

**3. `ia-designer` AI-ready `.md` (optional)**
Navigation model and content inventory — helps specify how navigation patterns change at different breakpoints (e.g. a top navigation bar collapsing to a hamburger menu at mobile).

**4. Design system documentation (optional)**
If the design system defines responsive grid behaviour, breakpoint tokens, or responsive component variants, provide this. The skill will reference design system behaviour where it exists rather than specifying new behaviour that conflicts with it.

---

## How to use

### Step 1 — Provide inputs
Paste the `screen-state-mapper` AI-ready `.md` and any optional inputs. The skill reads everything before responding.

### Step 2 — Confirm breakpoints

> **What are your breakpoints?**
>
> Provide the breakpoints the team is designing for. For each breakpoint, give:
> - A name (e.g. "Mobile", "Tablet", "Desktop")
> - The minimum width in pixels at which this breakpoint applies
>
> Example:
> | Breakpoint | Min width |
> |-----------|-----------|
> | Mobile | 0px |
> | Tablet | 768px |
> | Desktop | 1024px |
> | Wide | 1440px |
>
> If your design system defines breakpoints, use those. If you are not sure, the skill will recommend a standard set based on the device types likely to be used by the user profile (from `user-profile-definer` if available).

### Step 3 — Confirm primary design direction

> **What is the primary design direction?**
>
> | Direction | What it means |
> |-----------|--------------|
> | **Mobile-first** | The base design is mobile. Larger breakpoints add or expand. |
> | **Desktop-first** | The base design is desktop. Smaller breakpoints collapse or simplify. |
> | **Breakpoint-specific** | Each breakpoint is designed independently — no single base. |
>
> The direction affects how the spec is written — mobile-first specs describe what is added at larger breakpoints; desktop-first specs describe what is removed or collapsed at smaller breakpoints.

### Step 4 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Screens in scope:** [n screens from screen-state-mapper]
> - **Breakpoints confirmed:** [List with widths]
> - **Primary direction:** [Mobile-first / Desktop-first / Breakpoint-specific]
> - **Navigation pattern:** [From ia-designer if available — e.g. "Top nav collapses to hamburger at mobile"]
> - **Design system grid:** [Available / Not available]

### Step 5 — Review the spec

The skill produces the complete responsive spec for review. You can:
- Adjust the reflow behaviour for a specific screen or breakpoint
- Add a breakpoint-specific state the skill missed
- Correct a content priority decision
- Ask for the Mermaid diagram for a specific screen to be regenerated

### Step 6 — Request outputs

- *"Give me the full responsive spec"* — complete per-screen spec in `.md`
- *"Give me the layout diagrams"* — all Mermaid diagrams consolidated
- *"Give me the breakpoint-specific states list"* — states that only exist at specific breakpoints
- *"Give me the AI-ready .md"* — structured output for handoff-packager
- *"Give me everything"*

---

## Output format

---

### Responsive spec

```markdown
# Responsive behaviour spec — [Design name]
[Date] · Breakpoints: [List] · Direction: [Mobile-first / Desktop-first]
Based on: [screen-state-mapper version / date]

---

## Breakpoint reference

| Breakpoint | Min width | Grid columns | Gutter | Margin |
|-----------|-----------|-------------|--------|--------|
| [Mobile] | [0px] | [4] | [16px] | [16px] |
| [Tablet] | [768px] | [8] | [24px] | [32px] |
| [Desktop] | [1024px] | [12] | [24px] | [48px] |
| [Wide] | [1440px] | [12] | [32px] | [auto] |

[Grid values: use design system values if available. If not, the skill will recommend standard values based on the breakpoint set.]

---

## Navigation behaviour

[How the primary navigation behaves across breakpoints — from ia-designer navigation model]

| Breakpoint | Navigation pattern | Entry point | Behaviour |
|-----------|-------------------|-------------|-----------|
| [Mobile] | [e.g. Bottom tab bar / Hamburger menu / Inline] | [e.g. Persistent bottom bar] | [e.g. 4 primary destinations. Secondary navigation accessed via hamburger icon in top right. Menu slides in from left.] |
| [Tablet] | | | |
| [Desktop] | [e.g. Top navigation bar] | [e.g. Persistent top bar] | [e.g. All primary destinations visible inline. No hamburger. Secondary navigation in dropdown.] |

---

## Per-screen responsive spec

---

### S[nn] — [Screen name]

---

#### Layout diagrams

A Mermaid diagram per breakpoint showing the layout structure — which elements are present, their relative position, and how they relate to the grid.

**[Mobile] layout:**

```mermaid
graph TD
  subgraph Mobile["Mobile — [min-width]px"]
    Nav["Navigation — [pattern]"]
    H["[Heading element]"]
    C1["[Primary content block]"]
    C2["[Secondary content block — below primary at mobile]"]
    CTA["[Primary CTA — full width]"]
    Nav --> H --> C1 --> C2 --> CTA
  end
```

**[Tablet] layout:**

```mermaid
graph TD
  subgraph Tablet["Tablet — [min-width]px"]
    Nav["Navigation — [pattern]"]
    subgraph Row["Two-column layout"]
      C1["[Primary content — 5 cols]"]
      C2["[Secondary content — 3 cols]"]
    end
    CTA["[Primary CTA — inline right]"]
    Nav --> Row --> CTA
  end
```

**[Desktop] layout:**

```mermaid
graph TD
  subgraph Desktop["Desktop — [min-width]px"]
    Nav["Navigation — top bar"]
    subgraph Row["[n]-column layout"]
      C1["[Primary content — [n] cols]"]
      C2["[Secondary content — [n] cols]"]
      C3["[Tertiary — [n] cols / sidebar]"]
    end
    CTA["[Primary CTA — inline]"]
    Nav --> Row --> CTA
  end
```

---

#### Element behaviour per breakpoint

For each element on the screen, how it behaves at each breakpoint.

| Element | Mobile | Tablet | Desktop | Notes |
|---------|--------|--------|---------|-------|
| [Element name — e.g. "Account summary card"] | [Behaviour — e.g. "Full width, stacked. Summary fields displayed vertically."] | [e.g. "Full width. Summary fields in 2-column grid."] | [e.g. "Fixed width 360px. Sits in right column. Sticky on scroll."] | [Any constraint or note] |
| [Primary CTA] | [e.g. "Full width. Fixed to bottom of viewport on scroll."] | [e.g. "Right-aligned. Not fixed."] | [e.g. "Right-aligned. Not fixed."] | [e.g. "Touch target minimum 44px at mobile — confirm with a11y-annotator"] |
| [Form field group] | [e.g. "Single column. Full width fields."] | [e.g. "Two-column grid where fields are related (e.g. first name / last name)."] | [e.g. "Two-column grid. Max width 600px centred."] | |
| [Data table] | [e.g. "Hidden. Key data shown as stacked label-value pairs instead."] | [e.g. "Horizontal scroll. 4 columns visible."] | [e.g. "Full table. All columns visible."] | [e.g. "Mobile replacement pattern — stacked pairs — requires a separate mobile state design. See breakpoint-specific states below."] |

---

#### Content priority changes

Content that changes visibility, position, or prominence across breakpoints.

| Content | Mobile | Tablet | Desktop | Rationale |
|---------|--------|--------|---------|-----------|
| [Content item — e.g. "Secondary help text"] | [Hidden — behind 'Need help?' expand] | [Visible inline below primary content] | [Visible inline — sidebar] | [e.g. "Cognitive load on mobile — progressive disclosure keeps the primary task clear"] |
| [Content item — e.g. "Progress indicator"] | [Compact — step count only: 'Step 2 of 4'] | [Full step labels visible] | [Full step labels with icons] | [e.g. "Limited horizontal space at mobile"] |

---

#### Interaction pattern changes

Interactions that work differently across breakpoints.

| Interaction | Mobile | Tablet | Desktop | Notes |
|------------|--------|--------|---------|-------|
| [Interaction — e.g. "Tooltip on a technical term"] | [Tap to open full-screen overlay] | [Tap to open popover] | [Hover to open popover / tap to pin] | [e.g. "No hover on mobile — full-screen overlay provides accessible alternative to popover"] |
| [Interaction — e.g. "Filter panel"] | [Opens as bottom sheet] | [Opens as side drawer] | [Always visible — left sidebar] | |
| [Interaction — e.g. "Date picker"] | [Native mobile date picker] | [Custom date picker component] | [Custom date picker component] | [e.g. "Native picker on mobile reduces implementation overhead and respects device conventions"] |

---

#### Breakpoint-specific states

States that only exist at a specific breakpoint — because a design pattern changes significantly enough to require a distinct state definition.

| State | Breakpoint | What it is | Design required? |
|-------|-----------|------------|-----------------|
| [e.g. "Data table — mobile replacement"] | Mobile | [Stacked label-value pairs replacing the desktop table] | ✓ Yes — not in current screen-state-mapper; add to inventory |
| [e.g. "Filter panel — bottom sheet"] | Mobile | [Bottom sheet variant of the filter sidebar] | ✓ Yes — add to screen-state-mapper as mobile-specific state |
| [e.g. "Navigation — hamburger open"] | Mobile, Tablet | [Expanded navigation menu state] | ✓ Yes — add to screen-state-mapper |

**Note:** Breakpoint-specific states that are not in the current `screen-state-mapper` inventory must be added before high-fidelity design begins. The skill will produce a consolidated list of states to add.

---

[Repeat for each screen]

---

## Breakpoint-specific states — consolidated list

All states identified during the responsive spec that are not in the current screen inventory and must be added to `screen-state-mapper`.

| Screen | State name | Breakpoint | Description | Add to screen-state-mapper? |
|--------|-----------|-----------|-------------|---------------------------|
| S[nn] | [State name] | [Breakpoint] | [What it is] | ✓ Must add |
```

---

## Bias guards

**Happy-path-only responsive thinking**
Error states, loading states, and empty states also have responsive behaviour. The skill specifies responsive behaviour for every state in the screen inventory — not just the default state. An error message that works at desktop may overflow or truncate at mobile.

**Assuming mobile is just "smaller desktop"**
Mobile is not a scaled-down desktop. Navigation patterns change, interactions change, content priority changes, and some elements disappear entirely. The spec treats each breakpoint as having its own requirements — it does not produce a spec that says "same as desktop but narrower."

**Undocumented breakpoint-specific states**
New states introduced by responsive behaviour — a bottom sheet that replaces a sidebar, a stacked list that replaces a table — must be added to the screen inventory before high-fidelity design. The consolidated states list ensures these are not missed.

**Design system conflicts**
If the design system defines responsive behaviour for a component, the spec should reference that behaviour rather than defining new behaviour that conflicts with it. The skill flags any case where the defined behaviour differs from design system documentation.

---

## What this skill does not do

- It does not design the responsive layouts. It specifies what the designer needs to design.
- It does not produce the high-fidelity design brief. That is `hifi-design-briefer` — run this skill first, then feed the responsive constraints into the brief.
- It does not update `screen-state-mapper`. It identifies states that need to be added — the team adds them separately.
- It does not define animation or transition behaviour between breakpoints. That lives in the design system.

---

## Quality checklist

Before carrying the responsive spec into high-fidelity design, confirm:

- [ ] Every screen in the screen inventory has a responsive spec — no screens skipped
- [ ] Every state (not just default) has responsive behaviour defined
- [ ] Breakpoint-specific states are added to `screen-state-mapper` before design begins
- [ ] Content priority changes are documented — the designer knows what moves above the fold at mobile
- [ ] Interaction pattern changes are documented — hover patterns have touch alternatives
- [ ] No responsive behaviour conflicts with design system component documentation
- [ ] The consolidated states list has been reviewed by the PM — new states have an owner and a priority

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

The Mermaid layout diagrams can be added to most wikis and workspaces natively — paste the diagram code into a Mermaid macro or code block.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `hifi-design-briefer` — responsive constraints per screen appear in the design brief
- `handoff-packager` — the responsive spec is a required handoff artefact
- `screen-state-mapper` — breakpoint-specific states identified here must be added to the screen inventory
- `a11y-annotator` — touch target and interaction pattern changes flag accessibility annotation requirements
