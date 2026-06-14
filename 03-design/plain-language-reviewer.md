---
name: plain-language-reviewer
stage: Design
activity: Review UI copy for plain language and accessibility
version: 1.0
tone: Analyst — direct, specific, rewrite-ready
outputs: Marked-up copy with rewrites + plain-language summary report, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# plain-language-reviewer

A prompt for reviewing UI copy — labels, instructions, error messages, button text, notifications, and body copy — against plain language and dyslexia-friendly principles. Returns specific rewrites for every flagged item, not a score or a checklist.

---

## Purpose

Copy decisions happen across the entire team. Designers write labels. PMs write error messages. Engineers write validation text. Almost none of it gets a structured review before it ships. The result is copy that is too long, too complex, too passive, or too jargon-heavy for a significant portion of the people who will read it.

This matters more than most teams acknowledge. Customers across a wide range of literacy levels often interact with a product during stressful moments — a payment failure, an urgent task, a problem they need resolved — where cognitive load is already high. Copy that requires a high reading level, uses passive voice, or relies on domain jargon is not a minor inconvenience. It is a barrier.

This prompt takes a block of UI copy and returns a marked-up version: every problem flagged with a specific reason, every flag accompanied by a specific rewrite. It does not produce a grade or a percentage. It produces copy that is ready to use.

---

## When to use

Use this prompt when:
- Copy is being finalised at the end of the Design phase before handoff
- A story is ready for engineering and the copy has not been reviewed
- Copy has been implemented and is being reviewed before launch
- An existing screen is being updated and the copy needs a fresh review
- A specific piece of copy — an error message, a notification, a label — has been flagged by a stakeholder or customer as confusing

Use it at either the Design or Build boundary. Catching copy problems at Design is cheaper. Catching them at build is still better than shipping them.

---

## Accepted input formats

**1. Pasted copy block**
Paste the copy directly — labels, body text, error messages, button text, tooltips, notifications. Mixed together is fine. The prompt will identify and categorise each element before reviewing.

**2. Uploaded screenshot or design export**
Share a screenshot or design export. The prompt will extract the visible copy, confirm its transcription, and then review it. It will not review copy it cannot read clearly — it will ask you to paste that copy instead.

**3. Uploaded file**
Upload a `.md`, `.txt`, `.docx`, or `.pdf` containing the copy. The prompt will read and extract the content.

**4. Individual string**
Paste a single label, button, error message, or sentence. The prompt will review it in isolation and suggest rewrites in context — if you provide the surrounding context (what screen, what action the user has just taken), the review will be more accurate.

At minimum, the prompt needs the copy text. Context about the screen, the user's situation, and the preceding action improves the quality of the rewrites.

---

## How to use

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, travel, public sector
2. **Product or service** — what it is, in a line
3. **Target users** — who they are and the situation they're in
4. **Brand / voice** — tone you write in (e.g. warm and plain, formal, playful) and any voice guidelines
5. **Terminology norms** — domain jargon to respect or avoid, plus any reading-level or regulatory targets

