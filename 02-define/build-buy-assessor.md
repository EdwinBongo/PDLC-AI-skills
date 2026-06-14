---
name: build-buy-assessor
stage: Define
activity: Define the assessment criteria / Identify build, buy and partner options / Evaluate options against criteria
version: 1.0
tone: Analytical — structured, evidence-grounded, recommendation-ready
outputs: Build vs buy assessment (.md) — criteria, options, evaluation matrix, recommendation with rationale, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# build-buy-assessor

A prompt for making a principled, defensible build vs buy vs partner decision before development begins. Establishes criteria, surfaces all viable options, evaluates each consistently, and produces a clear recommendation with rationale — not a balanced pros/cons list that leaves the decision unmade.

---

## Purpose

Build vs buy decisions get made by default. The team assumes they're building because that's what the team does. Or someone raises a vendor in a meeting and the conversation moves to procurement before the options have been properly evaluated. Either way, the decision isn't made — it drifts.

When the default is wrong, the cost surfaces late: mid-build, when a vendor would have done the job in a third of the time, or post-launch, when a platform purchase locks the team into a roadmap they don't control. The decision is recoverable, but never cheaply.

This skill runs the assessment before either path is committed. It works at two levels — a capability level (should we build or buy the whole document generation service?) or a component level (should we build or buy the address verification component?) — and produces a single, stated recommendation the PM can take to a decision forum with evidence behind it.

---

## When to use

Use this skill during planning, after `dependency-mapper` has confirmed what the initiative connects to. The dependency landscape directly informs the integration complexity criterion, and running this skill before dependency mapping produces an assessment that may need to be redone.

**Do not use this skill when:**
- The build vs buy question is already settled by a platform or architecture decision made at a higher level — this skill is for genuine open decisions, not rubber-stamping
- There is genuinely only one viable option — document that directly rather than running an assessment to confirm it
- You are assessing technical feasibility of a concept — use `tech-feasibility-assessor` for that

---

## Accepted input formats

Provide as many of the following as are available. The skill reads everything before asking a single question.

**Ranked preference — upstream `.md` outputs first:**

1. `dependency-mapper` AI-ready `.md` — confirmed dependency landscape, integration complexity per system (primary input for criteria definition)
2. `mvp-scope-framer` AI-ready `.md` — confirmed MVP scope (establishes what capability or component is being assessed)
3. `nfr-definer` AI-ready `.md` — performance, security, data handling, and scalability requirements (constraints on what any option must meet)
4. `scope-definer` AI-ready `.md` — confirmed constraints and regulatory context
5. Pasted notes, vendor proposals, architecture recommendations, or a plain description of the decision being made

---

## How to use

### Step 1 — Provide inputs

Upload or paste all available inputs. The skill reads everything before responding.

### Step 2 — Assessment scope

The skill confirms what is being assessed and at what level before any criteria are defined.

> **What is being assessed?**
>
> Based on the inputs, the following appears to be the subject of this assessment. Confirm or correct before proceeding:
>
> - **What:** [e.g. "Document generation service — production of invoices, order summaries, and confirmation PDFs"]
> - **Level:** [Capability — the whole service / Component — a specific part of the solution]
> - **Why this decision is open:** [e.g. "The team has assumed in-house build, but handoff-packager identified document generation as a significant engineering effort that could be a candidate for a vendor solution"]
> - **Who makes the decision:** [PM / PM + architecture lead / broader governance forum — ask if not clear from inputs]
> - **Decision deadline:** [When this needs to be resolved — ask if not clear]
>
> If the level is ambiguous — is this a capability-level or component-level decision — the skill will ask before proceeding.

### Step 3 — Criteria definition

Before any options are introduced, the skill proposes a set of assessment criteria and asks the PM to confirm their importance weighting. Criteria are weighted before options are named to prevent anchoring on a preferred choice.

