---
name: user-needs-documenter
stage: Define
activity: Document key user needs and constraints
version: 1.0
tone: Analyst — structured, precise, constraint-aware
outputs: User needs and constraints document (.md, .docx)
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# user-needs-documenter

A prompt for documenting the key user needs and constraints for a defined opportunity. Asks about your industry and geography upfront to surface the relevant regulatory framework for your industry and geography (from your input or live research). Gives the team a choice of needs format. Produces a structured document ready to carry into Design.

---

## Purpose

The gap between discovery and design is where customer needs get lost. By the time a team reaches Design, what started as "customers struggle to know whether their order will arrive on time" has become "build an order status dashboard." The original need — confidence about arrival — has been replaced by a solution. The constraints — what is legally permissible to show, how it must be worded across the markets you serve — have never been documented at all.

This prompt captures both before that slippage happens. It records what the user needs (in a format that stays at the need level, not the solution level) and the constraints that any solution must operate within — regulatory, legal, technical, and accessibility. The result is a document the design and engineering team can reference throughout Design and Build without having to go back and ask.

---

## When to use

Use this prompt after `user-profile-definer` or `persona-validator`, once the target user and their context are confirmed. Also usable independently if the user context is already clear.

Use it before Design begins. The needs and constraints document is part of the design brief — not a retrospective record.

---

## Accepted input formats

**1. Upstream prompt outputs**
Paste carry-forward `.md` from:
- `user-profile-definer` — user context, goals, frustrations, use cases
- `persona-validator` — validation findings and confidence ratings
- `hypothesis-developer` — problem framing and assumptions
- `need-mapper` — structured customer need statements from Discover

**2. Plain description**
Describe the user, the opportunity, and what you know about their needs. The prompt will ask clarifying questions.

---

## How to use

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, logistics, public sector
2. **Product or service** — what it is, in a line
3. **Target users** — who they are and the situation they're in
4. **Geography / markets** — where this ships (country, region, or global / unsure)
5. **Regulatory environment** — list any regimes you know apply (privacy, financial, health, safety, advertising, accessibility), or say "research for me" and I'll identify likely-applicable frameworks for your industry and geography

If you don't know an answer, say "skip" and I'll use neutral placeholders or research it.

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and the regulatory reference specialized to your industry and geography — and save it as a personalized copy (e.g. `user-needs-documenter--[industry].md`) so you never re-answer these questions. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — Provide your input

### Step 2 — Choose your needs format

The industry, geography, and regulatory environment come from the context intake above. The prompt then asks how you'd like needs documented:

> **Needs format**
> How would you like user needs documented?
>
> | Format | Structure | Best for |
> |--------|-----------|---------|
> | **JTBD (Jobs to be Done)** | When [situation], I want to [motivation], so I can [outcome] | Keeping the team anchored to customer context and motivation. Good for design briefs and stakeholder communication. |
> | **Need statements** | The user needs to be able to [capability] in order to [goal] | Closer to functional requirements. Good when needs will feed directly into story-writer or engineering briefs. |
> | **Plain language** | Free-form sentences describing the need, without a fixed template | When the team is early in definition and a rigid format would constrain thinking. The prompt will still keep needs at the need level, not the solution level. |

Answering "skip" for industry, geography, or regulatory environment is valid — the prompt will produce the document with neutral placeholder constraints and flag that the constraints section should be revisited once the context is confirmed. If you said "research for me," the prompt does live research scoped to your industry and geography before drafting the constraints section.

### Step 3 — Confirm inferred needs

The prompt extracts the user needs from your input and presents them for review before structuring:

> **Inferred needs — please confirm, add, or remove**
>
> | # | Need (draft) | Source |
> |---|-------------|--------|
> | 1 | [Need] | [Inferred from: upstream output / description] |
> | 2 | [Need] | |
> | … | | |
>
> Add any needs that are missing. Remove any that are out of scope or already addressed. The prompt will not structure or constrain-check needs you have not confirmed.

### Step 4 — Review the constraints

Based on your industry, geography, and regulatory environment (from your input or live research), the prompt produces a constraints section for review. Confirm, add to, or remove items before the final document is produced.

### Step 5 — Request output

> **Default output:** Both `.md` and `.docx` are produced. See **Saving & integrations** below for pushing the document to a work tracker or workspace.

- *"Give me the full document"* — needs + constraints in a single .md
- *"Give me needs only"*
- *"Give me constraints only"*

---

## Output format

