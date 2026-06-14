---
name: a11y-ac-writer
stage: Build
activity: Write accessibility acceptance criteria
version: 1.0
tone: Analyst — precise, technical, testable
outputs: Gherkin AC scenarios (human-readable .md) + story append
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# a11y-ac-writer

A prompt for generating complete, testable accessibility acceptance criteria in Gherkin format — covering keyboard navigation, screen reader compatibility, focus management, colour contrast, touch targets, and error states. Designed to slot directly into the backlog format produced by `story-writer`.

---

## Purpose

Accessibility acceptance criteria are almost always missing, vague, or written as a single catch-all scenario that offers no real coverage. Stories pass QA with no accessibility evidence because the criteria never specified what "accessible" means for that component.

This prompt closes that gap. It takes a component description or an `a11y-annotator` output and writes Gherkin scenarios that are specific enough to be tested — by a human, an automated tool, or an assistive technology. Every scenario maps to a WCAG success criterion. Every scenario has a clear Given, When, Then that a QA engineer or developer can execute without interpretation.

It does not write generic accessibility scenarios. "Given I am a screen reader user, When I use the component, Then it is accessible" is not a scenario — it is an aspiration. This prompt writes criteria that can fail.

---

## When to use

Use this prompt when:
- A story has been written by `story-writer` and is missing accessibility acceptance criteria
- A component is ready for engineering and needs accessibility criteria before refinement
- Accessibility criteria have been written but are too vague to test against
- `a11y-annotator` output exists and needs to be translated into testable criteria

Do not use this prompt to generate accessibility annotations. Use `a11y-annotator` for that. This prompt converts the intended accessibility behaviour into criteria that verify whether the built component matches the annotation.

The typical sequence is: `a11y-annotator` → `a11y-ac-writer` → `story-writer` (to append criteria to the story).

---

## Accepted input formats

**1. `a11y-annotator` output**
Paste the annotation set from `a11y-annotator`. This is the preferred input — the annotations specify the intended behaviour precisely, and this prompt converts that specification into testable criteria.

**2. Component description**
Describe the component, what it does, and how it is interacted with. The prompt will infer the accessibility requirements and generate criteria from that inference. It will ask before assuming anything non-obvious.

**3. User story**
Paste the story from `story-writer`. The prompt will extract the component context and requirements, then write accessibility criteria to append to the story.

**4. Screenshot or design export**
Share a screenshot or design export. The prompt will describe what it sees, confirm its interpretation, and generate criteria from that.

At minimum, the prompt needs to understand: what the component is, what interactions it supports, and what states it can be in. If any of these are unclear, it will ask.

---

## How to use

### Step 1 — Provide your input
Paste the `a11y-annotator` output, component description, user story, or share a screenshot. The prompt will read everything before responding.

### Step 2 — Confirm inferred context

The prompt presents the following for confirmation before writing criteria:

> **Inferred context — please confirm or correct**
>
> - **Component type:** [e.g. Modal dialog / Dropdown / Form / Navigation / Card / Toggle]
> - **Interactions supported:** [e.g. Keyboard activation, form submission, drag-and-drop]
> - **States detected:** [e.g. Default, open, closed, error, disabled, loading, focus]
> - **Coverage scope selected:** [Derived from input — see Step 3]
> - **Source input:** [Annotation set / Component description / User story / Screenshot]
>
> Confirm with *"correct"* or correct any field before the prompt proceeds.

### Step 3 — Select coverage scope

Choose what the criteria should cover. If you are using an `a11y-annotator` output, the prompt will infer the scope automatically.

| Scope | What it covers |
|-------|---------------|
| **Full** | All six categories: keyboard, screen reader, focus, contrast, touch targets, error states |
| **Keyboard and focus** | Tab order, keyboard activation, focus management, focus visibility |
| **Screen reader** | Announcement content, ARIA roles, labels, state changes, live regions |
| **Forms** | Label association, required indicators, hint text, inline error messages |
| **Visual** | Colour contrast, focus indicator visibility, touch target size |
| **Error states** | Error identification, error messages, recovery guidance |

If unsure, select Full.

