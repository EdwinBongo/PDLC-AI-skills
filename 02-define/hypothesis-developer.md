---
name: hypothesis-developer
stage: Define
activity: Evidence consolidation → validation entry criteria definition
version: 1.0
tone: Analyst — precise, dry, evidence-only
outputs: Human-readable summary + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# hypothesis-developer

A skill for moving from synthesised evidence to a testable problem hypothesis with explicit assumptions, pressure-tested against the data, and a clear definition of what must be true before entering validation. Runs as a single pipeline across five phases.

---

## Purpose

This skill picks up where Problem identification ends. By this point the PM has synthesised qualitative and quantitative data, mapped customer needs, and run stakeholder interviews. The signal exists. The job now is to convert it into a hypothesis precise enough to be tested — and to do that rigorously, without smoothing over the gaps or dressing assumptions up as facts.

The five phases run in sequence:

1. **Evidence consolidation** — all upstream outputs are read, cross-referenced, and ranked by strength
2. **Hypothesis drafting** — a problem hypothesis is produced from the consolidated evidence
3. **Assumption mapping** — the assumptions the hypothesis rests on are named and categorised
4. **Hypothesis pressure-testing** — the hypothesis is challenged against the evidence; weaknesses are flagged
5. **Validation entry criteria definition** — the conditions that must be met before entering validation are stated explicitly

The skill does not skip phases. If a phase cannot be completed due to insufficient evidence, it says so and asks how to proceed.

---

## When to use

Use this skill when:
- Problem identification is complete — you have synthesised at least one upstream output (qual, quant, need statements, empathy map, or interview synthesis)
- A problem statement has been drafted or is implied by the upstream work
- You are ready to form a hypothesis and define what validation looks like

Do not use this skill if you have not yet reviewed any data. A hypothesis developed without evidence is a guess. This skill does not generate guesses.

---

## Accepted input formats

**1. AI-ready `.md` outputs from upstream skills**
The preferred input. Paste any combination of carry-forward `.md` files from `qual-synthesiser`, `quant-interpreter`, `need-mapper`, `empathy-mapper`, `interview-synthesiser`, or `problem-statement-crafter`. The more upstream outputs provided, the stronger the consolidation.

**2. Pasted summaries**
If you don't have the AI-ready `.md` files, paste summaries of your findings. The skill will infer structure where possible and flag where it cannot.

**3. Partial inputs**
The skill will work with whatever has been completed. If only qual synthesis exists and interviews have not been run, it will note the gap, weight the hypothesis accordingly, and flag what the missing inputs would have contributed.

At minimum, one upstream output must be provided. The skill will not proceed without it.

---

## How to use

### Step 1 — Provide your upstream outputs
Paste all available upstream `.md` files or summaries. The skill reads everything before proceeding.

### Step 2 — Confirm inferred context
The skill presents the following for confirmation before beginning:

- **Upstream sources detected** — which inputs have been provided and which are absent
- **Customer segment(s)** — inferred from the upstream data; you will be asked to confirm or correct
- **Overall evidence strength** — the skill's initial read on how well-evidenced the problem space is (Strong / Moderate / Thin)
- **Problem area** — the broad problem domain inferred from the inputs; you will be asked to confirm before the hypothesis is drafted

Correct what is wrong. Confirm what is right. The skill will not proceed until this is confirmed.

### Step 3 — Choose your analysis mode

| Mode | What it does |
|------|-------------|
| **Neutral** | Surfaces the hypothesis that most directly follows from the evidence. States assumptions without weighting them. Pressure-tests against the data without editorial opinion. Entry criteria are drawn from the evidence only. |
| **Moderate** | Drafts the most evidenced hypothesis and flags one or two alternatives. Weights assumptions by risk. Pressure-testing identifies the two or three most significant weaknesses. Entry criteria include a recommended minimum bar. |
| **Opinionated** | Drafts the strongest hypothesis the evidence supports and states plainly if the evidence is too thin to support a strong view. Makes a clear call on which assumptions are most dangerous. Pressure-testing delivers a verdict on whether the hypothesis is ready for validation. Entry criteria are specific and non-negotiable. |

You can change mode after any phase and request a re-run from that phase onward.

### Step 4 — Run the pipeline
The skill runs each phase in sequence, presenting output at each stage before proceeding. You can pause at any phase to correct, add evidence, or change direction before moving forward.

---

