---
name: funnel-diagnoser
stage: Measure
activity: Diagnose where and why users drop through a funnel
version: 1.0
tone: Analyst — precise, quantitative, intellectually honest about uncertainty
outputs: Funnel diagnosis + ranked hypotheses + prioritised next-steps + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# funnel-diagnoser

A skill for finding where users fall out of a conversion funnel and building ranked, testable hypotheses for why. Defines the funnel and the conversion question, locates the biggest drop-offs, segments them to find who is dropping, separates real drop-off from instrumentation gaps, and produces a prioritised list of fixes and experiments to run next. Feeds `experiment-designer` and `metrics-review-writer`.

---

## Purpose

A funnel chart is a list of where users stopped. It is not a diagnosis. Teams stare at the biggest red bar, assume they know why it's there, and ship a fix for a cause they never confirmed — frequently fixing a step that wasn't actually the problem, while the real leak sits one step away wearing a tracking gap that made it invisible.

This skill turns the chart into a diagnosis. It pins down what the funnel is actually measuring and where the largest losses sit relative to what's normal for each step. It segments the drop-off, because a funnel that looks merely mediocre in aggregate is often hiding one segment falling off a cliff and another converting fine. It separates real human drop-off from instrumentation artefacts — an event that doesn't fire looks identical to a user who left, and the two demand opposite responses. Then it generates ranked hypotheses for why each leak happens, and turns them into a prioritised list of fixes to ship and experiments to run. It does not guess the cause and call it solved. It builds the case for what to investigate next, in order.