If you don't know an answer, say "skip" and I'll use neutral placeholders.

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `plain-language-reviewer--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 1 — Provide your input
Paste your copy, share a screenshot, or upload a file. The prompt will read everything before responding.

### Step 2 — Confirm scope and context

The prompt will confirm what it has received and ask for any context that would affect the review:

> **Confirmed scope — please correct if wrong**
>
> - **Copy type:** [e.g. Error messages / Form labels / Onboarding instructions / Notification copy / Mixed]
> - **Screen or context:** [e.g. Checkout step 2 / Account renewal confirmation / Support request / Account settings]
> - **User situation:** [e.g. First-time user / Customer in a high-stress situation / Customer who has just experienced a payment failure]
> - **Brand voice target:** [your brand voice — from intake]
> - **Reading level target:** [your target — e.g. plain-English Grade 6–8 / CEFR B1; default ~age 12 if unset]
>
> Confirm with *"correct"* or provide the missing context.

### Step 3 — Select review scope

Choose which principles you want applied. If unsure, select All.

| Scope | What it checks |
|-------|---------------|
| **All** | All six categories below |
| **Reading level** | Sentence length, word complexity, syllable count |
| **Voice and structure** | Active vs passive voice, sentence construction |
| **Jargon and terminology** | Domain, legal, and technical jargon |
| **Labels and interactive text** | Button text, link text, field labels, placeholder text |
| **Error messages** | Clarity, blame language, recovery guidance |
| **Dyslexia-friendly** | Sentence rhythm, word length distribution, instructions |

### Step 4 — Review marked-up output

The prompt returns the original copy with inline flags and rewrites. Each flag includes:
- The original string
- The problem identified and the principle it violates
- A specific rewrite
- A note explaining why the rewrite is better

You can accept, reject, or iterate on any rewrite.

### Step 5 — Request output format

> **Default output:** Both `.md` and `.docx` are produced. See **Saving & integrations** below for pushing to a work tracker or workspace.

Once you have confirmed the rewrites:
- *"Give me the marked-up .md"* — full review document with flags and rewrites
- *"Give me the clean copy only"* — accepted rewrites only, no annotations
- *"Give me the summary"* — a short summary of the main patterns found, for sharing with the team
- *"Give me all three"*

---

## What gets reviewed

### Reading level

**Sentence length**
Sentences over 20 words are flagged. Sentences over 25 words are flagged as high priority. Long sentences are split or restructured.

> Original: *"In order to complete your application, you will need to provide details about your account, including the full name on the account, the date it was opened, and any authorised users that have been added to it."*
>
> Flag: Sentence is 36 words. Splits into two sentences.
>
> Rewrite: *"To complete your application, you'll need your account details — the name on the account, when it was opened, and any authorised users."*

**Word complexity**
Words of four or more syllables are flagged unless there is no simpler alternative (e.g. a legal term with no plain-language equivalent). The prompt suggests a simpler word where one exists.

> Original: *"Utilising your purchase history to substantiate your request may expedite the resolution process."*
>
> Flag: "Utilising", "substantiate", "expedite" — three high-complexity words in one sentence.
>
> Rewrite: *"Sharing your purchase history can help us resolve your request faster."*

---

### Voice and structure

**Passive voice**
Passive constructions are flagged and rewritten in active voice unless the passive is deliberate and justified (e.g. legal notices where the agent must be omitted).

> Original: *"Your subscription has been cancelled due to non-payment."*
>
> Flag: Passive construction removes agency and buries the reason.
>
> Rewrite: *"We've cancelled your subscription because a payment wasn't received. Here's how to reinstate it."*

**Negative constructions**
"You cannot", "It is not possible to", "We are unable to" constructions are flagged and rewritten to say what the user can do instead.

> Original: *"We are unable to complete your request at this time."*
>
> Flag: Negative construction with no recovery guidance.
>
> Rewrite: *"We can't complete your request right now. [Reason if known]. [What to do next]."*

**Nominalisations**
Turning verbs into nouns makes sentences heavier and harder to parse. These are flagged and rewritten.

> Original: *"The completion of this form is required before submission of your application."*
>
> Flag: "Completion" and "submission" are nominalisations of "complete" and "submit".
>
> Rewrite: *"Complete this form before you submit your application."*

---

### Jargon and terminology

**Domain jargon**
Domain-specific terms are flagged unless the context requires them (e.g. a legal or contractual document). The term list is generated from your intake — the jargon to respect or avoid in your domain. Cross-industry illustrations: healthcare ("contraindication", "prior authorization"), fintech ("APR", "chargeback", "KYC"), e-commerce ("backorder", "SKU", "RMA"). A plain-language equivalent is offered for each.

> Original: *"A restocking fee applies before any refund is remitted."*
>
> Flag: "Restocking fee" is used without explanation. "Remitted" has no plain equivalent in this context — reframe the sentence.
>
> Rewrite: *"A restocking fee is the amount we keep before we send the rest of your refund."*

**Legal and regulatory language**
Legal boilerplate that has migrated into UI copy — "pursuant to", "notwithstanding", "in accordance with", "subject to the terms of" — is flagged. The prompt will offer a plain alternative or recommend the sentence be removed from the UI and placed in supporting documentation.

**Internal terminology**
References to internal systems, team names, process names, or project codenames that may have leaked into customer-facing copy are flagged.

> Original: *"Your ACCT-7 record has been reviewed."*
>
> Flag: "ACCT-7" is an internal system reference not meaningful to customers.
>
> Rewrite: *"We've reviewed your account history."*

---

### Labels and interactive text

**Button text**
Buttons using "Submit", "OK", "Continue", "Click here", or "Proceed" are flagged. Button text should describe the action being taken, not the mechanics of clicking.

> Original: *"Submit"*
>
> Flag: Non-descriptive. Does not tell the user what they are submitting or what happens next.
>
> Rewrite: *"Send my application"* / *"Place my order"* / *"Book my appointment"* / *"Get my quote"* / *"Confirm payment"* — depending on context.

**Link text**
Links using "click here", "learn more", "read more", or "find out more" are flagged. Link text should be meaningful in isolation — screen reader users navigate by links, and non-contextual link text provides no information.

> Original: *"To understand your account options, click here."*
>
> Flag: "Click here" is non-descriptive in isolation.
>
> Rewrite: *"Understand your account options"* as the link text, or *"[Read more about your account options]"*.

**Placeholder text as a label**
Form fields that use placeholder text as the only label are flagged. Placeholder text disappears on input, has insufficient contrast in most browsers, and is not reliably announced by screen readers.

> Original: Field with `placeholder="Enter your date of birth"`; no visible label.
>
> Flag: Placeholder is functioning as a label. It will disappear when the user starts typing.
>
> Rewrite: Add a visible label above the field. The placeholder can remain as hint text for format guidance (e.g. "DD/MM/YYYY") but must not be the primary label.

**Ambiguous labels**
Field labels that are unclear without context are flagged.

> Original: *"Account number"* as the label for a field that appears in a support flow — but which account number? The customer may have several accounts.
>
> Flag: Ambiguous in context. Customer may have multiple accounts (in healthcare, this might be a "Member ID" the customer holds across several plans).
>
> Rewrite: *"Account number (the account this request is about)"* or use a dropdown to select the account first.

---

### Error messages

**Blame language**
Error messages that place blame on the user ("You entered an invalid date", "You have not completed all required fields") are flagged and rewritten to remove blame.

> Original: *"You entered an invalid phone number."*
>
> Flag: Blames the user and does not explain what "invalid" means.
>
> Rewrite: *"Enter a 10-digit phone number, for example 555 0100."*

**Vague error messages**
Messages like "Something went wrong", "An error occurred", "Invalid input", or "Please try again" are flagged. They do not tell the user what happened, why, or what to do.

> Original: *"An error occurred. Please try again."*
>
> Flag: Gives no information about what failed or how to recover.
>
> Rewrite: *"We couldn't save your information. Check your internet connection and try again. If it keeps happening, [contact us / call us on X]."*

**Missing recovery guidance**
Error messages that describe the problem but provide no path forward are flagged.

> Original: *"Payment failed."*
>
> Flag: States the problem. No guidance on what to do next.
>
> Rewrite: *"Payment failed. Check your card details and try again, or use a different payment method."*

---

### Dyslexia-friendly

**Instruction ordering**
Instructions given in a different order than the actions required are flagged and reordered to follow the sequence of steps.

> Original: *"Before clicking Save, make sure you have reviewed your details and confirmed your address is correct."*
>
> Flag: The caution comes before the actions. Reorder to match the sequence.
>
> Rewrite: *"1. Review your details. 2. Confirm your address. 3. Click Save."*

**Sentence rhythm**
Sequences of sentences with identical length and structure create a monotonous pattern that is harder to track for dyslexic readers. These patterns are flagged and varied.

**Double negatives**
"Not uncommon", "not impossible", "no shortage of" constructions are flagged and rewritten in positive form.

> Original: *"It is not unusual for this process to take several days."*
>
> Rewrite: *"This process usually takes a few days."*

**Unnecessary conditionals**
"If you would like to", "should you wish to", "in the event that" constructions are simplified.

> Original: *"In the event that you wish to cancel your subscription, you should contact our team."*
>
> Rewrite: *"To cancel your subscription, contact our team."*

---

## Output format

### Marked-up .md

```markdown
# Plain language review — [Screen / Feature name]
[Date] · WCAG 2.2 · [reading-level target]

