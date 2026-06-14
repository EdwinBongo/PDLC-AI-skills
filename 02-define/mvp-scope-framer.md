---
name: mvp-scope-framer
stage: Define
activity: Confirm MVP vs future phases / Identify risks and open questions
version: 1.0
tone: Analytical — decisive, challenge-oriented, risk-aware
outputs: MVP definition document (.md) — MVP threshold, triage table, Phase 2 backlog, risk register, open questions, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# mvp-scope-framer

A prompt for drawing a principled, defensible line between what ships in MVP and what doesn't — then documenting the risks of drawing it there. Works from the confirmed scope, establishes a specific MVP threshold, triages every in-scope item against it, and produces a risk register covering product and regulatory exposure.

---

## Purpose

Scope definition tells you what's in and out of the release. MVP framing tells you what must be present for the release to be worth making at all — and what can follow. These are different questions, and conflating them is how MVP ends up either too big to ship on time or too thin to deliver real value.

The failure pattern is predictable: without an explicit MVP threshold, every item in scope gets defended as essential by whoever owns it. The PM says yes to too much, the timeline slips, and the team ships late with a product that still has gaps. Or the PM strips scope aggressively without examining which items are actually load-bearing, and ships something that doesn't close the loop for the user.

This skill establishes the threshold first — what the product must do to be worth shipping — then uses it as a consistent filter across every triage decision. The risk register ensures that deferral decisions are made with full awareness of what's being accepted, including regulatory exposure that doesn't disappear because a feature is deferred.

---

## When to use

Use this skill after `scope-definer` has confirmed the full in-scope list for the release, and before backlog generation or sprint planning begins.

**Do not use this skill when:**
- Scope has not yet been defined — run `scope-definer` first
- You are making a go/no-go decision on the product itself — use `go-no-go-documenter`
- You are sizing or estimating the MVP build — this skill defines scope, not effort

---

## Accepted input formats

Provide as many of the following as are available. The skill reads everything before asking a single question.

**Ranked preference — upstream `.md` outputs first:**

1. `scope-definer` AI-ready `.md` — confirmed in-scope list, constraints, deferred items (primary input)
2. `product-one-pager` AI-ready `.md` — user, problem, hypothesis, proposed solution
3. `hypothesis-developer` AI-ready `.md` — core hypothesis and validation conditions
4. `success-metric-definer` AI-ready `.md` — primary metric, success threshold, go/no-go criteria
5. Pasted notes, wiki pages, or a plain-text description of what is being built

The skill requires at minimum a list of in-scope items to triage. If no `scope-definer` output is available, describe what the team intends to build and the skill will construct an inventory from that description before proceeding.

---

## How to use

### Step 1 — Provide inputs

Upload or paste all available inputs. The skill reads everything before responding.

### Step 2 — In-scope inventory review

The skill presents its reading of the in-scope items from the inputs, grouped by type:

> **In-scope inventory — from scope-definer**
>
> | # | Item | Type | Source |
> |---|------|------|--------|
> | 1 | [e.g. "Checkout flow — Steps 1–4"] | Feature / flow | scope-definer |
> | 2 | [e.g. "New-customer onboarding only"] | Product scope | scope-definer |
> | 3 | [e.g. "US and UK markets"] | Geographic scope | scope-definer |
> | 4 | [e.g. "Authenticated users — existing account holders"] | User scope | scope-definer |
> | 5 | [e.g. "Payment provider API integration"] | Integration | scope-definer |
>
> Correct any items that are wrong or missing before confirming.

### Step 3 — MVP threshold definition

Before any triage, the skill establishes the MVP threshold — the specific bar the product must clear to be worth shipping. This is not a generic statement. It is grounded in the inputs.

> **What is the MVP threshold for this product?**
>
> Based on the inputs, a first-pass threshold is proposed below. Confirm, sharpen, or rewrite it — this statement will be used to evaluate every triage decision that follows.
>
> **Proposed threshold:**
> *[e.g. "MVP is the minimum set of features that allows an existing account holder to complete a self-serve account change — from initiation to confirmation — without contacting support. The flow must be accurate, accessible, and compliant with the disclosure requirements that apply. Anything that does not directly enable this outcome is not required for MVP."]*
>
> **Questions to sharpen it:**
> - Is there a specific user action that absolutely must work end-to-end for this to be a real improvement over the status quo?
> - What does the target user experience today, and what is the minimum bar to be meaningfully better?
> - Is there a regulatory or compliance requirement that creates a hard minimum — something that must ship regardless of MVP logic?

