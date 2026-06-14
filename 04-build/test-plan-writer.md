---
name: test-plan-writer
stage: Build
activity: Functional QA test planning
version: 1.0
tone: Analytical — structured, coverage-driven, defect-ready
outputs: Functional test plan + test case table (.md + .docx) + AI-ready .md
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# test-plan-writer

A skill for producing a functional QA test plan and the test cases under it — derived directly from stories and acceptance criteria, covering the happy path, edge cases, error states, and regression. Distinct from `uat-planner`, which verifies that the right product was built against user acceptance; this skill verifies that the product works as specified.

---

## Purpose

A build can pass a click-through and still be broken. The happy path works because that's what everyone demonstrates; the edge cases, error states, and the things that used to work fail quietly, because nobody wrote a test for them. Then a regression ships, and the bug that was fixed last month is back.

A functional test plan prevents this. It derives test scenarios straight from the acceptance criteria, covers the paths nobody likes to think about — the empty inputs, the timeouts, the invalid states, the things that worked yesterday — and writes each one as a test case precise enough that anyone can run it and get the same answer. The result is coverage you can see, defects you can prioritise, and clear entry and exit criteria so testing starts and stops on evidence rather than on the calendar.

This skill writes the functional QA plan. It complements `uat-planner` (user acceptance) — functional testing asks "does it work as specified?"; UAT asks "did we build the right thing?". Run both.

---

## When to use

Use this skill during delivery, once stories and acceptance criteria exist and the build is functionally testable — ideally before code is considered done, so the test cases are ready when the build is.

Do not use this skill when:
- Stories and acceptance criteria don't exist yet — there is nothing to derive tests from. Write the stories first (`story-writer`).
- You mean user acceptance testing — that is `uat-planner`. This skill is functional QA: it tests against the specification, not against a stakeholder's sign-off.
- You mean non-functional testing of performance, security, or accessibility at depth — this skill names those as test types to include but defers their detailed planning to the specialist skills.

---

## Accepted input formats

1. `story-writer` AI-ready `.md` — stories and acceptance criteria (primary input)
2. `edge-case-mapper` output — edge cases and error states to cover (strongly recommended — this is where the non-obvious coverage comes from)
3. `nfr-definer` AI-ready `.md` — non-functional requirements that imply functional checks (e.g. an auth requirement implies an unauthenticated-access test)
4. Pasted stories, acceptance criteria, or a description of what was built and what it should do

---

## How to use

### Step 1 — Provide inputs
Paste all available inputs. The skill reads everything before responding.

### Step 2 — Confirm test scope and coverage targets

> **Test scope**
>
> - **What is being tested:** [Features / screens in scope]
> - **What is out of scope:** [Excluded areas, deferred items]
> - **Stories mapped:** [n stories — n acceptance criteria]
> - **Edge cases from edge-case-mapper:** [n]
> - **Coverage targets:** Happy path [✓], edge cases [✓], error states [✓], regression [✓ — scope to confirm]
>
> Confirm before test cases are drafted.

### Step 3 — Confirm test data needs

> **Test data**
>
> The skill lists the data each scenario needs — accounts in specific states, boundary values, invalid inputs, records that trigger error conditions — so it can be prepared before execution rather than improvised during it.
>
> | Scenario area | Data needed | Who prepares it |
> |--------------|-------------|-----------------|
> | [Area] | [e.g. account with no payment method on file] | [QA / Eng] |
>
> Confirm or flag any data that can't be created in the test environment.

### Step 4 — Derive and review test cases
The skill derives one or more test cases per acceptance criterion, adds cases for edge cases and error states, and flags which existing-functionality areas need regression coverage. Review, adjust, add, or cut before output.

### Step 5 — Request outputs

- *"Give me the test plan"* — full plan in `.md`
- *"Give me the test cases"* — the test case table for execution
- *"Give me everything"*

---

## Output format

