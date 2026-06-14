---
name: tech-feasibility-assessor
stage: Design
activity: Tech feasibility assessment
version: 1.0
tone: Analyst — precise, technical, direct
outputs: Human-readable feasibility assessment + stakeholder summary + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# tech-feasibility-assessor

A skill for assessing the technical feasibility of a confirmed product hypothesis. Works across four dimensions — constraints, dependencies, data availability, and complexity — and produces a clear verdict with evidence, ambiguity flags, and a recommendation on whether to proceed to POC.

---

## Purpose

Technical feasibility assessments happen informally all the time and formally almost never. Engineering leads form a view quickly, share it in a meeting, and the team proceeds — or doesn't — without a structured record of what was assessed, what assumptions were made, or what would change the verdict.

This skill makes the assessment rigorous. It takes the confirmed hypothesis and solution direction and works through each feasibility dimension systematically, surfaces what is known versus assumed, flags where the verdict depends on information not yet available, and produces a document that can be reviewed, challenged, and carried forward into POC planning or used as the basis for a decision to stop.

The verdict is not a single word. It is a position, with evidence behind it and explicit acknowledgment of where that evidence is thin.

---

## When to use

Use this skill when:
- A problem hypothesis has been confirmed through `hypothesis-developer` and a solution direction has been defined through earlier Define-stage outputs
- The team is entering validation and needs to establish whether the proposed solution is technically achievable before investing in a POC or customer validation
- An engineering lead or architect needs to produce a structured feasibility record for review by the PM or leadership

Do not use this skill before a hypothesis and solution direction exist. Feasibility assessment without a defined problem and approach produces a generic technical audit, not a useful verdict. Return to `hypothesis-developer` and `product-one-pager` first.

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what it is, in a line
3. **The technical context** — the system, stack, or integration this concerns (or "skip" if not known)

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry or tech environment, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, stack, and terminology — and save it as a personalized copy (e.g. `tech-feasibility-assessor--[industry].md`) you can reuse. This assumes a single, fixed context.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from any combination of:
- `hypothesis-developer` — confirmed hypothesis, assumptions, and entry criteria
- `product-one-pager` — solution direction, scope, and behaviour change framing
- `user-needs-documenter` — constraints, regulatory context, and technical requirements
- `success-metric-definer` — primary metrics and data requirements (informs data availability dimension)

The more upstream context provided, the more precise the assessment. Provide what exists — the skill will note what is missing and adjust confidence accordingly.

**2. Pasted summary or brief**
If formal upstream outputs don't exist, paste a description of the hypothesis, the proposed solution, and any known technical context. The skill will ask structured clarifying questions before assessing.

**3. Description only**
Describe the initiative in plain language. The skill will ask for what it needs before proceeding. Assessment confidence will be lower and flagged accordingly.

At minimum, the skill needs: a hypothesis or problem statement, and enough description of the proposed solution direction to identify what it would require technically. It will not produce a verdict from a product name or category alone.

---

## How to use

### Step 1 — Provide your inputs
Paste upstream outputs, a written brief, or a plain description. The skill reads everything before responding.

### Step 2 — Confirm inferred context

The skill reads the inputs and presents the following for confirmation before any assessment begins:

> **Inferred context — please confirm or correct**
>
> - **Hypothesis:** [Confirmed problem hypothesis — carried forward from upstream or inferred from description]
> - **Proposed solution direction:** [Plain-language description of what is being built — inferred from inputs]
> - **Upstream outputs detected:** [Which skill outputs have been provided — e.g. hypothesis-developer, product-one-pager]
> - **Gaps in upstream context:** [What is missing that would improve assessment confidence]
> - **Primary user / customer segment:** [Inferred from hypothesis]

Correct what is wrong. Confirm what is right. The skill will not begin assessing until this is confirmed.

### Step 3 — Provide tech stack context

Before assessing, the skill asks for the team's current technical environment. This is required — feasibility cannot be assessed in a vacuum. The skill will ask:

> **Tech stack inputs — please complete before the assessment begins**
>
> Answer as many of the following as apply. Leave blank what is genuinely unknown — the skill will flag those gaps in the assessment rather than assume.
>
> 1. **Core platform(s)** — What systems does this initiative need to work with or build on? (e.g. existing web app, mobile app, internal admin tool, CRM, data platform)
> 2. **Languages and frameworks in use** — What does the engineering team currently build in?
> 3. **Data sources** — Where does relevant customer or product data currently live? What format is it in? Is it accessible via API, direct DB access, or file export?
> 4. **Third-party services** — What external APIs, vendors, or data providers are currently in use that this initiative might touch or depend on?
> 5. **Infrastructure** — Cloud provider, deployment model, key constraints (e.g. on-premise requirements, data residency rules)
> 6. **Known technical debt or constraints** — Are there existing system limitations, deprecated components, or architectural decisions that would affect what can be built?
> 7. **Team capability** — What are the core engineering skills on the team? Are there capability gaps relevant to this solution direction (e.g. no ML experience if the solution requires it)?
> 8. **Regulatory or security constraints** — Any data handling, privacy, or security requirements the solution must comply with (e.g. data privacy law, PCI-DSS, internal security policies)?

