---
name: uat-planner
stage: Build
activity: UAT
version: 1.0
tone: Analytical — structured, criteria-driven, sign-off ready
outputs: UAT plan (.md + .docx) — test scenarios, pass/fail criteria, participant assignments, sign-off tracker
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# uat-planner

A prompt for designing a UAT that tests what the product is supposed to do — against real acceptance criteria, with the right participants, producing a sign-off record that means something. Not a click-through checklist: a structured verification that the product meets the commitments made during definition.

---

## Purpose

UAT done badly is a formality. Someone clicks through the happy path, confirms it works, and signs off. Edge cases aren't tested. Acceptance criteria from the stories aren't referenced. The feedback is vague. Two weeks after launch, a scenario that wasn't in the UAT produces a customer complaint.

UAT done well is a structured verification exercise: specific scenarios mapped to specific acceptance criteria, tested by the right people, with a clear pass/fail for each. The sign-off has meaning because it is attached to evidence, not impressions.

This skill designs the structured version. It maps UAT scenarios directly to the stories and acceptance criteria, selects the right participant mix, and produces a plan the team can execute and a sign-off document the PM can present.

---

## When to use

Use this skill during delivery, once the build is functionally complete for the scope being tested and before functional sign-off.

**Do not use this skill when:**
- Build is not yet complete for the UAT scope — UAT against incomplete builds produces noise, not signal
- You are planning performance or accessibility testing — use `a11y-test-planner` for accessibility

---

## Accepted input formats

1. `story-writer` AI-ready `.md` — stories and acceptance criteria (primary input)
2. `a11y-ac-writer` AI-ready `.md` — accessibility acceptance criteria
3. `edge-case-mapper` output — edge cases and error states that must be tested
4. `mvp-scope-framer` AI-ready `.md` — confirmed MVP scope
5. `go-no-go-documenter` output — go/no-go criteria that UAT must demonstrate
6. Pasted stories, a description of what was built, or a list of features to test

---

## How to use

### Step 1 — Provide inputs

Paste all available inputs.

### Step 2 — UAT scope confirmation

> **UAT scope**
>
> - **What is being tested:** [Screens and features in MVP scope]
> - **What is not in UAT scope:** [Phase 2 items, out-of-scope features]
> - **Stories mapped:** [n stories — n acceptance criteria]
> - **Edge cases from edge-case-mapper:** [n scenarios]
>
> Confirm before scenarios are drafted.

### Step 3 — Participant selection

> **Recommended participant mix**
>
> UAT participants should include people who will test different things:
>
> | Role | What they test | Suggested count |
> |------|---------------|----------------|
> | PM | End-to-end flow against acceptance criteria | 1 |
> | QA lead | Systematic scenario coverage, edge cases | 1 |
> | Business stakeholder (e.g. operations, risk, compliance) | Domain-specific scenarios — business rules, eligibility logic, regulatory requirements | 1–2 |
> | Representative end user (internal proxy or actual user) | Usability and real-world flow | 1–2 |
>
> Confirm participants and assign scenarios before the plan is finalised.

### Step 4 — Scenario mapping

The skill maps UAT scenarios to acceptance criteria — one scenario per acceptance criterion, plus additional scenarios for edge cases.

### Step 5 — Review and request output

- *"Give me the UAT plan"* — full plan in `.md`
- *"Give me the sign-off tracker"* — pass/fail tracker for use during UAT execution
- *"Give me everything"*

---

## Output format

