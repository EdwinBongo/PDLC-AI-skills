---
name: tech-poc-findings
stage: Design
activity: Tech feasibility validation
version: 1.0
tone: Analyst — precise, technical, direct
outputs: Engineering findings document + stakeholder decision document + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# tech-poc-findings

A skill for recording POC results against the blueprint's agreed pass/fail conditions, producing an architecture recommendation based on what was found, and generating a plain-language decision document for the PM and stakeholders. Runs as three sequential phases.

---

## Purpose

A POC produces results. What it does not automatically produce is a clear verdict, a defensible architecture recommendation, or a decision document the PM can act on. Those require the results to be recorded honestly against what was agreed before the POC ran — not reframed in light of what happened.

This skill does that work. It takes the blueprint from `tech-poc-brief` and the results from running the POC, records each scenario result against its defined pass/fail condition, synthesises an architecture recommendation from the evidence, and produces two outputs: a detailed findings document for engineering leadership, and a short decision document for the PM and wider stakeholders.

The verdict is set by the criteria agreed before the POC started. This skill will not help renegotiate them.

---

## When to use

Use this skill when:
- A technical POC has been run against a blueprint produced by `tech-poc-brief`
- Results are available for at least one architecture option's test scenarios
- The engineering lead is ready to record findings and produce a recommendation

Do not use this skill before the POC has produced results. It is a findings document, not a planning tool. If the POC is still running, return when results are available.

Do not use this skill without the `tech-poc-brief` AI-ready `.md`. Without the blueprint, there are no agreed pass/fail conditions to record against — and without those, a findings document is just an opinion.

---

## Accepted input formats

**1. `tech-poc-brief` AI-ready `.md` (required)**
The blueprint the POC was run against. The skill reads the architecture options, test scenarios, pass/fail conditions, success criteria, failure definitions, and timebox. All results are recorded against these — they cannot be modified in this skill.

**2. POC results (required)**
Describe what happened for each test scenario. Accepted formats:
- Pasted notes or a written summary per option
- Uploaded documents — `.md`, `.docx`, `.pdf`, or `.txt`
- A verbal description — the skill will ask structured questions to capture results per scenario if no document is available

Results do not need to be formatted. The skill will extract what it needs and confirm its interpretation before recording.

**3. Additional context (optional)**
Any technical observations, unexpected findings, or new information that surfaced during the POC that was not anticipated in the blueprint. Include this — the findings document should capture what was learned, not just whether scenarios passed or failed.

---

## How to use

### Step 1 — Provide your inputs
Paste the `tech-poc-brief` AI-ready `.md` and the POC results. The skill reads everything before responding.

### Step 2 — Confirm inferred context

The skill reads the blueprint and results and presents the following for confirmation:

> **Inferred context — please confirm or correct**
>
> - **Hypothesis:** [Carried forward from blueprint]
> - **Solution direction:** [Carried forward from blueprint]
> - **Architecture options tested:** [List from blueprint — confirm which were actually run]
> - **Options not tested:** [Any options from the blueprint that were not run — reason required]
> - **PM sign-off confirmed:** [Yes / Not confirmed — if no PM sign-off is recorded, the skill will note this]
> - **Timebox:** [From blueprint — was the POC completed within timebox? Yes / No / Over by X days]

Correct what is wrong. Confirm what is right. If any option from the blueprint was not tested, state why — this is recorded in the findings.

### Step 3 — Provide results per scenario

For each architecture option and each test scenario, the skill prompts for results:

> **Option A — [Name]**
> **Scenario 1: [Scenario name]**
> Pass condition: [Exact pass condition from blueprint]
>
> What was the result? Describe what was observed, measured, or encountered.

The skill records the result and makes a pass/fail determination based on the pass condition. It will present its determination for confirmation before proceeding:

> **Recorded result:**
> [Description of what was observed]
>
> **Determination: Pass / Fail**
> [Brief reason — e.g. "Measured throughput of 620 events/sec with 0.04% error rate — meets the ≥500 events/sec, <0.1% error rate condition" / "Connection to [System] API failed consistently above 200 concurrent requests — does not meet the ≥500 events/sec condition"]
>
> Confirm this determination or correct it before the skill proceeds to the next scenario.

The engineer confirms or corrects each determination. The skill will not silently assign a pass to an ambiguous result — if the result does not clearly meet or fail the pass condition, it flags this:

> ⚑ **Ambiguous result:** The observed result of [X] is [close to / partially meets] the pass condition of [Y]. This cannot be recorded as a clear pass or fail without additional information. Please clarify: [specific question — e.g. "Was the 480 events/sec result consistent across multiple runs, or was it a single measurement?"]

### Step 4 — Run the three phases

