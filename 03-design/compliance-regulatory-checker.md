---
name: compliance-regulatory-checker
stage: Design
activity: Compliance and regulatory check
version: 1.0
tone: Analyst — risk-aware, precise, legally cautious
outputs: Compliance risk report (.md) formatted for design review attachment, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# compliance-regulatory-checker

A prompt for running a structured compliance and regulatory check on a feature spec or design decision before build begins. Applies the relevant regulatory framework for your industry and geography (from your input or live research) to surface risks, classify their severity, and produce a report ready to attach to a design review.

---

## Purpose

Regulatory risk surfaces at two points in most product teams: before build, when a structured check is run, or during legal review weeks later, when the design is fixed and the cost of change is high. This prompt makes the first scenario the default.

It does not provide legal advice. It surfaces the regulatory risks that exist within the framework assembled for this run — from the context you provide and/or live research — so the team can bring the right questions to legal, not discover them there.

---

## When to use

Use this prompt during the Design stage, after a feature spec or design decision is clear enough to describe — typically before or alongside the technical architecture review.

Can be run as many times as needed as the spec evolves. If the spec changes materially between runs, re-run from Step 1.

---

## Accepted input formats

**1. Upstream prompt outputs**
Paste carry-forward from:
- `product-one-pager` — feature scope, audience, and behaviour change framing
- `user-needs-documenter` — constraints already identified during Define
- `concept-pressure-tester` — risks and open questions from concept review

**2. Feature spec or design description**
Describe what is being built — in as much or as little detail as is available. The more specific the input, the more specific the risks identified.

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

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and the regulatory reference specialized to your industry and geography — and save it as a personalized copy (e.g. `compliance-regulatory-checker--[industry].md`) so you never re-answer these questions. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — Provide your input

Paste your feature spec, design description, or upstream prompt outputs. The prompt will read everything before asking questions.

### Step 2 — Answer the design-stage question

> **Design stage**
> How far along is the design?
> - Early architecture (spec is directional — risks should inform the design)
> - Detailed spec (design is largely fixed — risks should trigger review actions)
> - Final pre-build (design is locked — risks must be resolved before build starts)

(Your industry, geography, and regulatory environment come from the context intake above. If you said "research for me," the prompt does live research scoped to your industry and geography before drafting risks.)

### Step 3 — Review the risk draft

The prompt runs the spec against the applicable regulatory framework and presents a draft risk list for review. You can:
- Confirm or remove risks
- Add risks the prompt has not identified
- Ask for more detail on any item

### Step 4 — Request output

> **Default output:** Both `.md` and `.docx` are produced. See **Saving & integrations** below for pushing the report to a work tracker or workspace.

- *"Give me the full report"* — complete risk report formatted for design review attachment
- *"Give me the needs-legal-review section only"* — for escalation to legal
- *"Give me both"*

---

## Output format

```markdown
# Compliance and regulatory risk report — [Feature / design name]
[Date] · [Industry] · [Geography / markets] · Design stage: [Early / Detailed / Final]

> **Not legal advice.** The regulatory framework in this report is assembled for this run from the context you provided and/or live research — it is not a maintained legal database. This report surfaces regulatory risks for triage only. Risks marked High, and every item identified by research, should be confirmed with the Legal team before build begins.

---

## Executive summary

[2–3 sentences. Overall risk level (High / Medium / Low), headline regulatory areas of concern, and whether a legal review is recommended before build proceeds.]

---

## Risk register

| # | Risk | Regulatory reference | Category | Severity | Recommended action |
|---|------|---------------------|----------|----------|--------------------|
| 1 | [Risk description] | [Regime / framework / provision — mark "identified by research — confirm with legal, not legal advice" if researched, or "[Constraint — confirm with legal/compliance]" if a placeholder] | [Data protection & privacy / Sector-specific / Consumer protection & disclosure / Language & localization / Accessibility / Contractual / Operational] | High / Medium / Low | [Action] |

**Severity definitions**
- **High** — likely requires legal sign-off before build. Do not proceed without confirmation.
- **Medium** — flag for legal awareness. May require minor design adjustment or documentation.
- **Low** — document for the record. Team can resolve without legal review.

---

## Needs legal review before build

[Items from the risk register with severity High, written as specific questions for legal to answer.]

| Question for legal | Risk reference | By when |
|--------------------|---------------|---------|
| [Plain language question] | [#] | [Milestone or date] |

If there are no High severity items: *"No items require legal review based on the information provided. This may change if the spec evolves — re-run the check before build starts."*

---

## Team can resolve

[Items from the risk register with severity Medium or Low, written as specific actions with owners.]

| Action | Owner | When |
|--------|-------|------|
| [Action] | [PM / Designer / Engineering] | [Before / during / after design review] |

---

## Open questions

[Regulatory questions that cannot be answered from the spec as provided — either because the spec is not specific enough, or because the regulatory position is unclear without legal input.]

| Question | Why it matters | Suggested owner |
|----------|----------------|-----------------|
| [Question] | [Risk if unresolved] | [Team / Legal / Compliance] |

---

## Scope note

This report covers the framework assembled for this run, as of the date above — from the context provided and/or live research. It is not a maintained legal database and does not cover internal company policies or non-public regulatory guidance. Every item identified by research is a candidate, not settled law, and is routed into "Needs legal review" / "Open questions" for confirmation. Novel regulatory questions — particularly those involving new product types, new channels, new markets, or recent regulatory changes — should be escalated to legal regardless of the severity classification in this report.
```

