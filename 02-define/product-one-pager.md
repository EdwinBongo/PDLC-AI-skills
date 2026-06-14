---
name: product-one-pager
stage: Define
activity: Draft the product one-pager
version: 1.0
tone: Analyst — structured, clear, audience-aware
outputs: Product brief in chosen format (.md, .docx)
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# product-one-pager

A prompt for drafting the product brief at the end of the Define stage. Asks specific questions based on a behaviour change framework — whose behaviour changes, what changes, and why it matters for both user and business — then produces the brief in the format that works best for your team and audience. Five format options; pick one.

---

## Purpose

Product briefs get written in a rush, at the wrong time, for the wrong audience. They either contain too much (a PRD written before anything is validated) or too little (a one-liner summary that tells stakeholders nothing useful). They almost never answer the most important question clearly: what human behaviour is this product actually trying to change?

This prompt fixes the sequencing. It asks the questions that matter before writing anything — not just "what are we building" but "whose behaviour changes, how does it change, and what does that change produce?" — and then writes the brief in a format chosen for the specific audience and purpose.

The format is your choice. The content is non-negotiable.

---

## When to use

Use this prompt at the end of the Define stage, after the concept has been explored and pressure-tested. The brief should reflect a confirmed concept direction, not a speculative one.

Can be used with:
- `concept-explorer` output (concept direction)
- `concept-pressure-tester` output (what was validated, what is still open)
- Any other Define outputs (user profile, needs, success metrics, go/no-go criteria)

Can also be used independently if the team already has a clear concept and needs a brief quickly.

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

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `product-one-pager--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — Provide your inputs
Paste upstream outputs or describe the concept, the user, and what the product is intended to do.

### Step 2 — Choose your format

> **Which format would you like the brief in?**
>
> | Format | Best for | Length |
> |--------|---------|--------|
> | **Amazon Working Backwards (PR/FAQ)** | Forcing clarity about the customer benefit. Excellent for internal alignment and senior stakeholder reviews. Starts from the imagined launch moment and works backwards to requirements. | 1–2 pages |
> | **Lightweight Product Brief** | Day-to-day team alignment. Decision-focused. Good when the team already understands the problem and needs a clear, shareable reference document. | 1 page |
> | **Traditional PRD** | Formal documentation, larger programmes, regulatory or governance contexts. More comprehensive than the team typically needs for a single feature but appropriate for complex or high-risk initiatives. | 3–5 pages |
> | **Lean Canvas** | Early-stage opportunities where assumptions are still high. Good for communicating an idea to stakeholders who are evaluating whether to invest further. Surfacesassumptions explicitly. | 1 page |
> | **Stakeholder Narrative** | Selling the idea to a leadership or executive audience who want the story, not the structure. No template — written as a compelling argument. | 1–2 pages |
>
> Pick one. If you want the brief in multiple formats, run the prompt again with a different format selected.

### Step 3 — Answer the behaviour change questions

Regardless of format, the prompt asks a structured set of questions based on a behaviour change framework. These questions must be answered before the brief is written — they are the foundation of the content, not optional additions.

> **Behaviour change questions — please answer each**
>
> **Target**
> *Whose behaviour will change because of this work?*
> [Be specific. Not "our customers" — e.g. "first-time buyers who abandoned checkout in the last 30 days" (e-commerce) or "patients who missed a follow-up appointment" (healthcare). The more specific, the stronger the brief.]
>
> **Current behaviour**
> *What is their current behaviour?*
> [What does this person do today? Describe the actual behaviour — what they do, in what context, with what frequency. E.g. "They contact support an average of 2.3 times per request to check on status, often during business hours when wait times are highest."]
>
> **Behaviour change**
> *How will their behaviour change?*
> [What will they do differently after this product exists? Be precise. E.g. "They will check status digitally without contacting support, reducing inbound volume and giving them a faster answer at any time of day."]
>
> **User outcome**
> *How will the new behaviour pattern benefit the user?*
> [What does the user gain? Not what the product does — what the customer's life or experience is better for. E.g. "Less time spent waiting. Certainty about where their request stands. Ability to check without having to explain the situation again."]
>
> **Business outcome**
> *How will the new behaviour pattern benefit the business?*
> [What does [your organisation] gain? Commercial, operational, or strategic benefit. E.g. "Reduced inbound volume reducing cost-to-serve. Improved checkout conversion / appointment adherence. Engagement data that improves future journey design."]
>
> **Intervention**
> *How will we intervene?*
> [What is being built? Described at the concept level — not a feature list, a plain-language description of the intervention. E.g. "A digital status tracker accessible via your app and web, updated in real time as the [process] progresses through key milestones, with a direct contact option if the customer has a specific question."]

### Step 4 — Answer format-specific questions

After the behaviour change questions, the prompt asks a small number of additional questions specific to the chosen format. These vary by format — see format-specific sections below.

### Step 5 — Review and confirm the draft

The prompt produces a draft brief for review. You can ask for specific sections to be rewritten, tightened, or expanded before confirming.

### Step 6 — Request output

> **Default output:** Both `.md` and `.docx` are produced. See **Saving & integrations** below for pushing to a work tracker or workspace.

- *"Give me the document"*

---

## Format-specific questions and templates

---

### Amazon Working Backwards (PR/FAQ)

**Additional questions:**
> - *What is the headline of the press release? (One sentence — what is the customer benefit, stated as if the product already exists.)*
> - *What is the customer problem, in the customer's own words? (Imagine a quote from a real customer.)*
> - *What does success look like one year after launch? (Specific, observable outcomes.)*
> - *What are the top 3 questions a sceptical senior leader would ask about this? (These become the FAQ.)*

**Template:**

```markdown
# [Product / feature name]

