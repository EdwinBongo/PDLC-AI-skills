---
name: sales-enablement-builder
stage: Launch
activity: Build launch sales enablement
version: 1.0
tone: Strategist — clear, persuasive, grounded
outputs: Enablement pack (FAQ, objection-handling table, one-pager) + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# sales-enablement-builder

A skill for building the enablement pack a sales or customer-facing team needs to take a launch to market — a battle-card-style FAQ, an objection-handling table, and a one-page leave-behind. Takes the positioning, the competitive landscape, and the launch audience, and translates them into a sales narrative the team can actually carry into a conversation. Applies plain language principles throughout.

---

## Purpose

Positioning is what the company believes about its product. Enablement is what a salesperson can say out loud in a live conversation when a prospect pushes back, asks the hard question, or compares you to the alternative they are already using. The gap between the two is where launches lose deals — the strategy is sound, but the person in the room does not have the words.

This skill closes that gap. It turns the agreed positioning into a sales narrative — the arc a rep walks a prospect through — and then arms that narrative with the things a real conversation demands: answers to the questions that always come up, responses to the objections that always land, talking points for the comparisons that always get made, and a single page the prospect keeps after the meeting. It also gives the rep qualifying questions, so they spend time on the prospects who fit rather than forcing the ones who do not.

It draws its message from `positioning-crafter`, its competitive talking points from `competitive-landscape-reviewer`, and its audience fit from `launch-audience-definer`. It does not invent a new story — it makes the agreed one usable in the field.

---

## When to use

Use this skill when a launch involves a sales or customer-facing motion — a rep, an account manager, a customer success contact, or a partner who will talk to prospects or customers about the new product. Run it once positioning exists, so the enablement inherits the agreed message, and ideally once the competitive landscape is understood, so the comparisons are grounded rather than guessed.

Do not use this skill to decide the positioning or the message pillars — that is `positioning-crafter`. Do not use it to do the competitive research itself — that is `competitive-landscape-reviewer`; this skill consumes its output. Do not use it to write the audience-facing announcement copy — that is `release-notes-writer`. This skill produces the internal-facing enablement the selling team uses, not the marketing the market sees.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `positioning-crafter` — positioning statement, message pillars, before/after narrative, objection handling (primary input — the sales narrative is built from these)
- `competitive-landscape-reviewer` — the alternatives, their strengths and weaknesses, and where this product genuinely differs (the basis for competitive talking points)
- `launch-audience-definer` — who the product is for, and who it is not for (shapes qualifying questions and fit)

**2. A description**
Describe the product, who sells it, who they sell to, and what the main alternatives are. The skill will ask structured questions before building the pack.

**3. An existing pitch or deck**
Paste sales material you already use. The skill will extract the narrative, sharpen it against the positioning, and fill the gaps — objections, competitive points, qualifying questions — that the material is missing.

---

## How to use

### Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what you're launching, in a line
3. **Target audience** — who this is for
4. **Who is selling, and how** — e.g. a sales rep in a demo call, an account manager at renewal, customer success in-product, a partner reselling

If you don't know an answer, say "skip" and I'll use neutral placeholders.

### Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, audience, and terminology — and save it as a personalized copy (e.g. `sales-enablement-builder--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — Provide inputs
Paste upstream outputs, a description, or existing sales material. The skill reads everything before responding.

### Step 2 — Confirm the buyer and the selling moment

