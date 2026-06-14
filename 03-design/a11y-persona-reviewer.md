---
name: a11y-persona-reviewer
stage: Design
activity: Review a design or codebase through the lens of eight accessibility personas
version: 1.0
tone: Analyst — direct, evidence-based, persona-grounded
outputs: Consolidated persona impact report (design mode or code mode, .docx)
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# a11y-persona-reviewer

A prompt that reviews a design file or HTML codebase through the lived experience of eight accessibility personas. It produces a single consolidated report — not eight siloed outputs — with findings mapped to the specific people they affect, the barriers they would encounter, and the actions needed to resolve them.

The prompt begins by asking whether the input is a **design** or **code** review. This determines the depth of analysis and the shape of the output.

---

## Purpose

Accessibility audits typically produce a list of WCAG violations organised by success criterion. That format is useful for compliance but bad for empathy — it tells you what's wrong with the code, not who can't use the product. Teams fix the list but never build intuition for how access barriers compound across real people.

This prompt reverses the frame. It takes the same input — a screen, a component, a page — and runs it through the perspective of eight named people with specific needs, tech setups, and barriers. The output is still actionable and WCAG-referenced, but it is organised around impact: who is affected, what they can't do, why, and what to change.

Over time, teams who use this prompt start designing with these people in mind before the review happens. That is the real goal.

---

## The eight personas

These personas represent a broad cross-section of access needs relevant to most digital products. Each persona has a name, an access need, a technology setup, and documented barriers. The prompt uses all of this when reviewing.

| Persona | Access need | Primary barriers | Review strength |
|---------|------------|------------------|-----------------|
| **Ali** | Blind — screen reader user | Unlabelled elements, poor heading structure, inaccessible PDFs, missing form labels | Very high — almost all barriers are structurally detectable |
| **Ashley** | Profoundly deaf | Audio-only content, missing captions, phone-based support | Moderate — narrow scope, but critical when media is present |
| **Bo** | Dyslexia | Dense text, justified copy, small fonts, complex language, italics | High — typographic and content patterns are assessable |
| **Jesse** | Financially vulnerable / Dyscalculia | Complex pricing, percentage-based discounts, unclear financial language | Moderate — identifies high-risk content areas rather than concrete violations |
| **Jude** | Autism / Sensory processing | Auto-play, time limits, pop-ups, inconsistent navigation, sensory-heavy design | Moderate-high — many triggers are detectable in both design and code |
| **Lei** | Older user / Multiple conditions (macular degeneration, arthritis) | Small targets, low contrast, small fonts, complex navigation, jargon | High — compound barriers amplify issues other personas catch individually |
| **Sacha** | Spinal cord injury — keyboard only | Mouse-dependent interactions, missing focus indicators, drag-and-drop, non-keyboard-navigable components | Very high — keyboard accessibility is structurally testable |
| **Shannon** | Partially sighted — screen magnification | Content that breaks at zoom, low contrast, small click areas, colour-only information | High — reflow behaviour and contrast are measurable |

---

## When to use

Use this prompt when:
- A screen or component is in design review and you want to understand who it might exclude before engineering begins
- A page or component has been built and you want a persona-grounded accessibility review of the implementation
- A design or product review has been flagged as "needs accessibility input" but no specific issues have been identified yet
- You want to build team awareness of how access barriers affect real people, not just WCAG line items
- A stakeholder has asked "who does this affect?" and you need a clear, human-centred answer

Do not use this prompt as a substitute for automated accessibility testing tools (axe, Lighthouse). Those tools catch a different class of issue. This prompt catches what they miss — context, comprehension, cognitive load, and interaction patterns that only make sense through a human lens.

---

## Accepted input formats

**1. Design screenshot or export**
Upload a screenshot of the screen, component, or flow. The prompt will describe what it sees and confirm before reviewing. Best for design-phase reviews where no code exists yet.

