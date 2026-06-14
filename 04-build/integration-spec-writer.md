---
name: integration-spec-writer
stage: Build
activity: Third-party and API integration
version: 1.0
tone: Technical — precise, implementation-ready, gap-aware
outputs: Integration specification (.md) — endpoint mapping, request/response schemas, error handling, auth, rate limits; optional code generation or edit, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# integration-spec-writer

A prompt for turning external API documentation, vendor guides, and other integration source material into a complete, implementation-ready integration specification — then optionally generating or editing the integration code directly. Reads whatever documentation exists, maps what the integration needs, surfaces gaps, and produces a spec engineers can build from without re-reading the source docs.

---

## Purpose

Integration work stalls in two predictable places. First: the engineer reads the external API documentation, the vendor guide, and the internal requirements in three separate windows and tries to reconcile them into something buildable — a task that takes a day and produces something in their head rather than on paper. Second: the spec written by a PM or architect doesn't go deep enough for engineering to build from, so the engineer re-derives it anyway.

This skill closes both gaps. It reads all the source material — however messy, however varied — maps the integration fully, identifies what's missing or ambiguous, and produces a spec at the level of detail engineers need: exact endpoints, request and response shapes, error codes and their handling, authentication pattern, rate limits, and retry behaviour. Then, if the team wants to move faster, it generates the integration code or edits existing code directly.

---

## When to use

Use this skill during the build, before an integration story is picked up, or at the start of a technical spike for a new integration.

**Do not use this skill when:**
- The integration has already been fully specced and confirmed — the spec may only need reviewing, not rebuilding
- You are assessing whether to build or buy the integration — use `build-buy-assessor` for that

---

## Accepted input formats

Paste or upload any of the following — the skill reads all of them before producing anything. The more source material provided, the more complete the spec.

**External documentation (paste or describe):**
- Third-party API documentation (REST, SOAP, GraphQL — any format)
- Product rules or business logic documentation
- Vendor integration guides
- Data dictionaries or schema definitions
- Sample request/response payloads

**Internal context:**
- `dependency-mapper` AI-ready `.md` — confirmed dependency landscape and integration notes
- `nfr-definer` AI-ready `.md` — performance, security, and data handling requirements
- `mvp-scope-framer` AI-ready `.md` — confirmed MVP scope (scopes which parts of the integration are needed for MVP)
- Existing integration code (paste directly — for edit mode)
- Engineering notes describing the integration requirement

**Minimum viable input:** A description of what the integration needs to do, plus whatever documentation exists for the external system.

---

## How to use

### Step 1 — Provide inputs

Paste all source material. The skill reads everything before responding. If pasting API documentation, include the full relevant sections — not a summary.

### Step 2 — Integration scope confirmation

The skill confirms what it understood from the inputs.

> **Integration scope — confirmed**
>
> - **External system:** [e.g. "Pricing engine — REST API"]
> - **What the integration needs to do:** [e.g. "Submit an order object and receive a price quote in real time — used on Steps 2–3 of the checkout flow"]
> - **MVP scope:** [e.g. "Standard plans — new orders only. Renewals and enterprise out of scope for MVP."]
> - **Source documentation provided:** [List what was ingested]
> - **Gaps identified in source material:** [Any areas where the documentation was missing, contradictory, or ambiguous]
>
> Confirm or correct before the spec is produced.

### Step 3 — Clarifying questions (if needed)

If the source material has gaps the spec cannot be written without resolving, the skill asks specific questions:

> **Questions before spec can be completed**
>
> | # | Question | Why it matters |
> |---|----------|---------------|
> | 1 | [e.g. "The API documentation does not specify the error code for an invalid postal code. Is there a test environment to confirm?"] | Error handling for Step 2 validation depends on this |
> | 2 | [e.g. "The product rules reference a 'priority tier' field but do not define the valid values. Is there a reference table?"] | Request schema for the order object is incomplete without this |

### Step 4 — Review the spec

The skill produces the complete integration specification for review. You can:
- Request changes to any section
- Ask the skill to expand a section with more detail
- Confirm the spec is complete and move to code generation

### Step 5 — Optional: code generation or edit

> **Would you like code generated from this spec?**
>
> Options:
>
> | Option | What it produces |
> |--------|----------------|
> | **Generate new integration code** | A complete integration module in your chosen language and framework, implementing the spec exactly |
> | **Edit existing code** | Paste your existing integration code and the skill will update it to match the spec — adding missing endpoints, fixing error handling, updating schemas |
> | **Generate tests only** | Unit and integration tests for the spec, without implementation code |
> | **No code — spec only** | Stop here |
>
> If generating or editing code: specify the language, framework, and any conventions the code must follow.

---

## Output format

---

### Integration specification