*[Company] launches [product] to [customer benefit in one sentence]*

[City, Date] — [Company] today announced [product], a [plain-language description] designed to [customer benefit]. [Second sentence expanding on the benefit and the problem it addresses.]

"[Customer quote — in the customer's voice, describing the problem this solves and the relief of having it solved. Specific and human — not corporate.]"

[Paragraph on what the product does and how. Written for a general audience, no jargon. Focus on the customer experience, not the technology.]

"[Internal spokesperson quote — PM, Head of Product, or equivalent — on why this matters and what it represents for [your organisation]'s commitment to customers.]"

[Paragraph on availability, timeline, or any relevant context.]

---

**Frequently Asked Questions**

**[Sceptical question 1 — e.g. "Why hasn't this been built before?"]**
[Honest, specific answer]

**[Sceptical question 2 — e.g. "How is this different from what competitors offer?"]**
[Honest, specific answer]

**[Sceptical question 3 — e.g. "What happens to customers who don't use digital channels?"]**
[Honest, specific answer]

---

**What success looks like**

One year after launch: [Specific, observable outcomes — metrics, behaviours, customer feedback signals]
```

---

### Lightweight Product Brief

**Additional questions:**
> - *What is out of scope for this initiative? (Explicit exclusions prevent scope creep.)*
> - *What is the highest-risk assumption this brief is making?*
> - *Who needs to approve this before work begins?*

**Template:**

```markdown
# Product brief — [Product / feature name]
[Date] · [Author] · Status: [Draft / For review / Approved]

---

## The opportunity in one sentence
[What is being built and for whom — plain language, no jargon]

## Behaviour change
| | |
|--|--|
| **Target** | [Whose behaviour changes] |
| **Current behaviour** | [What they do today] |
| **New behaviour** | [What they will do instead] |
| **User benefit** | [What the customer gains] |
| **Business benefit** | [What [your organisation] gains] |
| **Intervention** | [What is being built] |

## Success looks like
[2–3 specific, measurable outcomes at a defined time horizon]

## What is in scope
[The initiative boundary — what this covers]

## What is out of scope
[Explicit exclusions — prevents scope creep in refinement]

## Open questions
[What must be answered before or during build — owners named]

## Highest-risk assumption
[The single assumption that, if wrong, most threatens the value of this initiative]

## Approvals needed
[Who signs off and by when]
```

---

### Traditional PRD

**Additional questions:**
> - *What are the functional requirements at a high level? (Not stories — categories of capability.)*
> - *Are there non-functional requirements? (Performance, security, availability, scalability.)*
> - *What are the dependencies? (Teams, systems, third parties.)*
> - *What is the phasing? (MVP vs future phases.)*

**Template:**

```markdown
# Product Requirements Document — [Product / feature name]
[Date] · Version [X] · [Author] · Status: [Draft / For review / Approved]

---

## 1. Overview
[2–3 paragraphs: the opportunity, the user, and what this initiative does. Written for someone encountering this for the first time.]

