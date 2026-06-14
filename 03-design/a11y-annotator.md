---
name: a11y-annotator
stage: Design
activity: Generate accessibility annotations for design handoff
version: 1.0
tone: Analyst — precise, technical, no ambiguity
outputs: Structured annotation spec (human-readable) + dev handoff notes
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# a11y-annotator

A prompt for generating complete, engineer-ready accessibility annotations from a component or screen description. Covers ARIA roles, labels, states, keyboard interactions, focus management, screen reader announcements, and WCAG success criteria references — in a format that can be pasted directly into a Figma annotation layer or attached to a Jira story.

---

## Purpose

Accessibility annotations are the most consistently skipped or underdone part of design handoff. Designers either annotate nothing and leave engineering to guess, or annotate only the obvious things — alt text, maybe a label — and miss focus management, keyboard interactions, error states, and live region announcements entirely.

This prompt fills that gap. It takes a component description and works through every annotation category methodically, producing a complete spec the engineer can implement without a back-and-forth. It does not assume — if it doesn't have enough information to annotate something correctly, it asks before guessing.

This sits at the Design–Build boundary. It is written by a designer or PM during the design phase and handed to engineering as part of the story. It is not a QA checklist — that is what `a11y-ac-writer` produces.

---

## When to use

Use this prompt when:
- A component or screen is ready for handoff and needs accessibility annotations before engineering picks it up
- An existing component is being significantly updated and annotations need to be refreshed
- A design review has flagged that annotations are missing or incomplete
- Engineering has raised an accessibility question during build that reveals annotations were never done

Do not use this prompt to check whether a built component passes accessibility requirements. Use `a11y-ac-writer` to write the acceptance criteria, and test against those in QA.

---

## Accepted input formats

**1. Component description (text)**
Describe what the component is, what it does, and how a user interacts with it. Plain language is fine. You do not need to know the ARIA roles — that is what this prompt produces.

**2. Design notes or spec copy**
Paste in existing design notes, a Figma layer description, or a product spec section. The prompt will extract what it needs and ask for what is missing.

**3. Uploaded screenshot or design file export**
Share a screenshot or exported image of the component. The prompt will describe what it sees and confirm its interpretation before annotating.

**4. User story**
If you are annotating to support a specific user story, paste it in. The prompt will use the story statement and requirements to orient the annotation toward the intended behaviour.

At minimum, the prompt needs: what the component is, what it does, and what interactions it supports. If any of these are unclear, it will ask before proceeding.

---

## How to use

### Step 1 — Provide your input
Paste a description, design notes, a screenshot, or a user story. The prompt will read everything before responding.

### Step 2 — Confirm inferred context

The prompt reads the input and presents the following for confirmation before annotating:

> **Inferred context — please confirm or correct**
>
> - **Component type:** [e.g. Modal dialog / Form / Navigation / Data table / Card / Dropdown / Toggle]
> - **Primary interaction:** [e.g. Opens on button click, dismisses on Escape or close button]
> - **User goal:** [e.g. Complete a form and submit / Select from a list of options]
> - **States detected:** [e.g. Default, open, closed, error, disabled, loading]
> - **Context:** [e.g. Appears inline / Overlays the page / Part of a multi-step flow]
> - **Content type:** [e.g. Text only / Contains images / Contains form fields / Contains interactive controls]
>
> Confirm with *"correct"* or correct any field before the prompt proceeds.

### Step 3 — Choose annotation scope

Select what you need annotated:

| Option | What it covers |
|--------|---------------|
| **Full annotation** | All categories — ARIA roles, labels, states, keyboard, focus, screen reader, images, forms, colour |
| **Interaction only** | Keyboard interactions, focus management, and ARIA states — for components where the structure is already annotated |
| **Screen reader only** | What gets announced, when, and how — for teams who handle ARIA roles in code and need to know the expected reading experience |
| **Form fields only** | Label associations, hint text, error messages, required indicators — for form-heavy screens |

If unsure, select Full annotation.

### Step 4 — Review and correct
The prompt produces a draft annotation set. You can:
- Remove annotations that don't apply
- Add interactions the prompt missed
- Ask for a specific annotation to be explained or expanded

The annotation set is not final until you confirm it.

### Step 5 — Request output format
Once confirmed, request the format you need:
- *"Give me the Figma annotation copy"* — formatted for pasting into annotation layers
- *"Give me the dev handoff notes"* — formatted as a structured spec for the story description or workspace page
- *"Give me both"*

---

## Output format

### Figma annotation copy

