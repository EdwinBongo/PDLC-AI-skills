---
name: dependency-mapper
stage: Build
activity: Identify internal dependencies / Identify third-party dependencies / Assess dependency risks
version: 1.0
tone: Analytical — precise, ownership-focused, blocker-aware
outputs: Dependency map (.md) — internal dependencies, third-party dependencies, risk ratings, blockers register, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# dependency-mapper

A prompt for mapping every system, team, and service the initiative depends on before build begins — with a named owner, a confirmation status, and a risk rating for each. Produces a dependency map and a blockers register the PM can take into sprint planning.

---

## Purpose

Dependencies that aren't documented before build begins become blockers inside it. The order service team didn't know they were in scope. The catalog API isn't confirmed for the use case the team assumed. The third-party address verification service has a usage limit that affects the flow design. None of these are discovered until a sprint is already in flight.

This skill maps every dependency implied by the MVP scope — internal systems, other teams, third-party services — confirms which are actually agreed and ready, names an owner for every item, and rates each by risk. The output is a dependency map the team can use as a pre-build reference and a blockers register that tells the PM exactly what needs to be resolved before sprint planning begins.

---

## When to use

Use this skill after `mvp-scope-framer` has confirmed what is in MVP scope — the dependency map is built from confirmed MVP scope, not the full in-scope list. Running it before MVP is defined produces a map that will need to be redone.

**Do not use this skill when:**
- MVP scope has not been confirmed — run `mvp-scope-framer` first
- You are assessing technical feasibility of a concept — use `tech-feasibility-assessor` for that
- You are mapping system architecture — use `system-context-mapper` for that

---

## Accepted input formats

Provide as many of the following as are available. The skill reads everything before asking a single question.

**Ranked preference — upstream `.md` outputs first:**

1. `mvp-scope-framer` AI-ready `.md` — confirmed MVP scope and Phase 2 items (primary input — required)
2. `scope-definer` AI-ready `.md` — constraints register, confirmed in-scope integrations
3. `nfr-definer` AI-ready `.md` — non-functional requirements, performance targets, technical constraints
4. `system-context-mapper` AI-ready `.md` — system components and boundaries
5. `architecture-decision-recorder` AI-ready `.md` — architectural decisions and confirmed integration patterns
6. `handoff-packager` AI-ready `.md` — per-screen engineering notes and flagged dependencies
7. Pasted notes, architecture diagrams described in text, or a plain description of what the product needs to connect to

---

## How to use

### Step 1 — Provide inputs

Upload or paste all available inputs. The skill reads everything before responding.

### Step 2 — Inferred dependency inventory

Before asking any questions, the skill presents its first-pass reading of what the MVP scope implies in terms of dependencies — everything the artefacts suggest the product needs to call, read from, write to, or coordinate with.

> **Inferred dependency inventory — first pass**
>
> Based on the inputs, the following dependencies appear to be implied by the MVP scope. Review and correct before the confirmation probe begins.
>
> **Internal systems**
>
> | # | System | What the product needs from it | MVP-critical? | Source |
> |---|--------|-------------------------------|---------------|--------|
> | 1 | Pricing service | [e.g. "Real-time pricing call to return a quote for Steps 2–3"] | Yes | mvp-scope-framer / nfr-definer |
> | 2 | Account service | [e.g. "Read account data for the authenticated user — account ID, plan, status"] | Yes | system-context-mapper |
> | 3 | Payments | [e.g. "Payment confirmation on checkout — Step 4"] | Yes | handoff-packager |
> | 4 | [Other implied system] | [What is needed] | [Yes / No — Phase 2] | [Source] |
>
> **Internal teams**
>
> | # | Team | Dependency type | MVP-critical? | Source |
> |---|------|----------------|---------------|--------|
> | 1 | [e.g. "Platform / Identity team"] | [e.g. "Authenticated session — existing SSO integration assumed to be available for this product"] | Yes | [Source] |
> | 2 | [e.g. "Design system team"] | [e.g. "Component library — [n] new components identified in handoff that are not yet in the design system"] | Yes | handoff-packager |
>
> **Third-party services**
>
> | # | Service | What the product needs from it | MVP-critical? | Source |
> |---|---------|-------------------------------|---------------|--------|
> | 1 | [e.g. "Address verification service"] | [e.g. "Postal code / address validation on checkout form"] | Yes | [Source] |
>
> Correct any items that are wrong or missing. Add any dependencies that are not in this list before proceeding.