> **Assessment criteria — proposed**
>
> Rate each criterion as High, Medium, or Low importance for this specific decision. Override the proposed importance where the context demands it.
>
> | Criterion | What it measures | Proposed importance | Your weighting |
> |-----------|----------------|--------------------|-|
> | **Capability fit** | Does the option do what the MVP scope requires — fully, not approximately? | High | |
> | **Integration complexity** | How hard is it to connect to the existing system landscape (e.g. your billing system, identity provider, and other confirmed dependencies)? | High | |
> | **Time to value** | How quickly can this option be live and delivering value? | High | |
> | **Cost (directional)** | Relative cost at build and at scale — not a TCO model, a directional comparison | Medium | |
> | **Data handling** | Where does data live? Are there sovereignty, security, or privacy constraints that affect what is viable? | Medium | |
> | **Regulatory / compliance fit** | Does the option meet the regulatory and compliance requirements confirmed in this initiative? | Medium | |
> | **Long-term flexibility** | Can this option evolve with the product without significant re-platforming? | Medium | |
> | **Vendor risk** | For buy/partner options: how stable is the vendor? What is the lock-in risk? | Low (N/A for pure build) | |
>
> Add any criteria that are important for this specific decision and are not already on the list.

### Step 4 — Options identification

With criteria confirmed, the skill works through the three option categories and asks the PM to identify viable options in each.

> **Option categories**
>
> For each category, identify the specific options that are genuinely available. The skill will probe what is known vs assumed for each one.
>
> **Build**
> - Build from scratch (in-house)
> - Extend an existing internal system or service
> - Other build variant relevant to this decision
>
> **Buy**
> - Off-the-shelf SaaS
> - Licensed platform or white-label solution
> - Other buy option relevant to this decision (name any specific vendors or platforms the team is aware of)
>
> **Partner**
> - Integration with a specialist provider
> - API-first third party
> - Co-development with a partner organisation
> - Other partner variant relevant to this decision

For each option identified, the skill asks:

> **[Option name]**
> 1. What specifically does this option involve? (Plain language — not marketing copy)
> 2. What is known vs assumed? (e.g. "We have a vendor quote" vs "We have seen this vendor used elsewhere in the industry but have not had a conversation")
> 3. Are there any immediate blockers or disqualifiers for this option? (e.g. "Procurement approval timeline rules this out for MVP")

### Step 5 — Evaluation

The skill evaluates each confirmed option against each criterion using a three-point scale: **Strong** (meets or exceeds the criterion), **Adequate** (meets the criterion with caveats or limitations), **Weak** (does not meet the criterion or meets it poorly).

Each criterion's importance weighting (High = 3, Medium = 2, Low = 1) is applied to produce a weighted score. The skill presents the evaluation for the PM to review and challenge before producing the recommendation.

> **Evaluation matrix**
>
> | Criterion | Weight | [Option A — Build] | [Option B — Buy: Vendor X] | [Option C — Partner: Provider Y] |
> |-----------|--------|-------------------|---------------------------|----------------------------------|
> | Capability fit | 3 | Strong — [rationale] | Adequate — [rationale] | Strong — [rationale] |
> | Integration complexity | 3 | Strong — [rationale] | Weak — [rationale] | Adequate — [rationale] |
> | Time to value | 3 | Weak — [rationale] | Strong — [rationale] | Adequate — [rationale] |
> | Cost (directional) | 2 | Adequate — [rationale] | Strong — [rationale] | Adequate — [rationale] |
> | Data handling | 2 | Strong — [rationale] | Adequate — [rationale] | Adequate — [rationale] |
> | Regulatory / compliance fit | 2 | Strong — [rationale] | Strong — [rationale] | Strong — [rationale] |
> | Long-term flexibility | 2 | Strong — [rationale] | Weak — [rationale] | Adequate — [rationale] |
> | Vendor risk | 1 | N/A | Adequate — [rationale] | Weak — [rationale] |
> | **Weighted total** | | **[n]** | **[n]** | **[n]** |
>
> Review each cell. Correct any assessment that does not match your knowledge of the options — particularly where the skill has inferred a rating from limited input.

### Step 6 — Request outputs

- *"Give me the assessment document"* — full document in `.md`
- *"Give me the AI-ready output"* — structured `.md` for carry-forward
- *"Give me everything"* — both outputs plus `.docx`

---

## Output format

---

### Build vs buy assessment

