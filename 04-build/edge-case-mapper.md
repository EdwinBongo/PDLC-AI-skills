---
name: edge-case-mapper
stage: Build
activity: Define edge cases and error states
version: 1.0
tone: Analytical — systematic, exhaustive, implementation-ready
outputs: Edge case register (.md) — categorised states per screen with design and engineering implications, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# edge-case-mapper

A prompt for systematically surfacing every edge case and error state before a story enters a sprint. Takes the screen inventory and upstream artefacts, works through a structured taxonomy of failure modes, and produces a complete register that designers can use to design missing states, engineers can use to estimate and build, and QA can use to write test scenarios.

---

## Purpose

Edge cases get designed by accident. A screen gets designed for the happy path, the story gets picked up, and the error states emerge as questions mid-sprint: what happens when the API is slow? What does the empty state look like? What if the user has two accounts? By that point, the designer is context-switched, the engineer is blocked, and the sprint has a hole in it.

This skill runs the edge case exercise before any of that happens. It works through a consistent taxonomy — empty states, error states, loading states, permission and eligibility variations, data edge cases, and connectivity failures — and produces a register the whole team can work from. Designers know exactly what still needs to be designed. Engineers know what states to build. QA knows what to test.

---

## When to use

Use this skill during the build, after `story-writer` has produced the backlog and before stories containing complex screens are picked up. It is most valuable for screens with variable data, user-triggered actions, or API dependencies.

**Do not use this skill when:**
- Screens have no variable states (static content pages) — the register will be trivially short
- You have not yet run `story-writer` — edge cases should be mapped against confirmed stories

---

## Accepted input formats

**Ranked preference:**

1. `screen-state-mapper` AI-ready `.md` — screen inventory, state definitions, component mapping (primary input)
2. `story-writer` AI-ready `.md` — confirmed stories and acceptance criteria
3. `handoff-packager` AI-ready `.md` — per-screen engineering notes and open items
4. `user-profile-definer` AI-ready `.md` — user types and use cases that create variation
5. Pasted screen descriptions, design-tool links described in text, or a plain description of the screens in scope

---

## How to use

### Step 1 — Provide inputs

Paste all available inputs. The skill reads everything before responding.

### Step 2 — Screen inventory confirmation

The skill presents the screens it will work through, from the screen-state-mapper or the provided description.

> **Screens in scope for edge case mapping**
>
> | Screen | Confirmed states from screen-state-mapper | Key dependencies |
> |--------|------------------------------------------|-----------------|
> | S[nn] — [Name] | [States already defined] | [API, data, user type] |
>
> Confirm this list, add any screens that are missing, or remove screens that are static and don't need edge case mapping.

### Step 3 — Edge case taxonomy

For each screen, the skill works through six categories:

**1. Empty states**
What does the screen look like when there is no data to show? First-time users, users with no records, empty search results, cleared filters.

**2. Error states**
What happens when something goes wrong? API failure, validation failure, timeout, server error, data corruption.

**3. Loading states**
What does the screen show while waiting? Initial load, in-progress actions, long-running operations, partial load.

**4. Permission and eligibility variations**
What changes based on who the user is? Different account types, plan tiers, account statuses, regional differences, authenticated vs unauthenticated.

**5. Data edge cases**
What are the boundary conditions in the data? Very long names or text, missing optional fields, maximum values, minimum values, special characters, legacy data formats.

**6. Connectivity and session failures**
What happens when the connection drops, the session expires, or the user navigates away mid-task?

### Step 4 — Review and complete the register

The skill presents its initial register and asks:
- Are there any states in the register that are already designed and confirmed?
- Are there any edge cases specific to this product or user type that the taxonomy didn't surface?
- For each undesigned state: is this blocking (must be designed before the story is built) or non-blocking (can be designed in parallel)?

### Step 5 — Request outputs

- *"Give me the edge case register"* — full register in `.md`
- *"Give me the tracker-ready list"* — unresolved states formatted as sub-tasks
- *"Give me everything"*

---

## Output format

```markdown
# Edge case register — [Initiative name]
[Date] · Mapped by: [Role / name] · Stage: Build — pre-sprint

---

## Summary

| Screen | Total states | Already designed | Needs design | Blocking build |
|--------|-------------|-----------------|--------------|----------------|
| S[nn] — [Name] | [n] | [n] | [n] | [n] |
| **Total** | **[n]** | **[n]** | **[n]** | **[n]** |

---

## S[nn] — [Screen name]

### Already designed states
| State | Type | Notes |
|-------|------|-------|
| Default — data loaded | Default | Confirmed in screen-state-mapper |
| [State] | [Type] | |

### States requiring design
| State | Category | Description | Blocks build? | Owner |
|-------|----------|-------------|--------------|-------|
| Empty — no records | Empty state | User has no active records. What does the screen show? Is there a CTA? | Yes — S[nn] story cannot be built without this state | Designer |
| API timeout — pricing call | Error state | Pricing API does not respond within [n]s. Screen must show an error and offer a retry path. Does not show stale data. | Yes | Designer |
| Loading — pricing in progress | Loading state | Pricing call in flight. Show skeleton or spinner? How long before timeout state is triggered? | Yes | Designer |
| Localised user — translated label requirements | Permission / eligibility | Translated labels and copy required for the locale. Are these confirmed? | Yes — localisation requirement | UX writer / Designer |
| Display name exceeds 60 characters | Data edge case | Overflow behaviour — truncate, wrap, or resize? | No — can be designed in parallel | Designer |
| Session expired mid-checkout | Connectivity / session | User's session expires on Step 3. Where do they go? Do they lose their progress? | Yes | Designer + Engineering |

---

[Repeat for each screen]

---

## Unresolved states — tracker sub-tasks

For import as sub-tasks on the relevant story.

| Story ref | State | Type | Blocking? |
|-----------|-------|------|-----------|
| [Story ID] | [State name] | [Category] | [Yes / No] |
```

---

## Bias guards

**Happy path dominance**
Designers and PMs naturally focus on the state the user is intended to reach. This skill explicitly requires every category to be worked through for every screen — the taxonomy is not optional.

**"We'll handle it in engineering"**
Error states decided by engineers without a design brief produce inconsistent, off-brand error experiences. Every error state in this register should have a designer owner, not be left to engineering discretion.

**Eligibility variation blindspot**
The same screen often behaves differently based on region, account type, or status. These variations are easy to miss in a happy-path design review. The permission and eligibility category specifically prompts for these.

---

## Data threshold warning

**If no `screen-state-mapper` output is available:** The skill will ask the PM or designer to describe the screens in scope before building the inventory. The register will be less precise about existing confirmed states.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not design the states — it identifies what needs to be designed
- It does not write acceptance criteria — use `a11y-ac-writer` and `story-writer` for that
- It does not replace exploratory QA — it surfaces known edge cases before build, not all possible failures

---

## Quality checklist

- [ ] All six categories have been worked through for every screen with variable states
- [ ] Every state that blocks build has a designer owner and a timeline
- [ ] Eligibility and regional variations have been checked — not just happy-path user types
- [ ] States that are "already designed" have been confirmed against the current design files — not assumed from memory

---

## Carry-forward

The edge case register feeds directly into:
- `uat-planner` — unresolved states become UAT test scenarios once designed
- `a11y-test-planner` — edge cases with accessibility implications (error messages, focus management on state transitions) feed into the accessibility test plan
- `story-writer` — any blocking undesigned states should be added as blocking conditions on the relevant story before it is picked up