```markdown
# Functional test plan — [Initiative name]
[Date] · QA lead: [Name] · Target execution: [Dates] · Build under test: [Version / branch]

---

## Scope

**In scope:** [Features / screens]
**Out of scope:** [Excluded areas]
**Stories covered:** [n] · **Test cases:** [n] · **Edge / error cases:** [n] · **Regression cases:** [n]

---

## Test types in this plan

| Type | Included? | Notes |
|------|-----------|-------|
| Functional — happy path | ✓ | Core flows work as specified |
| Functional — edge cases | ✓ | Boundary and unusual-but-valid inputs |
| Functional — error states | ✓ | Invalid input, failures, timeouts |
| Regression | ✓ / scope | Existing functionality still works |
| Non-functional (performance, security, accessibility) | Referenced | Detailed planning deferred to specialist skills |

---

## Entry criteria

Testing begins only when all of these are true:
- [ ] Build is deployed to the test environment and smoke-passes
- [ ] Stories and acceptance criteria are final for the scope under test
- [ ] Test data is prepared and available in the environment
- [ ] Known blocking defects from prior cycles are resolved or documented

## Exit criteria

Testing is complete when:
- [ ] Every test case has been executed (pass / fail / blocked recorded)
- [ ] All Critical (S1) and High (S2) defects are resolved and re-tested
- [ ] Remaining open defects are documented with severity, priority, and a decision
- [ ] Regression suite for affected areas has passed

---

## Test cases

| ID | Title | AC ref | Type | Preconditions | Steps | Expected result | Priority |
|----|-------|--------|------|---------------|-------|-----------------|----------|
| TC-001 | [Happy path — e.g. complete the primary flow with valid input] | [Story/AC] | Happy path | [State required before the test] | 1. [Action] 2. [Action] 3. [Action] | [Exactly what should happen — specific enough that pass/fail is unambiguous] | P1 |
| TC-002 | [Edge — boundary value, e.g. maximum-length input] | [AC] | Edge | [Precondition] | 1. … 2. … | [Expected — including that the boundary is handled gracefully] | P2 |
| TC-003 | [Error — invalid input rejected with a clear message] | [AC] | Error state | [Precondition] | 1. … 2. … | [Error shown, no bad data saved, recovery offered] | P1 |
| TC-004 | [Error — dependency timeout / failure] | edge-case-mapper | Error state | [Simulate the failure — note how] | 1. … 2. … | [Designed failure state shown; no partial state; retry works] | P1 |
| TC-005 | [Regression — previously working flow unaffected by this change] | [Area] | Regression | [Precondition] | 1. … 2. … | [Behaves as it did before the change] | P2 |

Each case is independently runnable: a tester who has never seen the feature can execute it from the preconditions, steps, and expected result alone.

---

## Defect logging

Log each defect found with both a severity and a priority — they are different decisions:

**Severity** (impact if it occurs):
- **S1 Critical** — blocks a core flow, data loss, security exposure, no workaround
- **S2 High** — major function broken, workaround painful
- **S3 Medium** — function impaired, reasonable workaround exists
- **S4 Low** — minor or cosmetic

**Priority** (how soon to fix):
- **P1** — fix before release
- **P2** — fix this cycle if possible
- **P3** — backlog

| # | Title | Severity | Priority | Test case | Steps to reproduce | Status |
|---|-------|----------|----------|-----------|--------------------|--------|
| 1 | [Defect] | S1–S4 | P1–P3 | [TC ref] | [Reproduction] | Open / In fix / Resolved / Re-tested |

**Release gate:** all S1 and S2 defects resolved and re-tested before the exit criteria are met.

---

## Coverage summary

| Acceptance criterion | Test case(s) | Covered? |
|---------------------|--------------|----------|
| [AC text] | TC-001, TC-003 | ✓ |
| [AC text] | TC-002 | ✓ |

Every acceptance criterion maps to at least one test case. Any gap is listed here explicitly.
```

---

## Bias guards

**Happy-path-only coverage**
A plan that tests only the path where everything goes right confirms the build works when nothing fails. The skill requires edge cases and error states as their own test cases — drawn from `edge-case-mapper` where available — not as optional extras.

**Coverage from memory**
Test cases written from a tester's recollection of what the feature should do drift from what was actually specified. Every test case maps to a specific acceptance criterion, and the coverage summary makes any unmapped criterion visible.

**Severity / priority collapse**
Treating severity and priority as the same thing distorts the fix queue — a cosmetic bug on the launch screen can be low severity but high priority, and a rare data-loss bug can be high severity but lower priority. The skill records both, separately, for every defect.

**Skipped regression**
A change that fixes one thing and silently breaks another is the most common avoidable production incident. The skill flags the existing areas a change touches and requires regression cases for them, rather than assuming untouched-looking code is unaffected.

**Vague expected results**
"It should work" is not a testable expectation. Every test case states a specific, observable expected result so pass and fail are unambiguous and two testers reach the same verdict.

---

## What this skill does not do

- It does not execute the tests — it plans them and writes the cases.
- It does not perform user acceptance testing — that is `uat-planner`. Functional QA tests against the spec; UAT confirms the right thing was built.
- It does not plan performance, security, or accessibility testing at depth — it names them as types to include and defers detailed planning to the specialist skills.
- It does not write or fix the code under test, and it does not triage the product backlog beyond assigning defect severity and priority.

---

## Quality checklist

Before execution begins, confirm:

- [ ] Every acceptance criterion maps to at least one test case
- [ ] Edge cases and error states are present as their own cases, not folded into happy-path tests
- [ ] Regression cases exist for the existing areas this change touches
- [ ] Every test case has specific preconditions, steps, and an unambiguous expected result
- [ ] Each case is independently runnable by someone unfamiliar with the feature
- [ ] Test data needs are identified and can be created in the test environment
- [ ] Entry and exit criteria are agreed with the team before testing starts
- [ ] The defect scheme separates severity from priority, with a release gate on S1/S2

---

## Carry-forward

The functional test plan and results feed directly into:
- `uat-planner` — functional pass is a precondition for user acceptance testing; defects found here should be resolved before UAT begins
- Functional sign-off — test results and the defect register are evidence for sign-off
- Post-launch monitoring — open known issues at release are a baseline for what to watch after launch