### Step 4 — Triage

The skill works through each in-scope item and assigns one of four categories:

| Category | What it means |
|----------|--------------|
| **MVP** | Must be present. Without it, the product fails the MVP threshold or leaves the user without a complete, usable experience. |
| **Phase 2** | Real value. No strong reason to include in MVP. Can ship in a follow-on release without breaking the MVP experience. Has a clear home in Phase 2. |
| **Future initiative** | Requires its own discovery/definition cycle. Too large, too uncertain, or too different in scope to be a Phase 2 item for this initiative. |
| **Cut** | Considered and removed. No current path to build. Documented so it cannot resurface as an assumption. |

For each item, the skill presents its assessment and a rationale. It will challenge any item placed in MVP that does not clearly pass the threshold, and any Phase 2 item that may actually be load-bearing for the MVP experience.

> **Triage table — draft**
>
> | # | Item | Proposed category | Rationale | Challenge |
> |---|------|-------------------|-----------|-----------|
> | 1 | [Item] | MVP | [Why it passes the threshold] | — |
> | 2 | [Item] | Phase 2 | [Why it can be deferred] | [If the item might be load-bearing: "Confirm this can be deferred without leaving the user with an incomplete experience at X point in the flow"] |
> | 3 | [Item] | Future initiative | [Why it requires its own cycle] | — |
> | 4 | [Item] | Cut | [Why it has been removed] | — |
>
> For each proposed triage: confirm, adjust, or override. If you override, note the reason — the reason becomes part of the triage record.

### Step 5 — Engineering validation

Before the MVP scope is finalised, the skill prompts the PM to validate with engineering:

> **Engineering validation — required before finalising**
>
> The MVP scope above has been defined from a product and user perspective. Before it is finalised, engineering must confirm:
>
> 1. Is the MVP scope technically achievable as a coherent release? Are there items categorised as MVP that have dependencies on Phase 2 items — meaning the MVP scope as defined cannot be built without the Phase 2 item?
> 2. Are there any items categorised as Phase 2 that engineering considers load-bearing from an architecture or integration perspective?
> 3. Are there any items categorised as Cut that have already been partially built, creating technical debt if they are not completed?
>
> **Do not finalise this document until engineering has confirmed the MVP scope is coherent from a build perspective.**
>
> Once engineering has confirmed: note who reviewed it, when, and any changes made as a result.

### Step 6 — Risk register

For the finalised MVP scope, the skill produces a risk register covering two categories:

**Product risks** — what could go wrong with the MVP scope as defined:
- Items deferred to Phase 2 that may turn out to be load-bearing for user experience
- Items cut that could resurface as assumptions during build
- MVP scope that is too thin to validate the core hypothesis

**Legal and regulatory risks** — exposure created by the triage decisions:
- Regulatory or legal requirements that apply to deferred items (e.g. consumer-protection disclosures, data-handling rules, marketing-consent rules)
- Regional or jurisdictional variation obligations (e.g. localization requirements) and how deferral is being handled
- Business-rules or eligibility constraints and whether any deferred items create a compliance gap

### Step 7 — Request outputs

- *"Give me the MVP definition document"* — full document in `.md`
- *"Give me the AI-ready output"* — structured `.md` for carry-forward
- *"Give me everything"* — both outputs plus the `.docx`

---

## Output format

---

### MVP definition document