### Step 4 — Review draft criteria
The prompt produces a draft set of Gherkin scenarios. You can:
- Remove scenarios that don't apply to this component
- Ask for additional scenarios for states the prompt missed
- Ask for a scenario to be made more or less specific
- Request that criteria be grouped differently

The criteria are not final until you confirm them.

### Step 5 — Request output format
Once confirmed:
- *"Give me the .md"* — standalone accessibility criteria document
- *"Give me the story append"* — formatted to paste directly into the story description produced by `story-writer`
- *"Give me both"*

---

## Output format

### Accessibility acceptance criteria

Each scenario is written in standard Gherkin and includes the WCAG success criterion it maps to.

---

**Accessibility acceptance criteria — [Component name]**
*WCAG 2.2 AA · [Date]*

---

#### Keyboard navigation

```gherkin
Scenario: All interactive elements are reachable by keyboard
  Given I am navigating using a keyboard only
  When I press Tab to move through the [component name]
  Then focus moves to every interactive element in the correct sequence
  And no element that is visually interactive is skipped
  And focus does not move to any element that is not interactive

# WCAG 2.1.1 Keyboard (A)
```

```gherkin
Scenario: Primary action can be activated by keyboard
  Given I am a keyboard user and focus is on [primary interactive element]
  When I press Enter
  Then [expected action] is triggered
  And the result is the same as clicking with a mouse

# WCAG 2.1.1 Keyboard (A)
```

```gherkin
Scenario: Space activates toggle or button where applicable
  Given I am a keyboard user and focus is on [toggle / button]
  When I press Space
  Then [expected toggle state or action] occurs
  And the state change is consistent with pressing Enter

# WCAG 2.1.1 Keyboard (A)
```

```gherkin
Scenario: Escape dismisses overlays and menus
  Given I have opened [modal / dropdown / tooltip] using a keyboard
  When I press Escape
  Then the [overlay / menu] closes
  And focus returns to the element that triggered the open

# WCAG 2.1.2 No Keyboard Trap (A)
```

---

#### Focus management

```gherkin
Scenario: Focus is visible at all times
  Given I am navigating using a keyboard
  When focus moves to any element in the [component name]
  Then a visible focus indicator is shown on that element
  And the focus indicator has a contrast ratio of at least 3:1 against the adjacent background

# WCAG 2.4.7 Focus Visible (AA) · 2.4.11 Focus Appearance (AA)
```

```gherkin
Scenario: Focus moves to the correct element on open
  Given [component name] is closed
  When I open it using a keyboard
  Then focus moves to [first interactive element / heading / close button]
  And focus does not remain on the triggering element

# WCAG 2.4.3 Focus Order (A)
```

```gherkin
Scenario: Focus returns correctly on close
  Given [component name] is open and I activated it from [trigger element]
  When I close it using [Escape / close button / completing the action]
  Then focus returns to [the element that triggered the open]
  And no focus is lost or sent to the top of the page

# WCAG 2.4.3 Focus Order (A)
```

```gherkin
Scenario: Focus is trapped within modal while open
  Given a modal dialog is open
  When I press Tab repeatedly
  Then focus cycles only through the interactive elements within the modal
  And focus does not reach any element behind the modal overlay

# WCAG 2.1.2 No Keyboard Trap (A)
```

---

#### Screen reader

```gherkin
Scenario: Component role is correctly announced
  Given I am using a screen reader and navigate to [component name]
  When focus lands on or within the component
  Then the screen reader announces the correct role (e.g. "dialog", "menu", "listbox", "button")
  And the announcement is consistent across [NVDA+Chrome / JAWS+Chrome / VoiceOver+Safari]

# WCAG 4.1.2 Name, Role, Value (AA)
```

```gherkin
Scenario: Accessible name is announced with the component
  Given I am using a screen reader and navigate to [component name]
  When focus lands on [interactive element]
  Then the screen reader announces "[expected accessible name]"
  And the name is meaningful in isolation — not "button" or "link" without context

# WCAG 4.1.2 Name, Role, Value (AA) · 2.4.6 Headings and Labels (AA)
```