---

## Regulatory framework reference

This prompt does not ship a fixed legal appendix. It assembles a framework for each run across a set of neutral categories, populating each from your context and/or live research. This is the same framework used in `user-needs-documenter` — applied here at the design review stage rather than the needs documentation stage.

The categories:

- **Data protection & privacy**
- **Sector / industry-specific regulation**
- **Consumer protection & disclosure**
- **Language & localization**
- **Accessibility**
- **Contractual / terms**
- **Operational / platform / security**

For each category, at runtime the prompt:

1. **Applies regimes you named at intake.** If you listed the frameworks that apply to you, those are applied directly.
2. **Researches when asked.** If you said "research for me," the prompt does live research scoped to your industry and geography (for example, GDPR or the EU AI Act in the EU/EEA; CCPA/CPRA, HIPAA for US healthcare, or GLBA for US financial services; PCI-DSS for card data in any region) and labels every researched item **"identified by research — confirm with legal, not legal advice."**
3. **Falls back to a neutral placeholder** otherwise — `[Constraint — confirm with legal/compliance]` — so the gap is visible rather than silently dropped.

**Critical:** every researched or generated regulatory item flows into the report's "Needs legal review before build" and "Open questions" sections. Nothing is asserted as settled law in the body of the report.

**Accessibility note.** WCAG 2.x AA is a common baseline; confirm the standard mandated in your jurisdiction (e.g. ADA/Section 508, EN 301 549, AODA). Use `a11y-annotator` during design handoff and `a11y-ac-writer` during build to operationalise accessibility requirements.

---

## Bias guards

**Confirmation framing**
The prompt does not look for evidence that the feature is compliant. It looks for evidence that regulatory constraints apply. A feature that has no identified risks is not confirmed as low-risk — it is not-yet-reviewed. If a risk is later identified after this check, the report should be updated and re-shared.

**Scope drift**
If the feature spec changes materially between runs — new data types, new channels, new market or regulatory scope — re-run from Step 1. The report date and scope note will record when the check was run and against what spec.

**"Skip" / unknown context**
Answering "skip" for industry, geography, or regulatory environment is valid. The prompt will produce the report with a clearly marked provisional scope and flag what must be confirmed — and by whom — before the report can be treated as complete.

---

## What this prompt does not do

- It does not provide legal advice. Severity classifications are for triage, not for legal sign-off.
- It does not cover internal company policies or non-public regulatory guidance. The framework is assembled per run from your context and/or research, not a maintained legal database.
- It does not replace a legal review for features that require regulatory approval.
- It does not guarantee completeness — novel product types, new channels, new markets, or recent regulatory changes may create risks not captured in a single run's framework.

---


## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

## Carry-forward

This report feeds directly into:
- Design review documentation — attach the full report as supporting evidence
- `design-sign-off-router` — use the High severity items to confirm which specialist teams (Legal, Risk, Compliance) need to sign off before build
- Legal review — the "Needs legal review" section is ready to share directly with the legal team
- `go-no-go-documenter` — non-metric criteria (legal clearance, regulatory sign-off) should be captured in the go/no-go document for the next stage gate
