---
name: metrics-review-writer
stage: Measure
activity: Produce a periodic metrics review or scorecard
version: 1.0
tone: Analyst — precise, dry, evidence-only
outputs: Scorecard table + narrative summary + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# metrics-review-writer

A skill for turning a set of metric values into a periodic review — a scorecard and a narrative — that reads each number as a trend rather than a snapshot, separates signal from noise, attributes movement to causes, and tailors the same review to different audiences.

---

## Purpose

Most metrics reviews are recitations. A grid of numbers, each one a single value with no context, read aloud in a meeting where nobody can tell whether 4.2% is good, bad, or unchanged. The number that moved 30% gets the same line as the number that moved 0.3%, and the movement that is pure noise gets the same attention as the movement that is a real shift. By the time anyone asks "why did that change?", the meeting is over.

This skill produces a review that does the analytical work before the meeting. It reads each metric against its prior period, its target, and its forecast — so a value is never presented alone. It separates movement that is signal from movement that is within normal variation. It attributes changes to causes — launches, seasonality, known incidents — rather than leaving them unexplained. And it structures the output in tiers, so the headline is readable in ten seconds and the detail is there for whoever needs it.

It does not invent the metric set or define the metrics. It consumes definitions that already exist and reports against them.

---

## When to use

Use this skill when:
- You are running a periodic metrics review — weekly, monthly, or quarterly — and need a scorecard plus a narrative rather than a wall of numbers
- You have current values for a defined metric set, along with prior-period values and ideally targets or forecasts
- You need to present the same set of results to more than one audience — an exec brief and a team-level detail view, for example
- A metric has moved and you need to assess whether the movement is signal or noise before anyone acts on it

Do not use this skill to define which metrics matter. That is `success-metric-definer`. This skill reports against metrics that are already defined — it does not select them.

Do not use this skill to diagnose a single conversion drop in depth. That is `funnel-diagnoser`. This skill surfaces that a metric moved and attributes it at a summary level; the deep diagnosis is a separate piece of work whose findings this review can consume.

---

## Accepted input formats

**1. Current metric values (required)**
Paste or upload the current values for the metric set being reviewed. Any format — a table, a list, a pasted dashboard export, a spreadsheet. Label each metric and its value for the period under review.

**2. Prior-period values (required for trend reading)**
Provide the same metrics for the prior period (last week, last month, same quarter last year — whatever the comparison basis is). Without these, the skill can only report snapshots and will flag that the review is non-comparative. Where multiple prior periods are available, provide them — a single prior point cannot distinguish a trend from a blip.

**3. Targets and forecasts (optional but recommended)**
If targets or forecasts exist for any metric, provide them. The skill reads each metric against target and forecast as well as against the prior period. Where these come from a `success-metric-definer` AI-ready `.md`, provide that file — the definitions, go/no-go thresholds, and guardrail designations are read directly.

**4. Known causes and events (optional)**
Provide anything that explains movement: launch dates, marketing pushes, incidents, seasonality notes, pricing changes, external events. The skill uses these to attribute movement rather than leaving it unexplained. If a `funnel-diagnoser` or `experiment-analyser` finding is available for any metric, provide it — the attribution for that metric is taken from the diagnosis rather than inferred.

**5. Audience (optional — asked if not stated)**
State who the review is for. If more than one audience, the skill produces a tailored version per audience from the same underlying analysis.

---

## How to use

### Step 1 — Provide your inputs
Paste or upload current values, prior-period values, and any targets, forecasts, or known causes. The skill reads everything before responding.

### Step 2 — Confirm review context

> **Review context — please confirm or correct**
>
> - **Period under review:** [e.g. Week of [date] / [Month] / Q[n]]
> - **Comparison basis:** [vs prior week / vs prior month / vs same period last year — inferred from inputs]
> - **Metrics in set:** [List inferred from inputs]
> - **Targets available:** [Yes — for which metrics / No]
> - **Forecasts available:** [Yes — for which metrics / No]
> - **Known causes provided:** [List of launches/events/incidents inferred, or None]
> - **Upstream definitions available:** [success-metric-definer .md / None]
> - **Audience(s):** [Exec brief / Team detail / Both — ask if not stated]
>
> Confirm with *"looks right"* or correct any field before the skill proceeds.

### Step 3 — Confirm the noise threshold

Before reading movement as signal, the skill needs to know what counts as normal variation for this metric set.

> **Noise threshold — please confirm**
>
> Movement smaller than normal week-to-week (or period-to-period) variation should not be read as signal. For each metric, the skill needs a sense of normal variation. Provide whichever you have:
> - A stated control limit or expected variance per metric, or
> - Enough prior periods for the skill to estimate normal variation itself, or
> - A blanket rule (e.g. "treat moves under 2% as noise") if nothing more precise exists.
>
> Where none of these is available, the skill will mark movement as *unclassified* rather than calling it signal, and say so.

