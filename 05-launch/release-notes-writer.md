---
name: release-notes-writer
stage: Launch
activity: Write release notes and announcement copy
version: 1.0
tone: Strategist — clear, audience-aware, value-led
outputs: Announcement draft + changelog entry + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# release-notes-writer

A skill for writing the audience-facing copy that tells people what shipped — announcements, release notes, and changelog entries. Takes the positioning and message pillars, the list of what is being released, and the audience and channel — and produces an announcement draft that leads with user value, plus a versioned changelog entry. Applies plain language and accessibility writing principles throughout.

---

## Purpose

There is a real difference between a list of what changed and a message about what is now possible. A changelog that reads "added bulk export; fixed pagination; updated the settings layout" tells an engineer what moved. It tells a customer nothing about why they should care. Most release copy fails because it is written from the inside out — the team's view of the work — rather than the outside in — the reader's view of the value.

This skill writes from the outside in. It leads with what the reader can now do that they could not do before, then supports that with the detail. It tailors the copy to who is reading and where — an in-product announcement to end users reads differently from a developer changelog, which reads differently from a customer-facing release post. And it produces both registers when both are needed: a narrative announcement for the people who want the story, and a precise versioned changelog for the people who want the record.

It pulls its message from `positioning-crafter` so the announcement says the same thing the rest of the launch says, and it fits into the channel and timing plan from `comms-plan-drafter` rather than inventing a parallel one. It does not replace those skills — it writes the specific artefact they point to.

---

## When to use

Use this skill when something is shipping and the audience needs to be told — a feature launch, a product update, a versioned release, a recurring changelog entry. It works for a one-off marquee announcement and for the steady cadence of a "what's new" feed. Use it once the scope of what is shipping is settled and, ideally, after positioning exists, so the announcement inherits the agreed message rather than improvising one.

Do not use this skill to decide the message strategy or the segment-level messaging — that is `positioning-crafter`. Do not use it to plan which channels carry the announcement and when — that is `comms-plan-drafter`. Do not use it for internal stakeholder or leadership updates — those are a different register and a different skill. This skill writes the external, audience-facing release copy itself.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `positioning-crafter` — message pillars, before/after narrative, and tone guidance (primary input — the announcement leads from these)
- `comms-plan-drafter` — the channel, segment, timing, and format constraints for the release communication
- `launch-audience-definer` — who the release is reaching and any localization needs

**2. A release scope**
A list of what is shipping — features, improvements, fixes — ideally with a one-line note on the user value of each. Tickets, a release branch summary, or a bulleted list all work. The skill will sort them into what leads and what supports.

**3. A description**
Tell the skill what shipped, who it is for, and where the copy will appear. The skill will ask structured questions before drafting.

---

## How to use

### Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what you're launching, in a line
3. **Target audience** — who this is for
4. **Where this will appear** — the channel and format (e.g. in-product "what's new" panel, email announcement, public changelog page, developer release notes)

If you don't know an answer, say "skip" and I'll use neutral placeholders.

### Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, audience, and terminology — and save it as a personalized copy (e.g. `release-notes-writer--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — Provide inputs
Paste upstream outputs, a release scope, or a description. The skill reads everything before responding.

### Step 2 — Confirm audience and register

> **Who is reading, and in what register?**
>
> The same release is written differently for different readers. Confirm the primary audience — the skill can produce more than one version:
>
> | Audience | Register | Leads with |
> |----------|----------|-----------|
> | **End users** | Warm, plain, benefit-first | What you can now do |
> | **Customers / buyers** | Value- and outcome-led | What problem this now solves for you |
> | **Internal teams** | Direct, factual, context-rich | What changed and what it affects |
> | **Developers** | Precise, technical, complete | What the change is, exactly — APIs, breaking changes, migration notes |
>
> Confirm the primary audience and whether you need additional versions (e.g. an end-user announcement *and* a developer changelog for the same release).

### Step 3 — Sort the release scope into lead and support

> **What leads, and what supports?**
>
> Not everything in a release deserves equal weight. The skill proposes a split:
>
> - **Headline** — the one thing this release is really about; what the announcement is named for
> - **Also new** — meaningful additions worth their own mention
> - **Improvements** — refinements to existing behaviour
> - **Fixes** — corrections, listed for completeness
>
> | Item | Proposed placement | User value (why the reader cares) |
> |------|-------------------|-----------------------------------|
> | [Item] | Headline / Also new / Improvement / Fix | [One line — the outcome, not the mechanism] |
>
> Confirm the split. If everything is marked "headline," nothing is — the skill will ask you to choose.

