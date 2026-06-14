---
name: scope-definer
stage: Define
activity: Define what is in and out of scope / Identify constraints
version: 1.0
tone: Analytical — precise, structured, challenge-oriented
outputs: Scope definition document (.md) — scope statement, in/out table, constraints register, deferred items log, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# scope-definer

A prompt for making build scope explicit, defensible, and constraint-aware before a single story is written. Takes upstream design and planning outputs, infers what the artefacts imply is in scope, probes the PM on constraints and deferrals, and produces a single document that survives the first stakeholder challenge.

---

## Purpose

Scope is rarely undocumented — it's just distributed. By the end of solution design, it lives across the screen inventory, the handoff document, the product one-pager, and a dozen conversations. The problem isn't that the PM doesn't know what's in scope. The problem is that it hasn't been assembled into a single, signed-off artefact that everyone is reading from.

The cost of skipping this step shows up mid-build: a stakeholder asks why a feature isn't included, an engineer builds to a broader interpretation than intended, a deferred item resurfaces as an assumption. None of these conversations are difficult — they're just expensive at that point.

This skill assembles everything implied by the artefacts, surfaces the constraints that are shaping the boundary, forces a decision on deferred items, and produces a document the PM can take to sign-off with confidence.

---

## When to use

Use this skill at the start of planning, after solution design artefacts are complete and before backlog generation or sprint planning begins.

**Do not use this skill when:**
- Solution design is not complete — scope defined before the design is stable will need to be redone
- You are scoping a discovery spike or POC — use `pov-test-designer` instead
- You are updating scope mid-build — this skill is for initial scope definition; mid-build changes need a scope change record, not a new scope-definer run

---

## Accepted input formats

Provide as many of the following as are available. The skill reads everything before asking a single question. More inputs means fewer questions and a more accurate first-pass scope inference.

**Ranked preference — upstream `.md` outputs first:**

1. `handoff-packager` AI-ready `.md` — screen inventory, artefact index, open items log
2. `product-one-pager` AI-ready `.md` — initiative summary, user, problem, proposed solution
3. `nfr-definer` AI-ready `.md` — non-functional requirements and technical constraints
4. `compliance-regulatory-checker` AI-ready `.md` — regulatory and compliance constraints
5. Pasted notes, emails, wiki pages, or a plain-text description of what is being built

The skill works with whatever is available. If only a description is provided, the constraint probe becomes more extensive.

---

## How to use

### Step 1 — Provide inputs

Upload or paste all available inputs. The skill reads everything before responding.

### Step 2 — Implied scope review

Before asking any questions, the skill presents its first-pass reading of what the inputs imply is in scope:

> **Implied scope — first pass**
>
> Based on the inputs provided, the following appears to be in scope for this release:
>
> **Features / screens**
> - [Inferred from screen inventory or design artefacts]
>
> **User types**
> - [Inferred from persona or user profile references]
>
> **Products / lines of business**
> - [Inferred from one-pager or compliance checker]
>
> **Integrations**
> - [Inferred from nfr-definer or architecture references]
>
> **Apparent exclusions** (implied but not confirmed)
> - [Anything referenced in inputs but not clearly in scope]
>
> Review this before answering the questions below. Correct anything that's wrong — the constraint probe will be much more useful if the implied scope is accurate.

### Step 3 — Constraint probe

The skill asks a structured set of questions across four constraint categories. Answer each in as much detail as is available — partial answers are fine.

> **System and architecture constraints**
> - Are there any system limitations that affect what can be built in this release? (e.g. API rate limits, legacy system dependencies, platform restrictions)
> - Are there architectural decisions — from the `nfr-definer` or architecture review — that constrain the scope of this release?
>
> **Regulatory and compliance constraints**
> - Are there regulatory, legal, or industry-standard requirements that create hard boundaries on what must or cannot be included? (e.g. payment regulations for a fintech checkout, data-handling rules for a healthcare app)
> - Are there regional or jurisdictional variation requirements (e.g. language obligations, data-residency rules) that affect scope or sequencing?
> - Are there outstanding compliance or legal sign-offs that could change what ships in this release?
>
> **Business-rules constraints**
> - Are there business rules, pricing-engine limitations, or eligibility constraints that affect the features or user types in scope?
> - Has the business confirmed their requirements for this release, or are there open items that could expand or contract scope?
>
> **Timeline and capacity constraints**
> - Is there a fixed delivery date or milestone driving the scope boundary?
> - Are there team capacity or skill constraints that are shaping what's in or out?

### Step 4 — Scope challenge

Once the implied scope and constraints are confirmed, the skill reviews them together and flags any tension:

