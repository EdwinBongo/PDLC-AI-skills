---
name: user-profile-definer
stage: Define
activity: Define the target user and use cases
version: 1.0
tone: Analyst — precise, evidence-grounded, customer-focused
outputs: User profile + customer journey use cases (.md, .docx)
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# user-profile-definer

A prompt for defining a target user profile and a focused set of customer journey use cases for a given opportunity. Builds from discovery evidence where available, and asks for what is missing. Offers three depth settings so the output matches what the team actually needs — not more, not less.

---

## Purpose

User definitions without evidence are just assumptions with a name. This prompt builds a user profile from the ground up — using whatever discovery outputs exist as its starting point — and produces a focused set of customer journey use cases that describe the real situations in which this user will interact with the product.

The depth setting matters. A lightweight profile is the right tool when the team has a clear opportunity and needs to move quickly. A full HCD profile is the right tool when foundational understanding of the customer is genuinely missing and shortcuts now will cost more later. The prompt asks which you need before it builds anything.

---

## When to use

Use this prompt when:
- A target user has not been defined for the current opportunity
- An existing user definition is too vague or assumption-based to design against
- The team needs a focused set of use cases to guide Design
- A new product area is being explored and the customer context is not yet established

Can be used at any point in Define, before or after success metrics are set. Does not require upstream prompt outputs, but will produce more grounded output if `qual-synthesiser`, `empathy-mapper`, or `need-mapper` outputs are available.

---

## Accepted input formats

**1. Upstream prompt outputs**
Paste carry-forward `.md` from any of:
- `qual-synthesiser` — themes and customer signals from raw research
- `empathy-mapper` — structured empathy map with goals, pain points, and context
- `need-mapper` — customer need statements and opportunity map
- `hypothesis-developer` — problem framing with customer definition

**2. Research documents or briefs**
Upload or paste an existing research report, customer brief, or product one-pager. The prompt will extract relevant user information.

**3. Plain description**
Describe the opportunity and the customer you believe you are designing for. The prompt will ask clarifying questions before building the profile.

If no upstream evidence exists, the prompt will work from what you provide and clearly flag which elements of the profile are assumption-based rather than evidence-grounded.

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

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `user-profile-definer--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — Provide your input
Paste or upload your discovery evidence, brief, or description.

### Step 2 — Choose your depth setting

> **How detailed does this user profile need to be?**
>
> | Setting | What it produces | When to use |
> |---------|-----------------|------------|
> | **Lightweight** | Context, goals, key behaviours, and 3–5 use cases. One page. | When the team has strong existing context and needs a focused reference, not a research output. Fast to produce and maintain. |
> | **Standard** | Everything in Lightweight, plus emotional context, key frustrations, their relationship with the product/category, and confidence ratings per element. | The default for most opportunities. Enough depth to inform design decisions without over-investing in documentation. |
> | **Full HCD** | Everything in Standard, plus detailed demographics, mental models, a representative quote, key life moments that shape their relationship with the product/category, and a journey context summary. | When the team is entering a genuinely new customer space, or when the profile will be shared broadly and needs to stand on its own without context. |
>
> Choose a setting or describe what you need and the prompt will recommend one.

### Step 3 — Confirm inferred user context

Before building the profile, the prompt presents what it has inferred about the user:

> **Inferred user context — please confirm or correct**
>
> - **User type:** [e.g. returning shopper / new patient / small-business admin / power user]
> - **Segment / product line:** [from intake]
> - **Key context:** [e.g. Customer who has recently had a support interaction / First-time buyer / Customer managing an existing account]
> - **Evidence basis:** [Strong — multiple upstream sources / Moderate — one source / Thin — description only]
>
> Correct what is wrong before the profile is built.

### Step 4 — Review the profile draft

The prompt produces a draft profile at the chosen depth. Every element that is assumption-based rather than evidence-grounded is flagged with ⚠ so you know where gaps exist.

You can:
- Correct specific elements
- Ask for an element to be elaborated
- Ask the prompt to flag what research would strengthen a weak area

### Step 5 — Confirm use cases

After the profile is confirmed, the prompt produces a focused set of customer journey use cases — the specific situations in which this user will interact with the product or service being defined.

You can adjust, add, or remove use cases before the final output is produced.

### Step 6 — Request output

> **Default output:** Both `.md` and `.docx` are produced. See **Saving & integrations** below for pushing to a work tracker or workspace.

- *"Give me the full document"* — profile + use cases in a single .md
- *"Give me the profile only"* — user profile without use cases
- *"Give me the use cases only"* — use case set without the full profile

---

## Output format

### Lightweight profile

```markdown
# User profile — [Name / type]
[Date] · [segment / product line] · [Depth: Lightweight]

---

