---
name: bug-triage-documenter
stage: Build
activity: Bug triage and resolution
version: 1.0
tone: Analytical — precise, priority-driven, action-oriented
outputs: Bug triage report (.md) — categorised bug list, priority matrix, resolution plan, stakeholder summary
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# bug-triage-documenter

A prompt for turning a list of bugs into a structured triage: categorised by type and severity, prioritised against launch readiness, assigned to owners, and summarised for stakeholders. Removes the ambiguity from "what needs to be fixed before we ship" and produces a clear, defensible resolution plan.

---

## Purpose

Bug triage under launch pressure produces bad decisions in two directions. Either everything gets escalated to Critical and nothing is truly prioritised, or severity gets negotiated informally and the most vocal person in the room wins. Both produce a launch that either slips for the wrong reasons or ships with bugs that should have been fixed.

This skill runs the triage with a consistent framework: each bug gets a severity based on user impact and frequency, not importance to the person who found it. The output is a prioritised list, a clear resolution plan, and a stakeholder summary that tells leadership what is launching clean, what is launching with known issues, and what is being fixed before vs after launch.

---

## When to use

Use this skill during the build, after UAT or any testing phase that produces a bug list — and before a launch readiness review or sprint planning session where bugs need to be prioritised.

---

## Accepted input formats

1. Bug list — paste descriptions, test notes, or tracker exports directly
2. `uat-planner` sign-off tracker — failed scenarios become the bug list
3. `edge-case-mapper` output — unresolved states that were found to be broken during testing
4. `mvp-scope-framer` AI-ready `.md` — MVP scope (used to confirm which bugs are in-scope for launch)
5. `go-no-go-documenter` output — go/no-go criteria (bugs affecting go/no-go criteria are automatically Critical)

---

## How to use

### Step 1 — Provide inputs

Paste the bug list and any upstream outputs.

### Step 2 — Triage framework confirmation

> **Severity framework — confirm before triage begins**
>
> | Severity | Definition | Launch implication |
> |----------|-----------|-------------------|
> | **P1 — Critical** | Blocks core user journey. Data loss or corruption risk. Regulatory or compliance violation. | Must be fixed before launch. No exceptions. |
> | **P2 — High** | Significantly degrades the user experience for a common scenario. No data risk. Workaround exists but is poor. | Must be fixed before launch unless PM explicitly accepts the risk with a documented plan. |
> | **P3 — Medium** | Degrades the experience for an edge case or infrequent scenario. Workaround available. | Should be fixed before launch. Can be deferred to immediate post-launch if sprint capacity is full — with PM sign-off. |
> | **P4 — Low** | Cosmetic or minor. No functional impact. | Can be deferred to backlog. |
>
> Confirm this framework or adjust definitions before triage begins.

### Step 3 — Triage

The skill works through each bug and assigns a severity, a type, and a resolution recommendation.

### Step 4 — Review and challenge

The skill presents its triage for review. Challenge any severity assignment before the plan is finalised — severity changes require a stated reason.

### Step 5 — Request outputs

- *"Give me the triage report"* — full report in `.md`
- *"Give me the stakeholder summary"* — executive summary for leadership
- *"Give me the tracker-ready list"* — bug list with severity and owner for import
- *"Give me everything"*

---

## Output format

