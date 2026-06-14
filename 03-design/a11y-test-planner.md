---
name: a11y-test-planner
stage: Design
activity: Accessibility testing
version: 1.0
tone: Technical — precise, standards-grounded, verification-ready
outputs: Accessibility test plan (.md + .docx) — manual test scenarios, automated tooling checklist, WCAG mapping, sign-off tracker
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# a11y-test-planner

A prompt for producing a structured accessibility test plan that bridges from design-side annotations to verified implementation. Maps the accessibility acceptance criteria to executable test scenarios, specifies what to test manually vs with automated tooling, and produces a sign-off record tied to WCAG success criteria.

---

## Purpose

Accessibility testing done as a last step — "run an automated scanner, fix the red things, ship it" — catches automated-detectable issues and misses the ones that matter most: keyboard navigation flows, screen reader reading order, focus management after state changes, and the experience for users who depend on assistive technology.

The gap between a passing automated scan and a genuinely accessible product is where the most significant accessibility failures live. This skill plans the full test — automated and manual — structured around the acceptance criteria that were defined in `a11y-ac-writer`, for the screens and states that were annotated in `a11y-annotator`. The result is a test plan that is executable, WCAG-mapped, and produces a sign-off with evidence.

---

## When to use

Use this skill during delivery, once the build is functionally stable and before the non-functional sign-off.

---

## Accepted input formats

1. `a11y-ac-writer` AI-ready `.md` — accessibility acceptance criteria (primary input)
2. `a11y-annotator` AI-ready `.md` — accessibility annotations per screen
3. `edge-case-mapper` output — error states and dynamic state changes that have accessibility implications
4. `screen-state-mapper` AI-ready `.md` — screen inventory
5. `a11y-persona-reviewer` AI-ready `.md` — assistive technology personas tested in design review

---

## How to use

### Step 1 — Provide inputs

Paste all available inputs.

### Step 2 — Test scope confirmation

> **Accessibility test scope**
>
> - **Screens in scope:** [From screen-state-mapper or a11y-annotator]
> - **Conformance standard:** WCAG 2.x AA (confirm the standard mandated in your jurisdiction — e.g. ADA/Section 508, EN 301 549, AODA — and the WCAG version it references)
> - **Assistive technologies to test:**
>   - Screen reader (desktop): NVDA + Firefox, VoiceOver + Safari
>   - Screen reader (mobile): TalkBack (Android), VoiceOver (iOS)
>   - Keyboard only
>   - Browser zoom (up to 400%)
>   - High Contrast mode
>
> Confirm or adjust the AT scope before the test plan is produced.

### Step 3 — Test approach

The skill structures the plan across two testing methods:

**Automated testing**
Tools: a browser-extension accessibility scanner (e.g. axe DevTools, WAVE) plus a built-in auditor (e.g. Lighthouse). Catches: missing alt text, contrast failures, missing form labels, duplicate IDs, invalid ARIA. Fast, consistent, but covers only ~30% of WCAG criteria.

**Manual testing**
Covers what automated tools miss: keyboard navigation flow, reading order, focus management, screen reader announcements, dynamic content updates, timeout handling with AT.

### Step 4 — Request outputs

- *"Give me the test plan"* — full plan in `.md`
- *"Give me the sign-off tracker"* — for use during execution
- *"Give me everything"*

---

## Output format