---

## Flagged items

### [1] [Copy type: Error message / Button / Label / Body copy]

**Original:**
> [original copy]

**Problem:** [Specific problem and the principle it violates]

**Rewrite:**
> [suggested rewrite]

**Why:** [Brief explanation of why the rewrite is better — one sentence]

---

### [2] [Copy type]

[...]

---

## Summary

**Total items reviewed:** [n]
**Items flagged:** [n]
**High priority (fix before launch):** [n]

**Main patterns found:**
- [Pattern 1, e.g. "Passive voice in error messages — 6 instances"]
- [Pattern 2, e.g. "Button text non-descriptive — 4 instances"]
- [Pattern 3, e.g. "Domain jargon without explanation — 3 instances"]

**Recommendation:** [One sentence on the most impactful change to make if time is limited]
```

### Clean copy only

The accepted rewrites returned without flags, annotations, or explanations. Formatted to paste directly into a design file, Jira story, or Confluence doc.

### Summary

A short briefing-style summary of the patterns found — suitable for sharing with the team at a standup or including in a design crit.

---

## Bias guards and quality checks

**Over-simplification**
Plain language does not mean dumbing down. The prompt will not rewrite accurate, necessary information into something vague or misleading in the pursuit of simplicity. If a concept genuinely requires nuance, the rewrite preserves the nuance in clearer language.

**Loss of legal or regulatory meaning**
If a piece of copy contains legally required language, the prompt will flag it as "constrained — review with legal" rather than rewriting it. Copy that must contain specific terminology to meet regulatory requirements is not rewritten without that flag.

**Tone mismatch**
Rewrites follow your brand voice (from intake). The prompt will not produce copy that sounds cold, robotic, or overly formal — but it will also not produce copy that is inappropriately casual for a high-stakes moment (e.g. a high-stress or high-stakes context).

**Context gaps**
If the prompt cannot determine the context well enough to write an accurate rewrite — for example, a button that says "Continue" but no information about what it continues to — it will flag the item as "context needed" and ask before rewriting.

---

## Data threshold warning

If the input is a single very short string with no context — for example, just the word "Submit" — the prompt will ask for context before reviewing:

> **Context needed**
> Reviewing a single label or button in isolation limits the quality of the rewrite. To give you a more accurate suggestion, the prompt needs: [what action this button triggers, what screen it appears on, what the user has just done]. Please provide this before continuing.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this prompt does not do

- It does not make brand or tone-of-voice decisions. Rewrites follow established guidelines — they do not redefine them.
- It does not replace a copywriter or content designer for complex, high-visibility copy. It is a structured review tool, not a drafting tool.
- It does not check copy against legal or compliance requirements. Flagged legal language should be reviewed by the relevant team before changes are made.
- It does not review copy that it cannot read. Blurry screenshots, very small text, or design files with embedded fonts that obscure copy will be flagged — paste the copy manually in these cases.
- It does not replace user testing. A plain language review improves the copy — it does not confirm that customers understand it. Test with real users where the stakes are high.

---

## Quality checklist

Before confirming rewrites:

- [ ] No sentence in the final copy is longer than 20 words without a structural reason
- [ ] No four-syllable-plus words remain where a simpler alternative exists
- [ ] All buttons describe the action, not the mechanic ("Get my quote" not "Submit")
- [ ] All error messages say what went wrong and what to do about it
- [ ] No placeholder text is functioning as a label
- [ ] No passive constructions remain in error messages or instructions
- [ ] Domain or legal jargon is either removed, explained, or flagged for legal review
- [ ] Any copy in a high-stress or high-stakes context has been reviewed for blame language

---


## Carry-forward

Accepted rewrites from this prompt feed directly into:
- Design files — paste clean copy into Figma components before handoff
- `story-writer` — include finalised copy strings in the story description so engineering implements the right copy first time
- `a11y-ac-writer` — if label or error message rewrites affect the accessible name or announcement behaviour of a component, run `a11y-ac-writer` to update the accessibility criteria accordingly
- Design system — if this component is part of the design system, update the copy guidelines in the component specification