The skill will make its best assessment from whatever is provided. Where inputs are missing, it will flag the gap explicitly and note how it affects assessment confidence rather than making an assumption.

### Step 4 — Run the assessment

The skill assesses across four dimensions in sequence, presenting findings after each before proceeding to the next. You can pause at any dimension to add information or correct the direction.

### Step 5 — Review the verdict

After all four dimensions are assessed, the skill produces an overall verdict and flags any ambiguities that are verdict-changing. You can ask for any dimension to be reassessed with additional information.

### Step 6 — Request outputs

Once confirmed:
- *"Give me the full assessment"* — complete feasibility assessment in `.md`
- *"Give me the stakeholder summary"* — one-page version for PM or leadership audience
- *"Give me both"* — both documents
- *"Give me the AI-ready .md"* — structured output for input into `tech-feasibility-validator`

---

## Assessment dimensions and output format

---

### Dimension 1 — Technical constraints

What existing systems, architectural decisions, or platform limitations affect what can be built and how?

---

**Constraints inventory**

| # | Constraint | Source | Impact on solution | Verdict-changing? |
|---|-----------|--------|-------------------|------------------|
| 1 | [Constraint description] | [Where this comes from — e.g. existing architecture, regulatory requirement, platform limitation] | [How this affects the proposed solution] | Yes / No / Depends |
| 2 | … | | | |

**Verdict-changing** = if this constraint cannot be resolved or worked around, does it flip the feasibility verdict? Constraints that are verdict-changing are flagged again in the overall verdict.

**Known unknowns**
Constraints that may exist but could not be confirmed from the inputs provided:
- [Constraint area — e.g. "Database schema for [system] was not provided — unknown whether the required data structure exists"]
- [What would need to happen to resolve this unknown]

**Constraints summary**
[One paragraph. What the constraints picture looks like overall — whether the solution is working with, around, or against existing architecture. Written plainly for an engineering or PM audience.]

---

### Dimension 2 — Third-party dependencies

What external APIs, vendors, data providers, or services does this solution require — and what is the risk associated with each?

---

**Dependency inventory**

| # | Dependency | Type | Currently in use? | Availability | Risk |
|---|-----------|------|------------------|-------------|------|
| 1 | [Dependency name] | API / Vendor / Data provider / Service | Yes / No / Unknown | Available / Restricted / Unknown | Low / Medium / High |
| 2 | … | | | | |

**Availability** = whether this dependency can be accessed under current contracts, licences, or access arrangements.
**Risk** = combined reading of: how critical this dependency is to the solution, how stable it is, and what the fallback is if it fails or changes.

**New dependencies required**
Dependencies not currently in place that would need to be established:
- [Dependency] — [what it provides, estimated effort to establish, risk if unavailable]

**Dependency summary**
[One paragraph. Whether the solution is primarily self-contained, leans on existing stable dependencies, or introduces new external dependencies that carry meaningful risk.]

---

### Dimension 3 — Data availability

Does the data required to build, run, and measure this solution exist, is it accessible, and is it clean enough to be useful?

---

**Data requirements**

First, the skill identifies what data the solution needs across three categories:

- **Operational data** — data the solution needs to function (e.g. user records, transaction data, event data)
- **Measurement data** — data needed to track success metrics defined in `success-metric-definer` (if available)
- **Training or reference data** — data needed to configure, personalise, or improve the solution over time (e.g. if ML or rules-based logic is involved)

**Data inventory**

| # | Data requirement | Category | Currently tracked? | Accessible? | Quality | Gap |
|---|----------------|----------|------------------|-------------|---------|-----|
| 1 | [What data is needed] | Operational / Measurement / Training | Yes / No / Partial | Yes / No / Needs work | High / Medium / Low | [What is missing or unreliable] |
| 2 | … | | | | | |

**Quality** = the skill's assessment of whether the data is clean, consistent, and complete enough to be used — based on what has been described. Where data quality cannot be verified from inputs, it is marked Unknown and flagged.

