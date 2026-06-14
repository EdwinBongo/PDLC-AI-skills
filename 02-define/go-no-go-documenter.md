---
name: go-no-go-documenter
stage: Define
activity: Document go / no-go criteria
version: 1.0
tone: Analyst — precise, unambiguous, decision-ready
outputs: Go / no-go criteria document (.md) + stakeholder-ready summary, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# go-no-go-documenter

A prompt for producing a clear, agreed go / no-go criteria document at the end of the Define stage. Takes upstream inputs from `success-metric-definer` and `time-bound-target-definer`, surfaces any gaps, and produces a single document that defines exactly what has to be true — and by when — for the team to proceed to validation, and what happens if it isn't.

---

## Purpose

Go / no-go decisions fail in one of two ways. Either there are no documented criteria — and the decision gets made on gut feel, whoever is most senior in the room, or the sunk cost of work already done. Or there are criteria, but they are vague enough to be interpreted either way — "good user feedback", "positive test results", "stakeholder alignment" — and the team ends up relitigating the decision at the gate anyway.

This prompt closes both failure modes. It produces a document that pre-commits the team to specific, observable outcomes — before validation begins, before delivery pressure builds, and before anyone has an emotional stake in a particular result. The criteria are specific enough that the go/no-go call, when it comes, is a lookup, not a debate.

---

## When to use

Use this prompt at the end of the Define stage, after:
- `success-metric-definer` has produced confirmed primary metrics, baselines, and success thresholds
- `time-bound-target-definer` has produced a validation window, milestone schedule, and decision date

The go / no-go document is the last output of Define. It is the entry ticket to validation.

Do not use this prompt earlier in the PDLC. Criteria set before metrics are baselined, or before the validation timeline is defined, are premature — they will need to be rewritten once the real numbers exist.

---

## Accepted input formats

**1. Upstream prompt outputs (preferred)**
Paste the AI-ready `.md` from both:
- `success-metric-definer` — for metrics, baselines, thresholds, and OKR mapping
- `time-bound-target-definer` — for validation window, milestone schedule, and decision date

The prompt will extract all relevant inputs automatically.

**2. Partial inputs**
If only one upstream output is available, the prompt will use what is provided and ask for the missing information before producing the document.

**3. Plain description**
Describe the opportunity, the metrics you intend to track, and the timeline. The prompt will ask clarifying questions to fill gaps before drafting the criteria.

---

## How to use

### Step 1 — Provide your inputs
Paste the upstream prompt outputs or describe the situation. The prompt will read everything before responding.

### Step 2 — Confirm the extracted inputs

> **Extracted inputs — please confirm or correct**
>
> - **Opportunity / hypothesis:** [From upstream]
> - **Primary metric(s):** [Name, baseline, minimum success threshold, target]
> - **Secondary (guardrail) metrics:** [Name and tolerance]
> - **Decision date:** [From time-bound-target-definer]
> - **Decision owner:** [Who makes the go/no-go call — inferred from context or asked]
> - **Decision forum:** [Where the call is made — e.g. validation review, leadership sync]
>
> Confirm with *"correct"* or correct any field.

### Step 3 — Confirm roles and escalation

The prompt will ask two questions before drafting:

> *"Who has authority to make the go/no-go call?"*
> [e.g. Head of Product, VP Digital, product squad lead — confirm the name and role]

> *"If the result is ambiguous — above the minimum threshold but below target — who decides whether to proceed, and on what basis?"*
> [Escalation path for the grey zone. If this is not defined, the document will flag it as a gap.]

### Step 4 — Review and confirm the draft

The prompt produces a draft go / no-go criteria document for your review. You can:
- Adjust specific criteria or thresholds
- Add criteria that are not metric-based (e.g. regulatory sign-off, legal clearance, security review)
- Remove criteria that are not relevant to this specific decision
- Adjust the language for the intended audience

The document is not final until you confirm it.

### Step 5 — Request output format