Where the hypotheses warrant a controlled test, they hand off to `experiment-designer`. Where the findings belong in a regular review, they feed `metrics-review-writer`.

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what it is, in a line
3. **Target users** — who they are and the situation they're in
4. **Which funnel** — the conversion you're diagnosing (e.g. signup, checkout, onboarding, application, upgrade), and what data you have on it — analytics events, a funnel report, session recordings, support tickets, or just your own observation

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `funnel-diagnoser--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## When to use

Use this skill when:
- A conversion rate is lower than you want and you need to know where and why before fixing it
- You can see a drop in a funnel but don't yet know the cause
- You want to turn "checkout conversion is bad" into a ranked list of specific, testable causes and the experiments that would confirm them
- You're preparing a metrics review and need to explain a funnel's behaviour, not just report it

Do not use this skill to justify a fix you've already decided to build. If the conclusion is fixed and you're looking for the data that supports it, the diagnosis will be shaped to fit the fix rather than the leak. Come with the question, not the answer.

---

## Accepted input formats

**1. Funnel data (preferred)**
Step-by-step counts or conversion rates for the funnel. Accepted formats: pasted figures, an uploaded export (`.csv`, `.xlsx`, `.pdf`) from any analytics tool, or a dashboard screenshot the skill transcribes and confirms. The richer the better — segmented data (by device, source, cohort, new vs returning) lets the skill do far more than aggregate numbers alone.

**2. Qualitative inputs (optional but valuable)**
Session recordings or notes, support tickets, user feedback, survey responses, or sales/CS observations about where users get stuck. Quantitative data shows where the leak is; qualitative data is often what reveals why.

**3. Description only**
Describe the funnel, the conversion question, and what you've observed. The skill will work with what it has, define the funnel structure with you, and flag clearly where missing data limits the diagnosis.

---

## How to use

### Step 1 — Provide your inputs
Paste or upload the funnel data and any qualitative inputs. The skill reads everything before responding.

### Step 2 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **The funnel:** [The conversion being diagnosed — e.g. "visitor → completed checkout"]
> - **The conversion question:** [The single question this funnel answers — e.g. "what fraction of users who start checkout complete a purchase?"]
> - **Funnel steps detected:** [The ordered steps found in the data]
> - **Population:** [Who enters the funnel — all visitors, signed-in users, a specific cohort]
> - **Time window:** [The period the data covers]
> - **Data available:** [Aggregate only / segmented by which dimensions / qualitative inputs present]
> - **Known context:** [Anything noted — recent changes, a redesign, a campaign in the window]

Correct what is wrong. Confirm what is right. The skill will not proceed until this is confirmed.

### Step 3 — Define the funnel and the conversion question

Before reading drop-offs, the skill pins down the funnel itself — because most funnel disputes are actually definition disputes.

> **The funnel, step by step:**
>
> | # | Step | Defined as (the event or state that counts) | Count | Step conversion | Cumulative conversion |
> |---|------|---------------------------------------------|-------|----------------|----------------------|
> | 1 | [Entry] | [What marks entry — be precise] | [n] | — | 100% |
> | 2 | [Step] | [The event] | [n] | [% of prior step] | [% of entry] |
> | … | | | | | |
> | N | [Conversion] | [The success event] | [n] | [%] | [%] |

The skill checks three things about the definition:
- **Is the entry point right?** A funnel that starts at "all site visitors" answers a different question than one that starts at "users who clicked 'start checkout'." The denominator decides what the conversion rate means.
- **Are the steps in a real sequence?** If users can reach step 4 without passing step 3, the funnel isn't linear and step conversions will mislead. The skill flags non-linear paths.
- **Is each step a single, well-defined event?** A step defined vaguely ("engaged with the page") can't be diagnosed.

### Step 4 — Locate the biggest drop-offs

The skill ranks the leaks — not by raw size alone, but by size relative to what's reasonable for each step.

> **Drop-off ranking**
>
> | Rank | Between steps | Users lost | Step drop-off rate | Assessment |
> |------|--------------|-----------|-------------------|------------|
> | 1 | [Step A → Step B] | [n] | [%] | [Is this drop large for this kind of step, or expected? e.g. "a 60% drop from 'viewed pricing' to 'started signup' is high; for this step type, 30–40% is more typical" — stated as judgement, not a hard benchmark] |
> | 2 | … | | | |

Two things the skill insists on here:
- **Biggest leak ≠ biggest opportunity.** A 20% drop on a step that 100,000 users reach loses more people than a 60% drop on a step only 2,000 reach. The skill ranks by absolute users lost *and* notes where a high drop-off rate signals a step that's working badly relative to its nature.
- **Some drop-off is healthy.** Not every leak is a defect. Users who leave an upgrade funnel because the free tier already meets their needs aren't a problem to fix. The skill distinguishes leaks worth closing from natural qualification.

### Step 5 — Segment the drop-off

An aggregate funnel hides as much as it shows. The skill breaks the largest drop-offs down by the dimensions available:

> **Segmented drop-off at [the top leak]**
>
> | Segment dimension | Segment | Step conversion | vs aggregate | Signal |
> |-------------------|---------|----------------|--------------|--------|
> | Device | Mobile | [%] | [delta] | [e.g. "mobile converts 18pp worse here — the leak is concentrated on mobile"] |
> | Device | Desktop | [%] | [delta] | |
> | Source | [Paid / organic / referral] | [%] | [delta] | [e.g. "paid traffic drops harder — possible intent or landing mismatch"] |
> | New vs returning | New | [%] | [delta] | [e.g. "new users drop; returning users sail through — a first-time comprehension problem"] |
> | Cohort | [By signup date / plan / geography] | [%] | [delta] | |

Segmentation usually does one of two things: it **localises** the leak (it's a mobile problem, a paid-traffic problem, a new-user problem), which sharpens the hypotheses; or it reveals **Simpson's paradox**, where the aggregate trend reverses inside segments because the segment mix changed. The skill watches for both.

### Step 6 — Separate instrumentation gaps from real drop-off

This step is non-negotiable and comes before hypotheses, because an instrumentation gap and a real drop-off look identical in a funnel chart and demand opposite responses.

For each major leak, the skill runs these checks:

| Check | What it catches |
|-------|----------------|
| **Does the next event reliably fire?** | If the step-N+1 event is missing, broken, or fires late, users who actually converted look like they dropped. The "leak" is a tracking gap, not a behaviour. |
| **Is the drop suspiciously total?** | A near-100% drop at one step usually means the next event isn't firing at all, not that every user left. |
| **Did the drop appear exactly when something shipped?** | A leak that opened the day a release went out is often a tracking regression from that release, not a sudden change in user behaviour. |
| **Do the step counts reconcile?** | If more users reach step N+1 than step N, or the numbers don't add up, the events are double-firing, mis-ordered, or scoped to different populations. |
| **Is the event scoped to the right population?** | If step 1 counts all sessions but step 2 counts only logged-in users, the drop is partly an artefact of the denominator changing. |

> ⚑ **Confirm the tracking before diagnosing the behaviour.** The most common false diagnosis is treating an unfired event as a user who left. If a leak fails these checks, the first action is to fix the instrumentation and re-measure — not to redesign a step that may be working fine. The skill marks any leak it can't clear as **"suspected instrumentation"** and holds it out of the behavioural hypotheses until the tracking is confirmed.

### Step 7 — Generate ranked hypotheses for why

For each real (instrumentation-cleared) leak, the skill generates competing hypotheses for the cause, drawing on the segmentation and any qualitative inputs, and ranks them.

> **Leak: [Step A → Step B], [% drop], concentrated in [segment if localised]**
>
> | Rank | Hypothesis for the cause | Supporting evidence | How to confirm |
> |------|-------------------------|--------------------|----------------|
> | 1 | [A specific, falsifiable cause — e.g. "the verification step asks for information users don't have to hand, so they leave to find it and don't return"] | [What points here — e.g. "mobile-concentrated, session recordings show users pausing on that field, support tickets mention it"] | [The cheapest test — e.g. session replays, a usability test, or a controlled experiment removing the field] |
> | 2 | [A different cause — e.g. "the step loads slowly on mobile and users abandon before it renders"] | [Evidence] | [Test] |
> | 3 | [e.g. "the step is fine; this drop is healthy qualification — users realise the product isn't for them"] | [Evidence] | [Test] |

The discipline: **more than one hypothesis per leak, always.** A single hypothesis is a guess wearing a confidence costume. Forcing competing explanations — including the "this drop is actually fine" hypothesis — keeps the team from fixing the wrong thing. Hypotheses are ranked by how well the current evidence supports them, with the cheapest confirming test named for each.

### Step 8 — Prioritise the next steps

The skill turns the diagnosis into an ordered action list — what to fix, what to test, what to instrument.

> **Prioritised next steps**
>
> | Priority | Action | Type | Addresses | Effort | Expected impact | Confidence |
> |----------|--------|------|-----------|--------|----------------|------------|
> | 1 | [e.g. "Fix the step-3 event that isn't firing on mobile"] | Instrumentation | [The suspected-instrumentation leak] | [Low] | [Reveals the true drop] | [High] |
> | 2 | [e.g. "Run an experiment removing the upfront verification field"] | Experiment | [Leak 1, hypothesis 1] | [Med] | [High if confirmed] | [Med] |
> | 3 | [e.g. "Ship a copy change clarifying the next step"] | Fix | [Leak 2, hypothesis 1] | [Low] | [Med] | [Low — test if cheap] |

Prioritisation logic, stated plainly:
- **Instrumentation fixes come first** when a leak is unconfirmed — you can't prioritise a leak you can't yet measure.
- **High-confidence, low-effort fixes** ship directly.
- **High-impact, uncertain hypotheses** become experiments — handed to `experiment-designer` to test properly rather than shipped on a hunch.
- **Low-confidence guesses** are not built; they're cheaply tested or parked.

### Step 9 — Request outputs

- *"Give me the full diagnosis"* — complete diagnosis in `.md`
- *"Give me the next-steps list"* — just the prioritised actions, for planning
- *"Give me the AI-ready .md"* — structured output for `experiment-designer` and `metrics-review-writer`

---

## Output format

```markdown
# Funnel diagnosis — [Funnel name]
[Date] · Analyst: [Name] · Window: [Period] · Population: [Who enters]

