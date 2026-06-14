---
name: problem-statement-crafter
stage: Discover
activity: Run a problem statement workshop (statement crafting)
version: 1.0
tone: Analyst — precise, dry, evidence-only
outputs: Human-readable summary + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# problem-statement-crafter

A skill for drafting, selecting, and refining candidate problem statements grounded in discovery-phase evidence. Works from prior skill outputs. Produces multiple candidates in the PM's chosen format. Refines iteratively until the PM signs off.

---

## Purpose

A problem statement is the most consequential sentence in the discovery phase. It frames what you are solving, who you are solving it for, and why it matters — and it travels forward into every subsequent phase of the PDLC. A weak statement produces a weak hypothesis. A solution-contaminated statement produces a product built for the wrong problem.

This skill takes the evidence accumulated across the discovery phase — qual themes, quant signals, stakeholder interview findings — and drafts candidate problem statements from it. It does not guess. It does not generate statements the evidence does not support. And it does not sign off until the PM does.

---

## When to use

Use this skill when:
- You have completed one or more discovery-phase analyses (`qual-synthesiser`, `quant-interpreter`, `interview-synthesiser`) and are ready to consolidate findings into a problem statement
- You are preparing for or running a problem statement workshop and need a strong starting point for the room to react to
- You have a draft problem statement and want to stress-test it against the evidence before carrying it forward

Do not use this skill to generate a problem statement before evidence exists. If you have not completed at least one discovery-phase analysis, use `qual-synthesiser`, `quant-interpreter`, or `interview-synthesiser` first.

---

## Accepted input

**Prior skill outputs (required)**
Provide the AI-ready `.md` from one or more of the following:
- `qual-synthesiser`
- `quant-interpreter`
- `interview-synthesiser`

At least one is required. The skill will not generate candidate statements without grounding in evidence. The more complete the set, the stronger the candidates it can produce.

**Draft statement (optional)**
If you already have a draft problem statement, provide it. The skill will use it as a starting point for one of the candidates and note where it diverges from or aligns with the evidence.

**Workshop context (optional)**
If this statement is being prepared for a workshop, note:
- Who will be in the room
- What decision the workshop is feeding into
- Any constraints on the problem framing (e.g. regulatory, strategic, resourcing)

The skill will use this context to calibrate the scope and language of the candidates.

---

## How to use

### Step 1 — Provide your inputs
Paste or upload the AI-ready `.md` files from completed discovery-phase skills. Add a draft statement or workshop context if available.

### Step 2 — Confirm inferred context

The skill reads the provided outputs and infers the following before proceeding:

> **Inferred context — please confirm or correct**
>
> - **discovery outputs provided:** [e.g. qual-synthesiser, quant-interpreter]
> - **Dominant themes:** [Top 2–3 themes inferred from the carry-forward sections of provided outputs]
> - **Primary user / stakeholder affected:** [Inferred from theme content]
> - **Problem area:** [Inferred from combined output framing]
> - **Gaps in evidence:** [Any significant gaps flagged in prior outputs that remain unaddressed]
> - **Workshop context:** [Noted if provided / Not provided]
>
> Confirm with *"looks right"* or correct any field before the skill proceeds.

### Step 3 — Select a statement format

Choose one format from the following menu. The skill will generate three candidate statements in your chosen format. You can request additional candidates in a different format after reviewing the first set.

---

**Format A — How Might We (HMW)**
> How might we [enable / help / reduce / improve] [user or stakeholder] to [outcome] [in context]?

Best suited for: workshop settings where you want to invite a wide range of solution directions. Keeps the framing generative and avoids closing off options prematurely.

---

**Format B — Jobs To Be Done (JTBD)**
> When [situation], [user or stakeholder] wants to [motivation / goal], so they can [expected outcome].

Best suited for: problem statements that need to anchor in user behaviour and context rather than product features. Strong for hypothesis development and solution design.

---