> **Scope tensions identified**
>
> | Tension | Type | Recommendation |
> |---------|------|----------------|
> | [e.g. "A localized version is implied in scope by the compliance checker output but the delivery timeline is not confirmed"] | Regulatory / scope | [e.g. "Confirm whether localization ships in v1 or is deferred with a documented timeline obligation"] |
> | [e.g. "Screen S07 references a third-party data feed that nfr-definer flagged as high-risk dependency"] | Technical constraint | [e.g. "Confirm whether S07 is in scope or deferred pending dependency resolution"] |
>
> For each tension: confirm how it will be resolved before the scope document is finalised.

### Step 5 — Review and confirm deferred items

The skill presents a draft deferred items log for the PM to review and extend:

> **Deferred items — draft**
>
> The following items appear to have been considered and excluded. For each, confirm the reason and — critically — the trigger for re-evaluation.
>
> | Item | Inferred reason for deferral | Confirm / correct | Re-evaluation trigger |
> |------|------------------------------|-------------------|-----------------------|
> | [Item] | [Inferred from inputs] | | |

### Step 6 — Request outputs

Once the scope is confirmed and tensions are resolved:

- *"Give me the scope document"* — full scope definition document in `.md`
- *"Give me the AI-ready output"* — structured `.md` for carry-forward
- *"Give me everything"* — both outputs plus the `.docx`

---

## Output format

---

### Scope definition document

```markdown
# Scope definition — [Initiative name]
[Date] · Defined by: [PM name] · Stage: pre-build planning

---

## Scope statement

[2–3 sentences. What is being built, for whom, and what is explicitly not included in this release. Written to survive being read in isolation — clear enough that a stakeholder who hasn't read the handoff document understands the boundary.]

---

## In scope

| Item | Type | Rationale |
|------|------|-----------|
| [e.g. "New checkout flow — Steps 1–4"] | Feature | [e.g. "Core user journey confirmed in solution design — all screens designed and signed off"] |
| [e.g. "New-customer onboarding only"] | Product scope | [e.g. "Returning-customer flows excluded — separate initiative"] |
| [e.g. "US and UK markets"] | Geographic scope | [e.g. "EU excluded — localization requirements deferred to v1.1"] |
| [e.g. "Authenticated users — existing account holders"] | User scope | [e.g. "Guest checkout excluded — not designed in this release"] |

---

## Out of scope

| Item | Type | Reason | Deferred to |
|------|------|--------|-------------|
| [e.g. "Saved carts"] | Feature | [e.g. "Significant back-end complexity — would add 6 weeks to timeline. Deferred with PM sign-off."] | Phase 2 |
| [e.g. "Localized version"] | Regulatory / content | [e.g. "Content and QA capacity insufficient for v1. Localization obligation acknowledged — must ship within 6 months of launch. Legal sign-off obtained."] | v1.1 — by [date] |
| [e.g. "Enterprise tier"] | Product scope | [e.g. "Pricing engine does not support real-time enterprise quoting in this architecture"] | Separate initiative |

---

## Constraints register

### System and architecture

| Constraint | Impact on scope | Source |
|-----------|----------------|--------|
| [e.g. "Core API: 3 calls/sec rate limit"] | [e.g. "Rate limiting required on checkout steps 2–3 — engineering spike needed before S02 is built"] | [e.g. "nfr-definer output — [date]"] |
| [e.g. "Platform limited to web — no native mobile in this release"] | [e.g. "Mobile responsive only — no native app scope"] | [e.g. "Architecture review — [date]"] |

### Regulatory and compliance

| Constraint | Impact on scope | Source |
|-----------|----------------|--------|
| [e.g. "Payment disclosure requirements — order confirmation"] | [e.g. "Legal-approved disclosure copy required on S04 before this screen ships"] | [e.g. "compliance-regulatory-checker — [date]"] |
| [e.g. "Localization obligation for a regulated market"] | [e.g. "That market excluded from v1. Localized version must ship within 6 months of launch."] | [e.g. "Legal — [date]"] |

### Business rules

| Constraint | Impact on scope | Source |
|-----------|----------------|--------|
| [e.g. "Pricing engine: real-time enterprise quoting not supported"] | [e.g. "Enterprise tier out of scope for this release"] | [e.g. "Business team — [date]"] |
| [e.g. "Sign-off on pricing rules required before checkout step 3 ships"] | [e.g. "S03 blocked until confirmation — must be resolved before sprint containing S03"] | [e.g. "Business lead — [date]"] |

---

## Deferred items log

Items considered for this release and explicitly deferred. Each item has a trigger condition for re-evaluation — without this, deferred items resurface mid-build as assumptions.

| Item | Why deferred | Re-evaluation trigger | Owner |
|------|-------------|----------------------|-------|
| [e.g. "Saved carts"] | [e.g. "Timeline — would add 6 weeks. PM accepted trade-off."] | [e.g. "Phase 2 scoping session — after v1 launch metrics are available"] | [PM name] |
| [e.g. "Localized version"] | [e.g. "Content and QA capacity. Localization obligation acknowledged."] | [e.g. "Must re-enter scope by [date] — compliance deadline"] | [PM / Legal] |
| [e.g. "Guest checkout flow"] | [e.g. "Not designed in solution design — would require a new design cycle"] | [e.g. "Future initiative — initiate discovery when conversion data from authenticated flow is available"] | [PM name] |

---

## Open scope questions

Items not yet resolved at the time this document was produced. Each must be resolved before sign-off.

| Question | Owner | By when |
|----------|-------|---------|
| [e.g. "Sign-off on pricing rules for S03 — not yet obtained"] | [Business lead / PM] | [Date] |
| [e.g. "Legal confirmation of localization timeline obligation"] | [Legal / PM] | [Date] |
```

