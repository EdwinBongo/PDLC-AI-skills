---
name: concept-explorer
stage: Define
activity: Explore early concept approaches
version: 1.0
tone: Collaborative — generative, lateral, structurally rigorous
outputs: Concept directions document (.md) — divergent ideas organised into 2–3 distinct approaches, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# concept-explorer

A prompt for generating and organising early concept directions for a defined opportunity. Works from existing ideas, upstream evidence, or both. Runs a structured divergent phase to surface approaches the team hasn't considered, then synthesises into 2–3 distinct directions ready for pressure-testing or wireframing.

---

## Purpose

Early concept work fails in two predictable ways. Either the team jumps straight to a solution — usually the first one that comes to mind or the one the most senior person proposed — and exploration never really happens. Or exploration happens but stays shallow: a few rough ideas discussed in a meeting, no record, no structure, and two weeks later no one can remember what was considered.

This prompt runs a genuine exploration. It starts from what you know about the user and the opportunity, generates a range of concept approaches across different dimensions, and organises them into distinct directions — not a single recommendation. The output is designed to be carried into `concept-pressure-tester` or `ai-wireframe-prompter`, not to be the final answer.

---

## When to use

Use this prompt when:
- A problem and user have been defined and the team is ready to explore how to solve it
- There is a strong pull toward one solution and the team wants to deliberately consider alternatives before committing
- Existing rough ideas need to be organised and stress-tested against each other
- A design sprint or ideation session needs a structured starting point

Works best after `user-profile-definer` and `user-needs-documenter`. Can be used independently if the user and needs are described directly.

---

## Accepted input formats

**1. Upstream prompt outputs**
Paste carry-forward `.md` from:
- `user-profile-definer` — user context, goals, frustrations, use cases
- `user-needs-documenter` — structured needs and constraints
- `hypothesis-developer` — problem framing

**2. Existing rough ideas**
Describe or paste any concept ideas the team already has — sketches, meeting notes, Figma frames described in words, or a brief. The prompt will incorporate these into the exploration, not replace them.

**3. Plain description**
Describe the problem and the user. The prompt will build from there.

The prompt works best when both an upstream evidence base and at least one rough existing idea are provided. If neither exists, it will ask before generating.

---

## How to use

### Step 1 — Provide your input

### Step 2 — Confirm the opportunity framing

> **Opportunity framing — please confirm**
>
> - **The problem:** [Inferred from input]
> - **The user:** [Inferred from input]
> - **Key user need(s):** [Inferred — confirmed needs from upstream, or inferred from description]
> - **Constraints to respect:** [From `user-needs-documenter` if available — regulatory, technical, accessibility]
> - **Existing ideas in scope:** [What the team has already suggested, to be incorporated]
>
> Correct before proceeding.

### Step 3 — Choose your mode

> **How would you like to approach this?**
>
> | Mode | What it does |
> |------|-------------|
> | **Generate from scratch** | The prompt generates a range of concept directions based on the needs and constraints. Good when the team wants to explore before anchoring on anything. |
> | **Organise existing ideas** | The prompt structures and sharpens the ideas you've provided, identifies what is distinct about each, and highlights what's missing from the current set. Good when there are already ideas on the table and the goal is to make them clearer and more comparable. |
> | **Both (Recommended)** | The prompt organises your existing ideas first, then generates additional directions to fill gaps or introduce genuinely different approaches the team hasn't considered. Most useful for avoiding anchoring bias while respecting existing work. |

### Step 4 — Review the divergent set

Before synthesis, the prompt presents a wider set of concept directions for review. You can add, remove, or ask for a direction to be developed in more depth before the prompt synthesises.

### Step 5 — Review the synthesised concept directions

The prompt organises the divergent set into 2–3 distinct concept directions. Each direction is named, described, and evaluated against the confirmed needs and constraints.

You can ask for a direction to be re-framed, merged with another, or replaced before confirming.

### Step 6 — Request output

> **Default output:** Both `.md` and `.docx` are produced. See **Saving & integrations** below for how to route the output to your work tracker or workspace.


- *"Give me the full document"*
- *"Give me just the concept directions"* — without the divergent working