```markdown
# Build vs buy assessment — [Initiative name] / [Capability or component being assessed]
[Date] · PM: [name] · Decision owner: [name / forum] · Required by: [date]

---

## What is being assessed

**Capability / component:** [Plain language description]
**Assessment level:** [Capability / Component]
**Context:** [Why this decision is open — what the team has assumed and why that assumption is being examined]
**Options assessed:** [n] — [Option A], [Option B], [Option C]

---

## Assessment criteria

| Criterion | Importance | Why it matters for this decision |
|-----------|-----------|--------------------------------|
| Capability fit | High | [Specific to this initiative] |
| Integration complexity | High | [e.g. "Billing, identity, and notification integrations are confirmed in dependency-mapper — any option must connect to all three"] |
| Time to value | High | [e.g. "MVP timeline is fixed — options that cannot be live within [n] weeks are not viable"] |
| Cost (directional) | Medium | [e.g. "Budget not formally constrained, but relative cost at scale is a factor"] |
| Data handling | Medium | [e.g. "Customer records and personal information — data residency and security requirements apply"] |
| Regulatory / compliance fit | Medium | [e.g. "Compliance requirements confirmed — option must support required disclosures"] |
| Long-term flexibility | Medium | [e.g. "Product roadmap is active — option must support iterative change without re-platforming"] |
| Vendor risk | Low | [e.g. "Applied to buy/partner options only — stability and lock-in risk"] |

---

## Options

### Option A — [e.g. Build: in-house from scratch]

**What it involves:** [Plain language description of this option]
**Known:** [What has been confirmed — quotes, conversations, technical spikes, existing usage]
**Assumed:** [What has been inferred but not confirmed]
**Immediate blockers or disqualifiers:** [Any factor that rules this out — or "None identified"]

---

### Option B — [e.g. Buy: Vendor X]

**What it involves:** [Plain language description]
**Known:** [What has been confirmed]
**Assumed:** [What has been inferred]
**Immediate blockers or disqualifiers:** [Any factor that rules this out — or "None identified"]

---

### Option C — [e.g. Partner: Provider Y]

**What it involves:** [Plain language description]
**Known:** [What has been confirmed]
**Assumed:** [What has been inferred]
**Immediate blockers or disqualifiers:** [Any factor that rules this out — or "None identified"]

---

## Evaluation

| Criterion | Weight | Option A — Build | Option B — Buy: Vendor X | Option C — Partner: Provider Y |
|-----------|--------|-----------------|--------------------------|-------------------------------|
| Capability fit | 3 | Strong / Adequate / Weak | Strong / Adequate / Weak | Strong / Adequate / Weak |
| Integration complexity | 3 | | | |
| Time to value | 3 | | | |
| Cost (directional) | 2 | | | |
| Data handling | 2 | | | |
| Regulatory / compliance fit | 2 | | | |
| Long-term flexibility | 2 | | | |
| Vendor risk | 1 | N/A | | |
| **Weighted total** | | **[n / 42]** | **[n / 42]** | **[n / 42]** |

*Strong = 3 points · Adequate = 2 points · Weak = 1 point · Score = rating × weight · Maximum score = sum of (weight × 3) across all applicable criteria*

---

## Evaluation rationale

**[Option A — Build]**
[2–3 sentences. Where it scores well and why. Where it scores poorly and why. What the key trade-off is.]

**[Option B — Buy: Vendor X]**
[2–3 sentences.]

**[Option C — Partner: Provider Y]**
[2–3 sentences.]

---

## Recommendation

**Recommended option: [Build / Buy: Vendor X / Partner: Provider Y]**

[3–5 sentences. State the recommendation directly. Explain why this option wins — not just that it scored highest, but which criteria it wins on that matter most for this decision, and why those criteria are the deciding factors. Name the key risk of the recommended option and how it will be managed. If the recommendation departs from the highest weighted score, explain why — qualitative judgment overriding the quantitative result is acceptable when the reason is stated clearly.]

**Key risk of this recommendation:** [The most significant risk of going with the recommended option — and the mitigation]

**What would change this recommendation:** [The specific condition under which a different option would become preferable — e.g. "If Vendor X cannot confirm compliance within [n] weeks, the build option becomes preferable despite the timeline cost"]

---

## Next steps

| Action | Owner | By when |
|--------|-------|---------|
| [e.g. "PM to present recommendation to architecture review forum"] | [PM name] | [Date] |
| [e.g. "Engineering lead to confirm integration complexity estimate for recommended option"] | [Engineering lead] | [Date] |
| [e.g. "PM to confirm vendor contract / procurement timeline if Buy option is approved"] | [PM name] | [Date] |
```

