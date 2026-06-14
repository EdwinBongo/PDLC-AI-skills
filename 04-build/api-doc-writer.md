---
name: api-doc-writer
stage: Build
activity: Write API documentation
version: 1.0
tone: Technical — precise, consistent, consumer-ready
outputs: API documentation (.md + .docx) — endpoint reference, authentication guide, error codes, usage examples
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# api-doc-writer

A prompt for producing complete, consistent, consumer-ready API documentation from code, specs, or both. Covers authentication, endpoints, request and response schemas, error codes, and worked examples — formatted for internal teams, partner developers, or both.

---

## Purpose

API documentation written by engineers for engineers tends to document the endpoints that are easy to document, leave the edge cases implied, and assume the reader shares all the context of the person who built it. API documentation written after the fact from memory is missing the details that matter — the error codes that aren't in the 200 case, the rate limits, the quirks.

This skill writes from the code or spec at the moment of completion, when the details are available, and produces documentation structured for the person who needs to consume the API — not the person who built it.

---

## When to use

Use this skill once an API or integration endpoint is built and stable.

**Do not use this skill when:**
- You are documenting a third-party API for internal use — use `integration-spec-writer` for that
- The API is not yet stable — document after the interface is confirmed

---

## Accepted input formats

1. API code (paste directly — any language/framework)
2. OpenAPI / Swagger specification (YAML or JSON)
3. `integration-spec-writer` output — if the integration spec was produced first
4. Postman collection or similar
5. Plain description of what the API does

**Tell the skill:**
- Who is the audience? (Internal engineering team / partner developers / both)
- Is this a new API being documented for the first time, or an update to existing documentation?

---

## How to use

### Step 1 — Provide inputs and audience

Paste the code, spec, or description. Specify the audience.

### Step 2 — API inventory

The skill presents what it found:

> **Endpoints identified**
>
> | Method | Path | Purpose | Documented? |
> |--------|------|---------|------------|
> | POST | `/orders` | Submit an order, receive an order confirmation | New |
> | GET | `/orders/{id}` | Retrieve a saved order by ID | New |
>
> Confirm, add, or remove endpoints before documentation is produced.

### Step 3 — Review and request output

The skill produces the complete API documentation for review.

---

## Output format

```markdown
# API documentation — [API / service name]
Version: [n] · Base URL: `[URL]` · Last updated: [Date]

---

## Overview

[What this API does and who it is for. One paragraph.]

---

## Authentication

**Method:** [e.g. "OAuth 2.0 — client credentials flow"]
**Token endpoint:** `[URL]`
**Required header:** `Authorization: Bearer {access_token}`
**Token lifetime:** [n seconds]
**How to get credentials:** [Where to request API credentials]

---

## Base URLs

| Environment | URL |
|-------------|-----|
| Production | `[URL]` |
| Staging | `[URL]` |
| Sandbox | `[URL]` |

---

## Endpoints

---

### POST /orders

Submit an order to receive an order confirmation.

**Request**

Headers:
```
Content-Type: application/json
Authorization: Bearer {access_token}
```

Body:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `productType` | string | Yes | Product type code. Accepted values: `STD`, `EXP`. |
| `quantity` | integer | Yes | Number of units. Must be a positive integer. |
| `shippingMethod` | string | Conditional | Required when `productType` is `EXP`. |

Example request:
```json
{
  "productType": "EXP",
  "quantity": 3,
  "shippingMethod": "overnight"
}
```

**Response**

`200 OK`

| Field | Type | Description |
|-------|------|-------------|
| `orderId` | string | Unique order identifier. Use to retrieve or update the order. |
| `total` | number | Order total. |
| `validUntil` | string | ISO 8601 timestamp. Order pricing expires after this time. |

Example response:
```json
{
  "orderId": "o_8f3k2m",
  "total": 1247.50,
  "validUntil": "2024-04-08T23:59:59Z"
}
```

**Error responses**

| Code | Error | Description |
|------|-------|-------------|
| `400` | `INVALID_REQUEST` | Request body is missing required fields or contains invalid values. See `errors` array in response body. |
| `422` | `UNPROCESSABLE_ORDER` | The submitted order cannot be processed for the requested product. Order cannot be created. |
| `429` | `RATE_LIMIT_EXCEEDED` | Too many requests. Retry after the duration specified in the `Retry-After` header. |
| `500` | `INTERNAL_ERROR` | Server error. Log the `correlationId` from the response and contact support if the issue persists. |

---

[Repeat for each endpoint]

---

## Error handling guide

All error responses follow this structure:

```json
{
  "error": "ERROR_CODE",
  "message": "Human-readable description",
  "correlationId": "unique-request-id",
  "errors": [
    {
      "field": "quantity",
      "message": "Quantity must be a positive integer."
    }
  ]
}
```

**Retry guidance:**
- `429` and `503` responses are retryable. Apply exponential backoff with a maximum of [n] retries.
- `400`, `401`, `422` responses are not retryable — the request must be corrected before retrying.
- `500` responses may be retryable. Retry once after [n]s. If the error persists, do not retry — log the `correlationId` and escalate.

---

## Rate limits

| Limit | Value |
|-------|-------|
| Requests per second | [n] |
| Daily request quota | [n] |

When a rate limit is exceeded, the response includes a `Retry-After` header indicating how long to wait before retrying.

---

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| [n] | [Date] | [What changed] |
```

---

## Bias guards

**Endpoint-only documentation**
Documentation that covers endpoints but not authentication, error handling, or rate limits is incomplete. A developer integrating against an underdocumented API will discover the gaps mid-integration. This skill requires all sections.

**Happy path only**
Every endpoint must have its error responses documented, not just the 200 case.

---

## Data threshold warning

**If only a description is provided:** The skill will produce documentation at the level of the description. For accurate schema documentation, code or a spec must be provided.

---

## Integration options

**Version control:** Store API documentation in the repo alongside the code — it stays in sync with the implementation.
**Workspace / wiki:** Import the `.docx` for internal team reference.
**Developer portals:** The `.md` output can be imported to developer portals that support Markdown (Readme.io, Stoplight, etc.).

---

## What this skill does not do

- It does not generate an OpenAPI spec from code — it produces human-readable documentation
- It does not document third-party APIs — use `integration-spec-writer` for that
- It does not test the API

---

## Quality checklist

- [ ] Every endpoint has request schema, response schema, and error responses documented
- [ ] Authentication guide covers how to get credentials and how to use them
- [ ] Rate limits and retry guidance are documented
- [ ] Error structure is consistent across all endpoints
- [ ] Worked examples use realistic (not placeholder) values

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

API documentation feeds into:
- Partner and consumer onboarding — the primary reference for anyone building against this API
- `system-doc-writer` — API documentation is linked from the system documentation
- Future initiatives — teams building on top of this system start from this documentation