### Step 4 — Review the scorecard and narrative
The skill produces the scorecard table and the narrative summary. You can:
- Ask for a metric's movement to be re-read against a different comparison basis
- Correct an attribution, or supply a cause the skill did not have
- Adjust the noise threshold for a specific metric
- Request a different audience version

### Step 5 — Request outputs
- *"Give me the scorecard"* — the table on its own
- *"Give me the narrative"* — the written summary
- *"Give me the exec version"* / *"the team version"* — the audience-tailored review
- *"Give me the AI-ready .md"* — structured output for carry-forward
- *"Give me everything"*

---

## Output format — scorecard

The scorecard reads each metric on one row, never as a bare value. Every number appears next to what it should be measured against.

| Metric | Current | Prior | Δ vs prior | vs target | vs forecast | Movement | Status |
|--------|---------|-------|-----------|-----------|-------------|----------|--------|
| [Metric name] | [Value] | [Value] | [+X% / +X pp] | [On / Above / Below — by how much] | [Ahead / Behind / On] | Signal ▲ / Signal ▼ / Noise / Unclassified | ● On track / ◐ Watch / ○ Off track |

Column definitions:
- **Δ vs prior** — change against the comparison basis, expressed in the metric's own unit (percentage or percentage points, stated so the two are never confused).
- **vs target** — where the metric sits against its target, with the gap quantified. Blank where no target exists.
- **vs forecast** — where the metric sits against what was forecast for this period. Blank where no forecast exists.
- **Movement** — whether the change is signal (a real shift beyond normal variation), noise (within normal variation), or unclassified (no basis to judge). Direction arrows are applied only to signal.
- **Status** — a roll-up judgement: on track against target/forecast, worth watching, or off track. Status reflects the trend, not the single value — a metric below target but climbing toward it is not treated the same as one below target and falling.

A metric is never shown with only one comparison populated when more are available. If a metric has a target and a forecast and a prior value, all three appear.

---

## Output format — narrative summary

The narrative is tiered. A reader who stops after the headline should still have the truth; a reader who continues gets the detail.

---

### Headline