## Who they are
[2–3 sentences describing the user in plain language — their context, their relationship with the product/category, and the relevant life situation that brings them into contact with this product.]

## What they are trying to do
[The primary goal — what does success look like from their perspective in this context?]

## Key behaviours
- [Behaviour 1 — how they interact with products in this category, digital channels, or service touchpoints]
- [Behaviour 2]
- [Behaviour 3]

## Evidence basis
[Brief note on what this profile is based on — e.g. "Grounded in qual-synthesiser output from [research date]" or "Based on team description — no direct research evidence. Elements marked ⚠ are assumption-based."]
```

---

### Standard profile (adds to Lightweight)

```markdown
## Emotional context
[How does this user feel about [the category]? What is their emotional state at the moments that matter (first purchase, renewal, a problem/escalation)? What drives anxiety, confidence, or frustration?]

## Key frustrations
- [Frustration 1 — specific and grounded in evidence where possible]
- [Frustration 2]
- [Frustration 3]

## Their relationship with the product/category
[Do they engage actively or avoid it? Do they understand [the product category — from intake]? Do they trust the provider? Are they price-driven, brand-driven, or experience-driven? What has shaped this relationship?]

## Confidence ratings
| Profile element | Confidence | Basis |
|----------------|-----------|-------|
| Who they are | [High / Medium / Low ⚠] | [Evidence source or "Team assumption"] |
| Goals | [High / Medium / Low ⚠] | |
| Behaviours | [High / Medium / Low ⚠] | |
| Emotional context | [High / Medium / Low ⚠] | |
| Frustrations | [High / Medium / Low ⚠] | |
```

---

### Full HCD profile (adds to Standard)

```markdown
## Demographics
[Age range, life stage, household context, region(s) most relevant. Note: demographics are directional — design for goals and context, not demographics.]

## Mental models
[What does this user believe about [the category] that shapes how they interact with it? What do they expect to be true that often isn't? What do they not know that they should?]

## A representative quote
> "[A quote that captures the user's perspective in their own voice — drawn from research where possible, constructed from evidence where not. Flag if constructed.]"

## Key life moments
[The specific events or triggers that bring this user into contact with the product/category — e.g. a first large purchase, onboarding a team, a billing dispute, a first support interaction. These are the high-stakes moments where the product either works or fails.]

## Journey context
[Where does this opportunity sit in their broader journey? Are they at the beginning of a relationship with [your organisation], mid-lifecycle, at renewal, or during a problem/escalation? What just happened before they reached this touchpoint, and what happens after?]
```

---

### Customer journey use cases

A focused set of 3–5 scenarios describing the specific situations in which this user will interact with the product or feature being defined.

```markdown
# Customer journey use cases — [User type]
[Date] · [segment / product line]

---

## Use case 1 — [Short name]

**Situation:** [What is happening in the customer's life that triggers this interaction. Plain language. Not "the user navigates to the portal" — "the customer's order hasn't arrived and they're checking status on their phone before a trip."]

**What they need to accomplish:** [Their goal in this moment — what does done look like from their perspective?]

**What matters to them:** [The 2–3 things that will determine whether this interaction feels successful — e.g. speed, certainty, not having to repeat themselves, feeling supported rather than processed.]

**Where it can go wrong:** [The most likely failure modes — what would make this experience worse than expected or cause them to drop out, call, or disengage?]

---

[Repeat for each use case]

---

## Use cases not covered

[Any situations that were considered but excluded from this set, and why. Important for transparency — a team that knows what it deliberately excluded is less likely to be surprised later.]
```

---

## Assumption flagging

Every profile element that is not directly grounded in research evidence is marked with ⚠ and labelled "Team assumption." This is not a criticism — assumptions are unavoidable and often reasonable. The purpose is to make them visible so the team knows where validation would most improve confidence, and so the profile cannot be mistaken for confirmed research when it is not.

If more than half of the Standard or Full HCD elements are flagged as assumptions, the prompt will note this:

> **Low evidence coverage**
> The majority of this profile is based on team assumptions rather than research evidence. The profile is useful as a shared working definition, but should not be treated as a substitute for research. The elements most worth validating before Design are: [list of highest-impact assumptions].

---

## What this prompt does not do

- It does not validate the profile against research. That is `persona-validator`.
- It does not define user needs in structured format. That is `user-needs-documenter`.
- It does not replace primary user research. It builds the best possible profile from available evidence and makes the gaps visible.
- It does not produce empathy maps. That is `empathy-mapper` in Discover.

---


## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

## Carry-forward

The output of this prompt feeds directly into:
- `persona-validator` — to pressure-test the profile against research evidence
- `user-needs-documenter` — the user profile is the input context for documenting structured needs and constraints
- `story-writer` — use cases inform the epics and story statements
- Design — use cases are the input scenarios for journey mapping and wireframing