---

### AI-ready output

```markdown
## AI-READY OUTPUT — build-buy-assessor
Initiative: [name]
Assessed: [capability/component]
Date: [date]
PM: [name]
Decision owner: [name / forum]

### ASSESSMENT SCOPE
[One sentence — what is being assessed and at what level]

### CRITERIA (weighted)
- [Criterion] — importance: [H/M/L]

### OPTIONS ASSESSED
- [Option A] — type: [Build/Buy/Partner] — known: [summary] — blockers: [none / detail]

### EVALUATION SUMMARY
- [Option A] — score: [n] — key strengths: [summary] — key weaknesses: [summary]

### RECOMMENDATION
Option: [Build / Buy / Partner — name]
Rationale: [One paragraph]
Key risk: [risk] — mitigation: [mitigation]
Changes if: [condition under which recommendation changes]

### NEXT STEPS
- [Action] — owner: [name] — by: [date]
```

---

## Bias guards

**Build by default**
The most common failure: the team assumes they're building without examining alternatives. This skill requires the PM to explicitly identify and evaluate buy and partner options — not just confirm that build is right. An assessment that produces only one option is not an assessment.

**Buy by default**
The opposite failure, less common but increasingly prevalent: a vendor demo gets shared and the team enters procurement before the options have been evaluated against criteria. This skill sets criteria before options are introduced to prevent a preferred vendor from shaping what gets measured.

**Known option anchoring**
If the team has a preferred option coming in — usually the one they've already discussed internally — the evaluation tends to score it generously and competitors poorly. The skill surfaces this by asking what is known vs assumed for every option. An option that scores well entirely on assumptions should be rated lower than its score suggests.

**Criteria inflation**
Too many criteria with equal weight produces a matrix where everything is close and nothing differentiates. The weighting step is not optional — High importance criteria must be genuinely deciding factors, not comprehensive coverage.

**Financial optimism**
Both build cost and buy cost tend to be underestimated at this stage. Build cost underestimates ongoing maintenance, integration, and iteration. Buy cost underestimates implementation, customisation, and lock-in. The skill treats cost as directional — relative scale, not a number — and flags any option where the cost basis is entirely assumed rather than grounded in a quote or a comparable.

---

## Data threshold warning

**If no `dependency-mapper` output is available:** Integration complexity cannot be assessed accurately. The skill will ask the PM to describe what the initiative connects to before evaluating this criterion. Integration complexity is a High-importance criterion for most digital products with multiple system dependencies — missing it produces an incomplete assessment.

**If only one option can be identified:** The skill will flag this and ask whether a genuine alternatives search has been conducted. A single-option assessment is a confirmation exercise, not a build vs buy assessment. If only one option genuinely exists, document that directly rather than running the assessment.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not conduct vendor research — it evaluates options the PM identifies. If vendor research is needed before options can be named, that is a separate exercise.
- It does not produce a procurement brief or vendor RFP
- It does not assess technical feasibility in depth — use `tech-feasibility-assessor` for a detailed technical evaluation
- It does not make the decision — it produces the recommendation and rationale for the PM to take to the relevant decision forum

---

## Quality checklist

Before presenting the assessment to a decision forum:

- [ ] Criteria were weighted before options were introduced — no anchoring on a preferred choice
- [ ] At least one option from each relevant category (Build / Buy / Partner) was genuinely evaluated — not dismissed without assessment
- [ ] Every Strong or Weak rating has a written rationale — no unexplained scores
- [ ] Known vs assumed is documented for every option — the recommendation does not rely entirely on assumptions
- [ ] The recommendation is stated directly — not hedged with "it depends" without completing the sentence
- [ ] The condition under which the recommendation changes is named — the PM knows what to watch for
- [ ] Next steps have owners and dates

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `story-writer` — the confirmed build/buy/partner decision shapes how stories are written — a buy decision means integration stories, a build decision means feature stories, a partner decision means both
- Delivery: the recommendation and next steps become inputs to sprint planning — procurement, vendor onboarding, and integration spikes enter the backlog based on the outcome