```markdown
# User needs and constraints — [Opportunity / feature name]
[Date] · [Industry] · [Geography / markets] · [Needs format used]

---

## User context

**User:** [From upstream or confirmed in session]
**Opportunity:** [What is being designed]
**Key use cases:** [Brief reference to the confirmed use cases from user-profile-definer, if available]

---

## User needs

[Needs documented in the chosen format]

### Need 1 — [Short name]
[Full need statement in chosen format]

**Why this matters:** [One sentence on the customer impact if this need is not met]
**Confidence:** [High / Medium / Low] — [Evidence basis]

---

### Need 2 — [Short name]
[...]

---

## Constraints

### Regulatory constraints

[Populated from your industry, geography, and regulatory environment — applied from your input, or from live research, or left as neutral placeholders. See reference section below for how each category is populated. Mark every researched item "identified by research — confirm with legal, not legal advice." Route all such items into "Constraints to confirm."]

---

### Legal and compliance constraints

- **Plain language requirements:** Customer-facing communications in many jurisdictions must meet plain language standards. Copy decisions in the product should be reviewed by `plain-language-reviewer` before handoff.
- **Data protection & privacy:** Collection and use of personal information must comply with the privacy regime(s) that apply to your markets (for example GDPR in the EU/EEA, CCPA/CPRA in California, or another regime you named — `[Constraint — confirm with legal/compliance]` if unknown). Any feature that collects, stores, or surfaces personal data requires a privacy review.
- **Consumer protection & disclosure:** Disclosure requirements, complaint handling, and consumer protection provisions in your sector and geography may constrain how features are designed and communicated. `[Constraint — confirm with legal/compliance]` where the applicable regime is not yet identified.
- [Additional legal constraints from your context or research — mark researched items "identified by research — confirm with legal, not legal advice."]

---

### Accessibility constraints

- WCAG 2.x AA as a common baseline; confirm the standard mandated in your jurisdiction (e.g. ADA/Section 508, EN 301 549, AODA).
- Use `a11y-annotator` during Design and `a11y-ac-writer` during build to ensure coverage.

---

### Technical and operational constraints

[Any constraints provided by the team or inferred from context — e.g. "Must integrate with the existing fulfilment platform", "Cannot require an account number the customer may not have to hand". If none are known at this stage, flag this section as to be completed by engineering during scoping.]

---

## Constraints to confirm

[Any constraints that have been flagged but not confirmed — e.g. "skip" was selected for geography, an item was identified by research and needs legal/compliance confirmation, or a regulatory constraint needs legal team confirmation before it can be treated as final. These items should be resolved before Design is locked.]

| Constraint | Status | Owner | By when |
|------------|--------|-------|---------|
| [Constraint] | Needs confirmation | [Legal / Compliance / Engineering / PM] | [Date or milestone] |
```

---

## Regulatory constraint reference

This prompt does not ship a fixed legal appendix. It assembles a constraints framework for each run across a set of neutral categories, populating each from your context and/or live research:

- **Data protection & privacy**
- **Sector / industry-specific regulation**
- **Consumer protection & disclosure**
- **Language & localization**
- **Accessibility**
- **Contractual / terms**
- **Operational / platform / security**

For each category, at runtime the prompt:

1. **Applies regimes you named at intake.** If you listed the frameworks that apply to you, those are documented directly.
2. **Researches when asked.** If you said "research for me," the prompt does live research scoped to your industry and geography (for example, GDPR or the EU AI Act in the EU/EEA; CCPA/CPRA, HIPAA for US healthcare, or GLBA for US financial services; PCI-DSS for card data in any region) and labels every researched item **"identified by research — confirm with legal, not legal advice."**
3. **Falls back to a neutral placeholder** otherwise — `[Constraint — confirm with legal/compliance]` — so the gap is visible rather than silently dropped.

**Critical:** every researched or generated regulatory item flows into the "Constraints to confirm" table. None is asserted as settled law in the body of the document.

This is the same framework used in `compliance-regulatory-checker` — documented here at the Define stage, then applied again at the design review stage.

> **Not a maintained legal database.** The framework above is assembled for this run from your context and/or research. It is not a legal database, and it is not legal advice. Treat every constraint as a candidate for legal/compliance confirmation.

---

## Needs quality checks

The prompt applies the following checks to every need statement before including it in the document:

**Solution language**
If a need statement describes a feature or interface element rather than a customer need, it is flagged and rewritten. "The user needs a dashboard showing order status" is a solution. "The user needs to know whether their order will arrive on time without contacting support" is a need.

**Specificity**
Vague need statements — "the user needs a good experience" — are flagged and replaced with specific, observable needs.

**Duplication**
If two needs describe the same underlying customer requirement in different words, the prompt will flag this and ask whether to consolidate.

---

## What this prompt does not do

- It does not provide legal advice. Regulatory constraints are documented for awareness and design guidance — final confirmation of compliance must involve the legal and compliance teams.
- It does not provide exhaustive regulatory coverage. The constraints framework is assembled per run from your context and/or research, not a maintained legal database. Novel regulatory questions should be escalated to legal.
- It does not replace a legal review for product changes that require regulatory approval. It surfaces the constraints so the team knows when a review is needed.
- It does not define the solution. Needs are documented at the need level — how to meet them is Design's job.

---


## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

## Carry-forward

The user needs and constraints document feeds directly into:
- Design brief — needs and constraints are core inputs to the design brief
- `story-writer` — need statements (especially in JTBD or need statement format) translate directly into epic and story statements
- `a11y-annotator` and `a11y-ac-writer` — accessibility constraints are signposted here; those prompts operationalise them in design and build
- Legal / compliance review — the constraints section identifies what needs confirmation and by whom