### Step 3 — Dependency confirmation probe

For each inferred dependency, the skill asks the PM to confirm the details that artefacts cannot provide.

> **For each dependency, please confirm:**
>
> **[Dependency name]**
> 1. **Team / owner:** Who owns this system or service inside your organisation? (Name the team, not just the system.)
> 2. **Interface status:** Is the API or integration interface confirmed for this use case, or is it assumed based on existing usage elsewhere?
>    - *Confirmed* — the owning team has reviewed the use case and confirmed the interface will support it
>    - *Assumed* — the team believes it will work based on existing integrations, but has not confirmed with the owning team
>    - *Unknown* — the interface has not been discussed with the owning team
> 3. **SLA / availability:** Is there a confirmed SLA or availability commitment for this integration in production?
> 4. **Change risk:** Is the owning team actively working on this system in the same timeframe? Any planned changes that could affect this integration?

### Step 4 — Gap probe

After the inferred dependencies are confirmed, the skill asks about categories that artefacts frequently miss.

> **Are there dependencies in any of the following categories that are not already on the list?**
>
> **Internal systems — check each:**
> - Identity / authentication (SSO, session management, user lookup)
> - Notifications (email, SMS, push — any outbound communications the product triggers)
> - Data warehouse / analytics (any data the product writes to for reporting or monitoring)
> - Document generation or storage (any PDFs, files, or document outputs the product produces)
> - Shared platform components (feature flags, logging, error tracking, monitoring infrastructure)
> - Other product team outputs (any feature or API owned by another product team that this initiative depends on)
>
> **Internal teams — check each:**
> - Legal / compliance (any review or approval gate that must happen before a story can be built or shipped)
> - InfoSec (any security review or penetration testing requirement before launch)
> - Architecture (any architecture review or sign-off required during build)
>
> **Third-party services — check each:**
> - Data or reference data providers
> - Payment processing
> - Address, postal code, or geolocation verification
> - Identity verification / KYC
> - Any other external API the product calls directly

### Step 5 — Risk rating

For each confirmed dependency, the skill assigns a risk rating based on two factors: how critical it is to MVP and how confirmed its availability is.

| Rating | What it means |
|--------|--------------|
| **High** | MVP-critical AND interface or availability is not yet confirmed with the owning team. A sprint can start but will block without resolution. |
| **Medium** | MVP-critical but interface is confirmed — or not MVP-critical but interface is unconfirmed. Needs monitoring; not an immediate blocker. |
| **Low** | Phase 2 dependency, or confirmed and ready. No action required before sprint planning. |

The skill presents the full rated dependency map and asks the PM to confirm or adjust any rating before producing the final output.

### Step 6 — Request outputs

- *"Give me the dependency map"* — full map in `.md`
- *"Give me the blockers register"* — High-rated items only, formatted for action
- *"Give me the AI-ready output"* — structured `.md` for carry-forward
- *"Give me everything"* — all outputs plus `.docx`

---

## Output format

---

### Dependency map