```markdown
# Accessibility test plan — [Initiative name]
[Date] · Tester: [Name / role] · Conformance standard: WCAG 2.x Level AA (per mandated standard)
Screens in scope: [n] · AT combinations: [n]

---

## Test scope

| Screen | States in scope | AT tested |
|--------|----------------|-----------|
| S[nn] — [Name] | Default, Error, Loading, Empty | Keyboard, NVDA+Firefox, VoiceOver+Safari, zoom |

---

## Automated testing checklist

Run for every screen before manual testing begins.

**Tools:** browser-extension accessibility scanner + built-in auditor
**Environment:** Staging — production-equivalent build

| Check | Tool | Screen | Pass ☐ / Fail ☐ | Notes |
|-------|------|--------|-----------------|-------|
| No critical accessibility violations | Scanner | S[nn] | | |
| No serious violations (or documented exceptions) | Scanner | S[nn] | | |
| Contrast ratio ≥ 4.5:1 (normal text) | Scanner / auditor | S[nn] | | |
| All images have alt text or are marked decorative | Scanner | S[nn] | | |
| All form inputs have associated labels | Scanner | S[nn] | | |
| Page has a unique, descriptive title | Scanner | S[nn] | | |
| Landmark regions are present and correctly labelled | Scanner | S[nn] | | |
| No duplicate IDs | Scanner | S[nn] | | |
| 400% zoom — no content lost or overlapping | Manual + auditor | S[nn] | | |

---

## Manual test scenarios

---

### M01 — Keyboard navigation — [Screen name] — default state

**WCAG criterion:** 2.1.1 Keyboard, 2.4.3 Focus Order, 2.4.7 Focus Visible
**Acceptance criterion reference:** [a11y-ac-writer — AC ref]
**AT combination:** Keyboard only (no mouse, no screen reader)

**Steps:**
1. Load the screen
2. Tab through all interactive elements — confirm each receives focus in a logical order
3. Confirm focus indicator is visible on every element
4. Use Enter/Space to activate each interactive element — confirm expected behaviour
5. Use Shift+Tab to navigate backwards — confirm order is reversed correctly
6. Confirm no keyboard trap — Tab can always move forward out of any component

**Expected result:** All interactive elements are reachable by keyboard. Focus order matches visual reading order. Focus indicator is clearly visible. No keyboard traps.

**Pass criteria:** All steps produce expected result. No step fails.

**Result:** ☐ Pass ☐ Fail ☐ Partial
**Notes / Defects:**

---

### M02 — Screen reader — [Screen name] — default state

**WCAG criterion:** 1.1.1 Non-text content, 1.3.1 Info and Relationships, 4.1.2 Name, Role, Value
**Acceptance criterion reference:** [a11y-ac-writer — AC ref]
**AT combination:** NVDA + Firefox (desktop)

**Steps:**
1. Load the screen with NVDA running
2. Use H to navigate by headings — confirm heading structure is correct and complete
3. Tab through interactive elements — confirm each is announced with: name, role, and state
4. Confirm form labels are announced when the input receives focus
5. Confirm error messages are associated with their inputs and announced on error
6. Confirm images have appropriate alt text or are announced as decorative

**Expected result:** All content is announced correctly. Heading structure is logical. Interactive elements have correct names and roles. Errors are announced.

**Result:** ☐ Pass ☐ Fail ☐ Partial
**Notes / Defects:**

---

### M03 — Dynamic content — [Screen name] — state change (e.g. loading → result)

**WCAG criterion:** 4.1.3 Status Messages, 1.3.1 Info and Relationships
**Acceptance criterion reference:** [a11y-ac-writer — AC ref]
**AT combination:** NVDA + Firefox, VoiceOver + Safari

**Steps:**
1. Trigger the state change (e.g. submit form — transition from loading to result state)
2. Confirm loading state is announced to screen reader users (not silent)
3. Confirm result state content is announced or focus moves to result — user is not left on the loading indicator
4. Confirm success or error message is announced — not just visually displayed

**Expected result:** State transitions are announced. Users are not left on a loading indicator without feedback. Results are communicated to screen reader users.

**Result:** ☐ Pass ☐ Fail ☐ Partial
**Notes / Defects:**

---

### M04 — Error recovery — [Screen name] — validation error state

**WCAG criterion:** 1.3.1, 3.3.1 Error Identification, 3.3.2 Labels or Instructions
**Acceptance criterion reference:** [a11y-ac-writer — AC ref]
**AT combination:** Keyboard, NVDA + Firefox

**Steps:**
1. Submit the form with an invalid field
2. Confirm focus moves to the error summary or the first invalid field
3. Confirm each error message is associated with its input (programmatically — not just visually adjacent)
4. Confirm the error message is announced when the field receives focus
5. Confirm the error message describes what went wrong and how to fix it — not just "invalid"

**Result:** ☐ Pass ☐ Fail ☐ Partial
**Notes / Defects:**

---

[Repeat manual scenarios for each screen and key state — add scenarios for any edge cases from edge-case-mapper with AT implications]

---

## Sign-off tracker

| Screen | Automated | Keyboard | NVDA+Firefox | VoiceOver+Safari | Mobile AT | Signed off |
|--------|-----------|----------|--------------|------------------|-----------|-----------|
| S[nn] — [Name] | ☐ Pass ☐ Fail | ☐ | ☐ | ☐ | ☐ | ☐ |

**Accessibility sign-off** — by signing, I confirm that the above test scenarios have been executed and all WCAG Level AA criteria in scope (per the mandated standard) have been verified.

| Name | Role | Date |
|------|------|------|
| [Name] | [QA / Designer / Engineer] | |

---

## Outstanding accessibility defects

| # | Defect | WCAG criterion | Screen | Severity | Assigned to | Status |
|---|--------|---------------|--------|----------|-------------|--------|
| 1 | [Description] | [Criterion] | [Screen] | [P1–P4] | [Engineer] | [Open] |

**Sign-off gate:** All P1 and P2 accessibility defects must be resolved before sign-off. P1 defects are WCAG Level AA failures that affect core user tasks.
```

---

## Bias guards

**Automated testing as complete testing**
An automated scan with no violations does not mean the product is accessible. Automated tools detect approximately 30% of WCAG criteria. The manual testing scenarios in this plan cover the criteria that automated tools cannot check — keyboard navigation, reading order, focus management, screen reader announcements.

**Single AT combination**
Testing with one screen reader on one browser is not comprehensive. NVDA/Firefox and VoiceOver/Safari behave differently. Both are required. Mobile AT (TalkBack, VoiceOver iOS) is required if the product is accessed on mobile.

**Annotation ≠ implementation**
A screen with complete accessibility annotations has documented what should be implemented. This plan verifies that it was implemented correctly. Do not sign off based on annotations alone.

---

## Data threshold warning

**If no `a11y-ac-writer` output is available:** The skill will generate scenarios based on WCAG Level AA requirements for the screen types described. The scenarios will be less precise without specific acceptance criteria to map to.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not audit the design for accessibility — use `a11y-annotator` and `a11y-persona-reviewer` for that
- It does not write accessibility acceptance criteria — use `a11y-ac-writer` for that
- It does not test performance or functional behaviour

---

## Quality checklist

- [ ] Every screen has both automated and manual test coverage
- [ ] Manual scenarios cover keyboard, screen reader, dynamic content, and error recovery
- [ ] At least two AT combinations have been tested (NVDA+Firefox and VoiceOver+Safari)
- [ ] Mobile AT tested if the product is accessed on mobile
- [ ] All WCAG Level AA criteria relevant to the screens in scope are addressed (per the mandated standard)
- [ ] Sign-off gate is confirmed — P1/P2 defects resolved before sign-off

---

## Carry-forward

The accessibility test plan and sign-off feed into:
- Non-functional sign-off — accessibility testing is a non-functional sign-off requirement
- `launch-plan-definer` operational readiness checklist — accessibility sign-off is a launch gate
- Post-launch monitoring: accessibility defects deferred post-launch feed into the monitoring backlog