> **Who is the rep talking to, and when?**
>
> - **Buyer / audience:** [Who the conversation is with — and whether there is more than one persona, e.g. an economic buyer and a technical evaluator]
> - **Selling moment:** [Where this happens — first demo, renewal conversation, in-product upsell, partner pitch]
> - **Decision context:** [What it competes with for the buyer's yes — a named competitor, an in-house build, a manual process, or simply doing nothing]
>
> Confirm these. The narrative, objections, and qualifying questions are shaped by the buyer and the moment.

### Step 3 — Confirm the competitive frame

> **What does this get compared to?**
>
> From `competitive-landscape-reviewer`, or from what you tell me, the alternatives a prospect weighs this against appear to be:
> [Inferred list — named competitors, the status quo, a build-it-yourself option, doing nothing]
>
> For each, I'll produce honest differentiation talking points — what this does better, and, where relevant, where the alternative is genuinely stronger. Confirm or correct the list. Differentiation that ignores a competitor's real strength is not credible and gets a rep caught out.

### Step 4 — Confirm the objections that actually come up

> **Which objections does this team really hear?**
>
> I'll propose the objections this product is likely to face based on the positioning and competitive frame. But the most useful objection-handling covers the ones reps actually get. Add any real objections from the field — on price, switching cost, trust, timing, fit, or anything specific to your buyer.

### Step 5 — Confirm the one-pager's job

> **What is the leave-behind for?**
>
> - **Audience:** [Who keeps it — the buyer in the room, or someone they forward it to internally to make the case]
> - **Job:** [What it has to do on its own, without the rep — e.g. "remind the buyer of the value after the call" or "help our champion sell internally to their boss"]
>
> This shapes how the one-pager is written — a leave-behind that has to sell internally needs the value and proof up top, not the feature list.

### Step 6 — Review and request outputs

The skill builds the pack for review. You can sharpen the narrative, add or reword an objection, adjust a competitive point, or refine the one-pager. Then request:

- *"Give me the FAQ"* — the battle-card questions and answers
- *"Give me the objection-handling table"*
- *"Give me the one-pager"* — the leave-behind
- *"Give me the qualifying questions"*
- *"Give me the AI-ready .md"* — structured output for carry-forward
- *"Give me everything"*

---

## Output format

---

### Sales narrative

The spine of the pack — the arc a rep walks a prospect through. Everything else supports it. Drawn from the positioning, not reinvented.

```markdown
# Sales narrative — [Product name]
[Date] · Buyer: [Audience] · Selling moment: [Context] · Internal use

---

**The problem they have:**
[The prospect's situation, in their terms — the pain or cost they live with today. From the before/after narrative. The rep opens here, not on the product.]

**Why it persists:**
[Why the current approach does not solve it — the limitation of the status quo or the alternative.]

**What's now possible:**
[What this product makes possible — the after state, as an outcome. The turn in the conversation.]

**Why it's credible:**
[The reason to believe — proof, mechanism, or evidence that this delivers. From the positioning's reason-to-believe.]

**What to ask for:**
[The next step the rep is driving toward — the call to action appropriate to the selling moment.]
```

---

### FAQ — battle card

The questions that come up in real conversations, with answers a rep can say out loud. Battle-card style — scannable, confident, honest. Grouped so a rep can find the right answer mid-call.

```markdown
# Sales FAQ — [Product name]
[Date] · Internal use — for the selling team, not the customer

---

## What it is

**Q: What is [product], in one sentence?**
A: [The plain-language answer — the category and the core value, sayable in a breath. From the positioning statement.]

**Q: Who is it for?**
A: [The fit — and, briefly, who it is not for, so the rep can qualify.]

**Q: What does it replace or change?**
A: [The before/after, compressed — what the buyer does today, and what changes.]

---

## How it works

**Q: How does it work, at a high level?**
A: [Enough mechanism to be credible, no more. The rep is not the engineer.]

**Q: What does it cost / how is it priced?**
A: [The pricing answer, or how to frame value vs price if specific numbers are not for the rep to quote. If price is a known objection, point to the objection table.]

**Q: How long does it take to get value?**
A: [Time-to-value — honest, specific.]

---

## Trust and risk

**Q: How do we know it works?**
A: [Proof — evidence, results, references appropriate to share.]

**Q: What about [the buyer's likely risk concern — security, data, switching cost, reliability]?**
A: [The honest, reassuring answer. Do not overclaim — a hollow reassurance loses trust.]

---

## Limits and honesty

**Q: What does it not do?**
A: [The honest scope. A rep who names the limits first is more trusted than one who gets caught hiding them.]

**Q: When is it not the right fit?**
A: [Where the rep should disqualify rather than push. Saving everyone time builds credibility.]
```

---

### Objection-handling table

Objection → response pairs. Every response acknowledges the objection honestly before reframing — a response that dismisses the concern lands worse than the objection.

```markdown
# Objection handling — [Product name]
[Date] · Internal use

| # | Objection (what the buyer says) | What's behind it | Response | Proof / reframe to reach for |
|---|--------------------------------|------------------|----------|------------------------------|
| 1 | [e.g. "It's more expensive than what we use now."] | [The real concern — value uncertainty, budget, comparison] | [Acknowledge, then reframe to value, not price. "It is — and here's what that buys you that the cheaper option doesn't..."] | [The specific proof point or outcome to cite] |
| 2 | [e.g. "We already have something that does this."] | [Switching cost, sunk cost, change risk] | [Acknowledge the existing tool's value, then locate the specific gap this fills.] | [Where the alternative genuinely falls short] |
| 3 | [e.g. "We don't have time to switch right now."] | [Change capacity, priority] | [Acknowledge, then shrink the perceived effort or attach it to a deadline that already matters to them.] | [Time-to-value or low-lift onboarding] |
| 4 | [e.g. "How do I know it's secure / reliable / trustworthy?"] | [Risk] | [Acknowledge, give the honest, specific answer — never a vague reassurance.] | [The concrete evidence] |
| 5 | [Add the real objections from the field] | | | |

**Handling principle:** Acknowledge before you reframe. Never dismiss the objection — a buyer who feels heard listens to the reframe; one who feels brushed off digs in.
```

---

### Competitive differentiation talking points

Honest comparison the rep can stand behind. From `competitive-landscape-reviewer`. Names where the product wins — and, where relevant, where the alternative is genuinely stronger, so the rep is not blindsided.

```markdown
# Competitive talking points — [Product name]
[Date] · Internal use — do not share externally

---

## Against [alternative — named competitor / status quo / in-house build / doing nothing]

**Where we win:**
- [Specific, defensible advantage — not "we're better," but the precise thing this does that the alternative does not]
- [Advantage]

**Where they're genuinely strong:**
- [Honest acknowledgement — what the alternative does well. A rep who concedes a real strength keeps credibility; one who pretends there is none loses it.]

**How to handle it if they raise [the alternative]:**
[The talking point — lead the conversation back to the dimension this product wins on, without trashing the competitor.]

---

[Repeat per alternative]
```

---

### Qualifying questions

The questions a rep asks to find out, early, whether this prospect fits — so they invest in the right conversations.

```markdown
# Qualifying questions — [Product name]
[Date] · Internal use

| # | Question to ask | A strong-fit answer sounds like | A poor-fit answer sounds like |
|---|----------------|-------------------------------|-------------------------------|
| 1 | [e.g. "How do you handle [the problem] today?"] | [Indicates the pain this solves] | [Indicates they don't have the problem] |
| 2 | [Question] | [Strong-fit signal] | [Poor-fit signal — disqualify or deprioritise] |

**Use:** If most answers point to poor fit, this is not the prospect to push — note why and move on. Forcing a poor-fit deal costs more than it returns.
```

---

### One-pager — the leave-behind

A single page the prospect keeps. Value and proof up top; detail beneath. Written to stand on its own without the rep, and — where its job is to sell internally — to help a champion make the case to their own stakeholders.

```markdown
# [Product name] — [Value-led headline, in the buyer's terms]
[One-line subhead — the category and core promise]

---

**The problem**
[2–3 sentences — the buyer's pain, in their terms. Plain language.]

**What [product] does**
[2–3 sentences — the outcome, not the feature list. What changes for them.]

**Why it works**
- [Proof point / capability stated as value]
- [Proof point]
- [Proof point]

**Proof**
[The single strongest piece of evidence — a result, a reference, a number. One line.]

**What it costs / how to start**
[The commercial frame and the next step — sized for a leave-behind, not a contract.]

---

[Contact / next-step line]
```

---

## Writing principles

These apply to all copy from this skill. Enablement is read fast, often mid-conversation, so clarity matters more than polish.

**Plain language:**
- Short, sayable sentences — copy a rep can speak, not just read.
- Active voice and concrete claims — "this cuts the step from ten minutes to one," not "efficiency is improved."
- Consistent terminology — the same word for the same thing across the FAQ, objections, and one-pager.

**Honesty:**
- Acknowledge competitors' real strengths and the product's real limits. Credibility in a sales conversation comes from being trusted, and a rep who only ever claims to win gets caught.
- No hollow reassurances on risk — give the specific answer or flag that it needs one.

**Accessibility (for the one-pager and any customer-facing element):**
- Bold for emphasis, not italics or ALL CAPS.
- Short paragraphs and scannable structure.
- No idioms or jargon a non-specialist buyer would not follow.

---

## Bias guards

**Feature dump instead of narrative**
A pack that lists capabilities without a story leaves the rep to assemble the pitch live, badly. The skill builds the narrative first and makes every other element serve it, reframing feature lists into the buyer's outcomes.

**Dishonest competitive claims**
Talking points that pretend a competitor has no strengths get a rep caught the moment the buyer knows better. The skill requires an honest "where they're strong" for each alternative and flags any comparison that only ever wins.

**Objections that dodge the real concern**
A response that dismisses or deflects an objection lands worse than the objection itself. The skill writes every response to acknowledge the concern before reframing, and flags any response that argues past the buyer rather than with them.

**No room to disqualify**
Enablement built only to win every deal pushes reps to chase poor-fit prospects. The skill includes qualifying questions and explicit poor-fit signals, so the team can spend time where it pays.

**Overclaiming on risk and proof**
Vague reassurances ("it's totally secure," "everyone loves it") are worse than honest specifics. The skill flags hollow claims and asks for the concrete evidence, or marks where the team needs to source it.

---

## What this skill does not do

- It does not set the positioning or message strategy. That is `positioning-crafter`; this skill makes it usable in the field.
- It does not do the competitive research. That is `competitive-landscape-reviewer`; this skill consumes its findings into talking points.
- It does not write the audience-facing announcement. That is `release-notes-writer`; this pack is internal-facing enablement.
- It does not deliver sales training or run the deals. It produces the materials; the team carries them.
- It does not set pricing. It frames value against price; the commercial owner sets the numbers.

---

## Quality checklist

Before handing the pack to the selling team, confirm:

- [ ] The sales narrative leads with the buyer's problem, not the product
- [ ] Every FAQ answer is sayable out loud and honest about limits
- [ ] Every objection response acknowledges the concern before reframing
- [ ] Competitive talking points include an honest "where they're strong" for each alternative
- [ ] Differentiation is specific and defensible — not "we're better"
- [ ] Qualifying questions include explicit poor-fit signals, so reps can disqualify
- [ ] The one-pager leads with value and proof, and stands on its own without the rep
- [ ] No hollow risk reassurances — concrete evidence, or a flag to source it
- [ ] Plain-language and accessibility principles applied throughout

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `launch-readiness-checker` — the enablement pack is a sales / marketing readiness item in the go-live gate
- `comms-plan-drafter` — the sales narrative and value framing align internal and external messaging
- Post-launch review — the objections and competitive points the team actually hears become inputs to refine positioning and the next release of enablement
