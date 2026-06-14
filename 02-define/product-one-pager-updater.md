---
name: product-one-pager-updater
stage: Define
activity: Finalise the product one-pager
version: 1.0
tone: Analytical — precise, diff-aware, revision-focused
outputs: Updated product one-pager + changelog appendix (.md + .docx)
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# product-one-pager-updater

A prompt for bringing the product one-pager up to date before build begins. Reads the original document alongside everything learned in Stages 3–6, identifies what has materially changed, probes the PM only on the differences, and produces a revised version with a changelog appendix.

---

## Purpose

The product one-pager was written at the end of the Define stage — before the concept was validated, before the design was built, before scope was drawn, and before MVP was defined. By the planning stage, everything it was based on has been tested. Some of it held up. Some of it changed. None of those changes are reflected in the document.

A stale one-pager creates a specific kind of problem: it gets shared with stakeholders or new team members who form their understanding of the initiative from a document that describes a plan, not the product that actually emerged from it. The gap between what was intended at Define and what was decided in the stages since is precisely the gap that causes misaligned expectations mid-build.

This skill closes that gap. It doesn't rewrite from scratch — most of the original document is still right. It identifies what drifted and why, asks about the differences that actually matter, and produces a revised version the team can use with confidence.

---

## When to use

Use this skill at the planning stage, after `scope-definer` and `mvp-scope-framer` have been completed. Those two skills represent the most consequential post-Define decisions and should be the primary inputs to this update.

**Do not use this skill when:**
- The original one-pager was written less than one stage ago — there isn't enough downstream learning to make an update worthwhile
- No original one-pager exists — use `product-one-pager` to create one from scratch
- You are making a go/no-go decision — this skill updates a document, it does not evaluate whether to proceed

---

## Accepted input formats

**Required:**
- The original one-pager — paste the full document directly. Any format from `product-one-pager` is accepted: Amazon Working Backwards, Lightweight Product Brief, Traditional PRD, Lean Canvas, or Stakeholder Narrative.

**Optional — provide as many as are available:**
1. `mvp-scope-framer` AI-ready `.md` — MVP scope, Phase 2 backlog, risk register (highest value input for updating scope and risk sections)
2. `scope-definer` AI-ready `.md` — constraints register, deferred items, confirmed scope
3. `pov-test-analyser` AI-ready `.md` — validation verdict and what changed as a result
4. `validation-synthesiser` AI-ready `.md` — customer validation findings
5. `success-metric-definer` AI-ready `.md` — confirmed metrics and thresholds
6. `compliance-regulatory-checker` AI-ready `.md` — regulatory constraints that have emerged
7. `product-one-pager` AI-ready `.md` from the Define stage — if the structured output was saved separately from the formatted document
8. Pasted notes or a plain description of what has changed since the one-pager was written

The more inputs provided, the more accurate the diff analysis. If only the original document is provided with no downstream outputs, the skill will ask the PM to describe what has changed directly.

---

## How to use

### Step 1 — Provide inputs

Paste the original one-pager first, then any available upstream outputs. The skill reads everything before responding.

### Step 2 — Format check

The skill identifies the format of the original document and asks whether to keep it or switch.

> **Format identified:** [e.g. Lightweight Product Brief]
>
> **Keep this format, or switch?**
>
> If the audience for this document has changed since the one-pager was written — for example, the original was a Lean Canvas for an early investment conversation and the updated version is for the engineering team and delivery lead — switching format may be appropriate.
>
> | Format | Best for |
> |--------|---------|
> | Amazon Working Backwards (PR/FAQ) | Senior stakeholder alignment — customer-benefit-first framing |
> | Lightweight Product Brief | Team alignment — scoped, decision-focused, shareable |
> | Traditional PRD | Formal documentation — larger programmes, governance contexts |
> | Lean Canvas | Early-stage stakeholders — surfaces assumptions, good for investment conversations |
> | Stakeholder Narrative | Executive or leadership audience — story-first, no template |
>
> Confirm: keep current format, or switch to one of the above?

### Step 3 — Diff analysis