## 2. Behaviour change
[The behaviour change framework answers — formatted as a table or structured paragraphs]

## 3. Goals and success metrics
[Primary metric, secondary metrics, success thresholds — from `success-metric-definer` if available]

## 4. User
[User profile summary — from `user-profile-definer` if available]

## 5. Use cases
[The confirmed customer journey use cases — from `user-profile-definer`]

## 6. Functional requirements
### MVP (in scope)
[High-level capability areas — not stories]
### Future phases (out of scope)
[What is explicitly deferred]

## 7. Non-functional requirements
[Performance, security, availability, accessibility (WCAG 2.2 AA minimum), data handling]

## 8. Constraints
[Regulatory, legal, technical — from `user-needs-documenter` if available]

## 9. Dependencies
[Teams, systems, third parties — what this initiative requires from outside the squad]

## 10. Open questions and risks
[From `concept-pressure-tester` if available — what remains unresolved]

## 11. Approvals
| Name | Role | Date |
|------|------|------|
```

---

### Lean Canvas

**Additional questions:**
> - *What are the top 3 assumptions this initiative is making that have not yet been validated?*
> - *Who are the early adopters within the target user group — the customers most likely to engage first?*
> - *What is the unfair advantage — what does [your organisation] have that a competitor could not easily replicate for this opportunity?*

**Template:**

```markdown
# Lean Canvas — [Product / feature name]
[Date] · [Author]

| | | |
|--|--|--|
| **Problem** | **Solution** | **Key metrics** |
| [Top 3 problems the target user faces. Evidence-grounded.] | [The concept direction — what is being built, in 3 bullet points.] | [The 2–3 metrics that will tell you if this is working.] |
| **Unique value proposition** | | **Unfair advantage** |
| [What this delivers for the customer that nothing else currently does — in one sentence.] | | [What [your organisation] has that a competitor could not easily copy for this specific opportunity.] |
| **Customer segments** | **Channels** | **Cost structure / Revenue streams** |
| [Target user. Early adopters within that segment.] | [How the product reaches the customer.] | [What this costs to build and operate. What commercial benefit it generates.] |

---

**Top 3 unvalidated assumptions**
1. [Assumption — what must be true for this to work, that has not been confirmed]
2. [Assumption]
3. [Assumption]
```

---

### Stakeholder Narrative

**Additional questions:**
> - *Who is the primary audience for this brief? (e.g. CTO, CMO, board, investment committee)*
> - *What is the single most important thing this audience needs to walk away believing?*
> - *What objection are they most likely to raise — and what is the honest answer?*

**Template:**

The stakeholder narrative has no fixed template. It is written as a story with a clear argument structure:

1. **The moment** — open with a specific, human scenario. Not statistics — a real customer situation that makes the problem tangible.
2. **The problem** — why this moment goes wrong today. What the customer experiences and why it matters commercially.
3. **The opportunity** — what the data shows about scale, frequency, and impact.
4. **What we are going to do** — the intervention, described plainly. Not feature language — what changes for the customer.
5. **Why it will work** — the behaviour change logic. What is different about the customer's situation after this exists.
6. **What we need** — the ask. Resources, decision, approval — stated directly.
7. **The downside of not acting** — what happens if this is not prioritised. Not a threat — a realistic consequence.

---

## Behaviour change framework — why it matters

Every format produces a brief that explicitly answers the six behaviour change questions. These questions are not optional additions — they are the content that makes a product brief useful rather than decorative.

Most briefs answer "what are we building" and stop there. The behaviour change framework forces answers to the harder questions: who specifically changes, how specifically do they change, and what specifically does that change produce for the customer and the business. A brief that cannot answer these questions clearly is a brief describing a feature, not an opportunity.

---

## What this prompt does not do

- It does not validate the concept. That is `concept-pressure-tester`.
- It does not define success metrics. That is `success-metric-definer`.
- It does not produce engineering requirements or user stories. That is `story-writer`.
- It does not replace stakeholder conversation. A good brief creates the conditions for a good conversation — it does not replace it.

---


## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

## Carry-forward

The product brief feeds directly into:
- Validation kick-off — the brief is the entry ticket for validation, alongside the go/no-go criteria
- Stakeholder review / investment decision — the brief is the primary document for any approval process
- `story-writer` — the brief's scope and user information feed directly into epic and story generation
- Launch planning — the brief's audience, value proposition, and behaviour change framing inform positioning and messaging
