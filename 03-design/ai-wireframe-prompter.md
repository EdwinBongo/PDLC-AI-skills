---
name: ai-wireframe-prompter
stage: Design
activity: Explore early concept approaches
version: 1.0
tone: Precise — structured, specific, tool-ready
outputs: AI wireframing prompt(s) ready to paste into any AI design or prototyping tool
integrations: Figma Make, v0, Galileo, Uizard, Visily, Relume
---

# ai-wireframe-prompter

A prompt for building high-quality natural language prompts to feed into AI wireframing and prototyping tools. Takes your user profile, use case, concept direction, and constraints, and produces a structured prompt that gives AI design tools enough context to generate useful, relevant wireframes rather than generic layouts.

The output is a prompt — not a wireframe. Paste it directly into Figma Make, v0, Galileo, or any other AI design tool you're using.

---

## Purpose

AI wireframing tools are only as good as the prompt you give them. A vague input ("create a checkout screen for an app") produces a vague output — a generic layout that could belong to any product in any industry. A specific input produces something the team can actually react to, iterate on, and use as a starting point for detailed design.

The gap between a bad AI wireframe prompt and a good one is context: who the user is, exactly what they are trying to do, what happened before this screen, what happens after, what the interaction model should be, what the output should not include. This prompt collects all of that context from your Define outputs and structures it into a prompt that works.

---

## When to use

Use this prompt when:
- A concept direction has been defined (from `concept-explorer` or otherwise) and the team wants to generate early wireframes using an AI tool
- A designer wants a starting point for a specific screen or flow without designing from a blank canvas
- The team wants to quickly visualise two or three different approaches to the same screen for early comparison

Works best after `user-profile-definer`, `user-needs-documenter`, and `concept-explorer`. Can be used with just a described concept if upstream outputs are not available.

---

## Accepted input formats

**1. Upstream prompt outputs**
Paste carry-forward `.md` from:
- `concept-explorer` — concept direction(s) to wireframe
- `user-profile-definer` — user context and use cases
- `user-needs-documenter` — needs and constraints

**2. Concept description**
Describe the concept, the user, and the screen or flow you want to wireframe. The prompt will ask clarifying questions before building the wireframe prompt.

**3. Existing rough sketches or notes**
Describe what you have — a napkin sketch, a Figma frame, or a whiteboard photo described in words. The prompt will extract the relevant context and build from it.

---

## How to use

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, travel, public sector
2. **Product or service** — what it is, in a line
3. **Target users** — who they are and the situation they're in
4. **Brand / voice** — tone you write in (e.g. warm and plain, formal, playful) and any voice guidelines
5. **Terminology norms** — domain jargon to respect or avoid, plus any reading-level or regulatory targets