> **Default output:** Both `.md` and `.docx` are produced. See **Saving & integrations** below for how to route the output to your work tracker or workspace.

- *"Give me the full document"* — complete go / no-go criteria document in .md
- *"Give me the stakeholder summary"* — a one-page version for a leadership or steering committee audience
- *"Give me both"*

---

## Output format

### Go / no-go criteria document

```markdown
# Go / no-go criteria — [Opportunity / feature name]
[Date] · Define stage exit · Decision date: [Date]

---

## Purpose of this document

This document records the criteria that must be met for the team to proceed from validation to Design. It was agreed at the end of the Define stage, before validation began. The criteria in this document are not negotiable after validation starts — they represent the team's pre-committed definition of what success looks like.

If the criteria are met: proceed.
If they are not met: the options are defined in the No-go section below.
If the result is ambiguous: the escalation path is defined below.

---

## Opportunity

**Hypothesis:** [Carried forward from upstream]
**What we are validating:** [Plain language statement of what the validation test is designed to determine]
**Validation period:** [Start date] to [Decision date]

---

## Go criteria

All of the following must be true on [Decision date] for the team to proceed.

### Primary metric criteria

| Metric | Baseline | Minimum threshold (go) | Target | Measurement method |
|--------|----------|----------------------|--------|--------------------|
| [Metric name] | [Value] | [Minimum — below this is a no-go] | [Target — at or above this is full success] | [How it is measured and by whom] |

**What "minimum threshold" means:** The team proceeds if the primary metric meets or exceeds the minimum threshold. Reaching the target is the goal. Reaching the minimum is the floor — it means the hypothesis is supported but not at full strength. The conditions for a conditional go are defined below.

### Guardrail criteria

None of the following may be breached at any point during the validation period. A guardrail breach is an automatic abort — it takes precedence over primary metric performance.

| Guardrail metric | Baseline | Tolerance (maximum acceptable movement) | Action if breached |
|-----------------|----------|----------------------------------------|-------------------|
| [Metric name] | [Value] | [e.g. No more than 5% decline from baseline] | [e.g. Pause validation immediately, investigate, escalate to [name] within 24 hours] |

### Non-metric criteria

The following conditions must also be met by [Decision date]:

| Criteria | Owner | Status at decision date |
|----------|-------|------------------------|
| [e.g. Legal / compliance sign-off on [specific aspect]] | [Name / team] | To be confirmed |
| [e.g. Security review complete] | [Name / team] | To be confirmed |
| [e.g. Accessibility review passed] | [Name / team] | To be confirmed |

---

## No-go outcomes

If the go criteria are not met, the following options are available. The decision on which option to take rests with [Decision owner].

| Outcome | Trigger | Options |
|---------|---------|---------|
| **Proceed to validation with conditions** | Primary metric ≥ minimum threshold but < target. All guardrails within tolerance. | Proceed to Design with documented conditions — specific things that must be true for the solution to fully deliver on the opportunity. Conditions are recorded in the validation kick-off document. |
| **Extend validation** | Primary metric trending toward minimum threshold but observation period insufficient for a stable signal. | Extend validation by [X weeks — defined here, not at the gate]. New decision date: [Date]. This option is available once only. If the extended period does not produce a clear signal, the team takes the no-go path. |
| **Return to Discover / Define** | Primary metric below minimum threshold after the full observation period. | The hypothesis is not supported. Return to Discover to re-examine the problem, or return to Define to reframe the hypothesis. Document what was learned before restarting. |
| **Deprioritise** | Primary metric below minimum threshold and the opportunity is not a strategic priority in the current cycle. | Remove from the active roadmap. Document the findings. Re-evaluate in a future cycle if conditions change. |
| **Abort** | Any guardrail metric breached during the validation period. | Stop validation immediately. Investigate and remediate the harm before any further work on this opportunity. |

---

## Ambiguous result escalation

If the result is ambiguous — for example, the primary metric is above the minimum threshold but the observation period was shorter than planned, or a guardrail metric deteriorated but did not breach tolerance — the decision escalates to:

**Escalation owner:** [Name and role]
**Escalation forum:** [e.g. Product leadership sync / Steering committee]
**What they are being asked to decide:** [Plain language — e.g. "Whether to proceed given [specific ambiguity], acknowledging [specific risk]"]
**What information they need:** [e.g. Primary metric result, guardrail status, confidence assessment, recommendation from PM]

---

## Decision logistics

| | |
|--|--|
| **Decision date** | [Date] |
| **Decision owner** | [Name and role] |
| **Decision forum** | [e.g. validation review — [recurring meeting name and time]] |
| **Who should attend** | [Names / roles] |
| **Decision record location** | [Where the outcome will be documented — e.g. a workspace page or tracker ticket] |

---

## Agreed by

| Name | Role | Date |
|------|------|------|
| | | |
| | | |

*This document was agreed before validation began. Changes to these criteria after validation has started require sign-off from [Decision owner] and must be documented with a reason.*
```