```gherkin
Scenario: State changes are announced without requiring focus movement
  Given I am using a screen reader and [component name] is in [initial state]
  When [action occurs that changes the state]
  Then the screen reader announces the new state (e.g. "expanded", "selected", "loading", "error")
  And the announcement occurs without the user moving focus manually

# WCAG 4.1.3 Status Messages (AA)
```

```gherkin
Scenario: Dynamic content updates are announced appropriately
  Given I am using a screen reader and content within [component] updates asynchronously
  When the update completes
  Then the screen reader announces the update using an appropriate live region
  And the announcement does not interrupt a screen reader that is currently reading

# WCAG 4.1.3 Status Messages (AA)
```

---

#### Forms

```gherkin
Scenario: Form field label is programmatically associated
  Given I am using a screen reader and navigate to [form field]
  When focus lands on the field
  Then the screen reader announces the field label before the field type
  And the label is still announced after the user has typed in the field

# WCAG 1.3.1 Info and Relationships (A) · 4.1.2 Name, Role, Value (AA)
```

```gherkin
Scenario: Required fields are identified without relying on colour alone
  Given [form field] is required
  When a screen reader user navigates to it
  Then the required status is announced (e.g. "required" or "star required")
  And the required indicator is not communicated by colour or asterisk alone

# WCAG 1.4.1 Use of Colour (A) · 3.3.2 Labels or Instructions (A)
```

```gherkin
Scenario: Inline error message is associated with the field that caused it
  Given [form field] contains invalid input
  When the user attempts to submit or moves focus away
  Then an error message appears adjacent to the field
  And the error is announced by a screen reader when focus moves to the field
  And the error message describes what is wrong and how to fix it

# WCAG 3.3.1 Error Identification (A) · 3.3.3 Error Suggestion (AA)
```

```gherkin
Scenario: Hint text is available to screen reader users before they input
  Given [form field] has hint text describing the expected format or constraints
  When a screen reader user navigates to the field
  Then the hint text is announced after the label and before the field type
  And the hint text is not only visible on hover or focus

# WCAG 3.3.2 Labels or Instructions (A)
```

---

#### Colour and contrast

```gherkin
Scenario: Body text meets minimum contrast ratio
  Given [component name] contains text at a font size below 18pt (or 14pt bold)
  When a contrast ratio check is performed against the background
  Then the contrast ratio is at least 4.5:1 in all states (default, hover, focus, disabled)

# WCAG 1.4.3 Contrast Minimum (AA)
```

```gherkin
Scenario: Large text meets minimum contrast ratio
  Given [component name] contains text at 18pt or larger (or 14pt bold or larger)
  When a contrast ratio check is performed against the background
  Then the contrast ratio is at least 3:1 in all states

# WCAG 1.4.3 Contrast Minimum (AA)
```

```gherkin
Scenario: Non-text interactive elements meet minimum contrast
  Given [component name] contains non-text interactive elements (e.g. icons, input borders, toggle tracks)
  When a contrast ratio check is performed against the adjacent background
  Then the contrast ratio is at least 3:1 in default and focus states
  And contrast does not drop below 3:1 in hover or active states

# WCAG 1.4.11 Non-text Contrast (AA)
```

```gherkin
Scenario: Information is not conveyed by colour alone
  Given [component name] communicates status, error, or category information
  When colour is removed (e.g. viewed in greyscale)
  Then the same information is still conveyed through text, icon, or pattern
  And no meaning is lost

# WCAG 1.4.1 Use of Colour (A)
```

---

#### Touch targets

```gherkin
Scenario: Interactive elements meet minimum touch target size
  Given I am using a touch device and [component name] contains interactive elements
  When I inspect the touch target size of each interactive element
  Then every target is at least 24×24 CSS pixels
  And the preferred target size is 44×44 CSS pixels or the element is spaced to avoid accidental activation

# WCAG 2.5.8 Target Size Minimum (AA)
```

```gherkin
Scenario: Touch targets have sufficient spacing
  Given [component name] contains multiple adjacent interactive elements
  When I measure the spacing between targets
  Then adjacent targets are spaced at least 24px apart
  Or each target is at least 44×44 CSS pixels

# WCAG 2.5.8 Target Size Minimum (AA)
```

---

#### Error states