**Data gaps**
Any required data that does not currently exist or cannot be accessed:

> ⚑ **Data gap:** [Data requirement] is not currently tracked / accessible / of sufficient quality. Before this solution can be built or measured reliably, the following must be true: [what needs to happen — instrument the event / negotiate data access / resolve data quality issue / define a proxy].

**Data availability summary**
[One paragraph. Whether the solution is data-ready, has manageable gaps, or has a fundamental data availability problem that affects feasibility.]

---

### Dimension 4 — Complexity and effort

How technically complex is this solution, and how much engineering effort would it require?

These are assessed separately. Complexity is about the level of engineering skill and architectural sophistication required. Effort is about how long it would take.

---

**Complexity rating: Low / Medium / High**

| Rating | What it means |
|--------|--------------|
| **Low** | Achievable with the team's current skills and existing patterns. No novel technical problems to solve. Standard implementation. |
| **Medium** | Requires skills the team has but hasn't applied to this problem type before, or involves integrating systems in a non-standard way. Solvable but not routine. |
| **High** | Requires skills the team may not have, novel architectural decisions with no clear precedent, or significant integration complexity across multiple systems. |

**Complexity rating:** [Low / Medium / High]

**What makes it complex:**
- [Specific factor 1 — e.g. "Requires real-time event processing the team has not built before"]
- [Specific factor 2]
- [Specific factor 3 if applicable]

**What could reduce complexity:**
- [Simplification 1 — e.g. "Scoping to batch processing rather than real-time reduces this significantly"]
- [Simplification 2]

---

**Effort estimate: T-shirt sizing**

| Size | What it means |
|------|--------------|
| **XS** | Days to a week. Single engineer, self-contained. |
| **S** | 1–2 weeks. One or two engineers, limited dependencies. |
| **M** | 2–6 weeks. Small squad, some cross-team coordination. |
| **L** | 6–12 weeks. Multiple engineers, significant cross-team dependencies, phased delivery likely. |
| **XL** | 12+ weeks. Significant programme of work. Likely requires dedicated squad and phased roadmap. |

**Effort estimate:** [XS / S / M / L / XL]

**Range:** [Lower bound] to [Upper bound]
The range reflects uncertainty at this stage. The lower bound assumes knowns only; the upper bound includes the most likely unknowns materialising.

**Key effort drivers:**
- [Driver 1 — e.g. "Third-party API integration with unknown documentation quality"]
- [Driver 2]

**What would most reduce effort:**
- [Reduction 1 — e.g. "Reusing the existing notification service rather than building a new delivery mechanism"]
- [Reduction 2]

**Spikes required before reliable estimation:**
A spike is a time-boxed investigation needed to resolve an unknown before effort can be estimated with confidence.

| Spike | What it resolves | Estimated spike effort |
|-------|-----------------|----------------------|
| [Spike description] | [Which unknown this would close] | [e.g. 2–3 days] |

If no spikes are required, the skill states this explicitly.

---

## Overall verdict

**Verdict: Feasible / Feasible with caveats / Not feasible**

---

**Feasible**
The assessment across all four dimensions supports proceeding. No verdict-changing blockers identified. The recommended next step is `tech-feasibility-validator` to design and commission a POC.

**Feasible with caveats**
The solution is technically achievable, but one or more significant conditions must be met. Caveats are listed explicitly — each is either a prerequisite (must be resolved before proceeding) or a constraint (the solution must be designed to work within it).

| Caveat | Type | What it requires | Who owns it |
|--------|------|-----------------|-------------|
| [Caveat description] | Prerequisite / Constraint | [What needs to happen] | [Engineering / PM / Legal / Vendor] |

**Not feasible**
The solution as currently described cannot be built within the identified constraints, dependencies, or data availability conditions. The verdict is not permanent — it is specific to the current framing.

**What would need to change:**
- [Change 1 — e.g. "Scoping out the real-time requirement and building batch processing first"]
- [Change 2 — e.g. "Securing a data sharing agreement with [third party] before proceeding"]

---

**Ambiguity flags**

Where the verdict depends on information not yet available, the skill flags each ambiguity explicitly:

> ⚑ **Ambiguity:** [What is uncertain — e.g. "Whether [system] exposes an API that supports [capability] at the required volume"]. If this resolves positively: verdict remains [Feasible / Feasible with caveats]. If this resolves negatively: verdict changes to [Not feasible / Feasible with additional caveats]. Recommended action: [How to resolve — e.g. "Spike: 1–2 days to verify API capability against documented rate limits"].

