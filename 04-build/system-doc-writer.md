---
name: system-doc-writer
stage: Build
activity: Write system and architecture docs
version: 1.0
tone: Technical — structured, audience-aware, durable
outputs: System documentation (.md + .docx) — system overview, component descriptions, integration map, data flows, constraints
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# system-doc-writer

A prompt for producing system and architecture documentation that engineers, architects, and technical leads can actually use — not a diagram dump or a wiki graveyard. Takes upstream technical artefacts and produces structured documentation covering what the system does, how it is built, what it connects to, and what constraints govern it.

---

## Purpose

System documentation has two failure modes. Written too early, it describes the intended architecture and becomes obsolete when the build diverges from the plan. Written too late, it is written from memory by someone who has already context-switched and is missing half the decisions. Written never, which is the most common case.

The right time is at the end of delivery — when the system as built is stable and before the team disperses. This skill captures it at that point: what was built, how it works, what it depends on, and what the non-obvious decisions were. The result is a document that serves as an onboarding reference for new engineers, a technical input for future initiatives, and an operational resource for anyone maintaining or extending the system.

---

## When to use

Use this skill during or after the build, once the core system is built and stable. It can also be used mid-build to document the architectural decisions made so far.

---

## Accepted input formats

1. `system-context-mapper` AI-ready `.md` — system components and boundaries
2. `architecture-decision-recorder` AI-ready `.md` — ADRs
3. `nfr-definer` AI-ready `.md` — non-functional requirements
4. `integration-spec-writer` output — integration specifications
5. `dependency-mapper` AI-ready `.md` — dependency landscape
6. `handoff-packager` AI-ready `.md` — engineering notes
7. Code descriptions, architecture diagrams described in text, or a plain description of the system

**Tell the skill:** Who is the primary audience (engineers on the team, new engineers onboarding, architects reviewing, or all of the above)?

---

## How to use

### Step 1 — Provide inputs and audience

Paste all available inputs and specify the primary audience.

### Step 2 — Document scope confirmation

> **What will be documented:**
> - System overview and purpose
> - Component map and responsibilities
> - Integration and dependency map
> - Data flows for key scenarios
> - Non-functional characteristics
> - Key architectural decisions (summary — full ADRs linked separately)
> - Known constraints and limitations
>
> Confirm, add, or remove sections before the document is produced.

### Step 3 — Review and request output

The skill produces the complete system document for review.

---

## Output format

```markdown
# System documentation — [System / initiative name]
[Date] · Version: [n] · Maintained by: [Team name]

---

## Overview

[2–3 paragraphs. What this system does, for whom, and why it exists. Written for an engineer encountering it for the first time — enough context to understand the decisions that follow.]

---

## System components

| Component | Responsibility | Technology | Owned by |
|-----------|---------------|-----------|---------|
| [e.g. "Orders API"] | [What it does] | [e.g. "Node.js / Express"] | [Team] |
| [e.g. "Payments integration layer"] | [What it does] | [e.g. "TypeScript service"] | [Team] |

### [Component name]

**Responsibility:** [What this component does — and explicitly what it does not do]
**Technology:** [Language, framework, runtime]
**Key dependencies:** [What it calls or reads]
**Non-obvious decisions:** [Why it was built this way — decisions that are not obvious from the code]
**Known limitations:** [What it cannot do, what it will fail on, what is not yet built]

---

## Integration map

| External system | Direction | What is exchanged | Integration spec |
|----------------|-----------|-------------------|-----------------|
| [e.g. "Payments provider"] | Outbound call | [Order total → payment authorization] | [Link to integration-spec-writer output] |
| [e.g. "Account service"] | Inbound read | [Account record — authenticated user] | [Link] |

---

## Key data flows

### [Flow name — e.g. "Order submission — Steps 1–4"]

[Numbered sequence describing the data flow — what triggers it, what each component does, what data moves between them, and what the outcome is]

1. User submits the checkout form → Orders API receives order data
2. Orders API validates the order against schema → sends to Payments integration layer
3. Payments integration layer calls the payments provider → receives authorization
4. Confirmation returned to Orders API → passed to frontend → displayed to user

**Error path:** [What happens if any step fails]

---

## Non-functional characteristics

| Characteristic | Target | Actual (if measured) | Notes |
|---------------|--------|---------------------|-------|
| Response time (P99) | [Target from nfr-definer] | [Measured] | |
| Availability | [Target] | [Measured] | |
| Throughput | [Target] | [Measured] | |

---

## Architectural decisions

Key decisions made during build — not the full ADR set, but the ones that affect how the system is maintained and extended.

| Decision | What was decided | Why | ADR reference |
|----------|-----------------|-----|--------------|
| [e.g. "Synchronous payment authorization at checkout"] | [Decision summary] | [Rationale] | [Link to ADR] |

---

## Constraints and limitations

| Constraint | Impact | Origin |
|-----------|--------|--------|
| [e.g. "Payments API rate limit: 3 calls/sec"] | [Impact on system behaviour under load] | [integration-spec-writer] |
| [e.g. "Account service read-only — no write access"] | [System cannot update account records directly] | [architecture-decision-recorder] |

---

## What is not in this system

[Explicit statement of what was descoped, deferred, or decided against — and where that work lives or will live]

---

## Related documentation

| Document | Description | Location |
|---------|-------------|---------|
| Integration specifications | Endpoint-level specs for all integrations | [Link] |
| Architecture decision records | Full ADR log | [Link] |
| Runbook | Operational procedures and failure responses | [Link] |
| API documentation | External-facing API docs | [Link] |
```

---

## Bias guards

**Documentation as aspiration**
System documentation that describes intended architecture rather than actual implementation creates a dangerous gap — the document says one thing, the system does another. This skill documents what was built, not what was planned. If the build diverged from the plan, that divergence should be documented.

**Audience mismatch**
Documentation written for architects is unreadable by new engineers. Documentation written for new engineers omits the depth architects need. The skill asks for audience before writing and calibrates accordingly.

---

## Data threshold warning

**If only a plain description is provided:** The documentation will be accurate at the level of the description but may miss implementation detail. For the most accurate system documentation, provide technical artefacts alongside the description.

---

## Integration options

**Workspace / wiki:** Import the `.docx` and publish as the canonical system reference page. Link from the initiative page and from related documentation (runbook, API docs, integration specs).

---

## What this skill does not do

- It does not produce API documentation for external consumers — use `api-doc-writer`
- It does not write operational runbooks — use `runbook-writer`
- It does not make architectural decisions — it documents decisions already made

---

## Quality checklist

- [ ] Overview is written for someone encountering the system for the first time
- [ ] Every component has a documented responsibility and a clear statement of what it does not do
- [ ] Every external integration is in the integration map with a link to its spec
- [ ] Non-obvious architectural decisions are documented with their rationale
- [ ] Known constraints and limitations are explicitly stated — not left for engineers to discover

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

System documentation feeds into:
- `runbook-writer` — component map and integration map inform operational procedures
- Future initiatives using this system — architecture and constraints are starting-point context for the next discovery cycle
- New engineer onboarding — system doc is the first technical read for anyone joining the team
