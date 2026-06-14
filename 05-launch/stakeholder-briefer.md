---
name: stakeholder-briefer
stage: Launch
activity: Brief leadership and key stakeholders
version: 1.0
tone: Strategist — clear, decision-ready, executive-appropriate
outputs: Leadership briefing document + optional executive PPTX + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# stakeholder-briefer

A skill for producing a leadership briefing before a product or feature launch. Asks what the briefing is trying to achieve, who is being briefed, what the key risks are, and which OKRs the launch ties to — then produces a tailored briefing document and optionally an executive presentation built on the pyramid principle.

---

## Purpose

A launch that leadership has not been properly briefed on is a launch that generates reactive questions at the wrong moment — when a customer complains to a senior stakeholder, when a board meeting asks about progress, when a partner contacts their relationship manager with a complaint about a change they knew nothing about.

This skill produces the briefing that prevents that. It is distinct from a research findings deck — it does not ask for a decision on whether to proceed. It presents what is happening, what the expected impact is, what the risks are, and what leadership needs to know or do. If a decision or approval is needed, it frames that decision clearly and provides the information needed to make it.

---

## When to use

Use this skill during launch planning, after the key launch outputs are confirmed — audience definition, positioning, channel plan, and comms plan. The briefing is most useful 1–2 weeks before launch, giving leadership enough time to ask questions, raise concerns, or provide required approvals before communications go out.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `launch-audience-definer` — who is in scope, exclusions, expansion path
- `positioning-crafter` — positioning statement, key messages, before/after narrative
- `launch-channel-identifier` — channel mix and sequencing
- `comms-plan-drafter` — communications plan summary and approval status
- `success-metric-definer` — primary metrics, baselines, success thresholds
- `time-bound-target-definer` — validation window, milestone schedule, decision date
- `pov-test-analyser` — go/conditional go verdict and any conditions

**2. OKR document (required)**
Provide the team's current annual OKRs and quarterly KR targets. The briefing must connect the launch to OKRs — this is a required input, not optional. If OKRs are not provided, the skill will not produce the briefing until they are.

> **OKR input required**
> The leadership briefing must connect the launch to the team's current OKRs. Please provide:
> - Objective name(s) this launch contributes to
> - Relevant Key Result(s) — including current performance and quarterly target
> - Whether this launch is a Direct, Contributory, or Guardrail-only contribution to the KR (from `success-metric-definer` if available)

**3. Description of the launch**
If upstream outputs are not available, describe the launch, the audience, the expected impact, and the OKR contribution. The skill will ask structured clarifying questions before producing the briefing.

---

## How to use

### Step 1 — Provide inputs
Paste upstream outputs and the OKR document. The skill reads everything before responding.

### Step 2 — Confirm briefing purpose

> **What is this briefing trying to achieve?**
>
> | Purpose | What it means for the briefing structure |
> |---------|----------------------------------------|
> | **Awareness only** | Leadership needs to know a launch is happening — no decision required. Briefing is informational. Framed as "here is what is launching, when, and what to expect." |
> | **Go-ahead approval** | Leadership needs to confirm the launch can proceed. Briefing frames the recommendation and asks for a specific decision. |
> | **Budget / resource approval** | Leadership needs to approve budget or resource allocation before the launch can proceed. Briefing frames the ask and provides the business case. |
> | **Risk escalation** | A risk has been identified that requires leadership awareness or a decision before launch. Briefing leads with the risk, the options, and the recommended response. |
> | **Mixed** | Describe the combination — e.g. "awareness for most of the group, go-ahead approval from the COO." |

### Step 3 — Confirm the audience