```markdown
# Dependency map — [Initiative name]
[Date] · Defined by: [PM name] · Stage: Plan — pre-build

---

## Summary

| Category | Total | High risk | Medium risk | Low risk |
|----------|-------|-----------|-------------|----------|
| Internal systems | [n] | [n] | [n] | [n] |
| Internal teams | [n] | [n] | [n] | [n] |
| Third-party services | [n] | [n] | [n] | [n] |
| **Total** | **[n]** | **[n]** | **[n]** | **[n]** |

**Blockers requiring resolution before sprint planning:** [n High-risk dependencies]

---

## Internal dependencies

### Pricing service

**Owner:** [Team name]
**What is needed:** [e.g. "Real-time pricing API call — returns a quote based on inputs from Steps 1–2"]
**MVP-critical:** Yes
**Interface status:** [Confirmed / Assumed / Unknown]
**SLA / availability:** [e.g. "P99 < 2s confirmed — from nfr-definer. Production SLA not yet agreed with the Pricing team."]
**Change risk:** [e.g. "Pricing team is mid-migration to a new rules engine — target completion [date]. PM to confirm whether this affects the API interface for this use case."]
**Risk rating:** [High / Medium / Low]
**Action required:** [e.g. "PM to confirm with Pricing team: (1) API interface supports this use case, (2) migration timeline does not affect this integration. Owner: [PM name]. By: [date]."]

---

### Account service

**Owner:** [Team name]
**What is needed:** [e.g. "Read account record for the authenticated user — account ID, plan, status, renewal date"]
**MVP-critical:** Yes
**Interface status:** [Confirmed / Assumed / Unknown]
**SLA / availability:** [e.g. "Existing integration confirmed — same read pattern used by [other product]. SLA not documented."]
**Change risk:** [e.g. "No known changes in this timeframe — confirmed by [team] on [date]"]
**Risk rating:** [High / Medium / Low]
**Action required:** [e.g. "Confirm account service SLA for production read load at expected volume — [PM / engineering lead]. By: [date]."]

---

### Payments

**Owner:** [Team name]
**What is needed:** [e.g. "Payment confirmation on checkout — process the first payment and return a confirmation reference"]
**MVP-critical:** Yes
**Interface status:** [Confirmed / Assumed / Unknown]
**SLA / availability:** [e.g. "Interface not yet confirmed — Payments team has not reviewed this use case"]
**Change risk:** [e.g. "Payments team is aware of this initiative but has not committed to the integration timeline"]
**Risk rating:** High
**Action required:** [e.g. "PM to schedule Payments team review of the checkout flow — confirm API interface, timeline commitment, and SLA. Owner: [PM name]. By: [date]. This is a build blocker."]

---

### [Other internal system]

**Owner:** [Team name]
**What is needed:** [What the product needs]
**MVP-critical:** [Yes / No — Phase 2]
**Interface status:** [Confirmed / Assumed / Unknown]
**SLA / availability:** [Detail]
**Change risk:** [Detail]
**Risk rating:** [High / Medium / Low]
**Action required:** [Specific action, owner, date — or "None — confirmed and ready"]

---

## Internal team dependencies

### [Team name — e.g. Design system team]

**Dependency type:** [e.g. "Component library — [n] new components from handoff-packager not yet in the design system"]
**MVP-critical:** Yes
**Status:** [e.g. "New components confirmed in backlog — target availability: [date]"]
**Risk rating:** [High / Medium / Low]
**Action required:** [e.g. "Confirm new component delivery date with design system team before stories containing those components are picked up. Owner: [Designer / PM]. By: [date]."]

---

### [Team name — e.g. InfoSec]

**Dependency type:** [e.g. "Security review — required before launch per design-sign-off-router output"]
**MVP-critical:** Yes — launch gate
**Status:** [e.g. "Not yet scheduled — InfoSec review typically takes [n] weeks"]
**Risk rating:** Medium
**Action required:** [e.g. "Schedule InfoSec review no later than [date] to avoid launch delay. Owner: [PM name]."]

---

## Third-party dependencies

### [Service name]

**Owner / contract holder:** [Team in your organisation that owns the contract or relationship]
**What is needed:** [What the product calls or reads]
**MVP-critical:** [Yes / No]
**Interface status:** [Confirmed / Assumed / Unknown]
**Contract / rate limits:** [e.g. "Current contract supports [n] calls/day — confirm whether MVP volume is within limits"]
**Risk rating:** [High / Medium / Low]
**Action required:** [Specific action, owner, date — or "None"]

---

## Blockers register

Dependencies rated High that must be resolved before sprint planning begins. These are not items to monitor — they are items to act on now.

| # | Dependency | Why it is a blocker | Action | Owner | By when |
|---|-----------|-------------------|--------|-------|---------|
| 1 | [e.g. "Payments — payment API"] | [e.g. "Interface not confirmed. Payments team has not reviewed the use case. Stories touching Step 4 cannot be estimated or built without this confirmation."] | [e.g. "PM to schedule Payments team review — confirm interface and timeline commitment"] | [PM name] | [Date] |
| 2 | [e.g. "Pricing service — migration risk"] | [e.g. "Pricing team mid-migration. If migration affects the API interface, quote steps 2–3 are affected."] | [e.g. "PM to confirm with Pricing team: migration timeline and interface stability for this use case"] | [PM name] | [Date] |

**Sprint planning gate:** All High-risk blockers must be resolved or have a confirmed resolution plan before the first sprint planning session. A blocker without a confirmed resolution date is a sprint risk, not a planning input.
```