**2. HTML / code file**
Paste or upload the HTML file, component code, or URL content. The prompt will analyse the DOM structure, ARIA attributes, CSS properties, and interaction patterns directly.

**3. Component description (text)**
Describe what the component is, what it does, how a user interacts with it, and what content it contains. Plain language is fine.

**4. Figma link or design spec**
Share a Figma file link or paste the design spec. The prompt will extract layout, typography, colour, interaction, and content details for review.

At minimum, the prompt needs to understand: what is on the screen, how a user interacts with it, and what content it contains. If any of these are unclear, it will ask before proceeding.

---

## How to use

### Step 1 — Provide your input

Paste, upload, or describe the screen or component to be reviewed.

### Step 2 — Select review mode

The prompt asks:

> **What type of review is this?**
>
> **A — Design review**
> I'll assess the design for accessibility risks through each persona's perspective. You'll get a risk map: which personas are most affected, which areas of the screen are highest risk, and what to watch out for during build. This mode is directional — it flags what's likely to be a problem, not what definitively is.
>
> **B — Code review**
> I'll analyse the implementation against each persona's specific barriers. You'll get concrete findings: what fails, which WCAG criteria are affected, which personas are blocked, and what to fix. This mode is definitive — it identifies actual issues in the code.

### Step 3 — Confirm inferred context

Before reviewing, the prompt presents what it has understood for confirmation:

> **Inferred context — please confirm or correct**
>
> - **Screen / component:** [e.g. Pricing comparison table / Login form / Account summary page]
> - **Content types present:** [e.g. Text, images, form fields, data tables, pricing, video]
> - **Interaction model:** [e.g. Static content / Form submission / Multi-step flow / Interactive filtering]
> - **Media present:** [e.g. None / Video with captions / Audio-only / Animation]
> - **Complexity assessment:** [e.g. Simple — single purpose / Moderate — multiple content types / Complex — interactive, multi-state, data-heavy]

### Step 4 — Review the report

The prompt produces a consolidated report (see Output format below). Review the findings and:
- Flag any findings that don't apply to your context
- Ask for deeper analysis on any specific persona
- Request recommendations to be expanded with implementation detail

### Step 5 — Request output format

> **Default output:** Both `.md` and `.docx` are produced. See **Saving & integrations** below for how to route the output to your work tracker or workspace.


Once reviewed, request the format you need:
- *"Give me the full report"* — complete findings for all personas
- *"Give me the executive summary only"* — impact matrix and top actions
- *"Deep dive on [persona name]"* — expanded analysis for one persona
- *"Give me the tracker/workspace format"* — structured for story descriptions

---

## Output format

### Report header

---

**Accessibility persona review — [Screen/component name]**
*[Design review / Code review] · WCAG 2.2 AA · [Date]*
*Input: [Screenshot / HTML / Description / Figma]*

---

### Section 1 — Impact matrix

A single table showing every persona, their overall impact level for this screen, and the primary reason.

| Persona | Impact | Primary concern |
|---------|--------|----------------|
| Ali (Blind) | 🔴 High | [One-line summary — e.g. "Data table has no programmatic headers; screen reader cannot parse pricing tiers"] |
| Ashley (Deaf) | ⚪ None | [e.g. "No audio or video content present"] |
| Bo (Dyslexia) | 🟡 Medium | [e.g. "Dense paragraph copy in account summary; justified text in two columns"] |
| Jesse (Dyscalculia) | 🟡 Medium | [e.g. "Pricing table uses percentages without plain-language equivalents"] |
| Jude (Autism) | 🟢 Low | [e.g. "Consistent layout, no auto-play or time pressure; one modal could be disorienting"] |
| Lei (Older user) | 🔴 High | [e.g. "Multiple small tap targets; body text at 13px; low contrast on secondary labels"] |
| Sacha (Keyboard) | 🔴 High | [e.g. "Filter controls are mouse-only; no visible focus indicator on cards"] |
| Shannon (Low vision) | 🟡 Medium | [e.g. "Two-column layout breaks at 200% zoom; pricing badges use colour only"] |