Before asking any questions, the skill presents its reading of what has materially changed between the original document and the current state — section by section.

> **Diff analysis — what has changed since the one-pager was written**
>
> | Section | Original | Current state (from inputs) | Change? |
> |---------|----------|----------------------------|---------|
> | **User / target** | [Summary of original] | [What downstream outputs say] | [No change / Updated — [what changed]] |
> | **Problem / current behaviour** | [Summary] | [From validation outputs] | [No change / Updated] |
> | **Intervention / solution** | [Summary] | [From design and scope outputs] | [Updated — design confirmed [x], concept [changed/narrowed/expanded] in [way]] |
> | **User benefit** | [Summary] | [From validation findings] | [No change / Updated] |
> | **Business benefit** | [Summary] | [From success metrics] | [No change / Updated] |
> | **Scope** | [Summary] | [From scope-definer + mvp-scope-framer] | [Updated — MVP defined as [x], Phase 2 items are [y]] |
> | **Success metrics** | [Summary] | [From success-metric-definer] | [Updated — metrics confirmed as [x] with threshold [y]] |
> | **Constraints / risks** | [Summary] | [From compliance checker, scope-definer] | [Updated — [regulatory or policy constraint] identified] |
> | **Assumptions / open questions** | [Summary] | [From validation and scoping] | [Updated — [assumption validated / invalidated / still open]] |
>
> Sections marked "No change" will be carried forward as-is. Review the "Updated" rows and confirm, correct, or add context before the revision proceeds.

### Step 4 — Targeted probe

The skill asks about the material changes identified in the diff — not a full re-interview. Only the sections that changed are discussed.

For each changed section, the prompt presents the proposed updated content and asks:

> **[Section name] — proposed update**
>
> *Original:* [Original text]
>
> *Proposed revision:* [Revised text based on downstream inputs]
>
> Confirm this revision, adjust the wording, or note anything the downstream outputs missed.

If a section has changed significantly enough that the proposed revision requires context not present in the inputs, the skill will ask a specific question before writing:

> *[Section] has changed materially but the inputs don't give enough detail to write a confident revision. [Specific question about what changed and why.]*

### Step 5 — Review the updated document

The skill produces the full revised document for review. Unchanged sections appear exactly as in the original. Changed sections show the revised content. You can:
- Request further changes to any section
- Restore any section to its original wording
- Add a section that wasn't in the original format

### Step 6 — Request outputs

- *"Give me the updated one-pager"* — full revised document in `.md`
- *"Give me the changelog"* — changelog appendix in `.md`
- *"Give me everything"* — both documents plus the `.docx` package

---

## Output format

---

### Updated one-pager

The revised document in the confirmed format. Sections that haven't changed appear exactly as in the original. Changed sections are updated. The document header includes a version note.

```markdown
# [Original document title]
[Original date] → Updated: [Date] · Version 2 · [PM name]
*Updated at the planning stage. See changelog appendix for what changed and why.*

---

[Full document content in confirmed format — unchanged sections verbatim, updated sections revised]
```

---

### Changelog appendix

Produced as a separate document. Kept out of the main document so the one-pager can be shared cleanly without the revision history inline.