---

### AI-ready output

```markdown
## AI-READY OUTPUT — dependency-mapper
Initiative: [name]
Defined: [date]
PM: [name]

### INTERNAL DEPENDENCIES
- [System/team] — owner: [team] — MVP-critical: [Y/N] — interface: [Confirmed/Assumed/Unknown] — risk: [H/M/L]

### THIRD-PARTY DEPENDENCIES
- [Service] — owner: [team] — MVP-critical: [Y/N] — interface: [Confirmed/Assumed/Unknown] — risk: [H/M/L]

### BLOCKERS (HIGH RISK)
- [Dependency] — reason: [reason] — action: [action] — owner: [name] — by: [date]

### MEDIUM RISK — MONITOR
- [Dependency] — reason: [reason] — action: [action] — owner: [name]

### LOW RISK — NO ACTION
- [Dependency]
```

---

## Bias guards

**Assumed availability**
The most common dependency failure: a team assumes a system is available for their use case because it's used elsewhere in the product. The skill treats every dependency as unconfirmed until the owning team has explicitly reviewed the use case. "We use it for X, so it should work for Y" is an assumption, not a confirmation.

**Missing owner**
A dependency without a named team owner is a risk with no one accountable for resolving it. The skill requires a named owner for every dependency — not a system name, a team. If the PM doesn't know who owns a system, that is itself a High-risk signal.

**Core-service optimism**
Shared services like pricing, account, and payments are the most common sources of mid-build dependency surprises. They are explicitly surfaced in the inferred inventory and probed specifically — not left to emerge from generic questioning.

**Phase 2 dependency creep**
Dependencies classified as Phase 2 may still affect MVP architecture — especially integration patterns and data model decisions. The skill flags any Phase 2 dependency that the artefacts suggest has an architectural implication for MVP, even if the feature itself is deferred.

**Change risk blindspot**
A dependency that is confirmed today may be affected by parallel work on the owning system. The skill specifically asks about active changes and planned migrations on every internal system — not just whether the current interface works.

---

## Data threshold warning

**If no `mvp-scope-framer` output is available:** The skill cannot infer dependencies from confirmed MVP scope. It will ask the PM to describe what MVP includes before building the inferred inventory. The inventory will be less precise.

**If no technical artefacts are available (no nfr-definer, system-context-mapper, or architecture outputs):** The inferred inventory will be based on the MVP scope description only. The confirmation probe will be longer and the PM will need to provide more detail about integration points directly.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not assess technical feasibility — that is `tech-feasibility-assessor`
- It does not map system architecture — that is `system-context-mapper`
- It does not document the critical path — the critical path is a sequencing exercise the PM and engineering lead do together, informed by but not produced by this skill
- It does not resolve blockers — it identifies them and assigns them an owner

---

## Quality checklist

Before taking the dependency map into sprint planning:

- [ ] Every dependency has a named team owner — no unnamed systems
- [ ] Core shared services (pricing, account, payments) have all been explicitly reviewed — not inferred from other integrations
- [ ] Every interface status is confirmed by the owning team, not assumed by the PM or engineering lead
- [ ] Every High-risk blocker has a named owner and a resolution date
- [ ] Change risk has been checked for every internal system — owning teams have been asked about parallel work
- [ ] Phase 2 dependencies have been reviewed for architectural implications on MVP

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `build-buy-assessor` — confirmed dependency landscape informs build vs buy options and evaluation criteria
- `story-writer` — blockers register and interface confirmation status inform story-level dependency notes and acceptance criteria
- During build: the dependency map is a standing reference for engineering — each High and Medium item should be tracked until resolved