[One paragraph. The single most important thing the period's numbers show, stated plainly. Leads with the strongest real movement — signal, not noise. If the set is broadly flat, says so rather than manufacturing a story. Written for someone who will read nothing else.]

---

### Key metrics

The metrics that matter most this period — the ones tied to primary outcomes, plus any that moved with real signal. Each is read as a trend, with the movement attributed.

**[Metric name] — [Signal ▲ / Signal ▼ / Stable]**
[Current value, read against prior, target, and forecast. What moved and by how much. The attributed cause — launch, seasonality, known event, or "no identified cause" where the movement is real but unexplained. Whether the movement is expected to persist or revert.]

[Repeat for each key metric.]

---

### Watch list

Metrics that are not yet off track but are trending toward it, or where the signal is ambiguous and one more period will confirm or clear it.

- [Metric] — [Why it is on the watch list. What would move it from watch to off track. What to look for next period.]
- [Metric] — [...]

A metric belongs on the watch list when the trend is adverse but the threshold has not been crossed, or when movement is borderline between signal and noise. The point of the watch list is to name the thing before it becomes a problem, not after.

---

### Noise, not signal

Movement that looks notable but sits within normal variation, named explicitly so it does not get acted on.

- [Metric] — moved [X%], within normal variation of [±Y%]. Not a signal. No action warranted on this movement alone.

Do not omit this section. The most common failure in a metrics review is treating noise as signal — reacting to a number that was always going to wobble. Naming the noise is as important as naming the signal.

---

### Recommended actions

Specific actions, tied to the metrics that warrant them. Not generic.

- [Action — tied to a specific metric and its movement. E.g. "Investigate the [metric] drop — it is signal, not noise, and no cause has been attributed. Hand to funnel-diagnoser if it is a conversion step."]
- [Action]

In a flat period with no signal, this section says so rather than inventing work. Not every review produces actions, and a review that always does is not being honest about noise.

---

## Tailoring to audience

The same underlying analysis is rendered differently per audience. The numbers and their reading do not change between versions — the depth and framing do.

**Exec brief**
- Headline plus the three to five metrics tied to primary outcomes and OKRs.
- Status roll-ups, not full comparison tables.
- Attribution stated in one line per metric — the cause, not the mechanism.
- The watch list, condensed to the items that carry business risk.
- Recommended actions that require a decision or escalation. Routine team actions are omitted.

**Team detail**
- The full scorecard, every metric, every comparison column.
- Attribution with the mechanism, not just the cause.
- The complete watch list and the noise section in full.
- All recommended actions, including the routine ones the team owns.

When both are requested, the skill produces both from one analysis and notes that they are consistent — the exec version is a strict subset of the team version, never a different story told two ways.

---

## Bias guards

**Snapshot reading**
A metric presented as a single value, with no comparison, invites a wrong read. The skill refuses to present a bare number where a comparison is available — every value appears against prior, target, or forecast. Where no comparison exists at all, it says so rather than letting the snapshot stand as if it were a trend.

**Noise mistaken for signal**
Movement within normal variation is the most over-reacted-to thing in any review. The skill classifies movement against a noise threshold before calling it signal, and maintains a dedicated section for movement that looks notable but is not. A move is not signal because it is large — it is signal because it exceeds normal variation.

**Single-period trend illusion**
A change from one period to one prior period is not a trend. Where only a single prior point is available, the skill marks trend reads as provisional and notes that a direction cannot be confirmed from two points. It asks for more prior periods rather than asserting a trajectory it cannot support.

**Unattributed movement passed off as understood**
A metric that moved for an unknown reason is not the same as a metric that moved for a known one. The skill attributes movement to a cause only where a cause is provided or strongly implied by timing, and marks the rest as "no identified cause" rather than inventing a plausible-sounding explanation. A confident-sounding attribution with no basis is worse than an honest "we don't know yet".

**Attribution by coincidence**
A launch in the same period as a metric move is not proof the launch caused the move. The skill notes correlation in timing but does not assert causation without a mechanism or a controlled comparison. Where attribution genuinely requires a controlled read, it points to `experiment-analyser` rather than claiming the credit.

**Target gaming the status**
Status is read against the trend, not gamed to look green. A metric below target but improving is not marked "on track"; a metric above target but deteriorating is not left unflagged. The skill reports the direction honestly even when the level is comfortable.

**Cherry-picked comparison basis**
Choosing the comparison that flatters (vs forecast when forecast was sandbagged; vs same period last year when last year was anomalous) distorts the read. The skill uses a single declared comparison basis for the whole review and notes where a metric's story changes materially under a different basis, rather than silently picking the favourable one per metric.

---

## Data threshold warning

If prior-period values are not provided for the metric set, the skill will display:

> **Non-comparative review**
> No prior-period values have been provided. Without them, this review can only report current values as snapshots — it cannot read trend, classify movement as signal or noise, or assess direction against forecast. Snapshots are the weakest form of metrics review and routinely lead to over-reaction to numbers that were always going to vary. Provide prior-period values — ideally more than one — before treating any movement in this review as meaningful.

The skill will produce the snapshot scorecard. Every movement column will be marked unavailable, and the limitation will be repeated in the headline.

If only a single prior period is available, the skill will run but mark all trend reads as provisional and note that a two-point comparison cannot distinguish a trend from a blip.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not define the metric set or the metrics. That is `success-metric-definer`.
- It does not diagnose a conversion or funnel drop in depth. It surfaces and attributes at a summary level; the deep diagnosis is `funnel-diagnoser`.
- It does not establish causal attribution for an experiment. It reports the result; the controlled read is `experiment-analyser`.
- It does not set targets or forecasts. It reads against the ones provided.
- It does not decide what to do about an off-track metric. It produces the review the team uses to decide.
- It does not replace human judgement on what matters. The scorecard structures the read; the PM owns the call.

---

## Quality checklist

Before sharing the review, confirm:

- [ ] Every metric is read against at least one comparison — no bare snapshots where a comparison was available
- [ ] Movement is classified as signal, noise, or unclassified — not all movement is treated as signal
- [ ] The noise section is populated — movement within normal variation is named, not acted on
- [ ] Attribution is provided only where there is a basis — unexplained movement is marked as such, not invented
- [ ] Status reflects the trend, not the single value — improving-below-target and deteriorating-above-target are distinguished
- [ ] A single comparison basis is used across the review — not cherry-picked per metric
- [ ] The headline leads with real signal, not the largest number
- [ ] Where both audience versions exist, the exec version is a subset of the team version — not a different story

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `funnel-diagnoser` — any metric flagged as off-track signal at a conversion or funnel step is handed over for deep diagnosis
- `experiment-analyser` — where attribution for a movement requires a controlled read rather than timing correlation
- `retro-synthesiser` — the period's signal findings feed a post-period retrospective, where movement becomes learning and owned action
- The next `metrics-review-writer` run — this review's current values become the prior-period values for the following period, and its watch list becomes the things to confirm or clear