The skill runs each phase in sequence, presenting output before proceeding. You can pause at any phase to add information or correct the direction.

---

## Pipeline phases and output format

---

### Phase 1 — Results recording

For each architecture option tested, a structured record of every scenario's result.

---

**Option A — [Name]**

| # | Scenario | Pass condition | Result | Determination |
|---|----------|--------------|--------|---------------|
| 1 | [Scenario name] | [Exact pass condition from blueprint] | [What was observed — specific, measured where possible] | ✓ Pass / ✗ Fail / ⚑ Ambiguous |
| 2 | … | | | |

**Overall option result: Pass / Fail / Partial**
- Pass = all scenarios passed
- Fail = one or more scenario failed
- Partial = mixed results — some scenarios passed, some failed or were ambiguous

**Unexpected findings:**
[Anything observed during the POC that was not anticipated by the blueprint — positive or negative. This section is not optional. If nothing unexpected was found, state this explicitly.]

**New information surfaced:**
[Any technical information that emerged during the POC that changes the picture from the feasibility assessment — new constraints discovered, dependencies that behaved differently than expected, performance characteristics that differ from estimates.]

---

**Option B — [Name]**

[Same structure]

---

**Options not tested:**

| Option | Reason not tested | Impact on findings |
|--------|------------------|-------------------|
| [Option] | [Why it wasn't run — e.g. "Timebox ran out after Option A testing" / "Option A passed all scenarios, making Option B redundant"] | [What this means for the recommendation — e.g. "Option B remains an untested alternative if Option A is rejected during Design"] |

---

### Phase 2 — Architecture recommendation

Based on the results across all options tested, the skill produces a recommended architecture direction.

---

**Recommendation: [Option name] / No viable option identified**

---

**If one or more options passed:**

**Recommended direction: [Option name]**

**Evidence basis:**
[What the test results showed that supports this recommendation — specific, grounded in the scenario results]

**Why this option over alternatives:**

| Factor | [Option A] | [Option B] | Advantage |
|--------|-----------|-----------|-----------|
| All scenarios passed | [Yes / No / Partial] | [Yes / No / Partial] | [Which option] |
| Complexity (from assessor) | [Low / Medium / High] | [Low / Medium / High] | [Which option] |
| Effort (from assessor) | [XS–XL] | [XS–XL] | [Which option] |
| New constraints surfaced | [Any new constraints found] | [Any new constraints found] | [Which option] |
| Risk | [Assessment] | [Assessment] | [Which option] |

**What remains open:**
[Any questions the POC did not fully resolve — things that will need to be addressed during Design. These are not blockers to proceeding, but they are known unknowns the design phase needs to plan for.]

**Conditions on the recommendation:**
[Any conditions that apply to the recommended direction — e.g. "Option A is recommended, but the throughput result of 620 events/sec leaves limited headroom against the 500 events/sec requirement. Design should include load testing at projected peak volume before architecture is finalised."]

---

**If no option passed:**

**No viable option identified**

The POC has not produced a technically viable direction for the proposed solution as currently framed. This is not a failure of the POC — it is the POC doing its job.

**What the results showed:**

| Option | Result | What this means |
|--------|--------|----------------|
| [Option A] | Fail — [brief reason] | [What this reveals about the hypothesis or solution direction] |
| [Option B] | Fail — [brief reason] | [What this reveals] |

**Mapping to blueprint failure definitions:**

| Failure condition from blueprint | Triggered? | Recommended next action |
|----------------------------------|-----------|------------------------|
| [Failure condition 1] | Yes / No | [Recommended next action from blueprint] |
| [Failure condition 2] | Yes / No | [Recommended next action] |

**Recommendation:**
[Direct statement of what to do next — based on the failure definitions agreed in the blueprint. Options: return to Define to reframe the solution / explore a fundamentally different technical approach / stop and document the finding. This is not a new recommendation — it is the one that was agreed before the POC ran.]

---

### Phase 3 — Decision document

A separate, shorter document for the PM and wider stakeholders. Written in plain language. No architecture jargon. Verdict first.

---

```markdown
# POC findings — [Initiative name]
[Date] · Engineering lead: [Name] · For: [PM name] and [stakeholders]

---

## Verdict: Proceed / Proceed with conditions / Return to Define / Stop

[One paragraph. What the POC tested, what it found, and what the recommendation is. Written for someone who did not read the blueprint and will not read the full findings document. No technical detail — outcome and implication only.]

---

## What we tested

[2–3 sentences. What the POC was trying to prove, in plain language. E.g. "We ran a technical proof of concept to determine whether we could connect our order-management platform to our customer-facing portal in real time, without compromising the performance of either system."]

---

## What we found

**[Option A name]:** [One sentence result — pass or fail, and what that means in plain language]
**[Option B name]:** [One sentence result]

---

## Recommendation

**Proceed with [Option name]** / **Return to Define** / **Stop**

[2–3 sentences. What happens next, who owns it, and by when. E.g. "We recommend proceeding to Design using Option A. The engineering team will begin architecture design in the next sprint. The PM will be updated at the Design kick-off on [date]."]

---

## What this means for the timeline

[One sentence. How the POC result affects the overall validation timeline — does it keep us on track, does it add time, does it change what comes next?]

---

## Open items before Design

| Item | Owner | By when |
|------|-------|---------|
| [Any item that needs to be resolved before Design can begin] | [Name / role] | [Date] |

If no open items: state that Design can begin as planned.
```

---

## AI-ready `.md` output

A structured markdown file formatted for use as input to downstream skills. Contains:
- Hypothesis and solution direction (carried forward)
- Results table per option — all scenarios with determinations
- Architecture recommendation with evidence basis and comparison table
- Conditions on the recommendation
- What remains open
- Failure mapping (if applicable)
- Recommended next action

Request this output with: *"Give me the AI-ready .md"*

---

## Bias guards

**Result reframing**
The most common failure mode in POC findings is describing a result in a way that avoids stating it as a pass or fail. "The connection was established but performance was variable" is not a result — it is a description. The skill will push for a determination on every scenario and will flag if the language being used avoids committing to a verdict.

**Moving the goalposts**
If the results are close to but don't meet the pass condition, there will be pressure to lower the bar. The skill will not accept a pass determination for a result that does not meet the condition as written. If the condition was wrong, that is a separate conversation — but the findings document records what happened against what was agreed.

**Partial pass treated as pass**
If an option passed some scenarios but failed others, its overall result is Partial — not Pass. The skill will not allow a Partial result to be recorded as a Pass at the option level, even if the failed scenarios are judged to be less important.

**Optimism in the recommendation**
If the recommendation is to proceed but the results include ambiguous findings, untested options, or conditions that were borderline, the skill will ensure these are stated explicitly in the "conditions on the recommendation" section. Proceeding is fine — proceeding without acknowledging the caveats is not.

**Failure softening**
If no option passed, the recommendation should state this directly. The skill will flag if the findings document uses language that softens a clear failure — e.g. "the results were mixed" when both options failed, or "further investigation is needed" when the blueprint's failure definition called for returning to Define.

**Undocumented deviation from timebox**
If the POC ran over its timebox, this is recorded and the reason is stated. An overrun is not automatically a problem — but it is information, and it affects confidence in the effort estimates that will inform Design.

---

## Data threshold warning

If results are provided for fewer than half the test scenarios in the blueprint, the skill will display the following before proceeding to Phase 2:

> **Incomplete results**
> Results have been provided for [n] of [total] test scenarios. Phase 2 (architecture recommendation) requires results for all scenarios in at least one complete option before a recommendation can be made. Provide the remaining results or confirm which scenarios were not completed and why before the skill proceeds.

The skill will complete Phase 1 for the scenarios that have results and pause at Phase 2 until this is resolved.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not run or simulate the POC. Results must come from actual testing.
- It does not change the pass/fail conditions from the blueprint. Those were agreed before the POC ran and cannot be modified here.
- It does not replace the engineering lead's technical judgement. The skill structures and records the findings — the engineering lead is responsible for the accuracy of the results and the soundness of the recommendation.
- It does not design the solution. A passed POC means the approach is technically viable — Design builds on that foundation.
- It does not make the proceed/stop decision. The recommendation is the engineering lead's. The PM and stakeholders act on it.

---

## Quality checklist

Before sharing findings with the PM and stakeholders, confirm:

- [ ] Every scenario from the blueprint has a recorded result and a Pass / Fail / Ambiguous determination
- [ ] Every determination is grounded in a specific, observed result — not a general impression
- [ ] No result has been recorded as Pass that does not meet the exact pass condition from the blueprint
- [ ] Unexpected findings are documented — the "nothing unexpected" option has been considered, not just left blank
- [ ] The architecture recommendation clearly states which option is recommended and why
- [ ] Conditions on the recommendation are complete — nothing significant is left implicit
- [ ] The decision document has been reviewed for jargon — it should be readable by someone with no technical background
- [ ] Open items have named owners and dates — not just a list of things to figure out later
- [ ] The PM sign-off on success criteria is referenced — the findings are being assessed against criteria that were agreed, not set after the fact

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `proof-of-value-tester` — the confirmed architecture option and any conditions on the recommendation inform test design and timeline
- Design — the recommended option becomes the technical foundation; open items from Phase 3 become inputs to the Design kick-off
- `story-writer` — open items with named owners and dates can be converted directly into work-tracker stories for the next stage
