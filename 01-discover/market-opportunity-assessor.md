---
name: market-opportunity-assessor
stage: Discover
activity: Assess market and customer opportunity
version: 1.0
tone: Analyst — precise, quantitative, intellectually honest about uncertainty
outputs: TAM/SAM/SOM assessment (human-readable .md) + AI-ready summary, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# market-opportunity-assessor

A prompt for sizing the market and customer opportunity for a defined problem or product hypothesis. Produces a structured TAM/SAM/SOM analysis grounded in the context you provide, with explicit confidence levels and data sourcing for every estimate.

---

## Purpose

Opportunity sizing is routinely done poorly — either not done at all ("our customers want this"), or done with numbers pulled from generic market reports that don't map to the specific opportunity being assessed. Neither gives a leadership team what they need to make a resource commitment.

This prompt builds the sizing from the ground up. It starts from your problem statement and customer definition, uses the market data sources you name or provide as its reference baseline, and applies bottom-up and top-down estimation where appropriate. Every number is sourced or labelled as an estimate. Uncertainty is made explicit — not hidden in a confident-sounding slide.

---

## When to use

Use this prompt when:
- A problem or opportunity has been defined and leadership needs to understand its commercial scale before committing resources
- A business case is being built and needs a market sizing section
- Multiple opportunities are being compared and need to be sized before prioritisation in `opportunity-scorer`
- A hypothesis has been developed and you want to understand whether the addressable opportunity is large enough to justify the investment

Use it after `qual-synthesiser`, `quant-interpreter`, `hypothesis-developer`, or `competitive-landscape-reviewer`. The richer the upstream evidence, the more grounded the sizing will be.

---

## Accepted input formats

**1. Upstream prompt outputs**
Paste the carry-forward `.md` from any of the following:
- `hypothesis-developer` — provides the problem framing, customer definition, and assumptions
- `competitive-landscape-reviewer` — provides the market context and competitor scope
- `qual-synthesiser` or `quant-interpreter` — provides the evidence base for demand signals

**2. Problem statement or brief**
Paste a problem statement, product brief, or opportunity description. The prompt will extract the relevant inputs.

**3. Plain description**
Describe the opportunity in plain language. The prompt will ask structured clarifying questions before sizing.

---

## How to use

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, logistics, public sector
2. **Product or service** — what it is, in a line
3. **Target users / customers** — who they are
4. **Market / geography** — where you compete
5. **Currency** — the currency for all figures
6. **Unit of value** — what one sale/event is worth (ARPU, transaction fee, unit price, contract value)
7. **Data sources you trust or have access to** — industry reports, regulator/industry-body stats, analyst firms, internal data
8. **Any structural constraints** — anything limiting which segments you can serve

If you don't know an answer, say "skip" and I'll use neutral placeholders or research it.

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and reference specialized to your industry — and save it as a personalized copy (e.g. `market-opportunity-assessor--[industry].md`) so you never re-answer these questions. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — Provide your input
Paste your upstream output, brief, or description. The prompt will read everything before responding.

### Step 2 — Review the inferred opportunity framing

> **Opportunity framing — please confirm or correct**
>
> - **Problem / opportunity:** [Inferred from input]
> - **Customer definition:** [Who the opportunity addresses — e.g. "Active subscribers who have contacted support in the last 12 months"]
> - **Value proposition hypothesis:** [What we believe the opportunity delivers — e.g. "Reducing time-to-resolution from X days to Y"]
> - **Geography:** [market(s) from intake]
> - **Segment / product line:** [e.g. a product tier, customer segment, vertical, or service line]
>
> Confirm with *"correct"* or correct any field.

### Step 3 — Select sizing approach

The prompt recommends a sizing approach based on the opportunity type, but you can override.

| Approach | When to use |
|----------|------------|
| **Top-down (Recommended for most)** | Start from a published total-market figure from a source you name and narrow down to the addressable segment. Faster; relies more on market-level data. |
| **Bottom-up** | Build from the customer segment up — number of affected customers × frequency × value per event. More precise; requires more specific customer data. |
| **Both** | Run both approaches and compare. Useful when the top-down and bottom-up numbers should align — significant divergence is a signal worth investigating. |