```markdown
# UAT plan — [Initiative name]
[Date] · UAT lead: [PM name] · Target execution date: [Date] · Sign-off required from: [Names]

---

## UAT scope

**In scope:** [List of screens / features]
**Out of scope:** [Phase 2 items, excluded scenarios]
**Stories covered:** [n] · **Scenarios:** [n] · **Edge case scenarios:** [n]

---

## Participants and assignments

| Participant | Role | Scenarios assigned | Notes |
|-------------|------|--------------------|-------|
| [Name] | PM | Scenarios 1–[n] — end-to-end flow | |
| [Name] | QA lead | Scenarios [n]–[n] — edge cases and error states | |
| [Name] | [Operations / Risk] | Scenarios [n]–[n] — domain-specific | |

---

## Test scenarios

---

### Scenario 1 — [Scenario name, e.g. "Complete checkout — standard cart, single-item, default shipping"]

**Story reference:** [Story ID]
**Acceptance criterion:** [Exact AC text from story-writer]
**Participant:** [Name]
**Preconditions:** [What must be set up or true before this scenario runs]

**Steps:**
1. [Action]
2. [Action]
3. [Action]

**Expected result:** [Exactly what should happen — specific enough to make pass/fail unambiguous]
**Pass criteria:** [What constitutes a pass — must match the acceptance criterion exactly]

**Result:** ☐ Pass ☐ Fail ☐ Blocked
**Notes:** [Tester notes — populated during execution]
**Defect reference:** [If fail — link to bug]

---

### Scenario [n] — [Edge case: API timeout on Step 2]

**Story reference:** [Story ID]
**Source:** edge-case-mapper — error state
**Participant:** [QA lead]
**Preconditions:** [Simulate API timeout — confirm with engineering how to trigger in staging]

**Steps:**
1. Complete Step 1 — enter order details
2. Proceed to Step 2 — trigger the condition that causes the payment API to time out
3. Observe behaviour

**Expected result:** Error state is shown. User is offered a retry option. No partial or estimated total is displayed. Error message is in plain language.
**Pass criteria:** Error state matches designed state. Retry works. No stale data shown.

**Result:** ☐ Pass ☐ Fail ☐ Blocked
**Notes:**
**Defect reference:**

---

[Continue for all scenarios]

---

## Sign-off tracker

| Participant | Scenarios completed | Pass | Fail | Blocked | Signed off? |
|-------------|-------------------|------|------|---------|------------|
| [Name] | [n] / [total] | [n] | [n] | [n] | ☐ |
| [Name] | [n] / [total] | [n] | [n] | [n] | ☐ |

**UAT status:** ☐ In progress ☐ Complete — pending sign-off ☐ Signed off ☐ Failed — defects outstanding

**UAT sign-off** — by signing, I confirm that the scenarios assigned to me have been executed and the product meets the acceptance criteria as defined.

| Name | Role | Date | Signature |
|------|------|------|-----------|
| [Name] | PM | | |
| [Name] | QA lead | | |
| [Name] | [Business stakeholder] | | |

---

## Outstanding defects

Defects identified during UAT that have not yet been resolved.

| # | Defect | Severity | Scenario | Assigned to | Status |
|---|--------|----------|----------|-------------|--------|
| 1 | [Description] | [P1/P2/P3] | [Scenario ref] | [Engineer] | [Open / In fix / Resolved] |

**Sign-off gate:** All P1 (Critical) defects must be resolved before UAT sign-off. P2 defects may be accepted with PM sign-off and a documented resolution plan.
```

---

## Bias guards

**Click-through UAT**
A UAT that only tests the happy path confirms the product works when nothing goes wrong. This skill requires edge cases and error states from `edge-case-mapper` to be included as scenarios — not optional additions.

**Criteria drift**
UAT scenarios written from memory of what the product should do, rather than from the actual acceptance criteria, are unreliable. Every scenario in this skill is mapped to a specific acceptance criterion from `story-writer` or `a11y-ac-writer`.

**Participant homogeneity**
UAT run only by the PM and QA lead finds the things the PM and QA lead know to look for. Domain experts (operations, risk, compliance) test different things. The participant selection step is not optional.

**Blocking defects without a gate**
A UAT sign-off that ignores outstanding defects is not a sign-off — it is an acknowledgement that the product is not ready. The sign-off gate makes the P1/P2 distinction explicit.

---

## Data threshold warning

**If no `story-writer` output is available:** The skill will ask the PM to describe what the product should do before building scenarios. Scenarios built without acceptance criteria are directional but cannot guarantee coverage.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not execute UAT — it designs and plans it
- It does not test accessibility — use `a11y-test-planner` for that
- It does not test performance or security — those are non-functional QA activities
- It does not replace exploratory testing — UAT covers defined scenarios; exploratory testing finds the undefined ones

---

## Quality checklist

- [ ] Every acceptance criterion from `story-writer` has at least one corresponding UAT scenario
- [ ] Edge cases and error states from `edge-case-mapper` are represented in the scenario list
- [ ] Participants include at least one domain expert (operations, risk, or compliance) for domain-specific scenarios
- [ ] Every scenario has a specific expected result — not "it should work correctly"
- [ ] Sign-off gate (P1 defects resolved) is confirmed with all participants before UAT begins

---

## Carry-forward

The UAT plan and sign-off feed directly into:
- Functional sign-off — UAT sign-off is the primary evidence for functional sign-off
- `launch-plan-definer` operational readiness checklist — UAT sign-off is a launch gate
- Post-launch monitoring: defects resolved post-UAT are a baseline for monitoring — known issues at launch should be tracked