---

### Stakeholder summary

A one-page version for a leadership or steering committee audience. Contains:
- Opportunity and hypothesis (two sentences)
- What the validation test is designed to determine (one sentence)
- Go criteria in plain language — no tables, no jargon
- Decision date, decision owner, and decision forum
- What happens if the result is not a clear go

---

## Bias guards

**Vague criteria**
The prompt will flag any criterion that cannot be evaluated as a binary — met or not met — on the decision date. "Good customer feedback" is not a criterion. "Average CSAT score of 4.2 or above across 50 or more responses" is. If a criterion cannot be made specific, the prompt will ask for the data that would make it specific, or ask whether it should be removed.

**Missing guardrails**
If the upstream inputs do not include guardrail metrics, the prompt will flag this as a gap. A go / no-go document without guardrails creates an incentive to hit the primary metric at any cost — including degrading adjacent customer experiences or technical quality.

**No escalation path**
If the ambiguous result escalation path is not defined, the prompt will flag this as a required field. The grey zone between clear go and clear no-go is where most validation results land. A document that does not address it is incomplete.

**Post-hoc threshold erosion**
If the minimum threshold in this document is lower than the one established in `success-metric-definer`, the prompt will flag the discrepancy and ask for a reason. Thresholds should not quietly decrease between Define and validation.

**Single-owner decisions**
If only one person is identified as the decision owner with no forum or sign-off process, the prompt will ask whether this is intentional. Go/no-go decisions for significant opportunities should involve more than one person — not to slow the process, but to protect the team from individual bias.

---

## What this prompt does not do

- It does not design the validation test. That is `proof-of-value-tester`.
- It does not define the metrics or baselines. That is `success-metric-definer`.
- It does not define the measurement timeline. That is `time-bound-target-definer`.
- It does not make the go/no-go call. It defines the criteria and the process — the team makes the call on the decision date.
- It does not replace stakeholder alignment. The document must be read and agreed by the relevant people before validation starts, not presented to them on the decision date.

---

## Quality checklist

Before validation begins, confirm:

- [ ] Every primary metric criterion has a specific, measurable minimum threshold — not a range of "around X" or "roughly Y"
- [ ] Every guardrail metric has a specific tolerance and an explicit abort condition
- [ ] Non-metric criteria (legal, security, accessibility) are listed with named owners
- [ ] The ambiguous result escalation path is defined — not left blank
- [ ] The decision date, owner, and forum are confirmed and calendared
- [ ] The document has been read and agreed by the decision owner before validation begins — not circulated on the decision date
- [ ] A location for the decision record is confirmed

---


## Saving & integrations

By default I output a Markdown file (and a .docx or SVG where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

## Carry-forward

This document feeds directly into:
- `proof-of-value-tester` — the validation test is designed to produce signal against these specific criteria within the defined window
- Validation kick-off — the go criteria become the entry ticket and success definition for the validation stage
- Decision record — after the decision is made, the outcome is documented against this framework
