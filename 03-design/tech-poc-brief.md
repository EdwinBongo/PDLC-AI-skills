---
name: tech-poc-brief
stage: Design
activity: Tech feasibility validation
version: 1.0
tone: Analyst — precise, technical, direct
outputs: POC blueprint + PM sign-off note + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# tech-poc-brief

A skill for producing a structured POC blueprint that defines what needs to be proven, which architecture options to test, how to test them, what success and failure look like for each, and how long it should take. Takes the feasibility assessment output as its primary input. Requires PM sign-off on success criteria before the POC runs.

---

## Purpose

A proof of concept without a brief is just an engineering experiment with no agreed definition of done. The team builds something, shows it around, and then debates whether it proved enough to proceed — because no one wrote down what "enough" meant before they started.

This skill fixes that. It takes the ambiguities, caveats, and identified spikes from `tech-feasibility-assessor` and converts them into a structured testing blueprint: which architecture options are in scope, what each option needs to demonstrate, what a pass looks like versus a fail, and what the timebox is. The PM signs off on the success criteria before engineering starts. The output becomes the brief the engineering lead works from, and the reference document `tech-poc-findings` uses to assess results.

---

## When to use

Use this skill when:
- `tech-feasibility-assessor` has produced a verdict of Feasible or Feasible with caveats, and the team has decided to proceed to POC
- The feasibility assessment has identified ambiguities, unresolved spikes, or architecture options that need to be tested before the solution can be designed
- The engineering lead needs a structured brief to scope and run the POC, and the PM needs to sign off on success criteria before work begins

Do not use this skill if the feasibility verdict was Not feasible and no path to resolution was identified. Return to Define to reframe the solution direction before commissioning a POC.

Do not use this skill before `tech-feasibility-assessor` has been run. A POC brief without a feasibility assessment has no grounding in what needs to be proven — it is a solution looking for a problem.

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what it is, in a line
3. **The technical context** — the system, stack, or integration this concerns (or "skip" if not known)

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry or tech environment, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, stack, and terminology — and save it as a personalized copy (e.g. `tech-poc-brief--[industry].md`) you can reuse. This assumes a single, fixed context.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## Accepted input formats

**1. `tech-feasibility-assessor` AI-ready `.md` (required)**
The primary input. The skill reads the hypothesis, solution direction, verdict, caveats, ambiguity flags, identified spikes, complexity and effort ratings, and recommended next action. This is required — the POC blueprint is built from the specific unknowns and options the assessment identified.

**2. Additional context (optional)**
Paste or upload any of the following to sharpen the blueprint:
- `success-metric-definer` AI-ready `.md` — success metrics and go/no-go criteria inform what the POC needs to demonstrate at the data layer
- `product-one-pager` — solution scope and behaviour change framing helps calibrate which architecture options are in scope
- Any additional technical context not captured in the assessor — architecture diagrams, existing system documentation, vendor capability statements

**3. Verbal summary**
If the feasibility assessment was done informally without running `tech-feasibility-assessor`, describe the hypothesis, the proposed solution, what was assessed, and what the key unknowns are. The skill will ask structured clarifying questions before building the blueprint. Confidence will be noted as lower than when the assessor output is provided.

---

## How to use

### Step 1 — Provide your inputs
Paste the `tech-feasibility-assessor` AI-ready `.md` and any additional context. The skill reads everything before responding.

### Step 2 — Confirm inferred context

The skill reads the inputs and presents the following for confirmation before building the blueprint:

