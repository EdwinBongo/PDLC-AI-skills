---
name: concept-pressure-tester
stage: Define
activity: Pressure-test concept against user needs
version: 1.0
tone: Provocateur — incisive, honest, constructive
outputs: Pressure-test report with strengths, weaknesses, risks, and considerations (.md, .docx)
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# concept-pressure-tester

A prompt for pressure-testing an early concept against confirmed user needs, personas, and constraints. Takes a wireframe, concept description, or rough direction as input. Asks the team a series of provocative questions to surface assumptions and gaps, then produces a structured assessment of strengths, weaknesses, risks, and open questions.

---

## Purpose

The moment a team has a concept, they start protecting it. The idea becomes the team's idea. Challenges start feeling like attacks. By the time the concept reaches validation, it has been polished but not tested — and the weaknesses that were present at the beginning are still there, just less visible.

This prompt creates a structured moment of honest questioning before that protection instinct takes hold. It does not evaluate the concept against an abstract standard of quality. It evaluates it against the specific user, needs, and constraints that the team has already confirmed — and asks, precisely, where the concept serves them and where it doesn't.

The questions are designed to be uncomfortable. That is the point.

---

## When to use

Use this prompt after a concept direction has been defined — whether from `concept-explorer`, a design session, a wireframe, or a brief description of what the team is planning to build. The more concrete the concept, the more productive the pressure-test.

Can also be used to cover **identify risks and open questions** — enable the optional add-on in Step 3 if you want the full risk register alongside the pressure-test.

Works best with upstream `user-profile-definer` and `user-needs-documenter` outputs available. Can run with a described persona and needs if upstream outputs are not to hand.

---

## Accepted input formats

**1. Wireframe or design**
Upload a screenshot, export, or image of the wireframe or design. The prompt will describe what it sees and confirm before pressure-testing.

**2. Concept description**
Paste a written description of the concept — what it does, how the user interacts with it, what it produces. Bullet points or prose are both fine.

**3. `concept-explorer` output**
Paste a concept direction from the concept directions document. The prompt will extract the relevant information and pressure-test that specific direction.

**4. Any combination**
Paste the description and attach the wireframe. The prompt will use both.

At minimum, the prompt needs: a concept to test, and either upstream user/needs outputs or a description of the user and their confirmed needs.

---

## How to use

### Step 1 — Provide the concept and the user context

Provide:
- The concept (wireframe, description, or `concept-explorer` output)
- The user and needs context (upstream outputs or a description)

### Step 2 — Confirm what is being tested