```markdown
# Integration specification — [System name]
[Date] · Spec author: [Role / name] · MVP scope: [What is covered]

---

## Overview

**What this integration does:** [Plain language — one paragraph describing the integration from a product perspective]
**External system:** [System name, version, documentation source]
**Integration pattern:** [REST / SOAP / GraphQL / Webhook / etc.]
**Authentication:** [OAuth 2.0 / API key / mTLS / etc. — with specifics]
**Base URL (production):** [URL]
**Base URL (staging / sandbox):** [URL]

---

## Endpoints in scope

### [Endpoint name — e.g. "Submit order object and get quote"]

**Method:** [GET / POST / PUT / PATCH]
**Path:** `[/path/to/endpoint]`
**Purpose:** [What this endpoint does, in plain language]
**Called when:** [Which user action or system event triggers this call]
**MVP scope:** [Yes / No — Phase 2]

**Request**

| Field | Type | Required | Description | Example | Source |
|-------|------|----------|-------------|---------|--------|
| `[field_name]` | string | Yes | [What this field is] | `"[example]"` | [Where this data comes from — e.g. "User input — Step 2 form"] |
| `[field_name]` | integer | No | [What this field is] | `[example]` | [Source] |

**Sample request:**
```json
{
  "[field_name]": "[value]",
  "[field_name]": [value]
}
```

**Response**

| Field | Type | Always present | Description | Example |
|-------|------|---------------|-------------|---------|
| `[field_name]` | string | Yes | [What this field means] | `"[example]"` |
| `[field_name]` | decimal | Yes | [e.g. "Price quote — total amount"] | `1247.50` |

**Sample response:**
```json
{
  "[field_name]": "[value]",
  "price": 1247.50
}
```

**Error codes**

| Code | Meaning | How to handle |
|------|---------|--------------|
| `400` | Invalid request — [specific meaning for this endpoint] | [Show validation error to user / Log and retry / Show generic error] |
| `422` | [e.g. "Order object cannot be priced — ineligible for this product"] | [Show ineligibility message — do not retry] |
| `429` | Rate limit exceeded | [Retry after [n]s — apply exponential backoff] |
| `500` | Server error | [Show generic error, offer retry. Log with correlation ID.] |
| `503` | Service unavailable | [Show timeout error. Do not show stale data. Log.] |

**Timeout behaviour:** [How long to wait before treating as a timeout. What to show the user. Whether to retry.]
**Retry behaviour:** [Which errors are retryable. Max retry count. Backoff pattern.]

---

[Repeat for each endpoint]

---

## Authentication

**Pattern:** [e.g. "OAuth 2.0 client credentials flow"]
**Token endpoint:** `[URL]`
**Token lifetime:** [n seconds / minutes]
**Token refresh:** [How and when tokens are refreshed — before expiry or on 401 response]
**Credentials storage:** [Where credentials are stored — environment variables, secrets manager, etc. Do not store in code.]

---

## Rate limits

| Limit | Value | Applies to | Behaviour when exceeded |
|-------|-------|-----------|------------------------|
| Requests per second | [n] | [Endpoint or global] | [429 response — retry after [n]s] |
| Daily request limit | [n] | [Global] | [429 response — PM to be notified if daily limit is approached] |

---

## Non-functional requirements

| Requirement | Target | Source |
|-------------|--------|--------|
| Response time (P99) | [e.g. "< 2s"] | nfr-definer |
| Availability | [e.g. "99.5%"] | nfr-definer |
| Data handling | [e.g. "No PII stored in logs. Correlation IDs only."] | nfr-definer / compliance |

---

## Known gaps and open questions

| # | Gap | Impact | Owner | By when |
|---|-----|--------|-------|---------|
| 1 | [e.g. "Error code for invalid postal code not documented"] | Error handling for Step 2 incomplete | [Engineering lead] | [Date] |

---

## Out of scope

| Endpoint / feature | Reason | When it enters scope |
|-------------------|--------|---------------------|
| [e.g. "Renewals pricing endpoint"] | MVP scope — standard plans, new orders only | Phase 2 |
```

---

## Bias guards

**Documentation trust**
External API documentation is often out of date, incomplete, or contradicted by actual system behaviour. The skill flags any area where the documentation is ambiguous or where the spec makes assumptions that should be confirmed in a test environment before the story is built.

**Happy path spec**
A spec that only covers successful responses is not a complete spec. Every endpoint in this skill requires error codes, timeout behaviour, and retry logic — not as an afterthought, but as first-class spec content.

**Scope creep in integration**
Engineers building an integration sometimes build beyond the MVP scope because "it's right there in the API." The skill scopes every endpoint and field to MVP vs Phase 2, using the `mvp-scope-framer` output. Fields not needed for MVP are documented as out of scope.

---

## Data threshold warning

**If the external API documentation is incomplete or missing:** The skill will produce a partial spec and explicitly mark every gap. An incomplete spec is better than no spec — it surfaces what needs to be confirmed before the story can be built. Do not pick up an integration story until all blocking gaps are resolved.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not assess whether to build the integration or buy a solution — use `build-buy-assessor`
- It does not write end-to-end tests — use `uat-planner` for test planning
- It does not manage the vendor relationship or procurement

---

## Quality checklist

- [ ] Every endpoint in MVP scope has a complete request schema, response schema, and error handling spec
- [ ] Authentication and token lifecycle are documented — credentials are not in the spec itself
- [ ] Rate limits are confirmed and reflected in retry logic
- [ ] All known gaps have owners and dates — no unresolved gaps when the story is picked up
- [ ] Non-functional requirements from `nfr-definer` are reflected in the spec

---

## Carry-forward

The integration specification feeds directly into:
- Engineering build — the spec is the primary reference for the engineer building the integration
- `runbook-writer` — integration failure modes from this spec inform the operational runbook
- `uat-planner` — integration scenarios (error states, rate limit behaviour) become UAT test cases
