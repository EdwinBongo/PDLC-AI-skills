---
name: comms-plan-drafter
stage: Launch
activity: Draft external comms plan
version: 1.0
tone: Strategist — clear, execution-ready, audience-aware
outputs: Communications matrix + content briefs with draft copy + approval plan + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# comms-plan-drafter

A skill for producing a structured external communications plan from the channel recommendation and positioning framework. Produces a communications matrix, a content brief with suggested draft copy for each planned communication, and an approval and sign-off plan. Applies plain language and dyslexia-friendly writing principles throughout.

---

## Purpose

A positioning framework without an execution plan is a strategy document that sits in a wiki. A channel recommendation without content briefs produces a marketing team that interprets the strategy differently and writes copy that diverges from the agreed messages. The gap between "here is what we want to say" and "here is what actually goes out" is where launch plans fall apart.

This skill closes that gap. It takes the agreed channel mix, the agreed message pillars, and the agreed audience segments — and produces the plan the marketing team executes from: what goes on which channel, to whom, when, in what format, and what the first draft of the copy looks like. The copy is a starting point, not a final product. But it ensures the brief is never misinterpreted and the first draft is already directionally correct.

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what you're launching, in a line
3. **Target audiences** — who the comms need to reach (customers, internal teams, partners)

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, audiences, and terminology — and save it as a personalized copy (e.g. `comms-plan-drafter--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## When to use

Use this skill during launch planning, after `launch-channel-identifier` has produced a channel recommendation and sequencing plan, and `positioning-crafter` has produced the messaging framework. Both are required inputs — the comms plan is the intersection of channel and message.

---

## Accepted input formats

**1. Upstream skill outputs (required)**
Paste the AI-ready `.md` from:
- `launch-channel-identifier` — channel mix, sequencing plan, regulatory notes (required — the comms plan is built from the confirmed channels)
- `positioning-crafter` — message pillars per segment, before/after narrative, tone guidance (required — all copy draws from this)
- `launch-audience-definer` — audience segments, exclusions, localization needs (shapes which communications need translated versions)

**2. Supplementary context (optional)**
- Brand tone guidelines — if not already provided in `positioning-crafter`
- Format constraints — specific character limits, image ratios, or template specifications for any channel
- Sign-off process — who approves what and how long approvals typically take in this organisation

---

## Writing principles reference

All copy in this skill is produced against the following principles. This section appears once here. Every content brief references it rather than repeating it.

**Plain language:**
- Short sentences — 15–20 words maximum in customer-facing copy
- Active voice — "you can start your order" not "orders can be initiated"
- No internal jargon — acronyms and operational terms are not customer language
- Consistent terminology — the same word for the same thing throughout
- One idea per sentence

**Dyslexia-friendly writing:**
- Short paragraphs — maximum 3–4 sentences
- Bullet points for lists rather than run-on sentences
- Bold for emphasis — not italics or ALL CAPS
- Plain, evenly spaced sentence structures — avoid complex subordinate clauses

**Accessibility:**
- No figures of speech or idioms — "hit the ground running," "seamless experience" create comprehension barriers
- No urgency tactics — countdown language, scarcity claims create anxiety for users with anxiety-related access needs
- CTAs must be descriptive — "Start your order" not "Click here"

**Email and SMS consent:**
- Every email must include a clearly visible unsubscribe link
- Every email must identify the sender with a valid mailing address
- Subject lines must not be misleading or deceptive
- Confirm the consent basis with legal before any email or SMS communication is sent

**Localization / translated-language requirements (where a market requires another language):**
- All customer-facing communications reaching a market that requires another language must be available in that language
- The translated version must be at least as prominent as the primary-language version — equal size, equal position
- Translated copy is drafted alongside the primary version — it is not a translation made after the fact
- Native-speaker review is required before any translated copy is published

---

## How to use

### Step 1 — Provide inputs
Paste upstream outputs. The skill reads everything before responding.

### Step 2 — Confirm localization scope

Based on the launch audience definition and channel recommendation:

> **Which communications will reach a market that requires another language?**
>
> From the launch audience definition, those customers are: [Included in launch / Excluded — translated version not yet ready / Included from Tier [n] expansion]
>
> Communications reaching those customers require translated versions. The skill will produce draft copy in both languages for these communications.
>
> If that market is excluded from the initial launch, translated versions are still flagged as a requirement for the expansion tier and drafted for review — so they are ready when those customers are included.

### Step 3 — Confirm communications scope

The skill maps the confirmed channels and sequencing to a proposed set of communications:

> **Proposed communications — please confirm, adjust, or add**
>
> | # | Channel | Communication name | Segment | Timing | Translation required? |
> |---|---------|-------------------|---------|--------|-----------------|
> | C01 | In-app notification | "New: start your order in the app" | All in-scope app users | Launch day | No |
> | C02 | Email | "You can now manage your account online" | Primary segment | Launch day | Yes — Tier 2 market |
> | C03 | Website | Homepage banner update | All visitors | Launch day | Yes |
> | C04 | Organic social | Launch post | Public | Launch day | Yes |
> | C05 | Partner briefing email | "What to tell your customers about the new flow" | Partner network | 5 days pre-launch | No |
> | … | | | | | |
>
> Confirm this list. Add any communications the skill missed. Remove any that are out of scope.

### Step 4 — Confirm format constraints

> **Are there specific format constraints for any channel?**
>
> | Channel | Known constraints |
> |---------|------------------|
> | Push notification | [e.g. "iOS: 65 characters title, 240 characters body. Android: 65 characters title, 240 characters body."] |
> | Email subject line | [e.g. "Maximum 50 characters — longer subject lines are truncated on mobile"] |
> | In-app banner | [e.g. "Maximum 2 lines of body text. Single CTA. Image optional."] |
> | Social post | [e.g. "No character limit on LinkedIn. Instagram: 2,200 characters visible. Twitter/X: 280 characters."] |
>
> Provide any constraints not listed. The skill will apply them per content brief.

### Step 5 — Review the comms plan

The skill produces the complete plan for review. You can:
- Adjust a message direction for a specific communication
- Request a copy revision for any draft
- Add a communication the skill missed
- Adjust timing in the approval plan

### Step 6 — Request outputs

- *"Give me the communications matrix"* — the master grid
- *"Give me the content briefs"* — all briefs with draft copy
- *"Give me the approval plan"* — sign-off owners and deadlines
- *"Give me the AI-ready .md"* — structured output for carry-forward
- *"Give me everything"*

---

## Output format

---

### Communications matrix

```markdown
# Communications matrix — [Product name]
[Date] · Launch date: [Date] · Channels: [n] · Communications: [n] · Translation required: [Yes / No]

| # | Channel | Communication | Segment | Message pillar | Timing | Translation? | Approval owner | Status |
|---|---------|--------------|---------|---------------|--------|---------|----------------|--------|
| C01 | [Channel] | [Name] | [Segment] | [Pillar from positioning-crafter] | [Date / relative timing] | Yes / No | [Name] | Draft / In review / Approved / Live |
```

---

### Content briefs

One brief per communication. Each brief contains: message direction, format constraints, draft copy (and translated copy where applicable), CTA, what to include, what to avoid, and the approval requirement.

---

```markdown
## C[nn] — [Communication name]

**Channel:** [Channel name]
**Segment:** [Which audience segment this reaches]
**Timing:** [Date or relative to launch — e.g. "Launch day" / "5 days pre-launch"]
**Message pillar:** [Which pillar from positioning-crafter this draws from]
**Translated version required:** [Yes / No]
**Approval required from:** [Name / role]
**Approval deadline:** [Date]

---

### Format constraints

[Specific constraints for this channel — character limits, image requirements, link behaviour, template specifications]

---

### What this communication must do

- [Outcome 1 — e.g. "Tell the customer that they can now complete this task digitally without calling"]
- [Outcome 2 — e.g. "Give them one clear next action — open the app or click through to the product page"]
- [Outcome 3 — e.g. "Feel warm and reassuring — not promotional"]

### What this communication must not do

- [Anti-pattern 1 — e.g. "Overpromise — do not imply the entire process is now instant or fully automated"]
- [Anti-pattern 2 — e.g. "Use urgency language — 'Act now', 'Limited time'"]
- [Anti-pattern 3 — e.g. "Use internal jargon or acronyms the customer would not recognise"]

---

### Draft copy — primary language

**[Format-specific structure]**

*For email:*

> **Subject:** [Subject line — max [n] characters]
> **Preview text:** [Preview line — max [n] characters]
>
> ---
>
> Hi [First name],
>
> [Opening — 1–2 sentences. Warm, direct, no preamble.]
>
> [Body — 2–3 short paragraphs or a short bulleted list. Plain language. One idea per sentence. Maximum 3–4 sentences per paragraph.]
>
> [CTA — one primary action. Descriptive button label — "Start your order" not "Click here".]
>
> [Closing — 1 sentence. Reassuring, not promotional.]
>
> [Sender name and sign-off]
>
> ---
>
> [Legal footer — sender name, registered address, unsubscribe link — required for email/SMS consent compliance]

*For push notification:*

> **Title:** [Maximum [n] characters]
> **Body:** [Maximum [n] characters]
> **CTA / deep link:** [Where tapping the notification takes the user]

*For in-app banner:*

> **Headline:** [Maximum [n] characters]
> **Body:** [Maximum [n] characters — 1–2 lines]
> **CTA button:** [Label — maximum [n] characters]
> **Dismiss:** [Yes — user can dismiss / No — persistent until actioned]

*For social post:*

> [Post copy — platform-appropriate length and tone. Include suggested hashtags if relevant. Note if image or video is recommended alongside copy.]
>
> **Suggested image direction:** [Brief description of visual — e.g. "Person on mobile in a calm, everyday setting. Warm, natural light. On-brand palette."]

*For partner briefing email:*

> **Subject:** [Subject line]
>
> Dear [Partner name / partner team],
>
> [Context — 1 paragraph. What is launching, when, and who it affects.]
>
> [What your customers may ask you — 2–3 anticipated questions with short answers]
>
> [What we need from you — if anything]
>
> [Where to get more information]
>
> [Sign-off — team name and contact]

---

### Draft copy — translated version

*(Only included where a translated version is required)*

> **Translation note:** The following draft has been produced to convey the same meaning and tone as the primary version. It must be reviewed by a native speaker before publication. Do not publish translated copy that has not been reviewed — machine-translated or unreviewed content in customer communications creates a negative brand impression and may not satisfy local language requirements.

*[Translated draft — same format as the primary version. Translated for meaning and natural expression, not word-for-word.]*

> **Subject:** [Subject line, translated]
> **Preview text:** [Preview line, translated]
>
> [Greeting, translated]
>
> [Translated body copy — natural, idiomatic. Not a literal translation. Adapt sentence structure where necessary for natural expression.]
>
> [CTA, translated — confirm preferred terminology with the native-speaker reviewer]
>
> [Closing, translated]
>
> [Legal footer, translated — required; must match the primary footer in all substantive content]

---

### Regulatory and compliance notes

[Any consent, advertising, or disclosure requirements specific to this communication]

- [e.g. "Email/SMS consent: This email requires a functioning unsubscribe link. Confirm with legal that the launch audience email list has confirmed or implied consent before sending."]
- [e.g. "Localization: translated version required before this communication can be sent to that market. See translated draft above."]
- [e.g. "None — organic social post, email/SMS consent rules do not apply."]

---

### Accessibility checklist

Before this communication goes to approval, confirm:

- [ ] Subject line / headline is not misleading
- [ ] Body copy uses short sentences (15–20 words maximum)
- [ ] No internal jargon or unexplained acronyms
- [ ] CTA is descriptive — not "Click here" or "Read more"
- [ ] No italics used for emphasis — bold only
- [ ] No ALL CAPS used for emphasis
- [ ] No urgency language
- [ ] Translated version reviewed by a native speaker (if applicable)
- [ ] Consent footer included (if email or SMS)

---

[Repeat for each communication]
```

---

### Approval and sign-off plan

```markdown
# Approval and sign-off plan — [Product name]
[Date] · Launch date: [Date]

| # | Communication | Approval owner | Legal / compliance review? | Draft deadline | Approval deadline | Notes |
|---|--------------|---------------|--------------------------|---------------|------------------|-------|
| C01 | [Name] | [Name / role] | No | [Date] | [Date] | |
| C02 | [Name] | [Name / role] | Yes — email/SMS consent basis | [Date] | [Date] | Legal must confirm consent basis before approval |
| C03 | [Name] | [Name / role] | Yes — translated copy review | [Date] | [Date] | Native-speaker review required |

**Approval process notes:**
[Any organisation-specific approval routing — e.g. "All customer-facing communications must be approved by the Brand team before the Product team sign-off. Allow 3 business days for Brand review."]

**Critical path:**
- Partner briefing must be approved and sent [5–7 days] before customer-facing communications — partner sign-off is the earliest deadline in the plan
- Legal consent confirmation required before email and SMS approvals can be completed
- Translated copy review required before any communications to that market are approved
- All communications must be approved [2 business days] before activation to allow for scheduling and technical setup
```

---

## Bias guards

**Copy that pitches, not communicates**
Customer communications about a new product feature should inform — not sell. The drafts in this skill use a warm, informative tone rather than promotional language. The skill will flag any draft where the language tips into sales-speak (superlatives, urgency, benefit claims without substantiation) and ask for a revision.

**Primary-language-only by default**
A common oversight is producing copy in the primary language and treating translated versions as an afterthought. This skill produces translated drafts alongside primary drafts where applicable — they are part of the plan, not an add-on. If a translation is required and not produced, the communication is incomplete.

**Consent as an afterthought**
Email/SMS consent is noted per communication in the compliance section — not buried in a general legal note at the top of the document. If an email or SMS communication does not have a consent note, the skill flags this before the plan is finalised.

**All channels at once**
The sequencing plan from `launch-channel-identifier` defines the order channels activate. The communications matrix respects that sequence — partner briefing is always earlier than customer-facing communications. The skill will flag if any communication is dated before the partner briefing where a partner channel is included.

**Inaccessible draft copy**
Every draft is checked against the writing principles before it is included. If a draft sentence is longer than 20 words, uses jargon, uses italics or ALL CAPS for emphasis, or contains a non-descriptive CTA, the skill corrects it before producing the output rather than flagging it for the user to fix.

---

## What this skill does not do

- It does not publish or schedule communications. It produces the plan and copy for the marketing team to execute.
- It does not conduct a legal review. It flags consent requirements and recommends legal confirmation — the legal team makes the compliance determination.
- It does not replace a native-speaker review. The translated drafts are a starting point — publication without native-speaker review is explicitly flagged as a risk.
- It does not produce internal communications (team briefings, leadership briefings). Internal communications are produced by `stakeholder-briefer`.
- It does not manage creative production for paid digital. It produces the copy direction and message brief — creative production is a marketing team responsibility.

---

## Quality checklist

Before sharing the comms plan with the marketing team, confirm:

- [ ] Every confirmed channel has at least one communication in the matrix
- [ ] Every communication maps to a specific message pillar from `positioning-crafter`
- [ ] Translated drafts are included for all communications reaching a market that requires another language
- [ ] Translated copy is marked for native-speaker review — not approved for publication as-is
- [ ] Consent compliance note appears in every email and SMS brief
- [ ] Partner briefing is dated earlier than all customer-facing communications
- [ ] Every approval has a named owner and a deadline that fits the sequencing plan
- [ ] All draft copy has been checked against the writing principles in this document
- [ ] CTAs are descriptive — not "Click here" or "Learn more"

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `launch-plan-definer` — the communications matrix timing feeds into the rollout plan
- `stakeholder-briefer` — the key messages and before/after narrative from `positioning-crafter` (carried through this skill) inform the leadership briefing