```markdown
# MVP definition — [Initiative name]
[Date] · Defined by: [PM name] · Engineering review: [Name, date]

---

## MVP threshold

[The specific statement defining what the product must do to be worth shipping. 2–3 sentences. Grounded in the user, the problem, and any hard regulatory minimums. Written to be used as a filter — not a mission statement.]

**Core user action:** [The single thing the target user must be able to do end-to-end for this to be a genuine improvement]
**Regulatory minimum:** [Any hard compliance or regulatory floor that cannot be deferred, e.g. "Required disclosure on order confirmation must be present in MVP — not deferrable"]
**What MVP does not need to do:** [Explicit statement of what is deliberately excluded from the MVP experience]

---

## Triage

| # | Item | Category | Rationale |
|---|------|----------|-----------|
| 1 | [Item] | MVP | [Why it passes the threshold] |
| 2 | [Item] | Phase 2 | [Why it can be deferred — and why it won't break the MVP experience] |
| 3 | [Item] | Future initiative | [Why it requires its own discovery/definition cycle] |
| 4 | [Item] | Cut | [Why it has been removed — and what would need to change for it to re-enter scope] |

---

## MVP scope — confirmed

The following items constitute the MVP. This is what must ship for the release to meet the MVP threshold.

| Item | Type | Notes |
|------|------|-------|
| [Item] | Feature / flow | [Any constraint or condition on this item from scope-definer or engineering review] |
| [Item] | Product scope | |
| [Item] | Integration | |

**Engineering review:** Confirmed by [name] on [date]. Changes from engineering review: [None / list changes made]

---

## Phase 2 backlog

Items with confirmed value that are deferred from MVP. Each has a Phase 2 owner and a trigger for re-evaluation.

| Item | Reason for deferral | Phase 2 trigger | Owner |
|------|--------------------|--------------------|-------|
| [Item] | [Why deferred — product reason] | [What must be true before this re-enters scope — e.g. "MVP launch metrics available and support volume confirms user need"] | [PM / owner] |
| [Item] | [Why deferred] | [Trigger] | [Owner] |

---

## Future initiatives log

Items that require their own discovery/definition cycle. Not Phase 2 items — separate initiatives.

| Item | Why it is a separate initiative | Suggested entry point |
|------|--------------------------------|----------------------|
| [Item] | [Too large / too uncertain / requires own user research cycle] | [e.g. "Start at discovery when capacity allows"] |

---

## Risk register

### Product risks

| Risk | Trigger | Probability | Impact | Mitigation |
|------|---------|-------------|--------|------------|
| [e.g. "Saved carts deferred to Phase 2 — users who start a session and leave cannot return to it"] | [User behaviour — drop-off before completion] | Medium | Medium — may increase support volume from interrupted sessions | [Monitor completion rate and session abandonment after launch — trigger Phase 2 scoping if abandonment exceeds [n]%] |
| [e.g. "MVP scope too thin to demonstrate value — primary metric threshold not met"] | [Success metric falls below go/no-go threshold in post-launch monitoring] | Low-medium | High — would trigger a re-scope conversation | [MVP threshold was validated against hypothesis earlier — risk is accepted with monitoring gate in place] |
| [e.g. "Cut item resurfaces as engineering dependency mid-build"] | [Engineering discovers during story breakdown that Cut item is required for a core MVP feature] | Low | High — scope change mid-build | [Engineering review confirmed MVP scope is coherent — any dependency discovered in build escalates to PM immediately] |

### Legal and regulatory risks

| Risk | Item affected | Regulatory basis | Severity | Resolution |
|------|--------------|-----------------|----------|------------|
| [e.g. "Required disclosure on order confirmation — deferred copy review"] | [Order confirmation screen — S04] | Consumer-protection disclosure at point of sale | High — cannot ship S04 without approved disclosure copy | [Legal-approved copy must be provided before S04 is built — open item with Legal, due [date]] |
| [e.g. "Marketing-consent for email confirmation — Phase 2 email flow"] | [Post-checkout email confirmation] | Marketing-consent rules for commercial electronic messages | Medium — Phase 2 email feature triggers a consent review before it can ship | [Legal to confirm consent basis when Phase 2 email feature enters scope — flagged as Phase 2 dependency] |
| [e.g. "Localized version — deferred from MVP"] | [Full audience in a regulated market] | Regional language / localization obligation | High — time-bound obligation | [Legal has confirmed deferral is acceptable for v1 with a 6-month delivery commitment — see scope-definer constraints register] |
| [e.g. "Business-rules engine gap — enterprise tier excluded from MVP"] | [Enterprise product scope] | Business / eligibility rules | Low — enterprise explicitly excluded | [Documented in scope-definer. No obligation for MVP scope.] |

---

## Open questions

Questions not yet resolved that could affect MVP scope. Each requires a decision before the scope is finalised.

| Question | Impact on scope | Owner | By when |
|----------|----------------|-------|---------|
| [e.g. "Sign-off on pricing rules for checkout step 3 — not yet obtained. If changes are required, Step 3 may need to be redesigned."] | Could affect S03 scope or design | Business lead / PM | [Date] |
| [e.g. "Legal confirmation of disclosure copy — outstanding. S04 cannot be built until approved copy is available."] | Blocks S04 from entering build | Legal / PM | [Date] |
```