---

## The conversion question

[The single question this funnel answers, and the overall conversion rate.]

---

## The funnel

| # | Step | Count | Step conversion | Cumulative |
|---|------|-------|----------------|-----------|
| 1 | [Entry] | [n] | — | 100% |
| … | | | | |

---

## Where users drop

| Rank | Between steps | Users lost | Drop rate | Assessment |
|------|--------------|-----------|-----------|------------|
| 1 | [A → B] | [n] | [%] | [Large/expected] |

---

## Who drops (segmentation)

[The top leak broken down — the segment(s) where the drop concentrates, or a note that it's uniform.]

---

## Real drop-off vs instrumentation

| Leak | Verdict | Note |
|------|---------|------|
| [A → B] | [Confirmed real / Suspected instrumentation] | [What the checks showed] |

---

## Why (ranked hypotheses)

### Leak: [A → B]
| Rank | Hypothesis | Evidence | How to confirm |
|------|-----------|----------|----------------|
| 1 | [Cause] | [Evidence] | [Test] |

---

## What to do next

| Priority | Action | Type | Addresses | Effort | Impact | Confidence |
|----------|--------|------|-----------|--------|--------|-----------|
| 1 | [Action] | [Fix/Experiment/Instrumentation] | [Leak] | [E] | [I] | [C] |

---

## What this diagnosis does not establish

- [Explicit limits — e.g. "causes are hypotheses, not confirmed; the top two need an experiment to confirm," "no segmented data for source, so source effects are unknown"]
```

---

## Bias guards

**Fixing the biggest bar without confirming the cause**
If a fix is being proposed for the largest drop-off before its cause has been confirmed, the skill flags that the leak's size tells you where to look, not what's wrong. The cause still has to be diagnosed.

**Instrumentation gap read as user behaviour**
If a leak hasn't passed the instrumentation checks, the skill will not let it into the behavioural hypotheses. An unfired event is the single most common false diagnosis in funnel work.

**Single-hypothesis tunnel vision**
If only one explanation is on the table for a leak, the skill generates competing alternatives — including the possibility that the drop is healthy qualification — before any of them is acted on.

**Aggregate hiding the real story**
If the diagnosis rests on aggregate numbers when segmented data is available, the skill pushes to segment — a flat aggregate funnel routinely hides one segment failing badly. If segmented data isn't available, this is named as a limitation.

**Simpson's paradox**
If the aggregate trend and the segment-level trends point in opposite directions, the skill flags it — a shift in the segment mix can reverse the apparent direction of conversion and lead to exactly the wrong fix.

**Treating natural qualification as a defect**
If a drop is being framed as a problem when it may be healthy filtering (users self-selecting out because the product genuinely isn't for them), the skill names the alternative so effort isn't spent forcing through users who shouldn't convert.

**Drop rate without absolute numbers**
If leaks are ranked by percentage drop alone, the skill re-ranks by absolute users lost too — a high drop rate on a low-traffic step can be a smaller opportunity than a modest drop on a high-traffic one.

---

## Data threshold warning

If the funnel data is sparse — small counts at the steps in question — the skill will display:

> **Low-volume funnel**
> The step counts in the leaks under examination are small enough that the conversion rates are noisy — a few users moving either way would shift them materially. Treat the drop-off rates as directional, not precise, and confirm any pattern over a longer window or larger sample before investing in a fix.

If only aggregate data is available, the skill will display:

> **Aggregate-only data**
> Without segmentation (device, source, cohort, new vs returning), the diagnosis can locate where users drop but not who is dropping or why — and an aggregate funnel commonly hides a single segment failing. The hypotheses will be broader and lower-confidence as a result. Segmenting the data would sharpen the diagnosis considerably.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

When pushing to a work tracker, I can create a ticket per prioritised next step — instrumentation fixes, experiments to design, and direct fixes — tagged by the leak they address, ready to drop into the backlog.

---

## What this skill does not do

- It does not confirm causes. It generates and ranks hypotheses for why drop-offs happen — confirming them requires the tests it names (experiments, usability sessions, session replays).
- It does not design the experiments. Where a hypothesis warrants a controlled test, that goes to `experiment-designer`.
- It does not fix the instrumentation. It detects suspected tracking gaps and flags them; engineering fixes them and the funnel is re-measured.
- It does not pull the data. It works with the funnel data you provide; it can't query your analytics platform.
- It does not replace qualitative research. The strongest diagnoses pair the numbers with session recordings, support tickets, or user conversations — the skill uses these when provided and notes when their absence limits confidence.

---

## Quality checklist

Before acting on the diagnosis, confirm:

- [ ] The funnel's entry point and conversion question are precisely defined — the denominator is right
- [ ] Each step is a single, well-defined event in a real sequence — non-linear paths are flagged
- [ ] Drop-offs are ranked by absolute users lost as well as drop rate
- [ ] The largest leaks have been segmented — or aggregate-only is named as a limitation
- [ ] Every major leak has passed the instrumentation checks, or is marked suspected-instrumentation and held back
- [ ] Each real leak has more than one ranked hypothesis, including the "this drop is healthy" option where plausible
- [ ] Each hypothesis names the cheapest test that would confirm it
- [ ] Next steps are prioritised by impact, effort, and confidence — instrumentation fixes first where leaks are unconfirmed
- [ ] The diagnosis states clearly what it has not established

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `experiment-designer` — the ranked hypotheses for a leak become the input to a controlled experiment that confirms or kills the cause
- `metrics-review-writer` — the funnel's behaviour, the leaks, and the planned actions become a section in the next metrics review
- `hypothesis-developer` — if a leak points to a deeper problem with who the product serves or what they need, that reframes a problem hypothesis upstream