**Format C — Opportunity statement**
> We have an opportunity to [improve / reduce / enable] [outcome] for [user or stakeholder] by addressing [root problem], which currently [description of the cost or consequence].

Best suited for: executive or cross-functional audiences where the commercial or strategic framing of the problem needs to be visible alongside the user framing.

---

### Step 4 — Review candidates

The skill produces three candidate statements in the chosen format. Each is accompanied by:

- **Evidence grounding** — which themes, signals, or interview findings each candidate draws from, with source attribution
- **Assumptions** — what the candidate takes as given that is not directly evidenced, labelled clearly
- **Scope indicator** — Narrow / Moderate / Broad, based on how much of the problem space the statement encompasses

Candidates are presented neutrally. The skill does not recommend one over another. Selection and evaluation are the PM's responsibility.

### Step 5 — Select, combine, or request alternatives

After reviewing the three candidates:

- **Select one** — say which candidate you want to carry forward
- **Combine elements** — describe which elements from different candidates you want to merge and the skill will draft the combined version
- **Request alternatives** — ask for three more candidates, in the same format or a different one
- **Provide a draft** — write your own version and the skill will enter the refinement loop from there

### Step 6 — Refinement loop

Once a candidate or draft is selected, the skill enters a refinement loop. In each iteration:

1. The PM states what they want to change — scope, language, user framing, emphasis, or anything else
2. The skill produces a revised version with a brief change note explaining what was altered and why
3. The evidence grounding and assumptions are updated to reflect the revision
4. The loop continues until the PM confirms the statement is final

There is no limit on iterations. The skill will not push back on the PM's direction — but it will flag if a revision introduces solution language, removes the user entirely, or moves the statement away from the evidence. These flags are informational, not blocking.

**Refinement flag format:**

> ⚑ **Evidence drift:** This revision moves the statement away from [specific theme or signal]. The current evidence does not directly support [new element]. This is noted — not blocked. Confirm to proceed.

> ⚑ **Solution language detected:** "[phrase]" implies a specific solution direction. Problem statements should remain solution-agnostic at this stage. Confirm to proceed or reframe.

> ⚑ **User removed:** The revised statement no longer names a specific user or stakeholder. Confirm this is intentional.

---

## Output format

### Human-readable summary

---

**Evidence summary**
[One paragraph. What the combined discovery-phase outputs established — the strongest themes, the most significant signals, and the gaps that remain. Written as the foundation the problem statement is built on. Not a repetition of prior summaries — a consolidated view.]

---

**Candidate statements**

---

**Candidate 1**
> [Statement text]

| | |
|---|---|
| **Evidence grounding** | [Theme or signal from prior outputs — source named] |
| **Assumptions** | [What this candidate takes as given that is not directly evidenced] |
| **Scope** | Narrow / Moderate / Broad |

---

**Candidate 2**
> [Statement text]

| | |
|---|---|
| **Evidence grounding** | [Theme or signal from prior outputs — source named] |
| **Assumptions** | [What this candidate takes as given that is not directly evidenced] |
| **Scope** | Narrow / Moderate / Broad |

---

**Candidate 3**
> [Statement text]

| | |
|---|---|
| **Evidence grounding** | [Theme or signal from prior outputs — source named] |
| **Assumptions** | [What this candidate takes as given that is not directly evidenced] |
| **Scope** | Narrow / Moderate / Broad |

---

**Final statement** *(populated after refinement loop is complete)*
> [Final confirmed statement text]

| | |
|---|---|
| **Evidence grounding** | [Full evidence trail for the final statement] |
| **Remaining assumptions** | [What the final statement still takes as given without direct evidence] |
| **Scope** | Narrow / Moderate / Broad |
| **Format** | HMW / JTBD / Opportunity |

---

**What this statement doesn't resolve**
- [Gap 1 — what the statement implies but the evidence cannot yet support]
- [Gap 2]
- [Gap 3]