Formatted as numbered annotations you can reference on the design layer. Each annotation is self-contained — the engineer can read it without needing to cross-reference other documents.

---

**Accessibility annotations — [Component name]**
*WCAG 2.2 AA · [Date]*

---

**[1] Role**
`role="[value]"` — [Plain-language explanation of what this tells assistive technology and why this role is correct for this component.]

**[2] Label**
`aria-label="[value]"` — [What the label says and why. If using `aria-labelledby`, reference the element ID and explain the relationship.]

**[3] Description** *(if applicable)*
`aria-describedby="[element-id]"` — [What the description provides that the label doesn't. Typically: hint text, error messages, or supplementary context.]

**[4] States**
- Expanded: `aria-expanded="true"` — [When this state applies and what triggers it]
- Collapsed: `aria-expanded="false"` — [When this state applies]
- Disabled: `aria-disabled="true"` — [If applicable — when and why]
- [Additional states as applicable]

**[5] Keyboard interactions**

| Key | Action |
|-----|--------|
| Tab | [What happens] |
| Shift + Tab | [What happens] |
| Enter | [What happens] |
| Space | [What happens — note if different from Enter] |
| Arrow keys | [If applicable — which directions, what they do] |
| Escape | [What happens — especially for modals, dropdowns, overlays] |
| Home / End | [If applicable] |

**[6] Focus management**
- On open: Focus moves to [element] — [why this element, not another]
- On close: Focus returns to [the element that triggered the open] — [exceptions if any]
- Focus trap: [Yes / No] — [If yes: which elements are included in the trap and why]
- Focus order: [Describe the intended tab sequence through the component if non-obvious]

**[7] Screen reader announcements**
- On open: "[Exact text or pattern a screen reader should announce]" — [what triggers this]
- On state change: "[What gets announced]" — [what triggers this]
- On error: "[Exact error announcement pattern]" — [note: use `aria-live="assertive"` for errors that require immediate attention]
- On loading/async: "[Loading state announcement]" — [use `aria-live="polite"` for non-critical updates]
- On completion: "[Confirmation announcement]"

**[8] Images** *(if applicable)*
- Decorative images: `alt=""` — [which images are decorative and why]
- Informative images: `alt="[descriptive text]"` — [what the alt text should convey; note: do not describe the image literally if the meaning is conveyed by surrounding text]
- Functional images (e.g. icon buttons): `alt="[action name]"` or `aria-label="[action name]"` on the button

**[9] Form fields** *(if applicable)*
- Label: `<label for="[id]">` or `aria-labelledby` — [association method and why]
- Required: `aria-required="true"` — [do not rely on colour or asterisk alone; the requirement must be programmatically determinable]
- Hint text: `aria-describedby="[hint-id]"` — [hint text element ID]
- Inline error: `aria-describedby="[error-id]"`, `aria-invalid="true"`, `role="alert"` on the error container — [error message must be associated with the field, not just displayed near it]
- Grouping: `<fieldset>` and `<legend>` — [when to use, with the group label text]

**[10] Colour and contrast** *(flags only — not a substitute for a contrast check)*
- Text: [Flag any text that appears to be at risk of failing 4.5:1 — check with a contrast tool]
- Large text (18pt+ or 14pt+ bold): [Flag — minimum ratio is 3:1]
- Interactive elements: [Flag any non-text interactive element that may not meet 3:1 non-text contrast]
- Focus indicator: [Confirm the focus ring is visible against the background — minimum 3:1]

---

**WCAG success criteria reference**

| Annotation | WCAG criterion | Level |
|-----------|---------------|-------|
| Role | 4.1.2 Name, Role, Value | AA |
| Label | 4.1.2 Name, Role, Value | AA |
| Keyboard | 2.1.1 Keyboard | A |
| Focus management | 2.4.3 Focus Order | A |
| Focus visible | 2.4.7 Focus Visible | AA |
| Focus trap (modals) | 2.1.2 No Keyboard Trap | A |
| Screen reader announcements | 4.1.3 Status Messages | AA |
| Images | 1.1.1 Non-text Content | A |
| Form labels | 1.3.1 Info and Relationships | A |
| Error identification | 3.3.1 Error Identification | A |
| Error suggestion | 3.3.3 Error Suggestion | AA |
| Colour contrast (text) | 1.4.3 Contrast (Minimum) | AA |
| Colour contrast (non-text) | 1.4.11 Non-text Contrast | AA |

---

### Dev handoff notes

A companion document for the story or workspace page. Contains the same annotation content formatted as a technical specification with implementation notes, not as design-layer copy.

Includes:
- Component name and story reference
- Full annotation set in structured format
- Implementation notes per annotation (e.g. "use a native `<button>` element rather than a `<div>` with `role="button"` — the native element provides keyboard behaviour without additional scripting")
- Anti-patterns to avoid, specific to this component type
- WCAG success criteria table

Request this output with: *"Give me the dev handoff notes"*

---

## Anti-pattern guards

This prompt actively flags the following implementation errors before they reach engineering:

**`role="button"` on a non-button element**
If the component description suggests an interactive element that could be a native `<button>`, the prompt will recommend the native element and explain why — native buttons provide keyboard focus, Enter and Space activation, and `role="button"` semantics without any additional scripting.

**Missing focus trap on modals**
If the component is a modal, dialog, or overlay, the prompt will always annotate focus trap behaviour. A modal without a focus trap allows keyboard users to interact with content behind it, which fails WCAG 2.1.2.

**Placeholder text used as a label**
If the description mentions placeholder text as the field's identifier, the prompt will flag this. Placeholders disappear on input, have insufficient contrast in most browsers, and are not reliably announced by screen readers. A visible label is required.

**`aria-label` that duplicates visible text**
If a label annotation would duplicate text already visible on screen, the prompt will recommend `aria-labelledby` referencing the visible text element instead — it stays in sync automatically and avoids maintaining two separate strings.

**Generic link and button text**
If the description includes interactive elements with non-descriptive labels ("Click here", "Learn more", "Submit"), the prompt will flag these and suggest descriptive alternatives. WCAG 2.4.6 (Headings and Labels) and 2.4.9 (Link Purpose) require that the purpose is clear from the label alone.

**Colour used as the only means of conveying information**
If the description relies on colour alone to communicate status (e.g. "red means error, green means success"), the prompt will flag this against WCAG 1.4.1 and recommend an additional non-colour indicator (icon, text label, pattern).

**`aria-live` on a component that doesn't need it**
Overuse of `aria-live` creates a noisy screen reader experience. The prompt will only annotate live regions where dynamic content updates need to be announced, and will specify `polite` vs `assertive` correctly based on the urgency of the update.

---

## Data threshold warning

If the component description is too sparse to annotate accurately — for example, "a button" with no context about what it does or where it appears — the prompt will display the following before proceeding:

> **Thin description warning**
> The component description provided is minimal. Annotations generated from this level of detail will be generic rather than accurate. Before proceeding, the prompt needs: [specific list of what is missing — e.g. what the button does, what state it is in, what happens when it is activated, whether it is inside a larger interactive component]. Please provide this before the prompt annotates.

The prompt will not generate placeholder annotations. Vague annotations give engineers a false sense of coverage and are worse than no annotations.

---

## Saving & integrations

By default I output a Markdown file (and a .docx or SVG where this skill notes it) you can save or share. The numbered annotation copy is meant to attach to your design layer or story — I keep it in a paste-ready format.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this prompt does not do

- It does not test whether the built component is accessible. Annotations specify the intended behaviour — testing against those annotations is a QA and engineering responsibility.
- It does not replace a manual accessibility audit. Annotations define what should be built. An audit determines whether what was built matches.
- It does not generate acceptance criteria. That is `a11y-ac-writer`.
- It does not check colour contrast values directly. It flags elements at risk and directs the designer to check with a contrast tool.
- It does not cover every WCAG success criterion for every possible component. It covers the criteria most commonly violated in the component types it annotates.
- It does not replace human judgement. The designer is responsible for reviewing the annotations against the actual design before handing off.

---

## Quality checklist

Before handing off annotations to engineering, confirm:

- [ ] Every interactive element has a role, label, and keyboard behaviour annotated
- [ ] Focus management is specified — where focus goes on open, on close, and in what order
- [ ] Every state (open, closed, error, disabled, loading) is annotated, not just the default state
- [ ] Screen reader announcements are specified for every dynamic update, not just the initial render
- [ ] Every image has alt text guidance — decorative images are explicitly marked `alt=""`
- [ ] Every form field has its label association, required status, hint text, and error state annotated
- [ ] No annotation relies on colour alone to communicate anything
- [ ] WCAG success criteria are referenced for each annotation
- [ ] Anti-patterns have been reviewed and are not present in the design

---

## Carry-forward

The annotation set from this prompt feeds directly into:
- `a11y-ac-writer` — to generate Gherkin acceptance criteria that verify the annotated behaviour is correctly implemented
- Engineering story description — paste the dev handoff notes directly into the story
- Design system documentation — if this component is being added to the design system, the annotation set becomes part of the component specification