---

## Output format

```markdown
# Concept directions — [Opportunity name]
[Date] · Stage: Define · For pressure-testing or wireframing

---

## Opportunity framing

**Problem:** [Confirmed]
**User:** [Confirmed]
**Key needs:** [Confirmed]
**Constraints:** [Confirmed — regulatory, technical, accessibility]

---

## How we got here

**Existing ideas considered:** [Brief summary of what was on the table before this session]
**Additional directions generated:** [What the prompt added and why — the gaps or alternative approaches it identified]

---

## Concept direction 1 — [Name]

**The idea in one sentence:**
[What this direction proposes, in plain language. Not a feature description — a value proposition from the user's perspective.]

**How it works:**
[2–4 sentences on the core mechanism. What does the user do? What does the product do? What changes for them?]

**Why this addresses the need:**
[How it maps to the confirmed user needs. Direct reference to the need statements.]

**What makes it distinct from the other directions:**
[The fundamental difference in approach — not a feature list, a philosophical or strategic difference.]

**Constraints check:**
- Regulatory: [Does this direction create any regulatory constraints? Flag if yes.]
- Technical: [Any known technical dependencies or risks?]
- Accessibility: [Any accessibility considerations specific to this approach?]

**Unknowns:**
[What the team doesn't know yet that matters for this direction — questions that `concept-pressure-tester` or user research would resolve.]

---

## Concept direction 2 — [Name]

[Same structure]

---

## Concept direction 3 — [Name] *(if applicable)*

[Same structure]

---

## What was considered and set aside

[Any directions that were generated or discussed but not included in the final set, with a brief reason. Transparency about what was considered prevents these ideas from re-emerging in later stages as if they were never examined.]

---

## Recommended next step

[A direct suggestion: which direction(s) to take into pressure-testing, which to wireframe first, and whether any need more definition before they can be usefully tested. Not a recommendation on which to build — that is not this prompt's job.]
```

---

## Divergent thinking techniques

To generate directions the team may not have considered, the prompt applies the following lenses to the confirmed need:

**Opposite approach** — What would the solution look like if it did the inverse of the obvious first idea? Sometimes the best solution is not a digital feature but the absence of friction.

**Adjacent industry** — How have companies outside your industry solved an analogous customer need? What from a different sector is worth borrowing?

**Remove the assumption** — What is the team assuming must be true about this solution? What if the most central assumption is wrong?

**Minimum viable trust** — What is the smallest intervention that would move the customer from their current behaviour to the desired one? What does the version that requires the least from the customer look like?

**Extreme constraint** — What would this look like if it had to work with no technology at all? What does the phone call version reveal about what the customer actually needs?

Not all lenses will produce useful directions. The prompt uses them as prompts for generation and discards outputs that aren't meaningfully different from the confirmed set.

---

## Bias guards

**Anchoring on the first idea**
If the "both" mode is used and the existing ideas dominate the final set without any genuinely different directions being considered, the prompt will flag this and ask whether the team has meaningfully explored alternatives.

**Solution language in direction descriptions**
If a direction is described as a feature ("add a dashboard", "build a notification") rather than a value proposition or mechanism, the prompt will reframe it at the right level.

**Convergence too early**
If the divergent set collapses into fewer than two meaningfully distinct directions, the prompt will surface this before synthesising.

---

## What this prompt does not do

- It does not recommend which direction to build. That is `opportunity-scorer` and stakeholder decision-making.
- It does not produce wireframes or prototypes. Use `ai-wireframe-prompter` to generate a prompt for AI wireframing tools.
- It does not pressure-test directions against user needs. That is `concept-pressure-tester`.
- It does not produce a product brief. That is `product-one-pager`.

---


## Saving & integrations

By default I output a Markdown file (and a .docx or SVG where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

## Carry-forward

The concept directions document feeds directly into:
- `ai-wireframe-prompter` — each direction becomes the basis for an AI wireframe prompt
- `concept-pressure-tester` — each direction is pressure-tested against confirmed user needs
- `product-one-pager` — the chosen direction becomes the concept input for the product brief
