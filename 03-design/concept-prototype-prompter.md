---
name: concept-prototype-prompter
stage: Design
activity: Concept prototype
version: 1.0
tone: Precise — structured, specific, Figma Make-ready
outputs: Figma Make prompt(s) + prototype brief + AI-ready .md
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# concept-prototype-prompter

A skill for producing a structured, validation-ready prompt for Figma Make. Takes the confirmed concept direction, user profile, and use cases as inputs and produces a prompt specific enough that the resulting prototype can be used directly in a moderated customer validation session — not just reacted to as a static wireframe.

---

## Purpose

There is a meaningful difference between a wireframe that represents an idea and a prototype that can be used to test one. A wireframe prompt asks Figma Make to show what something looks like. A validation prototype prompt asks it to produce something a participant can interact with — navigating between screens, completing a task, encountering an error state — well enough that their behaviour reveals something real.

This skill produces the second kind. It is not a general-purpose design tool. It is specifically designed for the customer validation stage, where the prototype needs to be realistic enough that a participant's interaction is meaningful, but not so polished that it takes weeks to produce.

It pairs with `customer-validator`, which uses the prototype as the test artefact. The prototype brief produced here becomes an input to that skill.

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what it is, in a line
3. **Target users** — who they are and the situation they're in
4. **What concept is being prototyped** — the solution direction this prototype tests
5. **Prototyping tool** — Figma Make by default; tell me if you're using something else

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `concept-prototype-prompter--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## When to use

Use this skill when:
- A concept direction has been confirmed through Define-stage outputs
- The team is preparing for customer validation sessions and needs a prototype participants can interact with
- The prototype needs to cover a specific user journey or task scenario — not just a single screen

Do not use this skill for early exploratory wireframing. That is `ai-wireframe-prompter`, used earlier for exploratory work. This skill produces prompts for validation-stage prototypes — higher fidelity, interaction-aware, task-oriented.

Do not use this skill if the concept direction is still open. A prototype built on an unconfirmed concept wastes participant time and produces misleading findings. Confirm the concept direction through `concept-pressure-tester` and `product-one-pager` first.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from any combination of:
- `product-one-pager` — confirmed solution direction, target behaviour change, scope
- `user-profile-definer` — user context, goals, frustrations, use cases
- `user-needs-documenter` — user needs, constraints, regulatory context
- `concept-pressure-tester` — what was validated about the concept, what remains open

**2. Concept description**
Describe the concept, the user, and the key tasks the prototype needs to support. The skill will ask clarifying questions before building the prompt.

**3. Existing sketches or wireframes**
Describe what you already have — rough sketches, low-fidelity frames, or a whiteboard session captured in notes. The skill will extract the relevant context and build from it.

At minimum, the skill needs: what the prototype is for, who will use it in the session, and what task(s) it needs to support. It will not produce a prompt without these.

---

## How to use

### Step 1 — Provide your inputs
Paste upstream outputs or describe the concept and user. The skill reads everything before responding.

### Step 2 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Concept:** [What is being prototyped — plain language]
> - **User:** [Who will interact with the prototype in the session]
> - **Primary task(s):** [What the participant needs to be able to do in the prototype — the core journey]
> - **Key screens or states required:** [Inferred from the concept and use cases]
> - **Constraints to observe:** [Regulatory, accessibility, brand — from user-needs-documenter if available]
> - **What the prototype must not include:** [Inferred from scope — features or flows explicitly out of scope]

Correct what is wrong. Confirm what is right.

### Step 3 — Define validation task(s)

The skill asks for the specific task(s) the prototype needs to support in the validation session. These drive the screen and interaction requirements:

> **What task(s) will participants be asked to complete in the session?**
>
> Describe each task as you would give it to a participant — e.g. "You want to return an item you ordered last week. Use this app to start the return." The more specific the task, the more precisely the prototype prompt can be scoped.
>
> For each task, note:
> - The starting state — what screen or context the participant begins from
> - The end state — what completing the task looks like
> - Any decision points or branching paths the participant might take

The skill will map each task to the screens and interactions the Figma Make prompt needs to specify.

### Step 4 — Set prototype fidelity

> **What level of fidelity does this prototype need?**
>
> | Level | What it means | When to use |
> |-------|--------------|-------------|
> | **Mid-fidelity** | Realistic layout, placeholder content, basic interactions. Looks like a real product without final visual design. | When testing whether the structure and flow work — the concept itself. Most common for early validation. |
> | **High-fidelity** | Real or near-real content, close to final visual design, full interaction states. | When testing whether the detailed design works — copy, hierarchy, specific UI decisions. Use when mid-fidelity has already been validated or when copy and visual design are themselves the thing being tested. |
>
> If unsure, mid-fidelity is almost always the right choice for a first validation round. High-fidelity prototypes take longer to produce and participants often comment on visual design rather than the underlying concept — which is usually not what you want to learn at this stage.

### Step 5 — Review and confirm the prompt

The skill produces a Figma Make prompt for review. You can:
- Ask for the prompt to be adjusted to cover an additional screen or state
- Ask for a variant prompt that tests a different interaction approach
- Ask for the prototype brief (see Output formats) before finalising

### Step 6 — Request outputs

- *"Give me the Figma Make prompt"* — the prompt, ready to paste into Figma Make
- *"Give me the prototype brief"* — the structured brief for sharing with designers or stakeholders
- *"Give me the AI-ready .md"* — structured output for input into `customer-validator`
- *"Give me all three"*

---

## Output format

---

### Figma Make prompt

The prompt is structured in four parts. All four are required — Figma Make produces better output when it understands the user, the task, the interaction requirements, and the explicit exclusions.

---

**Figma Make prompt — [Prototype name]**

---

**User and context**
[Who this prototype is for and what situation they are in when they encounter it. 2–4 sentences. Specific — not "a customer" but "a first-time online shopper who has just received a damaged item and is trying to start a return from their phone. They are frustrated, unfamiliar with the returns process, and want it resolved quickly."]

---

**Tasks this prototype must support**

List each task the prototype needs to enable, in the order a participant would encounter them:

1. [Task 1 — e.g. "Start a return from the order history screen"]
2. [Task 2 — e.g. "Select the item, choose a reason, and upload a photo of the damage"]
3. [Task 3 — e.g. "Review the return summary and confirm"]

For each task, specify:
- **Starting screen:** [Where the participant begins]
- **End screen:** [Where successful task completion lands them]
- **Key decision points:** [Any branching — e.g. "If the user selects 'item damaged', show a photo-upload step; if they select 'changed my mind', skip it"]
- **Error state required:** [At least one error or edge case per task — e.g. "If the user tries to submit without selecting a reason, show a validation message"]

---

**Interaction requirements**

Figma Make needs explicit instruction on what should be interactive and how. Specify for each screen:

| Screen | Interactive element | Interaction | Result |
|--------|-------------------|-------------|--------|
| [Home screen] | [Primary CTA button] | [Tap] | [Navigates to next screen] |
| [Selection screen] | [Radio options] | [Select] | [Updates selection state, enables next button] |
| [Upload screen] | [Upload button] | [Tap] | [Shows upload confirmation state] |
| [Summary screen] | [Submit button] | [Tap] | [Navigates to confirmation screen] |

Minimum interactions required:
- Every task must have a navigable path from start to end state
- Every form or input screen must have at least one error state
- The prototype must not dead-end — every screen must have a visible next action or back navigation

---

**Fidelity and style**

- **Fidelity:** [Mid / High]
- **Device:** [Mobile / Desktop / Tablet — specify viewport]
- **Style:** [e.g. "Clean, minimal. Consistent with a modern consumer app. No decorative elements. Use placeholder text for any reference numbers — e.g. ORD-XXXXX."]
- **Content:** [e.g. "Use realistic but clearly placeholder content — real-looking item names and descriptions, not 'Lorem ipsum'. Reference numbers should be visually formatted but obviously fictional."]
- **Accessibility:** [e.g. "Text must meet WCAG AA contrast minimums. Touch targets minimum 44px. No colour-only status indicators."]

---

**Explicit exclusions**

Tell Figma Make what not to include — this is as important as what to include:

- Do not include: [e.g. "Navigation to any screen outside the returns journey — the prototype covers this flow only"]
- Do not include: [e.g. "Account settings, order details, or any screen not directly required by the three tasks above"]
- Do not include: [e.g. "Promotional or upsell content of any kind"]
- Do not include: [e.g. "Login or authentication screens — the prototype begins from a logged-in state"]
- Do not add: [e.g. "Features or screens not specified above — if a standard app pattern is not listed, omit it"]

---

**If the prototype does not match these requirements:**
Simplify rather than add. If Figma Make cannot produce a screen or interaction as specified, produce a simplified version that covers the same task — do not add alternative screens or flows not listed above.

---

### Prototype brief

A shorter document for sharing with designers, a research lead, or stakeholders who need to understand what the prototype covers before the session.

```markdown
# Prototype brief — [Concept name]
[Date] · For customer validation · Fidelity: [Mid / High] · Device: [Mobile / Desktop]

