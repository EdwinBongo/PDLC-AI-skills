---
name: persona-validator
stage: Define
activity: validate personas against research
version: 1.0
tone: Analyst — critical, evidence-first, constructive
outputs: Validation report with confidence ratings and gap recommendations (.md, .docx)
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# persona-validator

A prompt for pressure-testing a user profile or persona against the available research evidence. Rates each element by evidence confidence, flags what is assumption-based, and identifies the gaps most worth closing before Design begins.

---

## Purpose

User profiles drift from reality in one direction: toward what the team believes about the customer, not what the evidence shows. This happens slowly — a profile gets created from a mixture of research and assumption, the assumptions are never challenged, and over time they become treated as fact. Design decisions get made against a user that doesn't exist.

This prompt runs the profile against the evidence and makes the distinction explicit. It does not replace the profile — it tells you how much to trust it and where to invest if trust is low.

---

## When to use

Use this prompt when:
- A user profile has been produced (by `user-profile-definer` or otherwise) and the team wants to know how well it is grounded before designing against it
- An existing profile is being reused for a new opportunity and it's not clear whether it still holds
- The team is about to enter Design and there's disagreement about how well the team understands the customer
- A stakeholder has challenged the user profile and a structured evidence review would resolve it

Can be used independently — does not require `user-profile-definer` to have been run first.

---

## Accepted input formats

**1. `user-profile-definer` output**
Paste the profile document produced by `user-profile-definer`. The prompt will extract each element and validate it against the evidence you provide.

**2. Any existing user profile or persona**
Paste or upload the profile in any format — a Confluence page, a Figma frame description, a Word doc, a slide summary. The prompt will parse it and validate each meaningful element.

**3. Description of a persona**
Describe the persona in plain language. The prompt will structure it before validating.

At minimum, you need: a profile to validate, and some evidence to validate it against. Without both, this prompt cannot produce a meaningful validation.

---

## How to use

### Step 1 — Provide the profile
Paste or upload the user profile you want to validate.

### Step 2 — Provide the evidence
Paste or upload the research evidence to validate against. This can include:
- `qual-synthesiser` or `quant-interpreter` outputs
- `empathy-mapper` or `need-mapper` outputs
- Interview notes, research reports, NPS verbatim data, support ticket themes
- Any customer feedback that is relevant to the profile

The more evidence provided, the more accurate the validation. The prompt will work with what it has and explicitly note where evidence was insufficient to validate a specific element.

### Step 3 — Confirm the profile elements to validate

The prompt parses the profile and lists the elements it will validate:

> **Profile elements identified — please confirm**
>
> | # | Element | What will be validated |
> |---|---------|----------------------|
> | 1 | Who they are | Whether the user description matches evidence of who actually uses/is affected by this product |
> | 2 | Goals | Whether stated goals match what evidence shows customers are trying to accomplish |
> | 3 | Key behaviours | Whether described behaviours match observed or reported customer behaviour |
> | 4 | Frustrations | Whether stated frustrations appear in evidence, and at what frequency |
> | 5 | Emotional context | Whether the emotional description is grounded in evidence or inferred |
> | [+] | [Any additional elements from the profile] | |
>
> Confirm or adjust before the validation runs.

### Step 4 — Review validation findings

The prompt produces a validation report with a confidence rating for each element. You can ask for any element to be elaborated or for the prompt to identify what specific evidence would most improve a low-confidence rating.

---

## Output format

```markdown
# Persona validation report — [Profile name / type]
[Date] · Validated against: [evidence sources listed]

---

## Validation summary

**Overall confidence: [High / Medium / Low]**

[A brief paragraph summarising the overall picture — what is well-grounded, what is assumption-based, and the single most important gap to close before Design.]

---

## Element-by-element validation

### Who they are
**Confidence: [High / Medium / Low]**

**What the evidence shows:**
[What the research evidence actually says about this type of user — directly, not interpreted through the profile.]

**What the profile claims:**
[The relevant section of the profile, quoted or paraphrased.]

**Assessment:**
[Does the evidence support the profile claim? Where does it agree, where does it conflict, and where is the evidence silent?]

**Gap (if any):**
[What specific evidence would move this from Low/Medium to Higher confidence. If confidence is already High, state that.]

---

### Goals
[Same structure]

---

### Key behaviours
[Same structure]

---

### Frustrations
[Same structure]

---

### Emotional context
[Same structure]

---

[Additional elements as identified]

---

## What the evidence shows that the profile misses

[Any significant customer signals in the evidence that are not reflected in the current profile. These may be worth adding — or may indicate the profile is describing a different customer than the evidence represents.]

---

## Recommended actions

| Priority | Action | Rationale |
|----------|--------|-----------|
| High | [e.g. Conduct 3–5 discovery interviews to validate goal assumptions] | [Why this gap matters most for what the team is about to design] |
| Medium | [e.g. Review NPS verbatims from claims customers specifically] | |
| Low | [e.g. Confirm demographic details against policy data] | |

---

## Proceed / hold recommendation

**Recommendation: [Proceed / Proceed with caution / Hold]**

[A direct, one-paragraph recommendation on whether the profile is strong enough to design against. "Proceed" means the evidence-grounded elements are the ones that matter most for this opportunity and the gaps are acceptable. "Proceed with caution" means there are significant assumption-based elements, but they can be tracked and tested during validation. "Hold" means core elements of the profile are unsupported by evidence in ways that would materially affect design decisions — closing the gap is worth the delay.]
```

---

## Validation principles

**Evidence that contradicts the profile is more valuable than evidence that confirms it**
The prompt actively looks for contradictions, not just confirmation. A validation that only finds support for the profile is either working with insufficient evidence or not looking hard enough.

**Silence is not support**
If the evidence does not address a profile element, that element is rated as Low confidence — not as supported. Absence of contradiction is not the same as confirmation.

**Frequency matters**
A customer frustration mentioned once in twenty interviews is different from one mentioned in fifteen. The prompt notes frequency where evidence supports it.

**The profile is not the problem**
This is a constructive process. The output is not a verdict on whether the profile is good or bad — it is a map of where the team can trust it and where they should not. A profile with three high-confidence elements and two clear gaps is more useful than a profile with five untested assumptions.

---

## What this prompt does not do

- It does not conduct primary research. It validates a profile against evidence that already exists.
- It does not rewrite or improve the profile. It validates it. Updating the profile based on the findings is a separate step.
- It does not replace a research debrief or customer advisory process.
- It does not rate the quality of the evidence itself — if the evidence is thin, the ratings will be Low, and the prompt will say so.

---


## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

## Carry-forward

The validation report feeds directly into:
- `user-profile-definer` — findings can be used to update the profile before it is carried forward
- `user-needs-documenter` — the confidence ratings inform how firmly the needs can be stated
- Design kick-off — the proceed/hold recommendation is a direct input to the design brief