> **Inferred context — please confirm or correct**
>
> - **Hypothesis:** [Carried forward from assessor]
> - **Solution direction:** [Carried forward from assessor]
> - **Feasibility verdict:** [Carried forward — Feasible / Feasible with caveats]
> - **Caveats to address:** [List of caveats from assessor that the POC must resolve]
> - **Ambiguity flags:** [List of unresolved ambiguities from assessor]
> - **Spikes identified:** [Any spikes from the assessor's Dimension 4]
> - **Architecture options in scope:** [Inferred from ambiguity flags and caveats — to be confirmed or corrected]
> - **Upstream metrics available:** [Yes / No — whether success-metric-definer output was provided]

Correct what is wrong. Confirm what is right. The skill will not build the blueprint until this is confirmed.

### Step 3 — Confirm architecture options

Based on the assessor output, the skill identifies the architecture options the POC should test. It presents these for review before proceeding:

> **Architecture options identified — please confirm, adjust, or add**
>
> | Option | Description | What it resolves |
> |--------|-------------|-----------------|
> | Option A | [e.g. Extend the existing service to support real-time event streaming] | [Which ambiguity or caveat this would resolve] |
> | Option B | [e.g. New standalone microservice with dedicated event bus] | [Which ambiguity or caveat this would resolve] |
>
> Add any options the assessor didn't surface. Remove any that are out of scope. If only one option is viable given the constraints, state this and the skill will build a single-option blueprint.

The skill will flag if the proposed options don't map to any of the ambiguities or caveats from the assessment — an option that doesn't resolve a known unknown is not a useful thing to test at this stage.

### Step 4 — Confirm timebox recommendation

The skill produces a recommended timebox based on:
- The spikes identified in the assessor's Dimension 4 and their estimated effort
- The complexity and effort ratings from the assessor
- The number of architecture options to test
- Whether options can be tested in parallel or must run sequentially

> **Recommended timebox: [X] working days / [X] sprints**
>
> **Basis:**
> - [Spike 1]: [estimated effort from assessor]
> - [Spike 2]: [estimated effort]
> - [Architecture option testing]: [estimated effort per option]
> - [Parallel vs sequential]: [whether options can run in parallel and why]
> - [Buffer]: [recommended contingency, typically 20–30% of total estimate]
>
> **Lower bound:** [X days — knowns only, no scope expansion]
> **Upper bound:** [X days — if key unknowns materialise negatively]
>
> Adjust the timebox before the skill finalises the blueprint. If the adjusted timebox is shorter than the lower bound, the skill will flag this and ask what is being descoped.

### Step 5 — Review the blueprint draft

The skill produces a complete blueprint draft for review. You can:
- Adjust success or failure criteria for any option
- Add or remove test scenarios
- Change the timebox
- Add resource or access requirements the skill missed

The blueprint is not final until you confirm it.

### Step 6 — Generate PM sign-off note

After the blueprint is confirmed, the skill produces a draft PM sign-off note (see Output formats below). This is sent to the PM before the POC starts — their sign-off on the success criteria is recorded before engineering begins, not negotiated after the results are in.

### Step 7 — Request outputs

- *"Give me the full blueprint"* — complete POC blueprint in `.md`
- *"Give me the PM sign-off note"* — draft email for PM review and sign-off
- *"Give me both"* — both documents in sequence
- *"Give me the AI-ready .md"* — structured output for input into `tech-poc-findings`

---

## Output format

---

### POC blueprint

```markdown
# POC blueprint — [Initiative name]
[Date] · Engineering lead: [Name / TBC] · Timebox: [X] working days · Status: Awaiting PM sign-off

---

## Context

**Hypothesis:** [Carried forward from feasibility assessor]
**Solution direction:** [Carried forward]
**Feasibility verdict:** [Feasible / Feasible with caveats]
**What this POC needs to resolve:** [Plain-language statement of what the POC is for — what questions it answers before Design can begin]

---

## Architecture options under test

### Option A — [Name]

**Description:**
[What this option proposes — how the system would be structured, which components are involved, how they connect. Written at the level of architecture, not implementation detail.]

**What it resolves:**
[Which specific ambiguity or caveat from the feasibility assessment this option addresses]

**Test approach:**
[How Option A will be tested. Not a full implementation — a minimal technical demonstration that answers the question. E.g. "Build a lightweight adapter between [System A] and [System B] to verify that [capability] can be achieved at [required volume] without [known constraint] blocking it."]

**Test scenarios:**

| # | Scenario | What it tests | Pass condition | Fail condition |
|---|----------|--------------|----------------|----------------|
| 1 | [Scenario name] | [The specific technical question being answered] | [Observable, measurable outcome that confirms viability] | [Observable outcome that confirms this option is not viable] |
| 2 | … | | | |

Pass and fail conditions must be specific and observable. "It works" is not a pass condition. "The adapter successfully processes [X] events per second without [Y] error rate" is.

**Dependencies required to test:**
- [System / API / environment access needed to run this option's tests]
- [Data or credentials required]

**Estimated effort:** [X days — based on assessor spike estimates]

---

### Option B — [Name]

[Same structure]

---

## Success criteria (requires PM sign-off)

Success criteria apply across all options. They define the minimum bar the POC must reach — across at least one option — for the team to proceed to Design.

| Criterion | What it means | Source |
|-----------|--------------|--------|
| [Criterion 1 — e.g. "At least one option demonstrates real-time event processing at ≥500 events/sec with <0.1% error rate"] | [Plain language explanation] | [From success-metric-definer / assessor / engineering judgement] |
| [Criterion 2] | | |

**PM sign-off required:** These criteria must be agreed by the PM before the POC begins. See PM sign-off note below.

---

## Failure definition

The POC fails if:

| Failure condition | What it means | Recommended next action |
|------------------|--------------|------------------------|
| No architecture option passes all test scenarios for Criterion 1 | [What this reveals about the hypothesis or solution direction] | [Return to Define to reframe / stop and document / explore alternative approach] |
| [Specific failure — e.g. "Required API does not support the event volume needed"] | [What this means for the initiative] | [Specific next action] |

Failure is not a verdict on the team or the initiative. It is information. The recommended next action for each failure condition is stated here — before the POC runs — so the response to a negative result is decided when no one has an emotional stake in the outcome.

---

## Timebox

| | |
|--|--|
| **Start date** | [TBC — to be confirmed at POC kick-off] |
| **End date** | [TBC — start date + timebox] |
| **Duration** | [X working days] |
| **Decision date** | [End date + 1 day for findings consolidation] |

**Testing sequence:**
- [Option A and Option B run in parallel / Option A runs first, Option B runs only if Option A fails / single option]
- [Reason for sequence choice — e.g. "Options are independent and can be tested simultaneously; parallel testing fits within the timebox"]

**Contingency:** [X days buffer — included in the total timebox above]

---

## Resource and access requirements

| Requirement | Type | Status | Owner |
|------------|------|--------|-------|
| [e.g. Access to [System] staging environment] | Environment access | [Confirmed / Pending / Unknown] | [Name / Team] |
| [e.g. [API] test credentials] | Credentials | [Confirmed / Pending / Unknown] | [Name / Team] |
| [e.g. Engineering capacity — [X] days from [Role]] | Capacity | [Confirmed / Pending / Unknown] | [Engineering lead] |

All Pending or Unknown items must be resolved before the POC start date. The skill will flag if any requirement is Unknown and ask how it will be resolved.

---

## What this POC does not test

[Explicit list of things the POC is not trying to prove — equally important as what it is testing. Prevents scope creep during the POC and sets expectations about what will remain open after findings are produced.]

- [e.g. "End-to-end user experience — this is a technical integration test, not a usability test"]
- [e.g. "Production-scale load — tests are run at [X]% of expected production volume to stay within the timebox"]
- [e.g. "Data quality — the POC assumes clean test data; production data quality is assessed separately"]

---

## Carry-forward

The POC blueprint and results feed directly into:
- `tech-poc-findings` — results from each option's test scenarios are recorded against the pass/fail conditions defined here
- `proof-of-value-tester` — the architecture option confirmed by the POC informs test design
- Design — the confirmed option becomes the technical foundation for detailed architecture and design work
```

---

### PM sign-off note

A draft email from the engineering lead to the PM. The PM's sign-off confirms they agree on the success criteria before the POC begins.

```
Subject: POC success criteria — sign-off needed before we start — [Initiative name]

Hi [PM name],

We're ready to start the technical POC for [initiative name]. Before we begin, I need your sign-off on the success criteria — these define what the POC needs to demonstrate for us to proceed to Design.

**What we're testing:**
[One sentence — what the POC is trying to prove, in plain language]

**Success criteria — please confirm you agree:**
[List the success criteria from the blueprint — plain language, no technical jargon]

1. [Criterion 1]
2. [Criterion 2]

**If we meet these criteria:**
We proceed to Design. I'll share the findings document with you and [relevant stakeholders] on [decision date].

**If we don't meet these criteria:**
[Plain language description of the recommended next action from the blueprint — e.g. "We'll need to return to Define to reframe the solution approach before investing further."]

**Timebox:** [X] working days, starting [start date], with findings ready by [decision date].

Please reply to confirm you're happy with these criteria, or flag any changes before [date — ideally 1 day before POC start].

[Engineering lead name]
```

The PM's reply to this email constitutes sign-off. The email thread should be linked in the POC blueprint and referenced in `tech-poc-findings`.

---

### AI-ready `.md` output

A structured markdown file formatted for use as input to `tech-poc-findings`. Contains:
- Hypothesis and solution direction (carried forward)
- Architecture options under test with test scenarios and pass/fail conditions
- Success criteria as confirmed by PM sign-off
- Failure definitions and recommended next actions
- Timebox and decision date
- Resource and access requirements

Request this output with: *"Give me the AI-ready .md"*

---

## Bias guards

**Option proliferation**
If the assessor identified two ambiguities and the team proposes five architecture options, the skill will flag this. Options should map to specific unknowns. Testing options that don't resolve a known ambiguity consumes timebox without producing useful signal. The skill will ask which unknowns each additional option addresses before including it.

**Vague pass conditions**
If a test scenario's pass condition cannot be evaluated as a binary — pass or fail — on the decision date, the skill will flag it and ask for a specific, measurable version. "The system performs well" is not a pass condition.

**Optimistic timebox compression**
If the adjusted timebox is shorter than the lower bound estimate from the assessor's spike analysis, the skill will flag this and ask what is being descoped. Compressed timeboxes produce ambiguous results — not faster answers.

**Success criteria set after results are known**
The PM sign-off step exists to prevent success criteria from being adjusted retroactively to fit results. If this skill is being run after the POC has already started or completed, it will note this and flag that sign-off on criteria at this stage does not protect against post-hoc rationalisation.

**Scope creep into full implementation**
If test scenarios describe a full implementation rather than a minimal technical demonstration, the skill will flag this. A POC tests whether something is possible — it does not build the thing. The test approach should be the smallest demonstration that answers the question.

**Single option with no alternatives**
If only one architecture option is being tested and the assessor flagged multiple ambiguities, the skill will ask whether the single option resolves all of them or whether additional options are needed. Proceeding on one option without testing alternatives means the architecture decision is made before the POC, not by it.

---

## Data threshold warning

If the inputs do not include a `tech-feasibility-assessor` output and the verbal summary does not include clear ambiguities or unknowns to resolve, the skill will display the following before proceeding:

> **No unknowns identified**
> The inputs provided do not identify specific technical unknowns or ambiguities that the POC needs to resolve. A POC without a defined question is an engineering experiment, not a validation exercise. Before building a blueprint, confirm: what specific technical question does this POC need to answer? If the answer is "we just want to build something and see if it works," return to `tech-feasibility-assessor` first to identify the specific unknowns.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not run the POC. It produces the brief the engineering lead uses to run it.
- It does not design the full technical architecture. The POC tests options — Design produces the architecture.
- It does not define customer-facing validation. That is `customer-validator`. A technical POC proves the engineering is achievable; customer validation proves customers want the solution.
- It does not replace PM judgement on success criteria. The skill produces draft criteria based on the assessor output and upstream metrics — the PM reviews and confirms them, not rubber-stamps them.
- It does not guarantee the timebox is achievable. The recommendation is based on the assessor's estimates — engineering leads are responsible for confirming capacity before the POC starts.

---

## Quality checklist

Before sending the PM sign-off note and starting the POC, confirm:

- [ ] Every architecture option maps to a specific ambiguity or caveat from the feasibility assessment — no options are being tested "just to see"
- [ ] Every test scenario has a specific, observable pass condition and a specific, observable fail condition — no vague outcomes
- [ ] The timebox is realistic — not compressed to fit a deadline, with contingency included
- [ ] All resource and access requirements are Confirmed — nothing is Pending or Unknown
- [ ] The PM sign-off note has been sent and a reply received before the POC starts
- [ ] "What this POC does not test" is complete — the team knows what will remain open after findings
- [ ] The decision date is confirmed and calendared

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `tech-poc-findings` — results from each option's test scenarios are recorded against the pass/fail conditions defined here; the blueprint is the reference document for the findings
- `proof-of-value-tester` — the confirmed architecture option from findings informs test design and timelines
- Design — the confirmed option becomes the technical foundation for architecture and design work
