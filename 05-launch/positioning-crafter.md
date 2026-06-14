---
name: positioning-crafter
stage: Launch
activity: Define positioning and messaging
version: 1.0
tone: Strategist — clear, assertive, audience-aware
outputs: Positioning statement + key messages per segment + before/after narrative + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# positioning-crafter

A skill for producing the strategic messaging framework that sits beneath all external communications. Takes the validated concept, product one-pager, and launch audience definition — and produces a positioning statement, key messages with objection handling per audience segment, and a before/after customer narrative. Applies your brand tone guidelines if provided, and always applies plain language and accessibility writing principles.

---

## Purpose

Positioning is not a tagline. It is the strategic clarity that every piece of external communication draws from — the agreed answer to "what is this, who is it for, and why does it matter?" Without it, marketing writes one thing, product writes another, and the customer hears something inconsistent.

This skill produces that clarity before any copy is written. The positioning statement is internal — the anchor the team aligns on. The key messages are the message pillars that the marketing team executes from. The before/after narrative is the story arc that frames all communications: what was true before, and what is now different for the customer. None of this is final copy. It is the foundation copy is written from.

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what you're launching, in a line
3. **Target market / audience** — who the launch is aimed at
4. **Competitive frame** — the category you compete in, and the alternatives customers use today (including doing nothing)

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, market, and terminology — and save it as a personalized copy (e.g. `positioning-crafter--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## When to use

Use this skill during launch planning, after `launch-audience-definer` has confirmed who the initial launch audience is. The positioning must be grounded in the validated concept and the specific audience being addressed at launch — not the long-term target audience in the abstract.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `product-one-pager` — solution scope, behaviour change framing, what it does and doesn't do (primary input)
- `launch-audience-definer` — who the launch audience is, their context, what they are excluded from (shapes which segment the positioning must resonate with first)
- `validation-synthesiser` — what the validation round confirmed, including any language participants used to describe the value (gold for authentic message development)
- `user-profile-definer` — user goals, frustrations, and emotional context
- `hypothesis-developer` — the confirmed problem the product solves

**2. Description of the product and audience**
Describe what is being launched, who it is for, and what it does for them. The skill will ask structured clarifying questions before producing the positioning.

---

## How to use

### Step 1 — Provide inputs
Paste upstream outputs or describe the product. The skill reads everything before responding.

### Step 2 — Provide brand tone guidelines

> **Do you have brand tone guidelines to apply?**
>
> If yes: provide them now — paste your tone of voice document, brand guidelines extract, or describe the key principles. The skill will apply these to all message outputs.
>
> If no: the skill will apply plain language and accessibility principles as the default writing standard (see Writing principles below). Note that messages produced without brand guidelines will need to be translated into brand voice by the marketing team before use.

### Step 3 — Confirm competitive frame

> **What does this product position against?**
>
> It is often more effective to position against the current behaviour — what customers do today instead of using this product — than against a named competitor. The current behaviour might be a manual workaround, a spreadsheet, a phone call, a rival product, or doing nothing at all.
>
> Based on the inputs provided, the current behaviour this product replaces appears to be:
> [Inferred — e.g. "Calling a support line and waiting on hold" / "Stitching together two separate tools by hand" / "Tracking it in a spreadsheet"]
>
> Confirm this frame, or describe what the product is replacing if different. The positioning statement will position against this frame.

### Step 4 — Confirm segments for key messages

> **How many distinct audience segments need tailored key messages?**
>
> The launch audience may include more than one segment with meaningfully different contexts, needs, or objections. For example:
> - A first-time user vs a returning power user
> - A customer who arrived through self-serve sign-up vs one who came through a sales or partner channel
> - A small-business buyer vs an enterprise buyer (different expectations, different decision process)
>
> Based on the launch audience definition, the following segments appear distinct enough to warrant separate key messages:
> [Inferred from launch-audience-definer — presented for confirmation]
>
> Confirm, adjust, or consolidate segments before the skill builds the messaging framework. More segments produce more tailored messages — but too many segments make the framework unwieldy for the marketing team to execute from.

### Step 5 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Product:** [What is being positioned]
> - **Problem solved:** [From hypothesis-developer or product-one-pager]
> - **Launch audience:** [From launch-audience-definer]
> - **Segments for key messages:** [Confirmed above]
> - **Competitive frame:** [Current behaviour being replaced]
> - **Brand tone:** [Applied / Default plain language]
> - **Participant language available:** [Yes / No — from validation-synthesiser]

### Step 6 — Review and confirm outputs

The skill produces the full positioning framework for review. You can:
- Sharpen the positioning statement
- Adjust message pillars for a specific segment
- Add an objection the skill missed
- Adjust the before/after narrative arc

### Step 7 — Request outputs

- *"Give me the positioning statement"*
- *"Give me the key messages"* — all segments
- *"Give me the before/after narrative"*
- *"Give me the AI-ready .md"* — structured output for comms-plan-drafter and stakeholder-briefer
- *"Give me everything"*

---

## Output format

---

### Positioning statement

An internal-facing statement. Not a tagline. The single articulation the team aligns on before any external messaging is produced. Classic positioning structure — for [audience], [product] is the [category] that [key benefit] because [reason to believe].

```markdown
# Positioning statement — [Product name]
[Date] · Internal use — not for external publication

---

**For** [specific launch audience — from launch-audience-definer, not a generic description],

**[Product name]** is the [category — what kind of thing this is, in plain language — e.g. "self-serve account management experience" / "automated reconciliation tool"]

**that** [key benefit — what it does for the customer, stated as an outcome, not a feature — e.g. "lets you resolve the issue in minutes, without calling anyone"],

**because** [reason to believe — what makes this credible — e.g. "it pulls your account details automatically and guides you through exactly what's needed, step by step"].

---

**What this replaces:**
[The current behaviour being displaced — e.g. "Calling a support line, waiting on hold, and repeating your account details to an agent before anything can move forward"]

**What this does not replace:**
[Explicit scope — e.g. "Complex or disputed cases still require direct contact with a specialist. This product handles the straightforward path — not end-to-end case management."]

**Positioning rationale:**
[2–3 sentences on why this statement is right for this launch audience at this moment. Why this benefit over others. Why this competitive frame. This section helps the marketing team understand the strategic intent — not just the output.]
```

---

### Key messages per segment

For each confirmed audience segment, three to four message pillars with the supporting proof point and the primary objection it addresses.

```markdown
# Key messages — [Product name]
[Date] · [n] segments

---

## Segment [n] — [Segment name]

**Segment context:**
[Who this segment is and what makes their situation distinct — e.g. "First-time users who have never used a tool like this before. Likely to be uncertain about what to expect and cautious about trusting a new process."]

---

### Message 1 — [Pillar name]

**Pillar:**
[The core message — one assertive sentence. Not a question, not a feature description. An outcome statement. E.g. "You can sort this out in minutes — without calling anyone."]

**Proof point:**
[What makes this credible — specific, not generic. E.g. "Your details are pre-loaded. You answer a few questions about what happened. That's it for step one."]

**Objection this addresses:**
[The specific doubt or resistance this pillar is designed to overcome — e.g. "I don't trust doing this online — what if something goes wrong?" / "I've never done this before — I don't know what I'm supposed to do."]

**Messaging notes:**
[Any nuance in how this message should land for this segment — tone, emphasis, what to avoid. E.g. "Emphasise simplicity and speed for first-time users. Do not use 'seamless' or 'effortless' — those words feel corporate and ring false."]

---

### Message 2 — [Pillar name]

[Same structure]

---

### Message 3 — [Pillar name]

[Same structure]

---

### Message 4 — [Pillar name] *(if applicable)*

[Same structure]

---

## Segment [n+1] — [Segment name]

[Same structure for each additional segment]

---

## Cross-segment messages

Messages that apply consistently across all segments — the non-negotiables every communication should carry.

| Message | Why it's universal |
|---------|-------------------|
| [Message] | [Why it applies regardless of segment] |
```

---

### Before/after customer narrative

A structured articulation of what changes for the customer. Used by marketing to brief agencies, write content, and align on tone. Written from the customer's perspective — not the product team's.

```markdown
# Before/after narrative — [Product name]
[Date] · For: Marketing brief, agency briefings, content alignment

---

## Before

**The situation:**
[The customer's world before this product exists. Specific and honest — what actually happens, not a dramatised version. Written in plain language, from the customer's point of view.]

**How the customer feels:**
[The emotional reality of the before state — frustration, uncertainty, resignation. Grounded in what validation sessions and research showed, not assumed. E.g. "Uncertain whether they're doing it right. Resigned to a process that will probably take longer than they'd like."]

**What they do instead:**
[The current behaviour being displaced — specific and honest. E.g. "They call the support line. They wait. They repeat their account number and the details of the issue to whoever answers. They're told someone will be in touch. They wait again."]

---

## After

**What's different:**
[What changes for the customer — stated as an outcome, not a feature list. How their experience changes from the before state. E.g. "They open the app. Their details are already there. They answer a few questions, upload a file if they have one, and get confirmation that it's done — in under five minutes, without speaking to anyone."]

**How the customer feels:**
[The emotional reality of the after state — relief, confidence, control. Grounded in what validation confirmed. E.g. "They feel like they've done something about it. Like the process is moving. Like they're in control of something that usually feels out of their hands."]

**What hasn't changed:**
[Explicit about what stays the same — important for managing expectations and avoiding overpromising. E.g. "The review still takes time. A specialist still looks at it. But the moment of 'I need to do something about this right now' is no longer tied to business hours or hold times."]

---

## Tone guidance

[How the narrative should feel in execution — drawn from brand tone guidelines if provided, or from the accessibility principles below if not.]

**Do:**
- [Tone guidance 1 — e.g. "Be warm and specific — avoid corporate language"]
- [Tone guidance 2 — e.g. "Acknowledge the friction of the situation before introducing the solution"]
- [Tone guidance 3 — e.g. "Use the language participants used in validation sessions where it feels authentic"]

**Don't:**
- [Anti-pattern 1 — e.g. "Don't claim the process is 'effortless' or 'seamless' — it's still a real task"]
- [Anti-pattern 2 — e.g. "Don't lead with features — lead with what changes for the customer"]
- [Anti-pattern 3 — e.g. "Don't use jargon or internal terminology unless the audience is known to use it themselves"]
```

---

## Writing principles

These principles apply to all outputs from this skill, whether or not brand tone guidelines are provided. They are drawn from established accessibility standards and apply to all customer-facing messaging.

**Plain language:**
- Use short sentences. Aim for 15–20 words maximum per sentence in customer-facing copy.
- Use active voice — "you can start now" not "the process can be initiated."
- Avoid jargon — internal or technical terms are not customer language unless the customer uses them themselves.
- Use consistent terminology — if you call it a "request" in one message, call it a "request" everywhere. Don't swap between "request," "case," and "ticket."

**Dyslexia-friendly principles (British Dyslexia Association guidelines):**
- Keep paragraphs short — maximum 3–4 sentences.
- Use bullet points for lists rather than run-on sentences.
- Avoid italics for emphasis — use bold instead.
- Avoid ALL CAPS — it reduces readability significantly.
- Use plain, evenly spaced language — avoid complex sentence structures even if they feel more formal.

**Accessibility principles:**
- Do not use figures of speech, idioms, or ambiguous language — e.g. "hit the ground running," "a seamless experience." These create comprehension barriers.
- Do not use urgency tactics ("Act now," "Limited time") — these create anxiety for users with anxiety-related access needs.
- Keep forms and flows as short and simple as the message allows.

**Brand tone (if provided):**
[Applied from the brand guidelines provided in Step 2 — or noted as "Not provided — apply default plain language principles above."]

---

## Bias guards

**Overpromising**
A positioning statement that claims more than the product delivers in its launch scope will create customer disappointment and brand damage. The skill checks the positioning statement against the explicit scope from `product-one-pager` and flags any claim that exceeds what the launch version delivers.

**Feature-led messaging**
Message pillars that describe features rather than outcomes ("now with real-time tracking") are not positioning — they are product announcements. Every message pillar must be expressed as a customer outcome. The skill will flag feature-led language and ask for an outcome reframe.

**Generic category positioning**
"Simple, fast, digital" is what every player in a category claims. The skill checks whether the positioning is specific to this product, this audience, and this moment — or whether it could apply to any competitor's initiative. If it is generic, the skill will flag this and ask for what makes this specific.

**Ignoring validation language**
If `validation-synthesiser` output is provided and participants used specific, authentic language to describe the value, that language is more credible in messaging than language the team invents. The skill actively looks for participant language and surfaces it as messaging input.

**Single-segment positioning**
If only one audience segment is defined and the launch audience is heterogeneous, the positioning may not resonate with all segments. The skill flags this if the segment list appears to flatten meaningful differences.

---

## What this skill does not do

- It does not write the final copy. It produces the strategic framework copy is written from.
- It does not replace the marketing team. The messaging framework is an input to marketing execution, not a substitute for it.
- It does not produce customer communications. That is `comms-plan-drafter`.
- It does not write the leadership briefing. That is `stakeholder-briefer`.
- It does not validate the positioning with customers. The positioning is built from validated research — but positioning itself is typically tested through qualitative research or small-scale message testing before broad rollout.

---

## Quality checklist

Before sharing the positioning framework with the marketing team, confirm:

- [ ] The positioning statement uses the specific launch audience from `launch-audience-definer` — not a generic description
- [ ] The competitive frame is a current behaviour — not a named competitor
- [ ] Every message pillar is expressed as a customer outcome — no feature-led language
- [ ] Every pillar has a stated objection it addresses — no pillar exists without a purpose
- [ ] The before/after narrative is honest about what hasn't changed — no overpromising
- [ ] Tone guidance includes explicit don'ts — not just dos
- [ ] Plain language principles have been applied — no jargon, no ALL CAPS, no italics for emphasis
- [ ] If participant language was available from validation, it has been incorporated

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `comms-plan-drafter` — the message pillars per segment and the before/after narrative are the primary inputs to the communications plan
- `stakeholder-briefer` — the positioning statement and before/after narrative frame the leadership briefing
- `launch-plan-definer` — the segment structure informs how rollout communications are sequenced