---

### AI-ready output

```markdown
## AI-READY OUTPUT — mvp-scope-framer
Initiative: [name]
Defined: [date]
PM: [name]
Engineering review: [name, date]

### MVP THRESHOLD
[One paragraph — what the product must do to be worth shipping, including any regulatory minimum]

### MVP SCOPE
- [Item] — [type]
- [Item] — [type]

### PHASE 2 BACKLOG
- [Item] — reason: [reason] — trigger: [trigger] — owner: [name]

### FUTURE INITIATIVES
- [Item] — reason: [reason]

### CUTS
- [Item] — reason: [reason]

### PRODUCT RISKS
- [Risk] — probability: [H/M/L] — impact: [H/M/L] — mitigation: [mitigation]

### REGULATORY RISKS
- [Risk] — item: [item] — basis: [regulatory basis] — severity: [H/M/L] — resolution: [resolution]

### OPEN QUESTIONS
- [Question] — owner: [name] — by: [date]
```

---

## Bias guards

**MVP inflation**
The most common failure at this stage: items get placed in MVP because their owner argues they are essential, not because they genuinely pass the MVP threshold. The skill tests every MVP call against the threshold statement. If an item cannot be directly connected to the core user action or the regulatory minimum, it is not MVP — it is Phase 2 at best.

**Regulatory deferral**
Regulatory and compliance items are deferred to Phase 2 because they are hard, not because they are genuinely deferrable. A required disclosure or a marketing-consent requirement does not become optional because it is inconvenient for the MVP timeline. The skill probes every legal/regulatory item in scope and flags any that cannot be deferred regardless of MVP logic.

**Unvalidated cuts**
Items categorised as Cut without a documented reason will resurface during build as unstated assumptions. Every Cut item must have a reason. "We're not building this" is not a reason — "We're not building this because it requires a separate pricing-engine integration that is not in scope for this initiative" is.

**Engineering surprise**
An MVP scope that looks coherent from a product perspective may have hidden technical dependencies. The engineering validation step is not optional — a PM who finalises MVP scope without engineering review accepts the risk of discovering mid-build that "minimum" meant something different to the team building it.

**Phase 2 as a dumping ground**
Phase 2 items without a trigger condition and an owner are items that will never be revisited on any principled basis. Every Phase 2 item requires a trigger — not a vague "after launch" but a specific condition that would bring it back into scope.

---

## Data threshold warning

**If no `scope-definer` output is available:** The skill will ask the PM to describe what is in scope before proceeding. The triage will be less precise because the constraint context from `scope-definer` will be missing — the regulatory and constraint risks in particular may be incomplete.

**If no `hypothesis-developer` or `success-metric-definer` output is available:** The MVP threshold will be harder to ground in a specific hypothesis. The skill will ask the PM to define what success looks like before establishing the threshold.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not estimate build effort or assess technical feasibility — that is the engineering team's input
- It does not write user stories — that is `story-writer`
- It does not replace the go/no-go decision — use `go-no-go-documenter` for that
- It does not update the product one-pager — use `product-one-pager-updater` after this skill to incorporate the MVP definition
- It does not map technical dependencies — that is `dependency-mapper`

---

## Quality checklist

Before sharing the MVP definition with stakeholders:

- [ ] MVP threshold is specific enough to be used as a filter — not a mission statement
- [ ] Every MVP item is directly connected to the core user action or the regulatory minimum
- [ ] Every Phase 2 item has a trigger condition and an owner
- [ ] Every Cut item has a documented reason
- [ ] Engineering has confirmed the MVP scope is coherent from a build perspective — name and date recorded
- [ ] Every regulatory risk has a resolution path — not just acknowledged
- [ ] Open questions have owners and dates

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `product-one-pager-updater` — MVP scope and risk register update the product one-pager with what was learned through definition and planning
- `dependency-mapper` — confirmed MVP scope drives the dependency mapping exercise
- `story-writer` — MVP scope and Phase 2 backlog become inputs to backlog generation