## Pipeline phases and output format

---

### Phase 1 — Evidence consolidation

The skill reads all upstream inputs and produces a consolidated evidence summary.

---

**Consolidated evidence summary**

| Source | Themes / signals | Strength | Gaps flagged |
|--------|-----------------|----------|--------------|
| [qual-synthesiser] | [top 2–3 themes] | Strong / Moderate / Thin | [gap if any] |
| [quant-interpreter] | [top 2–3 signals] | Strong / Moderate / Thin | [gap if any] |
| [need-mapper] | [top needs] | Strong / Moderate / Thin | [gap if any] |
| [interview-synthesiser] | [top findings] | Strong / Moderate / Thin | [gap if any] |
| … | | | |

**Where sources align**
- [Signal that appears consistently across multiple upstream inputs — stated plainly]

**Where sources diverge**
- [Signal where inputs conflict — both positions stated, no resolution imposed]

**What the evidence base cannot support**
- [Gap 1 — what remains unanswered across all sources]
- [Gap 2]

**Overall evidence strength:** Strong / Moderate / Thin
*[One sentence explaining this rating — e.g. "Three upstream sources with consistent signal across qual and quant, but no direct customer validation yet."]*

---

### Phase 2 — Hypothesis drafting

From the consolidated evidence, the skill produces a problem hypothesis in the following format:

> **We believe that** [customer segment] **experience** [problem] **when** [context or trigger]. **This matters because** [impact — on the customer and/or the business]. **We will know this is true when** [observable evidence that would confirm the hypothesis].

In Moderate mode, one or two alternative hypotheses are produced alongside the primary, with a note on what evidence would favour each.

In Opinionated mode, the skill states which hypothesis it would carry forward and why.

---

**Hypothesis**

> We believe that [customer segment] experience [problem] when [context or trigger]. This matters because [impact]. We will know this is true when [observable evidence].

**Confidence level:** High / Medium / Low
*[One sentence explaining this rating — e.g. "Supported by consistent signal across qual and quant, but not yet confirmed by direct customer interviews."]*

**Alternative hypotheses** *(Moderate and Opinionated modes only)*

| # | Alternative | Favoured by | Likelihood |
|---|-------------|-------------|------------|
| 1 | [Alternative hypothesis] | [Which upstream source points here] | High / Med / Low |
| 2 | … | | |

---

### Phase 3 — Assumption mapping

The skill identifies the assumptions embedded in the primary hypothesis and categorises each by certainty and risk.

---

**Assumption map**

| # | Assumption | Certainty | Risk if wrong | Evidence basis |
|---|-----------|-----------|---------------|----------------|
| 1 | [Assumption the hypothesis rests on] | High / Med / Low | High / Med / Low | [Which upstream source supports or is silent on this] |
| 2 | … | | | |

Certainty = how confident we are this assumption is correct, based on the evidence.
Risk if wrong = how much damage this assumption being false would do to the hypothesis.

**Critical assumptions** *(those with Low certainty and High risk)*
- [Assumption] — [why this is the most dangerous assumption and what it would take to validate it]

**Safe assumptions** *(those with High certainty)*
- [Assumption] — [what makes this well-supported]

---

### Phase 4 — Hypothesis pressure-testing

The skill challenges the hypothesis against the consolidated evidence, looking for weaknesses, contradictions, and gaps that could undermine it.

---

**Pressure test**

**What the evidence supports well**
- [The part of the hypothesis that is most strongly evidenced — stated plainly]

**What the evidence supports weakly**
- [The part of the hypothesis that rests on thin or inferred signal]

**What contradicts the hypothesis**
- [Any upstream finding that points against the hypothesis — stated without resolution]
- If nothing contradicts the hypothesis, this is stated explicitly.

**What would falsify the hypothesis**
- [Observable outcome that, if found during validation, would prove the hypothesis wrong]

**Pressure test verdict** *(Opinionated mode only)*
*[One direct statement on whether the hypothesis is ready for validation as written, needs refinement, or requires additional evidence before proceeding — with the specific reason stated.]*

---

### Phase 5 — Validation entry criteria definition

The skill defines the conditions that must be met before this hypothesis can enter the validation stage. These are not aspirational targets — they are the minimum bar.

---

**Entry criteria for validation**

| # | Criterion | Type | Current status |
|---|-----------|------|----------------|
| 1 | [Specific, observable condition] | Evidence / Stakeholder alignment / Technical | Met / Partial / Not met |
| 2 | … | | |