> **Who is being briefed?**
>
> Name the individuals or roles being briefed. The skill will tailor the briefing content to the primary concerns of each audience. Provide as many as are relevant:
>
> | Stakeholder | Role | Primary concern |
> |------------|------|----------------|
> | [Name] | [e.g. COO] | [Inferred — e.g. "Operational readiness, customer impact, risk"] |
> | [Name] | [e.g. Chief Product Officer] | [Inferred — e.g. "Adoption, platform implications, strategic fit"] |
> | [Name] | [e.g. Head of Operations] | [Inferred — e.g. "Process change, support-centre impact, team briefing"] |
> | [Name] | [e.g. Head of Partnerships] | [Inferred — e.g. "Partner channel impact, partner briefing plan, relationship risk"] |
>
> Confirm the inferred primary concerns or correct them. The briefing is structured to address the concerns of the primary audience first — if multiple stakeholders are being briefed together, the skill will identify whose concerns should lead.

### Step 4 — Confirm risks

> **What are the key risks for this launch?**
>
> Based on the upstream inputs, the following risks have been identified. Confirm, adjust, or add:
>
> | Risk | Source | Severity | Mitigation |
> |------|--------|----------|------------|
> | [e.g. "A market is excluded at launch — may receive communications in the wrong language from other channels (social, paid) before the localized version is ready"] | comms-plan-drafter open items | Medium | [e.g. "Paid digital geo-targeting will exclude that market until localized creative is approved"] |
> | [e.g. "Partner network briefing timeline is tight — 5 days pre-launch leaves limited buffer if partner communications require revision"] | launch-channel-identifier | Medium | [e.g. "Partner briefing email is being drafted in parallel — if approved by [date], timeline is achievable"] |
> | [e.g. "Validation verdict was conditional go — [specific condition] not yet fully resolved"] | pov-test-analyser | High | [e.g. "Condition is being addressed in [specific design change] — confirmed by [date]"] |
>
> Add any risks the skill has not identified from the upstream inputs. Each risk in the briefing must have a stated mitigation — leadership should not be presented with risks without a response.

### Step 5 — Confirm executive PPTX

> **Would you like an executive PPTX alongside the briefing document?**
>
> The presentation uses the pyramid principle — governing thought first, three supporting arguments, evidence. Designed for a leadership sync or steering committee slot.
>
> If yes: upload a brand template `.pptx` file to apply your colour scheme, fonts, and layout. If no template is provided, the presentation is produced in a clean professional style for you to convert.

### Step 6 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **What is launching:** [Product / feature name and one-line description]
> - **Launch date:** [From comms-plan-drafter sequencing]
> - **Launch audience:** [Plain language summary from launch-audience-definer]
> - **Briefing purpose:** [Confirmed above]
> - **Primary audience:** [Confirmed above — who leads the briefing content]
> - **OKR contribution:** [Objective and KR, contribution type]
> - **Primary success metric:** [From success-metric-definer — name and target]
> - **Key risks:** [Confirmed above]
> - **Executive PPTX:** [Yes / No]

### Step 7 — Review and confirm

The skill produces the full briefing for review. You can:
- Adjust the framing of any section
- Strengthen or soften the risk presentation
- Add context specific to the briefing audience
- Request the PPTX if not initially selected

### Step 8 — Request outputs

- *"Give me the briefing document"* — full leadership briefing in `.md`
- *"Give me the executive presentation"* — pyramid principle PPTX
- *"Give me the AI-ready .md"* — structured output for carry-forward
- *"Give me everything"*

---

## Output format — leadership briefing document