### Step 4 — Confirm voice and known limits

> **Two things that shape honesty and tone:**
>
> - **Voice / tone** — paste brand tone guidelines if you have them, or the skill applies plain-language defaults (see Writing principles). If a `positioning-crafter` tone guidance is in the inputs, the skill uses it.
> - **Known limitations** — what this release does *not* do, or where it falls short, that a reader might reasonably expect. Naming limits up front builds trust and cuts support load. Say "none" if there are genuinely none worth stating.

### Step 5 — Confirm format constraints

> **Any format constraints for the channel?**
>
> E.g. character limits on an in-product panel, a fixed changelog template, a required version-number format, image or heading conventions. Provide them and the skill writes to fit. If none, the skill uses sensible defaults for the format.

### Step 6 — Review and request outputs

The skill drafts the copy for review. You can sharpen the headline, reweight an item, adjust tone, or add a limitation. Then request:

- *"Give me the announcement draft"* — the narrative, audience-facing version
- *"Give me the changelog entry"* — the versioned, structured record
- *"Give me the developer version"* — precise technical release notes (if applicable)
- *"Give me all versions"*
- *"Give me the AI-ready .md"* — structured output for `comms-plan-drafter` and carry-forward

---

## Output format

---

### Announcement draft

The narrative, audience-facing version. Leads with value, supports with detail, and is honest about limits.

```markdown
# [Headline — what the reader can now do, in plain language]
[Date] · [Audience] · [Channel] · [Version, if applicable]

---

**[Lead — 1–2 sentences. The single most important thing this release makes possible, from the reader's point of view. Not "we added X" — "you can now do Y." Warm, direct, no preamble.]**

---

## What's new

[The headline item, expanded — 2–3 short paragraphs or a short list. What it is, and what it changes for the reader. Plain language, one idea per sentence, short paragraphs.]

### Why it matters

[The value, stated plainly. The before/after — what was true before, what is now different. Grounded in the positioning, not invented. 1–2 short paragraphs.]

### How to use it

[The concrete next step. Where to find it, how to turn it on, what to do first. A descriptive action — "Open Settings and turn on bulk export" — not "Click here." Keep it short and literal.]

---

## Also in this release

- **[Item]** — [one line of user value]
- **[Item]** — [one line of user value]

---

## Good to know

[Known limitations, stated honestly and without apology. What this release does not do, where it stops, what is still coming. This section builds trust and prevents support contacts. Omit only if there is genuinely nothing worth saying.]

- [Limitation — e.g. "Bulk export currently covers the last 12 months. Older records are coming in a future update."]
- [Limitation — e.g. "This is available on web today; the mobile version follows next month."]

---

[Optional closing — 1 sentence. Where to give feedback or get help. Not promotional.]
```

---

### Changelog entry

The versioned, structured record. Terse, scannable, complete. For a "what's new" feed or a changelog page, where readers scan rather than read.

```markdown
## [Version] — [Date]

[Optional one-line summary of the release theme, if it has one.]

**Added**
- [New capability — stated as what it does for the user, kept to one line]
- [New capability]

**Improved**
- [Refinement to existing behaviour — what is better now]
- [Refinement]

**Fixed**
- [Correction — what was wrong, now resolved, in plain terms]
- [Correction]

**Changed** *(include only if behaviour the reader relied on has changed)*
- [Change — and, if it affects existing usage, a one-line note on what to do]

**Deprecated / removed** *(include only if applicable)*
- [What is going away, when, and the alternative]
```

---

### Developer release notes

*(Only included where a developer audience is in scope)*

Precise and complete. Developers need the exact change, not the value story.

```markdown
## [Version] — [Date]

### Summary
[One paragraph — what this release contains and who needs to act on it.]

### Breaking changes
*(List first and prominently, or state "None.")*
- [Change] — [what breaks, and the required migration step]

### Added
- [New endpoint / parameter / capability] — [precise description, with the signature or shape where relevant]

### Changed
- [Behaviour or interface change] — [exact before → after]

### Deprecated
- [What is deprecated, the removal timeline, and the replacement]

### Fixed
- [Bug] — [what was happening, now resolved]

### Migration notes
[Concrete steps for anyone upgrading, if action is required. Code or config shown literally. State "No action required" if none.]
```