**Verdict confidence: High / Medium / Low**
[One sentence explaining the confidence rating — e.g. "Medium: core constraints are well understood, but two data availability unknowns could affect the verdict if they resolve negatively."]

---

**Recommended next action**
[A direct, single recommendation. Either: proceed to `tech-feasibility-validator` to design the POC / resolve [specific ambiguity] before proceeding / return to Define to reframe the solution direction / stop and document the finding.]

---

## Stakeholder summary

A one-page version for a PM or leadership audience. Contains:
- Hypothesis and solution direction (two sentences)
- Verdict and confidence level
- Caveats or blockers in plain language — no technical jargon
- Recommended next action
- One table summarising each dimension: rating and key finding only

Request this output with: *"Give me the stakeholder summary"*

---

## AI-ready `.md` output

A structured markdown file formatted for use as input to `tech-feasibility-validator`. Contains:
- Confirmed hypothesis and solution direction
- All four dimension assessments with ratings
- Overall verdict and confidence level
- Caveats and ambiguity flags as structured lists
- Spikes identified, with effort estimates
- Recommended next action

Request this output with: *"Give me the AI-ready .md"*

---

## Bias guards

**Feasibility optimism**
Engineering leads under delivery pressure — or excited about a technical challenge — tend to rate feasibility higher than the evidence supports. The skill will flag if the assessment is drawing on assumptions rather than confirmed information, and will ask for the evidence basis before assigning a Feasible verdict to any dimension with unresolved unknowns.

**Complexity inflation**
The inverse bias: overestimating complexity to create space, avoid accountability, or signal engineering rigour. If complexity ratings are High across multiple dimensions without specific technical justification, the skill will ask for the factors driving each rating individually.

**Scope anchoring**
If the solution direction has been described as a specific technical approach (e.g. "we'll build a microservice that…"), the skill will check whether that approach has been validated or is simply assumed. A feasibility assessment of a specific implementation is not the same as a feasibility assessment of the underlying goal.

**Missing data treated as clean data**
Where data availability is unknown, the skill will not assume the data exists and is accessible. Unknown = flagged, not assumed positive.

**HiPPO-driven scope**
If the solution direction appears to have been defined by a senior stakeholder rather than derived from the hypothesis, the skill will note this and ask whether the solution direction has been formally confirmed or is still open to definition.

---

## Data threshold warning

If the inputs do not include enough context to assess one or more dimensions, the skill will display the following before proceeding:

> **Thin input warning**
> The inputs provided are insufficient to assess [dimension] with meaningful confidence. The skill will complete the assessment and mark [dimension] as Low confidence. To improve this, provide: [specific list of what is needed — e.g. "current data architecture diagram or description of where [data type] is stored and how it is accessed"]. You can re-run this dimension after providing additional context.

The assessment will still run. Low-confidence dimensions are marked clearly and excluded from the overall verdict confidence calculation.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not design the POC. That is `tech-feasibility-validator`.
- It does not estimate story points or sprint-level effort. T-shirt sizing is the appropriate level of precision at this stage. Detailed estimation happens during planning.
- It does not make the decision to proceed. The verdict and recommendation are inputs to that decision — the PM and engineering lead make the call together.
- It does not replace a formal architecture review for high-complexity initiatives. For XL-effort solutions or High-complexity verdicts, a dedicated architecture review session is recommended before proceeding.
- It does not validate the hypothesis. This skill assesses whether the solution is technically achievable — not whether solving the problem will produce the expected outcome. That is `proof-of-value-tester`.
- It does not replace human judgement. The engineering lead is responsible for the quality and honesty of the assessment.

---

## Quality checklist

Before carrying this assessment into POC planning, confirm:

- [ ] Every constraint is sourced — not inferred from general knowledge
- [ ] Every dependency has an availability status — Unknown is acceptable, but blank is not
- [ ] Every data requirement has been assessed for existence, accessibility, and quality
- [ ] Complexity and effort are rated separately — they are not the same thing
- [ ] At least one "what could reduce complexity" and one "what would most reduce effort" item has been identified
- [ ] All verdict-changing ambiguities have a recommended resolution action and an owner
- [ ] Any required spikes have been identified with estimated effort
- [ ] The stakeholder summary has been reviewed — does the verdict read clearly without the supporting detail?
- [ ] The overall verdict confidence rating honestly reflects how much is known versus assumed

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `tech-feasibility-validator` — to design a POC that addresses the specific unknowns and ambiguities identified here
- `proof-of-value-tester` — the feasibility verdict and complexity estimate inform test design and timeline
- `story-writer` — spikes identified in Dimension 4 can be imported directly as work-tracker spike tickets
