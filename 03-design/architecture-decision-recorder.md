---
name: architecture-decision-recorder
stage: Design
activity: Document architecture decisions
version: 1.0
tone: Analyst — precise, structured, technically rigorous
outputs: Architecture Decision Record (ADR) in MADR format + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# architecture-decision-recorder

A skill for producing a structured Architecture Decision Record (ADR) for a single architecture decision. Uses the MADR (Markdown ADR) format. Takes the decision context, options considered, chosen option, rationale, and consequences — and produces a complete, version-controlled ADR. Flags when a new decision appears to contradict or supersede a previous one if prior ADRs are provided. Designed to be run once per decision.

---

## Purpose

Architecture decisions get made in meetings and lost in email threads. Six months later, no one remembers why the async event pattern was chosen over a synchronous API, why the database schema was structured that way, or what alternatives were considered before committing to the current approach. When the original context is gone, the decision looks arbitrary — and gets relitigated, often expensively.

An ADR captures the decision at the moment it is made: what the situation was, what options were on the table, what was chosen, and why. It does not need to be long. It needs to be honest — including about the consequences and what becomes harder as a result of the decision.

This skill produces one ADR per run. Run it once per significant architecture decision, while the context is still fresh.

---

## When to use

Use this skill whenever a significant architecture decision is made during solution design — technology choices, integration patterns, data models, deployment approaches, security mechanisms. "Significant" means: if a new engineer joined the team in six months and asked "why is it done this way?", there should be a document that answers.

Also use it to record decisions made earlier in delivery that were never documented — for example, an architecture option confirmed by a technical proof-of-concept.

Do not use this skill for implementation decisions that can be inferred from the code itself (function naming, variable types, local code structure). Those belong in code comments.

---

## Accepted input formats

**1. Previous ADRs (optional — for contradiction checking)**
If previous ADRs exist for this initiative, paste them. The skill will check whether the new decision contradicts or supersedes any prior decision and flag this before producing the ADR.

**2. Proof-of-concept findings (optional)**
If the decision being recorded was informed by POC results, providing the findings gives the skill the context to populate the ADR accurately — particularly the options considered and the rationale sections.

**3. System context map (optional)**
Provides the system boundary and container structure as context for the decision.

**4. Description of the decision**
Describe the decision in plain language — what was decided, why the decision needed to be made, what alternatives were considered, and what the consequences are. The skill will ask structured questions if any of these are missing.

---

## How to use

### Step 1 — Provide inputs
Paste any previous ADRs and upstream outputs, or describe the decision. The skill reads everything before responding.

### Step 2 — Provide previous ADR context (if applicable)

> **Have any ADRs already been produced for this initiative?**
>
> If yes: paste them now. The skill will review them before producing the new ADR and flag any contradictions or supersessions.
>
> If no: the skill proceeds without checking for contradictions. You can add previous ADRs later — the skill can re-run the contradiction check if they are provided.

### Step 3 — Confirm decision context

The skill asks structured questions to fill any gaps before producing the ADR:

> **Decision context — please confirm or fill in**
>
> 1. **What decision was made?** [One clear statement — e.g. "Use a managed message queue for async event delivery between the order submission API and the fulfilment service"]
>
> 2. **What situation prompted this decision?** [The context that made this decision necessary — e.g. "The fulfilment service cannot handle synchronous API calls at the volume required during peak periods. A decoupled async pattern is needed to prevent order submission failures when the fulfilment service is under load."]
>
> 3. **What status should this ADR have?**
>    - **Proposed** — decision is being considered but not yet confirmed
>    - **Accepted** — decision has been made and is being implemented
>    - **Deprecated** — decision was once accepted but is no longer relevant
>    - **Superseded** — decision has been replaced by a newer decision (provide the ADR number of the superseding decision)
>
> 4. **What options were considered?** [List the alternatives that were evaluated before choosing this option. At minimum two options, including the chosen one.]
>
> 5. **Why was this option chosen over the others?** [The rationale — what made this option better than the alternatives for this specific situation]
>
> 6. **What are the consequences?** [What becomes easier, what becomes harder, and what is now constrained as a result of this decision]

### Step 4 — Contradiction check (if previous ADRs provided)

If previous ADRs were provided, the skill reviews them and flags any conflicts before producing the new ADR:

> **Contradiction check**
>
> Reviewing [n] previous ADRs...
>
> | Previous ADR | Conflict? | Detail |
> |-------------|-----------|--------|
> | [ADR title] | ✓ No conflict | — |
> | [ADR title] | ⚠ Potential conflict | [e.g. "ADR-003 specified synchronous API integration with the fulfilment service. This decision moves to async. If accepted, ADR-003 should be marked as Superseded by this ADR."] |
>
> Resolve conflicts before finalising. If this decision supersedes a previous one, the previous ADR will note the supersession in its status.

### Step 5 — Review the ADR draft

The skill produces a draft ADR for review. You can:
- Adjust any section
- Add an option that was considered but not captured
- Strengthen the rationale with additional reasoning
- Add a consequence the skill missed

### Step 6 — Request outputs

- *"Give me the ADR"* — complete ADR in MADR format `.md`
- *"Give me the AI-ready .md"* — structured output for carry-forward
- *"Give me both"*

---

## Output format — ADR (MADR format)