If unsure which to use, the prompt will recommend based on your input.

### Step 4 — Confirm the sizing inputs

Before running calculations, the prompt presents the data inputs it intends to use and asks you to confirm, correct, or supplement them:

> **Proposed sizing inputs — please confirm or add**
>
> **Market-level reference data (top-down)**
> - Total market figure: [total market figure from your source, with citation]
> - [Relevant segment]: [Estimated size for the relevant segment, sourced]
> - Estimated reachable share: [your reachable share — sourced or estimated]
>
> **Customer-level reference data (bottom-up, if applicable)**
> - Estimated total relevant customer population: [From your input or estimated]
> - Relevant event frequency: [e.g. events per customer per period — from a source you name or estimated]
> - Estimated value per event: [Unit price, transaction fee, contract value, or revenue impact]
>
> **Data you can add here:**
> If you have internal data — active accounts/users, transaction volumes, conversion rates, retention, contract values — paste it here. Internal data will produce a more accurate sizing than market-level estimates alone. All internal data is used only within this conversation.
>
> Confirm inputs or add data before the prompt calculates.

### Step 5 — Review the sizing output

The prompt produces a structured TAM/SAM/SOM analysis with an explicit confidence rating for each estimate. You can:
- Ask for a specific estimate to be recalculated with different assumptions
- Ask for the sensitivity of the sizing to a key assumption
- Ask the prompt to run a downside scenario

---

## Output format

### TAM/SAM/SOM assessment

```markdown
# Market opportunity assessment — [Opportunity name]
[Date] · [Industry] · [Market] · [Segment]

---

## Opportunity framing

**Problem / opportunity:** [Confirmed framing]
**Customer:** [Confirmed customer definition]
**Value proposition hypothesis:** [Confirmed]
**Sizing approach used:** [Top-down / Bottom-up / Both]

---

## Market sizing

### Total Addressable Market (TAM)
*The full market opportunity if we captured 100% of the relevant segment*

**Estimate:** $[X]M – $[Y]M CAD annually
**Confidence:** [High / Medium / Low]

**How this was calculated:**
[Step-by-step derivation. E.g.: "[total market figure from your source] × estimated % relevant to this problem area = ~$X". Every step sourced or labelled as estimate.]

**Key assumption:** [The single most important assumption in this estimate — if it is wrong, the TAM changes materially]

**Sources:** [List]

---

### Serviceable Addressable Market (SAM)
*The portion of the TAM you can realistically reach given your current market position, geographic footprint, and product capability*

**Estimate:** $[X]M – $[Y]M annually
**Confidence:** [High / Medium / Low]

**How this was calculated:**
[Derivation from TAM. E.g.: "TAM × [your reachable share] (~X%) = ~$Y". If internal data was provided, show how it was applied.]

**Key constraint:** [What limits the SAM — e.g. "Constrained to the markets and channels where you operate today"]

**Sources:** [List]

---

### Serviceable Obtainable Market (SOM)
*The realistic share we could capture in a defined timeframe given competitive intensity, execution capability, and investment level*

**Estimate:** $[X]M – $[Y]M annually (Year 1–3 horizon)
**Confidence:** [Low — this estimate is inherently speculative and should be treated as directional]

**How this was calculated:**
[Derivation from SAM. E.g.: "SAM × estimated capture rate of X%–Y%, based on [competitive intensity / comparable initiatives / analyst benchmarks]"]

**Key assumption:** [Most sensitive assumption in the SOM estimate]

**Sources / benchmarks:** [List]

---

## Customer opportunity

### Affected customer population
**Estimate:** [X]K–[Y]K customers annually
**Confidence:** [High / Medium / Low]
**Basis:** [How this was calculated — internal data, industry average, or estimate]

### Frequency
**Estimate:** [X] events per customer per year (or relevant period)
**Basis:** [Source or estimation method]

### Value per customer
**Estimate:** $[X]–$[Y] per customer (revenue / cost-to-serve / satisfaction impact — specify which)
**Basis:** [Source or estimation method]

---

## Sizing summary

| | Low estimate | Mid estimate | High estimate |
|--|-------------|-------------|--------------|
| TAM | $[X]M | $[Y]M | $[Z]M |
| SAM | $[X]M | $[Y]M | $[Z]M |
| SOM (Y1–3) | $[X]M | $[Y]M | $[Z]M |
| Affected customers | [X]K | [Y]K | [Z]K |

---

## Confidence assessment

**Overall confidence: [High / Medium / Low]**

[A brief, honest paragraph on what this sizing is based on, what the key uncertainties are, and what additional data would most improve confidence. Do not bury the uncertainty.]

**What would change this materially:**
- [Assumption 1 — e.g. "If event frequency is 20% lower than the industry benchmark you provided, the SAM drops to $X"]
- [Assumption 2]
- [Assumption 3]

---

## Data limitations

[Explicit list of what this sizing could not access and how that affects confidence. E.g. "Exact internal transaction volume was not provided — market-share estimates were used as a proxy. Internal data would improve the SAM estimate significantly."]
```