Impact levels:
- 🔴 **High** — This persona cannot complete the primary task or encounters a blocking barrier
- 🟡 **Medium** — This persona can complete the task but with significant friction or risk of error
- 🟢 **Low** — Minor issues that create slight friction but do not prevent task completion
- ⚪ **None** — No relevant barriers detected for this persona on this screen

### Section 2 — Persona findings

One block per persona, ordered by impact (highest first). Personas with ⚪ None impact are listed at the end with a single line confirming no issues.

---

#### 🔴 Ali — Blind / Screen reader

**What Ali experiences on this screen:**
[2–3 sentence narrative of what Ali's screen reader would announce, what it would miss, and where Ali would get stuck. Written in present tense, grounded in the actual content of the screen.]

##### Design mode — Risk areas and watch list

| # | Area | Risk | What to get right |
|---|------|------|-------------------|
| 1 | [e.g. Pricing table] | [e.g. Table structure must be programmatic, not visual-only] | [e.g. Use `<th>` with `scope` attributes; ensure each cell's meaning is clear without visual context] |
| 2 | [e.g. Filter controls] | [e.g. Custom dropdowns must announce selection state] | [e.g. Use `aria-expanded`, `aria-selected`; announce changes with `aria-live`] |

##### Code mode — Findings

| # | Element | Issue | WCAG | Severity | Fix |
|---|---------|-------|------|----------|-----|
| 1 | [e.g. `<div class="price-table">`] | [e.g. Data table built with divs, no `<table>` structure, no headers] | 1.3.1 | Blocker | [e.g. Rebuild as semantic `<table>` with `<th scope="col">` on tier names and `<th scope="row">` on feature names] |
| 2 | [e.g. `<span class="filter-btn">`] | [e.g. Filter trigger is a `<span>` with click handler, no keyboard access, no role] | 2.1.1, 4.1.2 | Blocker | [e.g. Replace with `<button>`; or add `role="button"`, `tabindex="0"`, keydown handler for Enter/Space] |

---

*[Repeat for each persona with 🔴, 🟡, or 🟢 impact]*

---

For personas with **design mode**: each finding is a **risk area** — it names the part of the screen, describes why it's high-risk for that persona, and gives specific guidance on what to get right. This is not a bug report. It is a focused briefing that tells the designer "if you get this wrong, here's who it hurts and how."

For personas with **code mode**: each finding is a **concrete issue** — it names the element, describes the violation, references WCAG, rates severity, and prescribes a fix.

### Section 3 — Consolidated actions

A deduplicated, prioritised list of actions that addresses findings across all personas. Each action is tagged with every persona it benefits.

| Priority | Action | Personas affected | WCAG |
|----------|--------|-------------------|------|
| 1 | [e.g. Rebuild pricing table as semantic `<table>` with proper headers] | Ali, Shannon, Lei | 1.3.1 |
| 2 | [e.g. Replace filter `<span>` elements with `<button>` elements] | Ali, Sacha | 2.1.1, 4.1.2 |
| 3 | [e.g. Increase body text to minimum 16px; increase secondary label contrast to 4.5:1] | Bo, Lei, Shannon | 1.4.3, 1.4.12 |
| 4 | [e.g. Add plain-language equivalents alongside all percentage values in pricing] | Jesse | 1.3.1 (advisory) |
| 5 | [e.g. Ensure content reflows in a single column at 200% zoom] | Shannon, Lei | 1.4.10 |

### Section 4 — Score summary

> **Personas with no blocking issues:** [count] / 8
> **Personas with at least one blocker:** [list names]
> **Top priority action:** [action #1 from consolidated list]
> **Estimated persona coverage after fixes:** [e.g. "Addressing the top 3 actions resolves all 🔴 High findings and improves experience for 6 of 8 personas"]

---

## Anti-pattern guards

This prompt actively prevents the following review failures:

**Reporting only WCAG violations and missing the human story**
Every finding is framed through a specific persona's experience. The prompt never produces a finding that says "fails 1.3.1" without explaining who is affected and what they cannot do.

**False negatives on low-confidence personas**
For personas like Jesse (dyscalculia) and Jude (autism), the prompt does not report "no issues" simply because their barriers are harder to detect. Instead, it identifies content areas that intersect with their documented barriers and reports them as risk areas — even in code mode — because these barriers require human judgement, not automated detection.

**Treating all personas as equally affected**
The impact matrix prevents this. A screen with no audio content does not generate findings for Ashley. A screen with no form fields generates minimal findings for Ali on forms. The prompt only reports findings that are genuinely relevant to each persona's documented barriers.

**Conflating design intent with implementation reality**
In design mode, the prompt is explicit that findings are risks, not confirmed issues. In code mode, findings are confirmed by inspecting the actual markup. The prompt never says "this will fail" in design mode or "this might fail" in code mode.

**Skipping compound barriers**
Lei (older user, multiple conditions) exists specifically to catch compound effects. If body text is 14px (a minor issue for Bo), clickable areas are 36px (a minor issue for Sacha), and contrast is 4:1 (a minor issue for Shannon) — individually these might each be 🟢 Low, but for Lei they compound to 🔴 High. The prompt evaluates Lei's experience holistically, not criterion by criterion.

---

## Data threshold warning

If the input is too sparse to review meaningfully — for example, a screenshot of a single button with no context about the page it sits on — the prompt will display:

> **Thin input warning**
> The input provided doesn't give enough context for a meaningful persona review. A persona review needs to understand the full screen or flow — not just an isolated element. Before proceeding, the prompt needs: [specific list — e.g. what page this component appears on, what content surrounds it, what task the user is performing, whether there is media content on the page].

The prompt will not produce a review with fabricated context. Generic findings help no one.

---

## Saving & integrations

By default I output a Markdown file (and a .docx or SVG where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this prompt does not do

- It does not replace automated testing. Use axe, Lighthouse, or WAVE for programmatic WCAG scanning. This prompt catches what those tools miss — context, comprehension, cognitive load, and interaction patterns.
- It does not audit an entire site. It reviews one screen or component at a time. For a full-site audit, run this prompt on each key screen in the user journey.
- It does not generate annotations for engineering handoff. Use `a11y-annotator` for that.
- It does not generate acceptance criteria. Use `a11y-ac-writer` for that.
- It does not make accessibility decisions for you. It presents findings, but the designer or engineer decides what to prioritise and how to fix it. The prompt will push back if asked to downgrade a blocker, but the final call is human.

---

## Quality checklist

Before sharing the persona review report, confirm:

- [ ] Every persona has been assessed — including those with ⚪ None (explicitly confirming no issues is itself a finding)
- [ ] Impact levels are justified — each 🔴/🟡/🟢 rating has a clear, specific reason
- [ ] Design mode findings are framed as risks with guidance, not as confirmed bugs
- [ ] Code mode findings reference specific elements, WCAG criteria, and fixes
- [ ] Jesse and Jude are not false-negatives — content areas that intersect with their barriers are flagged even if no objective violation exists
- [ ] Lei's compound barriers are assessed holistically, not as isolated criteria
- [ ] The consolidated action list is deduplicated — no action appears twice because it affects two personas
- [ ] Every action in the consolidated list names every persona it helps
- [ ] The score summary accurately reflects the findings

---

## Carry-forward

The persona review report feeds directly into:
- `a11y-annotator` — findings from this review identify which components need annotation or re-annotation
- `a11y-ac-writer` — high-severity findings from code review become inputs for acceptance criteria on fix stories
- Sprint planning — the consolidated action list can be converted directly into stories, each pre-tagged with affected personas and WCAG references
- Design system documentation — recurring persona findings may indicate the need for a component-level accessibility spec update