```markdown
# Bug triage report — [Initiative name]
[Date] · Triage lead: [PM / QA name] · Source: [UAT / QA testing / Internal review]

---

## Summary

| Severity | Count | Fix before launch | Defer |
|----------|-------|------------------|-------|
| P1 — Critical | [n] | [n] | 0 |
| P2 — High | [n] | [n] | [n] |
| P3 — Medium | [n] | [n] | [n] |
| P4 — Low | [n] | 0 | [n] |
| **Total** | **[n]** | **[n]** | **[n]** |

**Launch readiness:** [All P1s resolved and in fix → Launch can proceed subject to P1 resolution / P1s outstanding → Launch blocked]

---

## P1 — Critical (launch blocked until resolved)

| # | Bug | Type | User impact | Assigned to | Status | Target fix date |
|---|-----|------|-------------|-------------|--------|----------------|
| 1 | [Description] | [Functional / Data / Regulatory / Accessibility] | [Who is affected and how] | [Engineer] | [Open / In progress / In review] | [Date] |

**P1 rule:** No P1 bug may be deferred. If a P1 cannot be fixed before the target launch date, the launch date must move or the PM must descope the affected feature with a documented decision.

---

## P2 — High (fix before launch unless PM accepts risk)

| # | Bug | Type | User impact | Workaround | Assigned to | Status | Fix before launch? |
|---|-----|------|-------------|-----------|-------------|--------|-------------------|
| 1 | [Description] | [Type] | [Impact] | [Workaround if any] | [Engineer] | [Status] | [Yes / No — PM accepted risk, reason: [reason]] |

---

## P3 — Medium (fix before launch or defer with sign-off)

| # | Bug | Type | User impact | Assigned to | Fix before launch? | If deferred: backlog item |
|---|-----|------|-------------|-------------|-------------------|--------------------------|
| 1 | [Description] | [Type] | [Impact] | [Engineer / Backlog] | [Yes / Deferred — [reason]] | [Tracker ref] |

---

## P4 — Low (backlog)

| # | Bug | Type | Notes | Tracker ref |
|---|-----|------|-------|---------|
| 1 | [Description] | Cosmetic | [Notes] | [Ref] |

---

## Resolution plan

| Fix date | Items | Owner |
|----------|-------|-------|
| [Date] | P1 items [list] | [Engineer names] |
| [Date] | P2 items accepted for pre-launch fix | [Engineer names] |
| Post-launch | P3 deferred items | [Engineer / backlog] |
| Backlog | P4 items | [Backlog] |

---

## PM risk acceptances

Bugs where the PM has explicitly accepted the risk of launching with a known issue.

| Bug | Severity | Reason for accepting | PM | Date |
|-----|----------|---------------------|-----|------|
| [Bug description] | P2 | [Workaround is acceptable for initial launch audience. Fix will ship in sprint [n].] | [PM name] | [Date] |

---

## Stakeholder summary

For leadership review — plain language, no jargon.

**[Initiative name] — launch readiness as of [Date]**

[n] bugs were identified during [UAT / testing]. Of these:

- **[n] Critical (P1)** — [Status: all resolved / [n] outstanding. If outstanding: description of what they are and the fix timeline.]
- **[n] High (P2)** — [Status: [n] fixed pre-launch, [n] deferred with PM acceptance. Brief description of what was deferred and why.]
- **[n] Medium / Low** — [Deferred to backlog. No user-facing impact at launch.]

**Overall launch readiness:** [Ready to launch on [date] / Ready pending resolution of P1 items by [date] / Not ready — [reason]]
```

---

## Bias guards

**Severity inflation**
Under launch pressure, bugs get escalated to P1 because of urgency or stakeholder pressure rather than actual impact. The severity framework is defined before the bug list is introduced — any escalation requires a stated reason against the framework definition, not a judgment call.

**Scope creep in triage**
Bugs are sometimes raised for out-of-scope features or Phase 2 items. The skill checks every bug against the confirmed MVP scope from `mvp-scope-framer` — out-of-scope bugs are logged in the backlog, not the launch triage.

**Risk acceptance without documentation**
PM risk acceptance of a P2 bug is legitimate when the workaround is genuinely acceptable. But undocumented risk acceptances become "we thought it was fine" after launch. Every acceptance in this skill requires a stated reason and a PM name.

---

## Data threshold warning

**If the bug list is vague or incomplete:** The triage will be based on the descriptions provided. Vague bug descriptions produce vague triage. Each bug should include: what happened, what was expected, which screen and scenario, and whether it is consistently reproducible.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not find bugs — it triages bugs that have already been found
- It does not assign engineers to fixes — it recommends assignments; the engineering lead confirms
- It does not replace the engineering lead's judgment on fix complexity and timeline

---

## Quality checklist

- [ ] Every P1 has a named engineer, a status, and a target fix date
- [ ] Every PM risk acceptance has a stated reason — not just "PM accepted"
- [ ] Out-of-scope bugs have been moved to the backlog, not included in the launch triage
- [ ] Resolution plan is realistic — engineering lead has confirmed timelines
- [ ] Stakeholder summary is accurate and matches the triage detail

---

## Carry-forward

The bug triage report feeds into:
- Functional sign-off — all P1s resolved is a sign-off prerequisite
- `launch-plan-definer` operational readiness checklist — P1/P2 resolution status is a launch gate
- Monitoring: deferred P3/P4 bugs and post-launch fix commitments feed into the monitoring backlog