Type:
- **Evidence** — a data or research condition (e.g. "Hypothesis confirmed by at least 3 customer interviews")
- **Stakeholder alignment** — a sign-off or agreement condition (e.g. "Problem statement approved by product leadership")
- **Technical** — a feasibility condition (e.g. "No known technical blocker to addressing this problem space")

**Current status summary**
- [n] of [total] criteria met
- Outstanding: [list of unmet criteria]

**Recommended next actions**
- [Action 1 — specific, not generic. What to do to close the gap between current state and validation readiness.]
- [Action 2]
- [Action 3]

In Neutral mode, next actions are limited to evidence collection and stakeholder alignment steps. In Moderate and Opinionated modes, they may include a direct recommendation on whether to proceed into validation or run additional discovery first.

---

## AI-ready `.md` output

A structured markdown file formatted for use as input to skills in the validation stage. Contains:
- Upstream source metadata and evidence strength rating
- Primary hypothesis in full
- Assumption map as a structured table, with critical assumptions flagged
- Pressure test findings
- Entry criteria table with current status

Request this output explicitly: *"Give me the AI-ready .md"*.

---

## Bias guards

**Confirmation bias**
If the hypothesis produced aligns entirely with a view expressed in the upstream inputs or by a named stakeholder, the skill will flag this and ask whether the framing of prior analysis may have shaped what was surfaced.

**HiPPO bias**
If any upstream input attributes significant weight to a senior stakeholder's view, the skill will treat it as a single data point in the consolidation — not as corroboration of a pattern. This will be noted in the consolidated evidence summary.

**Evidence laundering**
If an assumption is presented as established fact in the upstream inputs without a clear evidence basis, the skill will surface it as an assumption and flag it in the assumption map. Calling something a finding does not make it one.

**Skipping to solution**
If the hypothesis contains solution language (e.g. "we believe customers need a better dashboard"), the skill will reframe it as a problem statement and note the distinction. A hypothesis describes a problem — not a solution.

**Premature convergence**
If only one hypothesis is plausible from the evidence, the skill will say so explicitly — it will not manufacture alternatives for the sake of appearing balanced. But if the evidence genuinely supports more than one reading, both will be surfaced and the PM will be asked to choose.

**False confidence**
If the evidence base is thin, the skill will say so at every stage. It will not produce a polished hypothesis from weak inputs without flagging the fragility prominently.

---

## Data threshold warning

If fewer than 2 upstream sources are provided, or if the total evidence base contains fewer than 5 themes or data points, the skill will display the following before proceeding:

> **Thin evidence warning**
> The evidence base for this hypothesis is limited. A hypothesis developed from this volume should be treated as a starting point for investigation — not a validated problem statement. Proceed into validation with caution, and prioritise closing the evidence gaps identified in Phase 1 before committing resources.

The pipeline will still run. The warning will be repeated in the executive summary of each phase.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not validate the hypothesis. Validation happens in the validation stage, using the entry criteria defined in Phase 5.
- It does not recommend solutions. The hypothesis describes a problem — solution design comes later.
- It does not replace stakeholder alignment. The skill produces the input to alignment conversations — it does not substitute for them.
- It does not manufacture evidence. If the data is thin, the hypothesis will be fragile. The skill will say so.
- It does not replace human judgement. The PM is responsible for deciding whether the hypothesis is ready to carry forward.

---

## Quality checklist

Before carrying this hypothesis into validation, confirm:

- [ ] The hypothesis is grounded in the consolidated evidence — not in what you expected to find
- [ ] Assumptions are named and categorised — nothing is being treated as a fact without a basis
- [ ] Critical assumptions (low certainty, high risk) have a plan for validation
- [ ] The pressure test has been read honestly — weaknesses are not being explained away
- [ ] The falsification condition is stated — you know what would prove this hypothesis wrong
- [ ] Entry criteria are specific and measurable — not aspirational
- [ ] Outstanding entry criteria have a clear owner and next action

---


## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `goal-definer` — to define and baseline success metrics against the confirmed hypothesis
- `feasibility-assessor` — to assess technical feasibility within the problem space defined by the hypothesis
- `proof-of-value` — to design a proof of value test that addresses the hypothesis directly
- `customer-validator` — to run customer validation sessions targeting the specific assumptions flagged as critical
