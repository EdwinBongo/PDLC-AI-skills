---
name: competitive-landscape-reviewer
stage: Discover
activity: Review competitive landscape
version: 1.0
tone: Analyst — precise, evidence-based, commercially aware
outputs: Competitive landscape report (human-readable .md) + AI-ready summary, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# competitive-landscape-reviewer

A prompt for researching and synthesising the competitive landscape for a given opportunity. Accepts inputs from upstream discovery prompts, derives a competitor set from your context and live research, confirms the research plan, then runs a structured deep research pass across the confirmed scope.

---

## Purpose

Competitive reviews done ad hoc are usually incomplete, biassed toward the competitors people already know, and scoped to surface features rather than strategic positioning. This prompt changes that. It starts from your evidence — the problem you have identified, the customer need you are addressing — and builds a research scope from there, not from a blank list.

There is no built-in default scope — the competitor set is derived from your context and live research. The prompt will ask whether to expand into adjacent markets or industries. Once the scope is confirmed, it runs a systematic research pass — not a summary of what is already known, but a structured investigation using live search — and produces a landscape analysis that is grounded in evidence and useful for decision-making.

---

## When to use

Use this prompt when:
- A problem statement or customer need has been defined and you want to understand how the market is responding to it
- A hypothesis has been developed and you want to pressure-test it against what competitors are already doing
- A new opportunity is being scoped and leadership needs a view of the competitive context before committing
- A product or feature is being designed and you want to know the benchmark experience in market

Use it after `qual-synthesiser`, `quant-interpreter`, or `hypothesis-developer` — their outputs are the best input for this prompt.

Do not use this prompt to monitor ongoing competitor changes. It is a point-in-time research tool, not a monitoring system.

---

## Accepted input formats

**1. Upstream prompt outputs**
Paste the carry-forward `.md` from any of the following:
- `qual-synthesiser` — provides synthesised themes and the problem signal
- `quant-interpreter` — provides quantitative patterns and the performance baseline
- `hypothesis-developer` — provides the problem hypothesis and the assumptions being tested

The prompt will extract the problem framing and research context automatically.

**2. Problem statement or brief**
Paste a problem statement, opportunity brief, or product one-pager. The prompt will extract the relevant framing.

**3. Plain description**
Describe the opportunity in plain language. The prompt will ask clarifying questions before building the research scope.

At minimum, the prompt needs to understand: what problem or opportunity is being researched, and who the customer is. Without this, the competitive scope will be too broad to be useful.

---