```markdown
# ADR-[nnn] — [Decision title]

**Date:** [YYYY-MM-DD]
**Status:** Proposed / Accepted / Deprecated / Superseded by ADR-[nnn]
**Deciders:** [Name(s) / role(s) of who made this decision]
**Technical area:** [e.g. Integration / Data / Infrastructure / Security / Front-end]

---

## Context and problem statement

[A clear description of the situation that made this decision necessary. Written so that someone with no prior knowledge of the initiative can understand why a decision was needed. Plain language — no assumed context.

Include:
- What the system needs to do that prompted this decision
- Any constraints that shaped the decision space (technical, regulatory, timeline, cost)
- What happens if the decision is not made]

---

## Decision drivers

[The criteria that mattered most when evaluating options. List 3–5. These are the things the options were measured against.]

- [Driver 1 — e.g. "Decoupling — the order submission flow must not fail if the fulfilment service is temporarily unavailable"]
- [Driver 2 — e.g. "Reliability — message delivery must be guaranteed; no events can be silently dropped"]
- [Driver 3 — e.g. "Operational simplicity — the pattern must be maintainable by the current engineering team without specialist event streaming expertise"]
- [Driver 4]

---

## Options considered

### Option 1 — [Option name] ✓ Chosen

**Description:**
[What this option involves — technically specific enough to be unambiguous]

**Pros:**
- [Pro 1 — linked to a decision driver where possible]
- [Pro 2]

**Cons:**
- [Con 1]
- [Con 2]

---

### Option 2 — [Option name]

**Description:**
[What this option involves]

**Pros:**
- [Pro 1]

**Cons:**
- [Con 1 — why this was the deciding factor against this option]
- [Con 2]

---

### Option 3 — [Option name] *(if applicable)*

[Same structure]

---

## Decision

**We will [chosen option].**

[A concise, unambiguous statement of what has been decided. Present tense. One or two sentences — no hedging. E.g. "We will use a managed message queue for async event delivery between the order submission API and the fulfilment service. Events will be published on submission confirmation and consumed by the fulfilment service worker."]

---

## Rationale

[Why this option was chosen over the alternatives — explicitly linking back to the decision drivers.

This section should be honest about trade-offs. If the chosen option has weaknesses, say so and explain why the pros outweigh them for this specific situation. "We chose this because it was easiest" is a legitimate rationale if it is true and the trade-offs are acknowledged.]

- [Rationale point 1 — e.g. "Option 1 directly addresses Driver 1 (decoupling) — the order submission flow is not blocked if the fulfilment service is down"]
- [Rationale point 2 — e.g. "Option 2 was rejected because synchronous calls create a direct dependency on fulfilment service availability — which the POC confirmed is a reliability risk at peak volume"]
- [Rationale point 3]

---

## Consequences

**What becomes easier:**
- [Consequence 1 — e.g. "Order submission can be developed and tested independently of the fulfilment service"]
- [Consequence 2]

**What becomes harder:**
- [Consequence 1 — e.g. "End-to-end tracing across the async boundary requires additional observability instrumentation — order event IDs must be propagated through the message payload"]
- [Consequence 2]

**What is now constrained:**
- [Constraint 1 — e.g. "Any future integration with the fulfilment service must use the same async event pattern — synchronous direct access is explicitly excluded"]
- [Constraint 2]

---

## Related decisions

| ADR | Relationship |
|-----|-------------|
| [ADR-nnn] — [Title] | [Superseded by this decision / Informed this decision / Conflicts with — see note] |

---

## Revision history

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 1.0 | [Date] | [Author] | Initial ADR |
```

---

## Bias guards

**Hindsight rationalisation**
ADRs written after a decision is already implemented tend to rationalise the outcome rather than document the reasoning. If the skill detects that the decision is described in past tense and the implementation is already underway, it will flag this and ask for honest documentation of the options that were actually considered — not a post-hoc justification of the result.

**Single-option ADRs**
An ADR with only one option considered is not a decision record — it is an announcement. The skill requires at least two options before producing the ADR. If only one option was genuinely considered, the rationale must explain why alternatives were not evaluated.

**Vague consequences**
"Things will be more complex" is not a consequence. The skill requires specific, actionable consequences — what specifically becomes harder, and what is constrained. Vague consequences are flagged and the skill will ask for specifics.

**Status ambiguity**
A decision that is "proposed" is not the same as one that is "accepted." The skill requires the status to be confirmed and will flag if an ADR is marked Accepted for a decision that has not yet been confirmed with the relevant stakeholders.

---

## What this skill does not do

- It does not make the architecture decision. It records the decision the team has made.
- It does not validate the technical correctness of the decision. That is the engineering team's responsibility.
- It does not replace a formal architecture review board process. It produces the document that goes into that process.
- It does not produce API contracts, system diagrams, or NFR documents. Those are separate skills.

---

## Quality checklist

Before marking the ADR as Accepted, confirm:

- [ ] The context section is readable by someone with no prior knowledge of the initiative
- [ ] At least two options were considered — the chosen option has been compared to a genuine alternative
- [ ] The rationale links explicitly to the decision drivers — "we chose this because" is followed by a reason
- [ ] Consequences include both what becomes easier and what becomes harder — no decision has only positive consequences
- [ ] If this decision supersedes a previous ADR, the previous ADR is updated to reflect Superseded status
- [ ] Deciders are named — the decision has an owner
- [ ] Status is Accepted only if the decision has been confirmed with the relevant technical stakeholders

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- Subsequent `architecture-decision-recorder` runs — provide this ADR as a previous decision for contradiction checking
- `nfr-definer` — architecture decisions often constrain NFRs (e.g. an async pattern affects reliability and observability requirements)
- `story-writer` — consequences that require engineering stories (e.g. "end-to-end tracing instrumentation") can be carried into the backlog
