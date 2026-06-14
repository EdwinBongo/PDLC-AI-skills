---
name: launch-channel-identifier
stage: Launch
activity: Identify launch channels
version: 1.0
tone: Analyst — strategic, constraint-aware, action-oriented
outputs: Channel recommendation + sequencing plan + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# launch-channel-identifier

A skill for identifying and recommending the right channel mix for a product launch. Works from a standard set of marketing and communication channels, asks which are operationally available and budgeted, assesses each against the launch audience and message type, and produces a channel recommendation with rationale, sequencing plan, and consent/regulatory flags per channel.

---

## Purpose

Channel decisions made informally produce launches that reach the wrong people at the wrong time through the wrong medium. The in-app banner goes to everyone including excluded segments. The email goes out before the product is live in their market. The partner channel is forgotten until two weeks after launch when partners start fielding confused customer questions.

This skill makes channel decisions explicit before launch planning begins — assessing each available channel against the launch audience, the message type, and the regulatory constraints that apply. The output is a channel recommendation the marketing team can execute from and a sequencing plan that ensures channels are activated in the right order.

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what you're launching, in a line
3. **Target market / audience** — who the launch is aimed at
4. **Where the audience is reachable** — channels you already use to reach them (in-app, email, SMS/push, social, partner/reseller network, sales team, your website, ads), and any you can't use

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, market, and terminology — and save it as a personalized copy (e.g. `launch-channel-identifier--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## When to use

Use this skill during launch planning, after `launch-audience-definer` and `positioning-crafter` have confirmed who the audience is and what the messages are. Channel selection depends on both — the right channel for a first-time user in one segment is not necessarily the right channel for a returning customer in another.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `launch-audience-definer` — who the launch audience is, exclusions, and expansion path (shapes which channels can reach the initial audience)
- `positioning-crafter` — key messages per segment (shapes which channel types suit the message)
- `user-profile-definer` — user context and digital behaviour (shapes channel preferences and reach assumptions)

**2. Description of the product, audience, and context**
Describe what is being launched, who it is for, and any known constraints on channels. The skill will ask structured clarifying questions before producing the recommendation.

---

## How to use

### Step 1 — Provide inputs
Paste upstream outputs or describe the product and audience. The skill reads everything before responding.

### Step 2 — Confirm partner / intermediary channel relevance

> **Does the launch audience include customers who reach you through a partner, reseller, agency, or other intermediary?**
>
> In many industries a significant share of customers are acquired or served through intermediaries. When the launch audience includes intermediary-originated customers, direct communications (email, SMS, in-app) may reach the customer — but the intermediary relationship means customers may also turn to their intermediary first with questions, concerns, or complaints about a new product.
>
> | Answer | Implication |
> |--------|-------------|
> | **Yes — intermediary-originated customers are in the launch audience** | The intermediary channel must be included in the channel plan. Partners need to be briefed before or at the same time as customers — they cannot be left to field customer questions without context. A separate partner communications plan is required (not produced by this skill — flagged as an open item). |
> | **No — direct-only customers** | Intermediary channel is excluded. Direct channels only. |
> | **Mixed — both direct and intermediary-originated** | Channel plan must cover both. The intermediary channel is included with a note that intermediary-originated customers receive communications through a different path than direct customers. |

### Step 3 — Confirm budget availability

> **Which of the following channel types have confirmed budget for this launch?**
>
> | Channel type | Budget status |
> |-------------|--------------|
> | Owned digital channels (in-app, email, SMS, website) | Confirmed / Needs approval / Not available |
> | Paid digital (search, display, social paid) | Confirmed / Needs approval / Not available |
> | Organic social | Confirmed / Needs approval / Not available |
> | Partner / intermediary communications | Confirmed / Needs approval / Not available |
> | Document / billing insertion | Confirmed / Needs approval / Not available |
>
> The skill will include channels with confirmed budget in the primary recommendation. Channels requiring budget approval will appear in the recommendation with an open item flag — the team confirms budget before activation. Channels marked not available are excluded.

### Step 4 — Confirm channel availability

The skill presents a standard channel set and asks the team to confirm which are operationally available for this launch:

> **Which of the following channels are operationally available for this launch?**
>
> Confirm each as: Available / Not available / Requires additional approval
>
> | Channel | Description | Status |
> |---------|-------------|--------|
> | **In-app / in-platform** | Notification, banner, or prompt within the existing app or web portal | |
> | **Email** | Direct email to existing customers | |
> | **SMS / push notification** | For customers with the mobile app installed and notifications enabled | |
> | **Partner / intermediary network** | Communications via partners to intermediary-originated customers | |
> | **Support / call centre** | Outbound or inbound agent communication — proactive outreach or scripted response | |
> | **Organic social** | Your owned social accounts (e.g. Facebook, Instagram, LinkedIn, X) | |
> | **Paid social** | Paid promotion on social platforms — requires marketing budget | |
> | **Paid search / display** | Search and programmatic advertising — requires marketing budget | |
> | **Website** | Homepage banner, product page update, news or blog section | |
> | **Documents / billing comms** | Inserted messaging in existing statements, invoices, or recurring communications | |
> | **In-person / field** | Relevant for complex or high-touch products only | |

### Step 5 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Product:** [What is being launched]
> - **Launch audience:** [From launch-audience-definer — markets, segments, channel origin]
> - **Intermediary-originated customers:** [In scope / Out of scope / Mixed]
> - **Budget confirmed for:** [List of channel types with confirmed budget]
> - **Available channels:** [Confirmed list]
> - **Message type:** [Awareness / Consideration / Activation / All three — inferred from positioning-crafter]
> - **Launch timeline:** [Ask if not provided — affects sequencing]

### Step 6 — Review the recommendation

The skill produces the full channel recommendation and sequencing plan for review. You can:
- Override a channel recommendation with a reason
- Adjust timing in the sequencing plan
- Add a channel the skill excluded
- Ask for additional detail on regulatory requirements for a specific channel

### Step 7 — Request outputs

- *"Give me the channel recommendation"* — full table with rationale
- *"Give me the sequencing plan"* — activation order and timing
- *"Give me the regulatory notes"* — consent and market-specific flags per channel
- *"Give me the AI-ready .md"* — structured output for comms-plan-drafter
- *"Give me everything"*

---

## Output format

---

### Channel recommendation

```markdown
# Channel recommendation — [Product name]
[Date] · Launch audience: [Summary from launch-audience-definer] · Budget confirmed: [Channel types]

---

## Recommended channel mix

| # | Channel | Role in mix | Audience reach | Budget status | Regulatory flag | Priority |
|---|---------|------------|----------------|---------------|----------------|----------|
| 1 | [Channel] | [Awareness / Consideration / Activation / Retention] | [Which segment(s) this reaches and how] | [Confirmed / Needs approval] | [Consent / None / See notes] | Primary / Secondary / Optional |

**Priority definitions:**
- **Primary** — essential to the launch; must be activated at or before launch date
- **Secondary** — significant reach or conversion value; activate within first two weeks
- **Optional** — useful if budget and capacity allow; not critical to launch success

---

## Channel rationale

### [Channel 1 name]

**Role:** [Awareness / Consideration / Activation]

**Why recommended:**
[Specific rationale — why this channel for this audience and this message. E.g. "In-app notification reaches the digital-active segment of the launch audience at the exact moment they open the product — no barrier to engagement, no dependency on the customer checking their email. For a product designed to be discovered in-product, this is the primary activation channel."]

**Reach estimate:**
[Who this channel reaches within the launch audience — e.g. "Customers with the app installed and notifications enabled — estimated [X]% of the launch audience based on current app download and notification opt-in rates. Confirm actual figures with the data team before planning."]

**Message fit:**
[Whether this channel suits the message type and tone — e.g. "Short, action-oriented message works well in this format. Limit to one primary CTA. Do not use for detailed explanation — link through to the product page for context."]

**Constraints:**
[Any limitations on use — e.g. "Can only be activated for customers who have opted into app notifications. Excluded segments must be filtered at the channel level — confirm with engineering that the feature flag and the notification audience list are aligned before launch."]

---

### [Channel 2 name]

[Same structure]

---

## Channels excluded from recommendation

| Channel | Reason excluded |
|---------|----------------|
| [Channel] | [Specific reason — e.g. "Not available for this launch" / "Intermediary-originated customers excluded from launch audience" / "Budget not confirmed" / "Not appropriate for this message type"] |

---

## Regulatory notes per channel

### Email — anti-spam / electronic-messaging consent

> **Most markets regulate commercial electronic messages.** Before activating the email channel, confirm:
>
> - **Consent basis:** Do the customers in the launch audience have a valid consent basis (express or, where applicable, implied) for commercial communications? Confirm with the legal/privacy team which basis applies for this audience.
> - **Unsubscribe mechanism:** Every commercial email must include a clearly visible, functioning unsubscribe mechanism that is processed promptly (timeframe varies by market — confirm the applicable rule).
> - **Sender identification:** The email must clearly identify the sender, with valid contact details including a physical mailing address where required.
> - **Content restrictions:** The email must not contain false or misleading information in the header or subject line.
>
> **Recommended action:** Confirm the consent basis with the legal/privacy team before the email list is segmented. Do not activate the email channel without that confirmation.

---

### SMS / Push notification — consent

> **SMS commercial messages are typically regulated like email.** Push notifications via an app are usually governed by the user's notification consent settings (given at app installation) — but commercial marketing content via push may still trigger electronic-messaging consent rules depending on content type.
>
> - **SMS:** Typically requires express consent for marketing messages. Transactional messages (e.g. an order or case confirmation) may be sent without express marketing consent.
> - **Push notification:** Confirm with the legal/privacy team whether the notification content triggers consent obligations or is covered by the app's existing consent framework.
>
> **Recommended action:** Confirm with the legal/privacy team whether the planned notification content is classified as commercial/marketing or transactional before activation.

---

### Partner / intermediary network — disclosure and briefing

> The intermediary channel is not a direct-to-customer channel. Communications go via the partner, who then communicates with the customer. This creates specific requirements:
>
> - **Partner briefing must precede customer communications.** If customers receive communication about a product before their partner is aware of it, they will contact their partner — who will have no information. This creates a negative partner experience and a negative customer experience simultaneously.
> - **Partner communication content:** Partners need product information, FAQs, and clear guidance on what their customers are being told — not the customer-facing message itself.
> - **Separate partner communications plan required:** This skill does not produce partner communications. Flag as an open item with the partner channel team.
>
> **Recommended action:** Brief the partner network at least [5–7 business days] before any customer-facing communications are activated. Assign a partner communications plan owner before launch planning proceeds.

---

### Paid digital (search, display, social paid) — advertising regulations

> Paid digital advertising is subject to advertising standards and, in some sectors and markets, additional rules. Key considerations:
>
> - **Truth in advertising:** Advertising must not be misleading. Benefit claims must be substantiated with evidence.
> - **Localisation:** If a campaign reaches a market with a required language or local advertising rule, ensure the creative complies before activation.
> - **Sector rules:** Some sectors (e.g. financial services, healthcare) carry additional disclosure or substantiation requirements — confirm whether any apply.
> - **General:** Avoid unsubstantiated superlatives ("fastest," "best," "most") unless they can be backed by evidence.
>
> **Recommended action:** Route paid digital creative through the compliance/legal review process before activation. Confirm localised creative is ready if the campaign reaches a market that requires it.

---

### Documents / billing communications — disclosure

> Inserting launch communications into statements, invoices, or recurring communications may trigger disclosure obligations depending on content type. If the communication describes a new product or a change that affects the customer's existing agreement, it may need to comply with statutory or contractual disclosure requirements.
>
> **Recommended action:** Confirm with legal whether the planned insert constitutes a contractual change or a marketing communication — the regulatory treatment differs significantly.

---

### Organic social — brand and compliance

> Organic social does not typically trigger electronic-messaging consent rules (it is published content, not a message sent to a recipient). However:
>
> - Product claims in social content are subject to the same advertising standards as paid content.
> - Engagement with customers about specific account or case details via social should be directed to appropriate support channels — do not use social for personalised account conversations.

---
```

---

### Sequencing plan

```markdown
## Channel sequencing plan

**Launch date:** [Date from launch-plan-definer / TBC]

| Week | Channels active | Purpose | Notes |
|------|----------------|---------|-------|
| Week -2 (pre-launch) | Partner briefing | Ensure the partner network has product information before customers receive communications | Partner communications plan required — see open items |
| Week -1 (pre-launch) | Internal / support briefing | Ensure support agents and customer-facing teams know the product is launching | Script and FAQ required for support team |
| Launch week | In-app notification, website update, email (primary segment) | Awareness and activation for the primary launch audience | Confirm feature flag and notification audience are aligned before activation |
| Week +1 | Organic social, SMS (if confirmed) | Extend awareness, reinforce key messages | |
| Week +2 | Paid digital (if budget confirmed) | Broaden reach beyond existing customer base | Requires legal/compliance review of creative before activation |
| Week +4 | Document / billing insertion | Reach customers who haven't engaged with digital channels | For next billing cycle — ongoing channel rather than launch-moment channel |

**Sequencing rationale:**
[Plain-language explanation of why this order — e.g. "Partner and support briefing must precede all customer-facing activity. In-app is the primary launch-moment channel because it reaches the digital-active audience at the point of maximum intent. Paid digital follows awareness channels — it supports consideration and conversion, not initial awareness for an existing-customer product."]
```

---

### Open items

```markdown
## Open items — must be resolved before channel activation

| # | Item | Channel | Owner | By when | Blocks |
|---|------|---------|-------|---------|--------|
| 1 | Electronic-messaging consent basis confirmed with legal/privacy | Email, SMS | [Legal / PM] | [Date before email activation] | Email and SMS channels |
| 2 | Partner communications plan assigned and drafted | Partner network | [Partner channel team] | [Date — at least 5 days before customer comms] | All customer-facing channels |
| 3 | Paid digital creative reviewed by compliance | Paid social, paid search | [Legal / Compliance] | [Date before paid activation] | Paid digital channels |
| 4 | Localised creative confirmed (if a market requires it) | Paid digital, email | [UX writer / Marketing] | [Date] | All channels reaching that market |
| 5 | Feature flag audience confirmed aligned with notification audience | In-app, push | [Engineering / PM] | [Date before launch] | In-app channel |
| 6 | Budget approval confirmed | [Channels needing approval] | [Marketing / Finance] | [Date] | Budget-dependent channels |
```

---

## Bias guards

**Default to email**
Email is often chosen by default because it is familiar and easy to measure. The skill assesses fit before defaulting to any channel — for a product designed for in-product discovery, in-app notification is almost always a better launch-moment channel than email.

**Ignoring the partner channel**
Intermediary-originated customers are a significant segment in many industries and are routinely forgotten in digital launch planning. The skill proactively asks about partner channel relevance and flags the sequencing requirement regardless of whether the team raises it.

**Budget-driven channel selection**
The cheapest available channels are not always the right channels. The recommendation is based on audience fit and message type first — budget status is noted as a flag, not the primary selection criterion.

**Overlooking electronic-messaging consent**
Consent compliance is non-negotiable for email and SMS commercial messages in most markets. The skill flags consent requirements per channel regardless of whether the team asks — it is not optional guidance.

**Activating all channels simultaneously**
Launching all channels on the same day before the partner network and support team are briefed produces confused customer contacts that partners and agents cannot answer. The sequencing plan explicitly starts with internal and partner briefing before any customer-facing channel is activated.

---

## What this skill does not do

- It does not produce the communications content. That is `comms-plan-drafter`.
- It does not produce the partner communications plan. It identifies that one is needed and flags it as an open item.
- It does not provide legal advice on electronic-messaging consent or advertising regulations. It flags the requirements — legal confirmation is required before channel activation.
- It does not confirm channel reach or audience size. It provides estimates and recommends the team confirms actual figures with the data team.
- It does not manage media buying or campaign setup. It produces the channel strategy — execution is a marketing team responsibility.

---

## Quality checklist

Before finalising the channel plan, confirm:

- [ ] Electronic-messaging consent basis confirmed with legal/privacy for email and SMS channels
- [ ] Partner communications plan assigned — a named owner before any customer-facing channel is activated
- [ ] Partner briefing scheduled at least 5 business days before customer communications
- [ ] Support / agent team briefed with script and FAQ before launch
- [ ] Feature flag audience and notification audience confirmed as aligned
- [ ] Localised creative confirmed if any channel reaches a market that requires it
- [ ] Budget confirmed for all channels in the primary recommendation
- [ ] Paid digital creative routed through compliance review before activation
- [ ] Open items have named owners and dates

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `comms-plan-drafter` — the channel mix and sequencing plan are the primary inputs to the communications plan
- `launch-plan-definer` — channel sequencing informs rollout tier timing
- Open items log — consent, partner plan, and compliance review items become pre-launch gate items in `handoff-packager`