---

### AI-ready carry-forward summary

A condensed version for input into `opportunity-scorer` or a business case document. Contains:
- Opportunity framing
- TAM/SAM/SOM mid-point estimates with confidence levels
- Affected customer population
- The single most important assumption

---

## Sizing principles

**Ranges, not point estimates**
Every estimate is a range with a low and high bound. A single number implies precision that market sizing does not support. Ranges are intellectually honest and more useful for decision-making.

**Source everything**
Every market-level number is sourced. Unsourced numbers are labelled "estimated" and the estimation method is shown. The prompt will not present an estimate as a fact.

**Explicit confidence levels**
Every estimate carries a confidence level (High / Medium / Low) with a brief explanation. A Low-confidence SOM estimate is still useful — it is just labelled correctly.

**Internal data improves everything**
Market-level sizing is a proxy for internal data. If you have active account counts, transaction volumes, retention rates, or conversion rates, paste them in. They will always produce a more accurate sizing than external estimates.

**The SOM is always directional**
SOM estimates require assumptions about capture rate that cannot be derived from market data alone. The prompt will always label the SOM as directional and note the assumptions driving it. A SOM presented as a confident number is usually not credible.

---

## Data threshold warning

If the input does not define the customer or the problem clearly enough to determine the relevant market segment, the prompt will display:

> **Sizing scope needed**
> Market sizing requires a defined customer and problem before a useful estimate can be produced. A TAM without a defined scope is just the size of an entire industry. Before proceeding, the prompt needs: [a description of the specific customer segment, the relevant segment or product line, and the problem or opportunity being sized]. Please provide this or paste an upstream prompt output.

---

## Reference data

This skill has **no built-in market data**. It does not assume any industry, geography, or data provider. It uses the sources you name or provide at intake:

- **Top-down sizing** requires a credible total-market figure from a source you cite (an industry report, a regulator or industry-body statistic, an analyst firm, or your own data). The prompt asks for that figure and its citation before it sizes.
- **Bottom-up sizing** is built from your own inputs: customer counts, event frequencies, and per-unit values you provide.
- Any number not tied to a source you give is labelled **"estimated"** and the estimation method is shown alongside it.

The prompt will note when it is extrapolating from a source rather than citing it directly.

---

## What this prompt does not do

- It does not access proprietary market research databases (e.g. Mintel, IBISWorld). It uses publicly available sources and the data you provide only.
- It does not produce financial projections or business case revenue models. It sizes the opportunity — translating that into a revenue forecast is a separate exercise.
- It does not access your internal data unless you provide it. If internal data is provided in the conversation, it is used for that session only.
- It does not replace finance or specialist analysis for formal business cases. This is a discovery-phase sizing tool.

---

## Saving & integrations

By default I output a Markdown file (and a .docx) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

## Carry-forward

The output of this prompt feeds directly into:
- `opportunity-scorer` — the TAM/SAM/SOM and customer population estimates are direct inputs to the scoring and prioritisation
- Business case documentation — the sizing section can be included directly in a business case or opportunity brief
- Strategy review — the confidence assessment and data limitations sections are written for stakeholder audiences