---

## Writing principles

These apply to all copy from this skill, whether or not brand tone guidelines are provided. They are drawn from established accessibility standards.

**Plain language:**
- Short sentences — 15–20 words maximum in audience-facing copy.
- Active voice — "you can now export your data," not "data export has been enabled."
- Lead with the outcome, not the mechanism — what the reader can do, before how it works.
- Consistent terminology — the same word for the same thing throughout. Do not alternate between "export," "download," and "extract" for one capability.

**Dyslexia-friendly writing (British Dyslexia Association guidelines):**
- Short paragraphs — 3–4 sentences maximum.
- Bullet lists rather than run-on sentences, especially in changelogs.
- Bold for emphasis — never italics or ALL CAPS.
- Plain, evenly spaced sentence structures.

**Accessibility:**
- No figures of speech or idioms — "game-changer," "under the hood," "out of the box" create comprehension barriers and say little.
- No urgency or hype tactics — "Don't miss this," scarcity, exclamation stacking. Let the value carry the message.
- Descriptive links and actions — "Open the export settings," not "Click here."
- Headings used in order and meaningfully, so the copy is navigable by screen reader and by scanning.

**Honesty:**
- State known limitations plainly. Omitting them does not make them go away; it just moves the discovery to a support ticket.
- Do not claim more than the release delivers. Match the announcement to the actual scope.

**Brand tone (if provided):**
[Applied from the inputs — or noted as "Not provided — default plain-language principles above applied."]

---

## Bias guards

**Feature list, not value message**
Copy that lists what changed without saying why the reader should care is a changelog masquerading as an announcement. The skill checks that the announcement leads with reader value and reframes any item written as "we added X" into "you can now do Y."

**Hype in place of substance**
"Revolutionary," "game-changing," "seamless," and a stack of exclamation marks signal that the copy is selling rather than informing — and they read as empty. The skill flags hype language and replaces it with the specific, concrete value.

**Hidden limitations**
Leaving out what the release does not do feels cleaner but erodes trust the moment a reader hits the edge. The skill prompts for known limitations and includes them honestly rather than letting the announcement imply more than ships.

**Wrong register for the audience**
A developer changelog written in marketing voice is useless to a developer; an end-user announcement written in API terms is useless to an end user. The skill holds each version to its audience's register and flags copy that drifts into the wrong one.

**Everything is the headline**
If every item in a release is given equal weight, the reader cannot tell what matters. The skill enforces a single headline and a clear hierarchy beneath it.

---

## What this skill does not do

- It does not decide the message strategy. The positioning and segment messaging are `positioning-crafter`; this skill writes the release copy from them.
- It does not plan the channels or timing. Which channels carry the announcement, and when, is `comms-plan-drafter`.
- It does not write internal or leadership updates. Those are a different register and a different skill.
- It does not publish or schedule the copy. It produces the drafts for the team to place and ship.
- It does not perform a native-speaker review of translated copy. Where localization is needed, it flags the requirement; review before publishing.

---

## Quality checklist

Before the release copy goes out, confirm:

- [ ] The announcement leads with reader value — what they can now do — not a list of changes
- [ ] There is one clear headline and a hierarchy beneath it
- [ ] Every item is written from the reader's point of view, as an outcome
- [ ] Known limitations are stated honestly — not omitted
- [ ] The register matches the audience — end-user, customer, internal, or developer
- [ ] The changelog is scannable, consistent, and complete (Added / Improved / Fixed, plus Changed / Removed where relevant)
- [ ] Developer notes list breaking changes first and include migration steps where action is required
- [ ] Plain-language and accessibility principles applied — no hype, no idioms, no ALL CAPS, descriptive actions
- [ ] The claims match the actual release scope — nothing overstated

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `comms-plan-drafter` — the announcement and changelog become the content for the in-app, email, and web communications in the comms matrix
- `sales-enablement-builder` — the headline and value framing inform the sales narrative and FAQ
- The product's changelog or "what's new" feed — the changelog entry is the durable record of the release