---

### AI-ready output

```markdown
## AI-READY OUTPUT — scope-definer
Initiative: [name]
Defined: [date]
PM: [name]

### SCOPE SUMMARY
[One paragraph — what is in scope, for whom, and what is explicitly excluded]

### IN SCOPE
- [Item] — [type] — [rationale]
- [Item] — [type] — [rationale]

### OUT OF SCOPE
- [Item] — [reason] — deferred to: [phase / initiative / date]

### CONSTRAINTS
System / architecture:
- [Constraint] — impact: [impact]

Regulatory / compliance:
- [Constraint] — impact: [impact]

Business rules:
- [Constraint] — impact: [impact]

### DEFERRED ITEMS
- [Item] — reason: [reason] — re-evaluation trigger: [trigger] — owner: [name]

### OPEN SCOPE QUESTIONS
- [Question] — owner: [name] — by: [date]
```

---

## Bias guards

**Scope inflation**
The most common failure mode at this stage: items keep being added without anything being removed, and the scope boundary quietly expands to accommodate every request. The skill tracks the difference between the implied scope from artefacts and the confirmed scope after the probe — any additions require an explicit rationale.

**Constraint acknowledgement without documentation**
Regulatory and business-rules constraints often get acknowledged verbally but never written down. This skill requires every constraint to be documented with its source and impact — "we know about the disclosure requirement" is not sufficient.

**Optimism about deferred items**
Deferred items without a trigger condition are items that will never be re-evaluated on any principled basis. The skill requires a trigger for every deferred item — not a vague "Phase 2" but a specific condition that would bring it back into scope.

**Implied scope acceptance**
The first-pass implied scope is inferred, not confirmed. The skill surfaces it explicitly so the PM can correct it — not so they can accept it without reading it. An uncorrected implied scope that turns out to be wrong is the skill's fault for not making the inference visible enough.

**Constraint source gaps**
A constraint without a source is a constraint that can't be verified or challenged. Every constraint must have a named source — a document, a team, a date. This is especially important for regulatory and business-rules constraints, where the source determines how fixed the constraint is.

---

## Data threshold warning

**If only a description is provided (no upstream `.md` outputs):** The implied scope review will be shallow and the constraint probe will be longer. The skill will ask more questions to compensate — expect a more interview-style session before the document is produced.

**If the handoff-packager output is not available:** The screen-level scope cannot be inferred. The skill will ask the PM to describe what screens and states are in scope directly.

**If no constraint information is provided:** The skill will run the full constraint probe across all four categories. It cannot produce a constraints register from artefacts alone — constraint documentation requires PM input.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not assess technical feasibility — that is `tech-feasibility-assessor`
- It does not estimate build effort or sprint capacity
- It does not write user stories or acceptance criteria — that is `story-writer`
- It does not get scope sign-off — it produces the document that enables the PM to get sign-off
- It does not define MVP vs future phases — that is `mvp-scope-framer`

---

## Quality checklist

Before sharing the scope document with stakeholders:

- [ ] Implied scope was reviewed and corrected by the PM — not accepted without scrutiny
- [ ] Every out-of-scope item has a reason, not just a label
- [ ] Every constraint has a named source and a documented impact
- [ ] Every deferred item has a re-evaluation trigger and an owner
- [ ] Open scope questions have owners and dates — not left as open questions without a path to resolution
- [ ] Scope statement can be read in isolation and correctly describe the boundary to someone who hasn't seen the artefacts

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `mvp-scope-framer` — confirmed scope and constraints are the primary input for MVP vs future phases decision
- `dependency-mapper` — in-scope features and integrations drive the dependency mapping exercise
- `story-writer` — in-scope screen and feature list shapes backlog generation