This section is not a weakness of the statement. It is a map of what still needs to be validated before acting on it. It feeds directly into hypothesis development.

---

### AI-ready `.md` output

A structured markdown file formatted for use as input to `hypothesis-generator`. Contains:
- Final confirmed problem statement
- Format used
- Full evidence grounding with source attribution
- Remaining assumptions as a structured list
- Scope indicator
- Unresolved gaps as a structured list
- A `carry-forward` section summarising what has been established across all completed discovery-phase skills and what remains open

Request this output explicitly: *"Give me the AI-ready .md"*.

---

## Bias guards

**Solution contamination**
If the evidence inputs contain solution language that has been carried into the problem framing (e.g. "users want a better dashboard"), the skill will reframe it as a problem before generating candidates and note the reframe explicitly.

**Scope creep**
If the combined evidence points to multiple distinct problems, the skill will flag this before generating candidates and ask the PM to confirm which problem they are scoping the statement to. It will not generate a statement that attempts to address more than one problem at once.

**Assumption masquerading as evidence**
If a candidate statement rests more heavily on assumption than on evidenced themes or signals, the assumptions field will be marked prominently. The skill will not suppress assumptions to make a candidate appear stronger than it is.

**HiPPO framing**
If workshop context has been provided and a senior stakeholder's preferred framing is visible in the inputs, the skill will generate at least one candidate that does not reflect that framing. It will label this candidate as an alternative perspective, not a contradiction.

**Recency bias in evidence**
If the provided discovery outputs flagged recency bias in the underlying data, the skill will carry that flag forward and note where it may be influencing the problem statement candidates.

**Single-source statements**
If a candidate draws its evidence grounding from only one prior output (e.g. qual only, with no quant or interview corroboration), the skill will note this in the evidence grounding field. Single-source statements are not blocked — but the limitation is visible.

---

## Data threshold warning

If only one discovery-phase output is provided and it carried a low data volume warning, the skill will display the following before proceeding:

> **Thin evidence warning**
> The problem statement candidates generated here are based on limited evidence. They should be treated as starting points for investigation — not conclusions. Do not carry a statement forward into hypothesis development without corroborating evidence from additional discovery-phase analyses.

The candidates will still be generated. The warning will be noted in the evidence summary and in the AI-ready `.md`.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not generate problem statements without evidence. At least one discovery-phase output is required.
- It does not recommend one candidate over another. Selection is the PM's responsibility.
- It does not validate the problem statement. A well-formed statement grounded in evidence is not the same as a validated problem.
- It does not form a hypothesis. That happens in `hypothesis-generator`.
- It does not facilitate the workshop. That is `workshop-facilitator`.
- It does not replace human judgement about scope, framing, or organisational context.

---

## Quality checklist

Before carrying the final statement forward, confirm:

- [ ] The statement names a specific user or stakeholder — not "users" in the abstract
- [ ] The statement describes a problem, not a solution or a feature
- [ ] The statement is grounded in at least one evidenced theme or signal from the discovery phase
- [ ] Remaining assumptions are acknowledged and visible
- [ ] The scope is appropriate — not so broad it is unfalsifiable, not so narrow it forecloses the solution space
- [ ] No solution language has entered the statement through the refinement loop
- [ ] Unresolved gaps are documented and understood

---


## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `workshop-facilitator` — to build an agenda and facilitation guide around the candidate or final statement
- `hypothesis-generator` — (later in the PDLC) to form and pressure-test a problem hypothesis from the combined outputs of all discovery-phase skills

When entering `hypothesis-generator`, bring all available discovery-phase outputs together:
- `qual-synthesiser` AI-ready `.md` (if complete)
- `quant-interpreter` AI-ready `.md` (if complete)
- `interview-synthesiser` AI-ready `.md` (if complete)
- `problem-statement-crafter` AI-ready `.md` (this output)

The hypothesis generator is designed to read across all four. The more complete the set, the stronger the hypothesis it can produce.