```gherkin
Scenario: Error state is communicated to all users
  Given an error occurs within [component name]
  When the error state is presented
  Then the error is communicated by at least two of: text, icon, pattern (not colour alone)
  And the error state is announced by a screen reader without requiring the user to navigate to it

# WCAG 1.4.1 Use of Colour (A) · 3.3.1 Error Identification (A)
```

```gherkin
Scenario: Error recovery guidance is provided
  Given a validation error has occurred on [form / action]
  When the error message is displayed
  Then the message describes what is wrong in plain language
  And the message describes how to correct it
  And the message does not use technical or jargon language

# WCAG 3.3.3 Error Suggestion (AA)
```

```gherkin
Scenario: Focus moves to the first error on form submission failure
  Given a form has been submitted with one or more validation errors
  When the page responds to the submission
  Then focus moves to the first field with an error, or to an error summary at the top of the form
  And the error summary (if used) lists all errors as links that move focus to the relevant field

# WCAG 3.3.1 Error Identification (A) · 2.4.3 Focus Order (A)
```

---

### Jira story append

Formatted to paste directly into a `story-writer` story. Add as a new section at the end of the story's acceptance criteria block.

```
**Accessibility acceptance criteria**
[WCAG 2.2 AA]

[Paste confirmed Gherkin scenarios here, one per code block, each with its WCAG reference as a comment]
```

---

## Anti-pattern guards

This prompt flags and rewrites the following before producing output:

**Generic accessibility scenarios**
"Given the user is on the page, When they use the component, Then it is accessible" is not testable. The prompt will replace these with specific scenarios that can pass or fail.

**WCAG criteria cited without testable conditions**
Citing "WCAG 1.3.1" as an acceptance criterion is not a scenario. The prompt writes the specific condition, action, and expected outcome that maps to that criterion.

**"Meets WCAG AA" as a single criterion**
This cannot be tested as a single scenario. The prompt decomposes it into the specific criteria relevant to the component.

**Scenarios written only for the happy path**
Accessibility failures almost always occur in error states, edge cases, and non-default states. If a draft only has default-state scenarios, the prompt will flag this and generate additional scenarios for error, disabled, and loading states.

**Missing assistive technology combinations**
The prompt specifies the screen reader and browser combination for each announcement scenario. "Screen reader announces X" is not specific enough — different combinations behave differently.

---

## Data threshold warning

If the component description is too sparse to write specific scenarios — for example, "a form" with no fields, states, or interactions described — the prompt will display:

> **Thin input warning**
> The component description is insufficient to write testable accessibility criteria. The following information is needed before writing: [specific list — e.g. what fields the form contains, what the error states are, whether any fields are conditionally required]. Please provide this before continuing.

The prompt will not write placeholder scenarios. Generic criteria are worse than no criteria — they create the appearance of coverage without any.

---

## Saving & integrations

By default I output a Markdown file (and a .docx or SVG where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this prompt does not do

- It does not test the built component. These are criteria to test against — not a test report.
- It does not replace a manual accessibility audit. The criteria define what should be true. An audit determines whether it is true.
- It does not generate annotations. Use `a11y-annotator` for annotations. Use this prompt to convert annotations into testable criteria.
- It does not cover every WCAG criterion for every possible component. It covers the criteria most commonly violated in the component type being tested.
- It does not replace human judgement. QA engineers should review criteria before testing — some scenarios may need to be adjusted for specific implementation details.

---

## Quality checklist

Before adding criteria to a story, confirm:

- [ ] Every interactive element has at least one keyboard scenario
- [ ] Every dynamic state change has a screen reader announcement scenario
- [ ] Every form field has label association, required status, hint text, and error state scenarios
- [ ] No scenario relies on colour alone — all visual criteria have non-colour alternatives
- [ ] Touch target scenarios are included for any component that will be used on mobile
- [ ] Every scenario maps to a specific WCAG success criterion
- [ ] No scenario uses "accessible" or "WCAG compliant" as the expected outcome — all outcomes are observable and specific

---

## Carry-forward

The accessibility criteria from this prompt feed directly into:
- `story-writer` — paste into the story's acceptance criteria section before refinement
- QA test plan — criteria are written to be executable in a test plan without modification
- Design system documentation — if this component is part of the design system, the criteria become part of the component specification