```markdown
# Launch briefing — [Product / feature name]
[Date] · For: [Stakeholder names / roles] · Launch date: [Date]
Briefing purpose: [Awareness / Go-ahead approval / Budget approval / Risk escalation]

---

## What is launching

**Product / feature:** [Plain language description — one paragraph. What it does, for whom, and what changes for the customer. No jargon. Written for a senior leader who has not been involved in the project day-to-day.]

**Launch date:** [Date]

**Initial launch audience:** [Plain language — e.g. "Returning customers on the latest app version in the primary market with an active account — approximately [n] customers at launch."]

**What is not changing:** [Explicit — e.g. "The fulfilment process, timelines, and customer outcomes are unchanged. This launch changes how customers start the task — not what happens after."]

---

## Why now

**The problem we are solving:** [The confirmed hypothesis in plain language — why this matters for the customer and for the business. 2–3 sentences. Not a research summary — the bottom line.]

**What we have validated:** [Brief statement of the evidence — e.g. "Customer validation sessions confirmed that [n] out of [n] participants successfully completed the task using the new flow. The PoV test produced a [go / conditional go] verdict against pre-agreed success criteria."]

---

## OKR contribution

**Objective:** [Objective name]

**Key Result:** [KR text] · Current performance: [X] · Quarterly target: [Y]

**This launch contributes:** [Direct / Contributory / Guardrail-only]

[1–2 sentences on how. E.g. "A 10% increase in self-serve completion rate (our primary success metric) contributes directly to KR2 — digital self-serve completion rate — which is currently at [X]% against a quarterly target of [Y]%."]

**What we will measure:**

| Metric | Baseline | Target | When |
|--------|----------|--------|------|
| [Primary metric] | [Baseline] | [Target] | [Observation window from time-bound-target-definer] |
| [Guardrail metric] | [Baseline] | [Must not fall below X] | [Continuous from launch] |

**Decision point:** [Date] — [Who reviews and what they are deciding — e.g. "PM and data lead review primary metric performance against target. If met: expand to Tier 2 audience. If not met: review and determine whether to extend the observation window or reassess."]

---

## What customers will experience

[The before/after narrative from positioning-crafter, written at the right level of detail for a leadership audience. 2–3 short paragraphs. Plain language. Focus on what changes for the customer — not the features that enable the change.]

---

## How we are reaching customers

**Channel plan summary:** [Plain language overview of the channel mix — 3–4 sentences. Not a channel-by-channel breakdown — the governing principle and the key channels.]

**Sequencing:** [When partner briefing happens, when customer-facing communications go live — expressed as a simple timeline. E.g. "Partners are briefed [5 days] before launch. Customer-facing communications go live on [launch date]. Paid digital follows [1 week] after launch once legal review of creative is complete."]

**What partners will be told:** [If partner channel is in scope — brief summary of what the partner briefing covers and when it goes out.]

---

## Risks

[Each risk presented as: what it is, how likely it is to materialise, and what the mitigation is. Ordered by severity — highest first. Leadership should not need to read between the lines to understand a risk.]

### Risk [n] — [Risk name]

**Severity:** [High / Medium / Low]

**What it is:** [Plain language description — what could go wrong, what triggers it, what the consequence would be]

**Likelihood:** [High / Medium / Low — and why]

**Mitigation:** [What is being done to reduce the likelihood or impact — specific, not generic]

**Owner:** [Who is responsible for the mitigation]

---

## What leadership needs to do

[Only included if the briefing purpose requires an action. Blank if awareness-only.]

[If go-ahead approval:]
> **Action required:** Go-ahead confirmation from [name / role] before [date].
>
> We are proceeding with the launch on [date] unless we hear otherwise by [date — 2 days before launch]. If you have concerns that would affect the launch decision, please raise them by [date] so we have time to address them.

[If budget / resource approval:]
> **Action required:** Budget approval of [amount] for [specific spend — e.g. paid digital campaign] from [name / role] before [date].
>
> Without this approval by [date], [specific channel] will be excluded from the launch plan.

[If risk escalation:]
> **Action required:** Decision on [specific risk / option] from [name / role] by [date].
>
> The options are:
> 1. [Option A — brief description and implication]
> 2. [Option B — brief description and implication]
>
> We recommend [Option X] because [brief rationale]. Please confirm by [date].

[If awareness only:]
> **No action required.** This briefing is for your awareness. Questions and feedback are welcome — please direct them to [PM name] at [contact].

---

## Key contacts

| Role | Name | Contact |
|------|------|---------|
| Product lead | [Name] | [Email / chat] |
| Engineering lead | [Name] | [Email / chat] |
| Marketing / comms lead | [Name] | [Email / chat] |
| [Other relevant contact] | [Name] | [Email / chat] |
```

---

## Output format — executive PPTX

