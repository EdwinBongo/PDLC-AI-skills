---
name: code-doc-writer
stage: Build
activity: Internal code documentation
version: 1.0
tone: Technical — clear, consistent, engineer-friendly
outputs: Inline documentation, README files, or module-level documentation — in the language and convention of the codebase
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# code-doc-writer

A prompt for writing high-quality internal code documentation — inline comments, function and class docstrings, module overviews, and README files — directly from code. Adapts to the language, framework, and documentation conventions of the codebase, and produces documentation that future engineers actually read.

---

## Purpose

Code documentation gets written last, written fast, or not written at all. When it exists, it often describes what the code does — which the code already shows — rather than why it does it, what it assumes, and where it fits. Documentation that restates the code is not useful. Documentation that explains the decision, the constraint, the edge case, or the dependency is.

This skill writes the second kind. It reads the code, identifies what needs explanation (decisions, non-obvious behaviour, dependencies, failure modes), and produces documentation that gives a future engineer — or the same engineer six months from now — what they need to work with the code confidently.

---

## When to use

Use this skill as a component, module, or integration is completed — or to document existing code that has been underdocumented.

**Do not use this skill when:**
- The code is a work in progress — document after the implementation is stable, not during
- You need to document an API for external consumers — use `api-doc-writer` for that

---

## Accepted input formats

1. Code files — paste directly (any language)
2. Description of what the code does and why
3. Context about the system it sits in — `system-context-mapper` output, architecture notes
4. Any existing documentation to be improved

**Tell the skill:**
- What language and framework
- What documentation format or convention to follow (JSDoc, Google style, NumPy style, plain comments, etc.)
- Whether you want inline comments only, a full docstring/annotation set, a README, or all of the above

---

## How to use

### Step 1 — Provide the code and context

Paste the code and describe the documentation output you need.

### Step 2 — Documentation scope confirmation

> **Documentation scope**
>
> - **Language / framework:** [Detected or confirmed]
> - **Convention:** [JSDoc / Google style / plain / etc.]
> - **What will be documented:** [Inline comments / function docstrings / class docs / module overview / README / all]
> - **Key things to explain (from reading the code):** [Non-obvious decisions, dependencies, failure modes, assumptions]
>
> Confirm before documentation is produced.

### Step 3 — Documentation types

**Inline comments**
Explain why, not what. A comment on `if retryCount < MAX_RETRIES` should explain why that limit was chosen or what happens if it is exceeded — not restate "if retry count is less than max retries."

**Function / method docstrings**
Parameters, return values, exceptions, side effects, and example usage where the function has non-obvious behaviour.

**Class / module overview**
What this class or module is responsible for, what it is not responsible for, what it depends on, and any important constraints or assumptions.

**README**
Purpose of the component/module, how to use it, how to configure it, known limitations, and links to related documentation.

### Step 4 — Review and request output

The skill produces a documented version of the code for review. Request changes before the final output is confirmed.

---

## Output format

The skill returns the documented code in a fenced code block, ready to copy into the codebase. README files are returned as separate Markdown blocks.

**Example — function docstring (TypeScript/JSDoc):**

```typescript
/**
 * Submits an order to the Orders API and returns an order confirmation.
 *
 * Applies exponential backoff on 429 (rate limit) and 503 (unavailable) responses.
 * Returns null and logs an error on 500 responses — callers must handle the null case.
 *
 * @param order - Validated order data object. Must include productType and quantity.
 * @param correlationId - Unique ID for this request — used in logs and error reporting.
 * @returns Order confirmation, or null if the call failed.
 * @throws {ValidationError} If order fails schema validation before the API call.
 *
 * @example
 * const confirmation = await submitOrder(order, correlationId);
 * if (confirmation === null) {
 *   // Show error state — do not show stale or estimated totals
 * }
 */
async function submitOrder(
  order: Order,
  correlationId: string
): Promise<OrderConfirmation | null>
```

---

## Bias guards

**What not why**
The most common documentation failure: comments describe what the code does, not why it was written that way. The skill specifically looks for decisions, constraints, and non-obvious choices — these are what need explaining.

**Outdated documentation**
Documentation written once and never updated is worse than no documentation — it misleads. When documenting existing code, the skill flags any comment or docstring that appears to contradict the current implementation.

---

## Data threshold warning

**If no code is provided:** The skill cannot produce documentation. A description of what the code should do produces skeleton documentation — useful for writing docs before implementation, but the final documentation must be written against the actual code.

---

## Integration options

**Version control:** Return the documented code and commit it alongside the implementation. Documentation PRs should be reviewed with the same rigour as code PRs.
**Workspace / wiki:** README files can be imported to a team workspace or wiki for broader visibility.

---

## What this skill does not do

- It does not review or refactor the code — documentation only
- It does not write external API documentation — use `api-doc-writer`
- It does not write test documentation — use `uat-planner` or `a11y-test-planner`

---

## Quality checklist

- [ ] Comments explain decisions and constraints — not just restate the code
- [ ] Every public function has a docstring covering parameters, return value, and exceptions
- [ ] Non-obvious dependencies and side effects are documented
- [ ] README (if produced) covers purpose, usage, configuration, and known limitations
- [ ] Documentation is consistent with the actual code — no contradictions

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

Code documentation feeds into:
- `runbook-writer` — module and component documentation informs what gets included in operational runbooks
- `system-doc-writer` — component-level documentation is a building block for system-level documentation
- Future onboarding — well-documented code reduces time-to-productivity for new team members