If you don't know an answer, say "skip" and I'll use neutral placeholders.

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `ai-wireframe-prompter--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — Provide your input

### Step 2 — Confirm wireframing scope

> **Wireframing scope — please confirm**
>
> - **Concept:** [What is being wireframed — described in plain language]
> - **User:** [Who the wireframe is for]
> - **Use case / scenario:** [The specific customer journey situation this screen sits in]
> - **Screen(s) or flow:** [Single screen / Multi-screen flow / Specific component]
> - **Fidelity:** [Low fidelity (structure only) / Mid fidelity (structure + content placeholders) / Annotated (structure + interaction notes)]
> - **Tool:** [Which AI tool will this prompt be used in — e.g. Figma Make, v0, Galileo. If unsure, select "tool-agnostic"]
>
> Correct before the prompt is built.

### Step 3 — Answer context questions

The prompt asks a focused set of questions to gather context that most teams forget to include:

> **1. What just happened before the user reaches this screen?**
> [The trigger — e.g. "They've just placed an order / submitted a request and have been told to expect a follow-up digitally." Context before the screen shapes what the user brings to it emotionally and practically.]

> **2. What does the user need to accomplish on this screen?**
> [Their goal — not the product's goal. Not "display order status" — "understand where their order stands without needing to call."]

> **3. What are the 2–3 most important things this screen must communicate?**
> [Priority information — what the user must see first and what must never be buried.]

> **4. What should this screen NOT include?**
> [Explicit exclusions — features, content, or UI patterns to avoid. E.g. "No login wall before showing status", "No upsell or promotional content", "Do not require a sensitive ID on this screen."]

> **5. Are there accessibility or regulatory constraints that affect the layout?**
> [E.g. "Must meet WCAG 2.2 AA", "[sensitive ID] field cannot be pre-filled with personal data", "Error messages must not use red alone"]

> **6. What existing product or brand context should the wireframe respect?**
> [E.g. "[your brand — from intake] — no specific design system details at this stage", "Should feel like a mobile-first experience", "Navigation pattern consistent with existing app structure."]

### Step 4 — Review the wireframe prompt

The prompt produces a structured wireframe prompt for review. You can:
- Ask for the prompt to be rewritten for a specific tool
- Ask for a variant focused on a different aspect of the same screen
- Ask for a second prompt that generates a contrasting layout approach

### Step 5 — Generate additional prompts

If you are wireframing multiple concept directions (from `concept-explorer`), say: *"Build a prompt for Direction 2"* and the prompt will generate a variant optimised for the second direction.

---

## Output format

### AI wireframe prompt

The prompt is structured in three parts: context, requirements, and constraints. All three are required — tools that receive context-only prompts without requirements produce over-designed layouts; tools that receive requirements without context produce generic ones.

---

**AI wireframe prompt — [Screen / flow name]**
*For use in: [Tool — or "any AI wireframing tool"]*

---

**Context**
[Who the user is, in 2–3 sentences. What just happened before this screen. What emotional and practical state they are in when they arrive. What they are trying to accomplish.]

*Example A — healthcare (appointment booking confirmation):*
> "The user is a patient who has just booked a follow-up appointment through the provider's app. They selected a time 2 minutes ago and want reassurance it's confirmed. They are on their phone, mildly anxious about the appointment itself, and want to know what to bring and whether they need to do anything before the visit."

*Example B — fintech (transfer confirmation):*
> "The user has just initiated a money transfer to a new recipient. They tapped 'Send' 30 seconds ago and are watching to confirm it went through. They are slightly nervous because the recipient is new and the amount is significant. Their primary goal is certainty that the money is on its way and a clear reference if anything goes wrong."

---

**Requirements**
[What the screen must do, in priority order. Written as user requirements, not layout instructions — the AI tool translates these into layout decisions.]

1. [First priority — the most critical thing the screen must communicate or enable]
2. [Second priority]
3. [Third priority]
4. [Supporting content or functionality]
5. [Optional — what would be good to have if space allows]

*Example (order / request confirmation):*
> 1. Show the customer that their order / request has been received and is being processed — a clear, immediate confirmation that removes the uncertainty of "did it go through?"
> 2. Show what happens next — the next step in the process, who does it, and approximately when.
> 3. Provide a single, obvious way to contact someone if the customer has an urgent question.
> 4. Show the reference number prominently so the customer can quote it if they get in touch.
> 5. If space allows, a brief summary of what documents or information might be needed later.

---

**Constraints**
[What the screen must not do or include. Explicit constraints produce better outputs than implicit ones.]

- Do not include: [list]
- Accessibility: [e.g. "All interactive elements must meet WCAG 2.2 AA minimum contrast. Do not use colour alone to communicate status."]
- Tone: [e.g. "The language in any placeholder copy should be warm and plain — no domain jargon, no passive constructions."]
- Layout: [e.g. "Mobile-first. Assume a 390px viewport. Avoid horizontal scrolling. Primary action above the fold."]
- Brand: [e.g. "[your brand — from intake] — no specific component library at this stage. Prefer clean, minimal layout."]

---

### Tool-specific formatting notes

**Figma Make**
Figma Make responds best to prompts that describe layout structure explicitly (e.g. "a card-based layout with a status indicator at the top") alongside the content requirements. If the prompt produces a layout that is too complex, add: *"Simplify — this is a wireframe, not a finished design. Use placeholder text and basic shapes."*

**v0 (Vercel)**
v0 is code-first — it generates React components. For wireframing purposes, ask it to produce a "low-fidelity wireframe component with Tailwind CSS". Including a rough component hierarchy in the constraints section improves output quality.

**Galileo AI**
Galileo responds well to mood and context cues as well as functional requirements. Adding a brief description of the emotional tone you want the design to convey (calm, urgent, supportive) often improves output.

**Uizard / Visily**
These tools work best with explicit screen type labelling (e.g. "mobile app screen", "web dashboard", "onboarding step 3 of 5"). Include the screen type prominently in the context section.

**Relume**
Primarily for marketing and website structures. If using Relume for a product screen, note explicitly that this is a product UI, not a marketing page.

**Any other tool**
The three-part structure (context, requirements, constraints) works across all current AI design tools. If a tool asks for a single text input, concatenate the three sections in order.

---

## Prompt quality principles

**Requirements before layout**
Never describe the layout in the requirements section. "Put the order status at the top of the screen" is a layout instruction. "The order status must be the first thing the user sees" is a requirement. The AI tool makes better layout decisions than you will at this stage — give it requirements to work from.

**Specificity over length**
A 100-word prompt with specific context, clear priorities, and explicit exclusions produces better outputs than a 400-word prompt that describes everything including optional features. Pare back to what matters.

**Explicit exclusions are as important as requirements**
AI tools fill space with what they expect to see in a given context. Depending on the domain, AI tools default to generic patterns — extra form fields, small print, promotional banners. The constraints section prevents this.

**Iterate on the prompt, not just the output**
If the first wireframe isn't right, the most efficient fix is usually adjusting the prompt, not regenerating with the same input. Ask this prompt to help you diagnose what in the original prompt produced the unwanted output.

---

## What this prompt does not do

- It does not generate wireframes. It produces prompts that AI tools use to generate wireframes.
- It does not replace a designer. AI wireframes are starting points for iteration, not finished designs.
- It does not validate the concept against user needs. That is `concept-pressure-tester`.
- It does not specify the full design system or component library. That work happens in Design.

---

## Carry-forward

The wireframes generated using this prompt feed directly into:
- `concept-pressure-tester` — upload or describe the wireframe for pressure-testing against user needs
- Design critique / team review — AI wireframes are good starting points for structured critique sessions
- `a11y-annotator` — once the concept is more defined, use this to annotate the design for accessibility handoff