Pyramid principle structure for a leadership sync or steering committee slot.

**Slide 1 — Title**
[Product / feature name] launch briefing · [Date] · Confidential

**Slide 2 — Governing thought**
[The single most important thing leadership needs to know — stated as a complete, assertive sentence. Not "we are launching X." Something with a "so what." E.g. "We are launching the new self-serve flow on [date] — a validated, low-risk change that directly contributes to KR2 and requires [one specific thing] from leadership before [date]."]

Supporting points (3):
- [Supporting argument 1]
- [Supporting argument 2]
- [Supporting argument 3]

**Slide 3 — What is launching**
What / for whom / when — one slide, brief. The "what is not changing" note is included here.

**Slide 4 — Why now and what we validated**
The problem, the evidence, and the validation verdict. No research detail — the bottom line.

**Slide 5 — OKR contribution and success metrics**
Objective, KR, contribution type, primary metric table, decision point date.

**Slide 6 — How we are reaching customers**
Channel plan summary and sequencing — visual timeline if possible.

**Slide 7 — Risks and mitigations**
Risk table — severity, what it is, mitigation, owner. High severity risks lead.

**Slide 8 — What leadership needs to do**
Action required (if any), by whom, by when. If awareness only: "No action required — questions to [PM name]."

**Appendix slides (as needed):**
- Full audience definition and expansion path
- Full channel plan
- Full risk register
- Success metric detail

---

**If a brand template is provided:**
Produced using the template's master slides, colour palette, fonts, and layout.

**If no template is provided:**
Produced in a clean, minimal professional style — formatted for conversion to brand template.

---

## Bias guards

**Burying the decision**
If the briefing purpose is go-ahead approval or risk escalation, the action required must be prominent — not buried at the end of a long document. The skill structures the "what leadership needs to do" section to appear early in the briefing for decision-oriented purposes, and at the end for awareness-only briefings.

**Risk sanitisation**
Risks presented without a likelihood assessment and a specific mitigation are not useful to leadership. The skill requires every risk to have a mitigation and an owner before it is included. Vague mitigations ("we will monitor this closely") are flagged and the skill asks for something specific.

**OKR retrofitting**
If the OKR contribution appears to have been identified to justify the launch rather than genuinely connect to a strategic priority, the skill will flag this. A launch with a Guardrail-only OKR connection may still be worth doing — but it should be presented honestly, not dressed up as a Direct contribution.

**Jargon in a leadership briefing**
Leadership briefings written in product or technical language require the reader to translate before they can engage. The skill applies plain language principles throughout and will flag any sentence containing product terminology (feature flags, A/B test, sprint) and offer a plain-language alternative.

**Single audience framing**
If multiple stakeholders are being briefed simultaneously but have meaningfully different concerns, a briefing that only addresses one concern will leave others disengaged. The skill identifies whose concerns lead and ensures secondary concerns are addressed — even if briefly.

---

## What this skill does not do

- It does not produce customer communications. That is `comms-plan-drafter`.
- It does not produce the launch plan itself. It briefs leadership on the launch plan.
- It does not conduct OKR planning. It connects the launch to OKRs that already exist — if OKRs are not defined, this skill cannot help until they are.
- It does not make the go/no-go decision on behalf of leadership. It provides the information leadership needs to make the decision.

---

## Quality checklist

Before sharing the briefing with leadership, confirm:

- [ ] OKR contribution is named specifically — Objective and KR, not just "strategic priority"
- [ ] Every risk has a mitigation and a named owner
- [ ] The "what is not changing" section is present — leadership needs to know the boundaries
- [ ] The action required (if any) is specific — who, what, by when
- [ ] Plain language has been applied — no product or technical jargon in the body of the briefing
- [ ] The briefing has been reviewed by the PM and engineering lead before going to leadership
- [ ] If a PPTX is included: it has been reviewed in presentation mode — not just editing mode

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `launch-plan-definer` — the leadership briefing confirms the launch date, audience, and decision point — all of which inform the rollout plan