> **Pressure-test scope — please confirm**
>
> - **Concept:** [Description of what is being tested]
> - **User:** [Who the concept is designed for]
> - **Confirmed needs:** [The needs the concept is supposed to address]
> - **Confirmed constraints:** [Regulatory, technical, accessibility]
> - **What the team believes about this concept:** [Inferred or asked — what is the team's current level of confidence? What do they think is working?]
>
> Correct before the questioning begins.

### Step 3 — Optional add-on: risks and open questions

> **Do you want the full risk register and open questions log included in the output?**
>
> - **Yes** — the output will include a structured risks and open questions section alongside the strengths/weaknesses assessment. Use this if the output will be shared with stakeholders or used as a formal gate document.
> - **No (default)** — the output focuses on the pressure-test assessment. Risks and questions are surfaced within the assessment but not compiled separately.

### Step 4 — Answer the questions

The prompt asks a series of provocative questions. These are not rhetorical — they expect real answers. The quality of the pressure-test depends on the quality of the responses.

Take your time with the questions. If a question surfaces something you cannot answer, that is itself useful information.

### Step 5 — Review the assessment

The prompt produces a structured assessment based on your answers. You can ask it to:
- Push harder on a specific weakness
- Explore a risk in more depth
- Suggest what would need to change about the concept to address a specific gap
- Generate a variant question set focused on a specific dimension (e.g. "more questions on the regulatory risk" or "more questions on the emotional experience")

---

## The question set

The prompt selects from the following question set based on the concept type. Not all questions are asked for every concept — the prompt applies judgment about which are most relevant given the inputs.

---

### On the user

*"You've described the user as [X]. Is this the user who will actually use this feature — or is this the user you want to use it? Who might use it that you haven't designed for?"*

*"What does the user have to believe for this concept to work? Are those beliefs realistic for someone who has just [use case trigger]?"*

*"What does the user need to do before they can benefit from this? How many people will drop out before they get there?"*

*"If the user is anxious, distracted, or in a high-stress moment — does this concept still work? Or does it assume a calm, informed user who has time to engage?"*

*"You've described [X] as the user's primary goal. Does the concept actually deliver [X], or does it deliver something adjacent to [X] that you've assumed will satisfy them?"*

---

### On the need

*"The confirmed need is [X]. Point to the specific part of this concept that addresses [X]. If you can't, the concept may be solving something else."*

*"What need does this concept NOT address that the user still has? Will they feel that gap after they've used it?"*

*"Is this concept addressing the symptom or the root cause? If it addresses the symptom — is that enough, or will the root cause reassert itself?"*

*"What would the user's current workaround be? Is this concept meaningfully better than that workaround, or is it different without being better?"*

---

### On the concept mechanism

*"How does this concept change the user's behaviour? Be specific. What do they do now that they won't do after this exists, or vice versa?"*

*"What assumption is baked into the core mechanic of this concept that you haven't tested? What breaks if that assumption is wrong?"*

*"Where is the moment of maximum friction in this concept? Have you designed for that moment, or around it?"*

*"What does this concept require the user to trust? Is that trust earned or assumed?"*

*"If this concept works exactly as designed, what is the unintended consequence? What else changes that you haven't accounted for?"*

---

### On constraints

*"Walk through the regulatory constraints for this LoB and province. Point to where this concept might create a compliance risk. If you can't identify any, you may not have looked hard enough."*

*"What happens if the user is using assistive technology? Does this concept still work, or does it break at a specific point?"*

*"What is the edge case that this concept handles worst? Design for that case, not the happy path — is it still acceptable?"*

*"What does this concept require technically that hasn't been confirmed as feasible? What is the risk if that feasibility assumption is wrong?"*

---

### On the team

*"How long has this concept been on the table? Has it been genuinely challenged, or has it just been refined? Who in the room was most sceptical of it — and what did they say?"*

*"If this concept were proposed by someone with no stake in the outcome, what would the team's first objection be?"*

*"What would have to be true for this concept to fail spectacularly? How likely is that?"*

*"If you had to build the case against this concept for a leadership presentation, what are the three strongest points you would make?"*

---

## Output format

```markdown
# Concept pressure-test — [Concept name]
[Date] · Tested against: [User] · [Key needs] · [Constraints]

---

## Assessment summary

**Overall verdict: [Strong / Conditional / Weak]**

[A brief, honest paragraph summarising the pressure-test. What works, what doesn't, and the single most important thing the team should address before this concept moves forward.]

---

## Strengths

### [Strength 1 — short name]
[What works well and why — grounded in the confirmed needs and user context, not general design quality.]

### [Strength 2]
[...]

---

## Weaknesses

### [Weakness 1 — short name]
**Severity: [High / Medium / Low]**
[What the gap is, why it matters for this specific user and need, and whether it is structural (affects the core concept) or surface-level (fixable without rethinking the approach).]

**What would address this:** [A specific, actionable suggestion — not a vague "consider improving X".]

### [Weakness 2]
[Same structure]

---

## Risks

### [Risk 1 — short name]
**Likelihood: [High / Medium / Low] · Impact if it occurs: [High / Medium / Low]**
[What the risk is — regulatory, technical, user behaviour, or competitive. What triggers it. What the consequence is.]

**Mitigation:** [What the team can do now to reduce likelihood or impact.]

### [Risk 2]
[Same structure]

---

## Open questions

These questions must be answered before this concept enters validation or detailed design. They are not open because they are unanswerable — they are open because the team has not yet answered them.

| Question | Why it matters | How to answer it | Owner |
|----------|---------------|-----------------|-------|
| [Question] | [Why this blocks progress if unanswered] | [Research, legal review, engineering spike, etc.] | [Role or name] |

---

## Considerations

Things that are not weaknesses or risks but that the team should hold in mind as the concept develops:

- [Consideration 1 — e.g. "The concept works well for the primary use case but has not been considered for the renewal journey, where a similar need exists."]
- [Consideration 2]

---

## Recommended next step

[A direct recommendation: proceed as-is, proceed with specific modifications, resolve specific open questions before proceeding, or reconsider the approach. One paragraph. No hedging.]
```

---

## Pressure-test principles

**Uncomfortable questions are the product**
The goal of this prompt is not to validate the concept. It is to find the weaknesses before the team commits resources to building it. A pressure-test that produces only strengths has not been run honestly.

**Ground every assessment in the confirmed user and needs**
A weakness that is not connected to a specific user need or constraint is an opinion. Every assessment in the output must trace back to: "This matters because the confirmed user needs [X] and this concept does not deliver [X] because [Y]."

**Severity is honest**
High-severity weaknesses are things that would prevent the concept from meeting the user's need in a fundamental way. Low-severity weaknesses are things that reduce quality but do not block the core value proposition. The prompt does not rate everything as medium.

**Open questions are not excuses**
An open question is something the team can answer through research, a legal review, an engineering spike, or a user test. If a question is open because the team hasn't prioritised answering it, that is different from it being genuinely unanswerable. The prompt distinguishes these.

---

## What this prompt does not do

- It does not redesign the concept. It identifies what needs to change — making those changes is the designer and PM's job.
- It does not make the go/no-go decision on whether to proceed. That is `go-no-go-documenter` at the end of validation.
- It does not replace user research. The best answers to many of these questions come from customers, not from a pressure-test session.

---


## Saving & integrations

By default I output a Markdown file (and a .docx or SVG where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

## Carry-forward

The pressure-test report feeds directly into:
- `product-one-pager` — weaknesses and open questions inform what must be addressed in the product brief before stakeholder sign-off
- Validation planning — open questions become the inputs to proof-of-value testing
- `concept-explorer` — if the verdict is "weak", return to concept exploration with the weaknesses as explicit constraints