```markdown
# Changelog — [Initiative name] one-pager
Updated: [Date] · Updated by: [PM name] · Stage: Plan

---

## What this update reflects

This revision was produced at the planning stage, after validation, design, go-to-market planning, and the initial scoping and MVP framing activities. It reflects decisions and learning from those stages that materially affect how the initiative is described.

---

## Changes made

| Section | What changed | Why | Source |
|---------|-------------|-----|--------|
| [e.g. "Intervention / solution"] | [e.g. "Description updated from early concept to confirmed design scope — checkout flow confirmed as Steps 1–4 only, with saved carts deferred to Phase 2"] | [e.g. "Concept validated during validation; scope confirmed in scope-definer; MVP defined in mvp-scope-framer"] | [scope-definer, mvp-scope-framer] |
| [e.g. "Success metrics"] | [e.g. "Metrics confirmed and baselined — primary metric is self-serve completion rate with a threshold of ≥20% within 90 days of launch"] | [e.g. "success-metric-definer output confirmed metrics and thresholds at Define; carried forward to planning"] | [success-metric-definer] |
| [e.g. "Constraints / risks"] | [e.g. "Disclosure requirement added — required on the confirmation screen; cannot be deferred"] | [e.g. "compliance-regulatory-checker identified as High severity during validation"] | [compliance-regulatory-checker] |
| [e.g. "Scope"] | [e.g. "MVP defined — localised version deferred to v1.1 with acknowledgement of the obligation"] | [e.g. "scope-definer constraints register; mvp-scope-framer triage"] | [scope-definer, mvp-scope-framer] |

---

## Sections unchanged

| Section | Reason unchanged |
|---------|----------------|
| [e.g. "Target user"] | [e.g. "User profile confirmed in validation — no material change"] |
| [e.g. "Problem / current behaviour"] | [e.g. "Problem statement validated — original framing still accurate"] |

---

## What is still open

Items from the original one-pager that are still unresolved and have not been updated:

| Item | Status | Owner | By when |
|------|--------|-------|---------|
| [e.g. "Sign-off on pricing factors"] | Open — not yet obtained | [Owner] / PM | [Date] |
| [e.g. "Confirmation of localisation delivery timeline"] | Open — verbal agreement, not documented | Legal / PM | [Date] |
```

---

## Bias guards

**Over-updating**
Not everything downstream learning touches needs to be in the one-pager. The one-pager is a summary document — not a repository of every decision made since the one-pager was written. The skill updates sections where the core content has materially changed, not sections where additional detail is now available but the fundamental point is the same.

**Under-updating**
The opposite failure: sections that have meaningfully changed get left as-is because they "feel right" or the PM doesn't want to reopen the conversation. The diff analysis surfaces these explicitly — a section marked "Updated" in the diff that the PM confirms as "no change" should be explained, not silently accepted.

**Format inertia**
Keeping the original format when the audience has fundamentally changed is a bias, not a decision. If the document is going from an early-stage Lean Canvas to a build-ready reference for the engineering team, that's a genuine format question — the skill surfaces it rather than assuming continuity.

**Stale assumptions presented as decisions**
The original one-pager may contain assumptions that have since been tested and invalidated. The skill specifically looks for assumptions in the original that downstream outputs contradict and surfaces them for explicit resolution — they should not carry forward as if they are still open, and they should not carry forward as facts if they were not validated.

---

## Data threshold warning

**If no downstream outputs are provided (only the original one-pager):** The skill cannot infer what has changed. It will ask the PM to describe what is different since the one-pager was written before running the diff analysis. The quality of the update depends entirely on what the PM describes.

**If the original one-pager is not provided:** The skill cannot run. It requires the original document as the base. If no one-pager exists, use `product-one-pager` to create one.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not create a one-pager from scratch — use `product-one-pager` for that
- It does not evaluate whether to proceed with the initiative — use `go-no-go-documenter`
- It does not rewrite the entire document — it updates what has changed and preserves what hasn't
- It does not resolve open questions — it surfaces them in the changelog for the PM to close

---

## Quality checklist

Before sharing the updated one-pager:

- [ ] Every section marked as changed in the diff has been reviewed and confirmed — not just accepted without reading
- [ ] The intervention / solution description reflects confirmed design scope, not early concept language
- [ ] Success metrics reflect confirmed thresholds from `success-metric-definer`, not the original estimates
- [ ] Regulatory and compliance constraints identified since the one-pager was written are documented
- [ ] MVP scope and Phase 2 deferral decisions are accurately reflected
- [ ] Assumptions that have been invalidated are removed or corrected — not carried forward
- [ ] The changelog is complete — every change has a source
- [ ] Open items in the changelog have owners and dates

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `dependency-mapper` — updated scope and constraints inform the dependency mapping exercise
- `story-writer` — updated intervention description and confirmed MVP scope feed into backlog generation
- GTM and stakeholder communications — the updated one-pager is the current source of truth for anyone briefing stakeholders on the initiative