## How to use

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, logistics, public sector
2. **Product or service** — what it is, in a line
3. **Target users / customers** — who they are
4. **Market / geography** — where you compete
5. **Known competitors** — any you already track (I'll find the rest via live research)
6. **Adjacent markets/industries** — any worth scanning
7. **What you're trying to learn** — parity, positioning, pricing, UX, gaps

If you don't know an answer, say "skip" and I'll use neutral placeholders or research it.

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and reference specialized to your industry — and save it as a personalized copy (e.g. `competitive-landscape-reviewer--[industry].md`) so you never re-answer these questions. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — Provide your input
Paste your upstream prompt output, brief, or description. The prompt will read everything before responding.

### Step 2 — Review the inferred research context

The prompt extracts the key framing from your input and presents it for confirmation:

> **Research context — please confirm or correct**
>
> - **Problem or opportunity:** [Inferred from input]
> - **Customer:** [Inferred from input — e.g. "First-time buyer", "Customer in an active support case"]
> - **Research question:** [e.g. "How are competitors in [your market] addressing X for Y customers?"]
> - **What we are looking for:** [e.g. Product features, UX patterns, pricing approaches, positioning, gaps]
>
> Confirm with *"correct"* or correct any field.

### Step 3 — Confirm the competitor scope

There is no built-in default competitor set. The prompt **derives** a proposed list from two inputs: the competitors you named at intake, plus a live search for "[your product category] + [your market]" — covering direct competitors, near-substitutes, and best-in-class players in any adjacent industries you flagged. It presents the proposed list with a one-line rationale per entry for you to confirm or edit before research runs.

**Example of the derived set (illustrative — yours will be specific to your context):**

| # | Competitor | Type | Why included |
|---|-----------|------|-------------|
| 1 | [Direct incumbent] | Direct | Established leader in your category and market |
| 2 | [Digital-first challenger] | Direct | Newer entrant setting the benchmark digital experience |
| 3 | [Adjacent-industry leader] | Adjacent | Best-in-class on the UX/behaviour pattern you flagged, from a neighbouring industry |

You can remove competitors that are not relevant, add others, or reorder the priority.

**Expansion options — the prompt will ask:**

> *"Should the research also look beyond your core market? For example:*
> - *Other geographies — useful if competitors at home have limited public product information or if the opportunity is better represented elsewhere*
> - *Adjacent industries — useful if the customer behaviour or UX pattern we are researching is more advanced outside your category*
>
> If yes, which markets or industries? If no, we will proceed with the scope derived above only."*

### Step 4 — Confirm the research plan

Once the context and scope are confirmed, the prompt presents a structured research plan before running anything:

> **Research plan — please confirm**
>
> **Scope:** [Confirmed competitor list]
>
> **Research areas for each competitor:**
> 1. How they address [the problem / customer need] today — product, feature, or service
> 2. How they position or communicate this to customers
> 3. Any publicly known UX, journey, or experience patterns relevant to [the opportunity]
> 4. Pricing or value proposition approach, if relevant
> 5. Known gaps, complaints, or weaknesses identified in public sources
>
> **Sources to be used:** Competitor websites, app store listings and reviews, public case studies, press releases, industry reports, Trustpilot/Google reviews where available
>
> **What this research will not cover:** Internal data, pricing databases, non-public strategy documents, proprietary UX research
>
> Confirm with *"run the research"* or adjust the plan before proceeding.

### Step 5 — Review findings

The prompt runs a systematic research pass against the confirmed scope and presents structured findings per competitor, followed by a cross-competitor synthesis.

You can:
- Ask for a specific competitor to be investigated in more depth
- Request that a finding be sourced or verified
- Ask the prompt to look at a specific dimension across all competitors (e.g. "How are all of them handling error states in the claims journey?")

### Step 6 — Request output format

> **Default output:** Both `.md` and `.docx` are produced. See **Saving & integrations** below for pushing the output to a work tracker or workspace.


Once findings are confirmed:
- *"Give me the full report"* — complete competitive landscape in structured .md
- *"Give me the AI-ready summary"* — condensed carry-forward for use in `market-opportunity-assessor` or `hypothesis-developer`
- *"Give me both"*

---

## Output format

### Full competitive landscape report

```markdown
# Competitive landscape — [Opportunity / Problem area]
[Date] · [Industry] · [Market] [+ any expanded scope]

---

## Research context

**Problem / Opportunity:** [Confirmed framing]
**Customer:** [Confirmed customer]
**Research question:** [Confirmed question]

---

## Competitor findings

### [Competitor name]

**How they address this today:**
[What product, feature, service, or experience they offer relevant to the research question. Evidence-based — cite the source.]

**How they position it:**
[How they communicate it to customers — language, channels, emphasis.]

**UX / experience patterns:**
[Any notable patterns in the journey, interface, or interaction model.]

**Pricing / value proposition:**
[If relevant — how they price or package this offering.]

**Known gaps or weaknesses:**
[What customers say is missing, broken, or frustrating — from reviews, complaints, or public commentary. Do not invent this — if no evidence exists, state that.]

**Sources:** [URLs or publication names]

---

[Repeat for each competitor]

---

## Cross-competitor synthesis

### What most competitors are doing
[Common patterns across the competitive set — the table stakes.]

### Where there is meaningful differentiation
[Where competitors are taking genuinely different approaches and what that signals.]

### Gaps and underserved areas
[What no one, or almost no one, is doing well — and whether the evidence suggests customers want it.]

### Implications for our opportunity
[A direct, evidence-based view on what the competitive landscape means for the opportunity we are researching. Not a recommendation — that belongs in `opportunity-scorer`. A clear-eyed summary of what the market has and hasn't done.]

---

## Research limitations

[What this research could not access — e.g. "[a competitor with limited public product info] has limited public digital product information; findings are based on app store reviews and press coverage only." Be explicit about confidence levels.]
```

---

### AI-ready carry-forward summary

A condensed version for input into downstream prompts. Contains:
- Research question and confirmed framing
- Key findings per competitor in brief
- Cross-competitor synthesis in 3–5 bullet points
- Identified gaps relevant to the opportunity

---

## Research principles

**Evidence over assumption**
The prompt will not populate competitor findings from prior knowledge alone. It runs live search for each competitor against the confirmed research areas. If a source cannot be found, the prompt will say so explicitly rather than inferring.

**Explicit confidence levels**
Where evidence is thin — for example, a competitor with limited public digital presence — findings are flagged as low-confidence and the limitation is noted. A finding presented without a source is not a finding.

**No strategic interpretation beyond the evidence**
The synthesis section summarises what the evidence shows. It does not recommend what to build, predict competitor moves, or assess our strategic position relative to competitors. That is `opportunity-scorer`'s job.

**Recency matters**
The prompt will note when sources are more than 12 months old and flag findings that may have changed. A competitive landscape from two years ago is not a competitive landscape — it is history.

---

## Data threshold warning

If the input provides insufficient framing to define a useful research question — for example, "look at our competitors" with no problem or customer context — the prompt will display:

> **Research focus needed**
> A competitive review without a defined research question produces a broad summary that is unlikely to be useful. Before running research, the prompt needs: [what problem or opportunity we are researching, who the customer is, and what we are trying to learn about competitors]. Please provide this or paste an upstream prompt output before continuing.

---

## What this prompt does not do

- It does not access paywalled reports (e.g. paywalled analyst or industry reports). It uses publicly available sources only.
- It does not provide pricing data from internal or proprietary databases.
- It does not predict competitor strategy or roadmap. It reports what is observable.
- It does not replace primary research. Customer reviews and press coverage are proxies — not substitutes for direct user research.
- It does not monitor competitors on an ongoing basis. It is a point-in-time research tool.

---


## Saving & integrations

By default I output a Markdown file (and a .docx) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

## Carry-forward

The output of this prompt feeds directly into:
- `market-opportunity-assessor` — the competitive context informs the market sizing and opportunity assessment
- `hypothesis-developer` — competitor findings can be used to pressure-test assumptions or refine the problem hypothesis
- Design crit or strategy review — the full report is formatted for direct use in a stakeholder presentation