---

## What this prototype covers

[2–3 sentences. What the prototype is, what the user does with it, and what it is designed to test.]

## Tasks supported

1. [Task 1 — plain language, as it would be given to a participant]
2. [Task 2]
3. [Task 3]

## What is deliberately out of scope

- [Exclusion 1]
- [Exclusion 2]

## Constraints observed

- [Regulatory or accessibility constraints that shaped the prototype design]

## How it was produced

Generated using Figma Make from a structured prompt produced by `concept-prototype-prompter`. Not a final design — a validation artefact.

## Next step

This prototype is used in customer validation sessions run using `customer-validator`.
```

---

### AI-ready `.md` output

A structured markdown file for input into `customer-validator`. Contains:
- Prototype description and fidelity level
- Tasks supported with start and end states
- Screens and key interactions
- Explicit exclusions
- Constraints observed

Request this output with: *"Give me the AI-ready .md"*

---

## Bias guards

**Over-scoping the prototype**
The most common failure mode is building too much. A prototype for a 60-minute validation session needs to support 2–4 tasks — not an entire product. The skill will flag if the task list implies more than 8–10 screens, and will ask which tasks are essential to the validation goal vs nice to have.

**High fidelity by default**
High fidelity prototypes take longer to produce, participants comment on visual design rather than concept, and they create a false impression of completeness that makes it harder to iterate. The skill will default to mid-fidelity and ask for a specific reason before recommending high.

**Missing error states**
A prototype with no error states produces sessions where participants always succeed — which tells you nothing about where the concept breaks down. The skill will flag if no error states are specified for any task and require at least one per task before producing the prompt.

**Prototype as design specification**
The Figma Make prompt produces a validation artefact, not a design handoff. The skill will flag if the prompt is being used to specify production UI patterns, final copy, or design system components — that is the Design stage's job.

---

## What this skill does not do

- It does not produce the prototype. It produces the Figma Make prompt that generates the prototype.
- It does not run the validation session. That is `customer-validator`.
- It does not replace a designer's judgement on what the prototype should look like. The prompt gives Figma Make enough to work with — a designer should review the output before it goes into a session.
- It does not produce wireframes for other tools. For Galileo, v0, or other AI design tools, use `ai-wireframe-prompter`.
- It does not validate the concept. The prototype is the test artefact — `customer-validator` and `validation-synthesiser` produce the validation.

---

## Quality checklist

Before pasting the prompt into Figma Make, confirm:

- [ ] Every task has a defined start state and end state
- [ ] Every task has at least one error or edge case specified
- [ ] The interactions table covers every required navigation path
- [ ] Explicit exclusions are complete — Figma Make will fill gaps with default patterns if not told otherwise
- [ ] Fidelity level matches what the session is trying to learn
- [ ] The prototype brief has been reviewed by whoever is running the session — they need to know exactly what the prototype covers before participants arrive

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `customer-validator` — the prototype brief and task list inform the session guide structure, task prompts, and observation framework
- `validation-synthesiser` — the prototype tasks become the framework for organising participant findings
