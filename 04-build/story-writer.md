---
name: story-writer
stage: Build
activity: Write user stories and acceptance criteria
version: 1.0
tone: Analyst — precise, structured, no padding
outputs: Human-readable .md + Jira-importable .csv
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output (Markdown + Jira-import CSV)
---

# story-writer

A skill for writing production-ready epics and user stories from any input — existing docs, discovery outputs, or a plain description — and exporting them as a structured `.md` and a Jira-importable `.csv` with parent-child hierarchy preserved.

---

## Purpose

Writing epics and stories well is harder than it looks. The format is familiar, but the quality bar is high: every story needs a persona, a clear goal, prioritised requirements in a testable format, Gherkin acceptance criteria, and a definition of done. Most teams shortcut this and pay for it in scope creep, QA failures, and rework.

This skill enforces the full format on every item it produces. It asks before it guesses. It does not move on until the inputs are sufficient to write to standard.

---

## When to use

Use this skill when you are ready to convert a defined scope into a Jira-ready backlog. The input can be:
- Discovery outputs from upstream skills (`hypothesis-developer`, `need-mapper`, etc.)
- A product brief, one-pager, or requirements document
- A plain description of what is being built
- An existing set of stories that need to be reformatted or completed

Do not use this skill to figure out what to build. If the scope is not yet defined, return to the relevant discovery or validation activities first. Stories written before the problem is understood produce the wrong backlog, faster.

---

## Accepted input formats

**1. Uploaded files**
Upload any of the following: `.md`, `.docx`, `.pdf`, `.txt`, or `.csv`. The skill will read the content and infer scope, personas, and requirements before asking clarifying questions.

**2. Pasted content**
Paste a product brief, discovery summary, or rough requirements directly into the conversation.

**3. AI-ready `.md` from upstream skills**
Paste the carry-forward output from `hypothesis-developer`, `need-mapper`, or any other PDLC skill. The skill will extract the problem statement, customer needs, and assumptions and use them as the basis for story generation.

**4. Description only**
If you have no documents, describe what you are building. The skill will ask structured follow-up questions before writing anything.

At minimum, the skill needs to understand: what is being built, who it is for, and what it needs to do. If any of these are absent from what you provide, the skill will ask before proceeding.

---

## How to use

### Step 1 — Provide your input
Upload a file, paste content, or describe what you are building. The skill will read everything before responding.

### Step 2 — Confirm inferred context
The skill will present the following for confirmation before any writing begins:

- **Product or feature** — what it understands is being built
- **Primary persona(s)** — who the epics and stories are for
- **Scope** — how many epics it intends to create, with their proposed titles
- **OKRs** — if inferable from the input; you will be asked to confirm or provide them
- **Current-state summary** — a brief description of the existing experience or baseline; if absent from the input, you will be asked to provide it

Correct what is wrong. Confirm what is right. The skill will not write a single story until this is confirmed.

### Step 3 — Answer Jira configuration questions
Before generating the CSV, the skill will ask about your Jira setup. These fields vary by team and cannot be guessed:

- **Status for new items** — e.g. "To Do", "Backlog", "Ready for refinement" — what status should all items be created with?
- **Assignee** — should items be assigned? If so, provide the email address(es).
- **Reporter** — email address of the reporter, if required by your space.
- **Labels** — any labels to apply to all items, some items, or none.
- **Components** — if your project uses components, which apply here?
- **Fix version / Sprint** — if items should be tagged to a version or sprint at import.

Any field left blank will be omitted from the CSV. The skill will not invent values.

### Step 4 — Review draft output
The skill produces a draft of all epics and stories for your review before generating any files. You can:
- Request changes to specific items
- Add stories the skill missed
- Remove stories that are out of scope
- Adjust personas, requirements, or acceptance criteria

The draft is not final until you confirm it.

### Step 5 — Request outputs
Once confirmed:
- *"Give me the .md"* — structured markdown file with all epics and stories
- *"Give me the CSV"* — Jira-importable CSV with hierarchy preserved
- *"Give me both"* — both files in sequence

---

## Epic format

Every epic must contain all of the following. If any element cannot be derived from the input, the skill will ask before writing.

**Title**
Short, clear, action-oriented. No jargon. Typically 2–5 words. Examples: "Checkout", "Account self-serve", "Onboarding".

**Story statement**
> As a [individual persona], I want [goal] so that [gain].

The persona must be specific — not "user" or "customer". The goal must describe an outcome, not a feature. The gain must be meaningful to the persona.

**Current-state summary**
A brief description of how this works today, and any relevant baseline metrics (e.g. completion rate, support ticket volume, NPS verbatims). If no metrics are available, state that explicitly — do not invent them.

**OKR contribution**
Which OKR(s) does this epic contribute to, and how? If OKRs are not provided, the skill will ask. It will not generate placeholder OKRs.

**Definition of completed**

| Outcome | Y/N |
|---------|-----|
| [Observable, measurable outcome] | |
| [Observable, measurable outcome] | |

Outcomes must be specific and verifiable. "Users can complete the journey" is not sufficient. "Quote completion rate ≥ 72% in user testing" is.

---

## User story format

Every story must contain all of the following. If any element cannot be derived from the input, the skill will ask before writing.

**Title**
Short and specific. Describes what the story delivers. Examples: "View order summary before purchase", "Edit saved payment method", "Receive confirmation after submission".

**Story statement**
> As a [individual persona], I want [goal] so that [gain].

Same rules as the epic statement. The persona should be consistent with the parent epic unless there is a specific reason it differs — in which case, note the reason.

**Prioritised requirements**

| ID | Actor | Action (shall) | Object | Condition / Context |
|----|-------|---------------|--------|---------------------|
| REQ-001 | [Actor] | shall [verb] | [object] | [when / if / so that] |
| REQ-002 | | | | |

IDs are sequential within the story (REQ-001, REQ-002…). Actor is the system, user, or component performing the action. "Shall" is the imperative — not "should", "may", or "can". Object is what the action is performed on. Condition is the context that constrains or triggers the requirement.

**Acceptance criteria (Gherkin)**

```
Scenario: [Scenario name]
  Given [pre-condition]
  When [action]
  Then [expected result]

Scenario: [Edge case or error state]
  Given [pre-condition]
  When [action]
  Then [expected result]
```

Every story must have at least two scenarios: the happy path and at least one edge case or error state. Stories with no edge case coverage will be flagged before output is produced.

**Definition of done**

| Activity | Y/N |
|----------|-----|
| Acceptance criteria reviewed and signed off by product | |
| Design completed and handed off | |
| Code reviewed and merged | |
| Unit and integration tests passing | |
| Tested against acceptance criteria in staging | |
| Accessibility checked | |
| No open P1/P2 bugs | |

The default DoD above is applied to every story. You can add, remove, or modify rows before confirming the draft.

---

## Output format

### Human-readable `.md`

```markdown
# [Epic title]

**Story statement:** As a [persona], I want [goal] so that [gain].

**Current state:** [Summary of current experience and baseline metrics]

**OKR contribution:** [OKR name] — [how this epic contributes]

**Definition of completed**

| Outcome | Y/N |
|---------|-----|
| [Outcome] | |

---

## Story: [Story title]

**Story statement:** As a [persona], I want [goal] so that [gain].

**Prioritised requirements**

| ID | Actor | Action (shall) | Object | Condition / Context |
|----|-------|----------------|--------|---------------------|
| REQ-001 | | | | |

**Acceptance criteria**

Scenario: [Scenario name]
  Given [pre-condition]
  When [action]
  Then [expected result]

**Definition of done**

| Activity | Y/N |
|----------|-----|
| [Activity] | |
```

Each epic is a top-level heading. Stories are second-level headings nested under their parent epic.

---

### Jira-importable `.csv`

The CSV preserves the epic-story hierarchy using Jira's Work item ID and Parent columns. Epics have no parent. Stories reference the Work item ID of their parent epic.

**Column structure:**

```
Work type,Status,Summary,Work item ID,Parent,Description,Label,Component,Assignee,Reporter
```

- `Work type` — `Epic` or `Story`
- `Status` — confirmed in Step 3; applied to all items
- `Summary` — the item title (short, no special characters)
- `Work item ID` — sequential integer (1, 2, 3…); epics numbered first, stories follow
- `Parent` — empty for epics; Work item ID of the parent epic for stories
- `Description` — full structured content of the item (story statement, requirements, AC, DoD) encoded as a single quoted string with internal line breaks as `\n`
- `Label`, `Component`, `Assignee`, `Reporter` — populated from Step 3 responses; omitted if not provided

**CSV rules applied:**
- All field values containing commas, line breaks, or special characters are enclosed in double quotes
- Internal double-quote characters are escaped by doubling them (`""`)
- No punctuation in the header row
- Encoding: UTF-8

**Example rows:**

```csv
Work type,Status,Summary,Work item ID,Parent,Description,Assignee,Reporter
Epic,To Do,Checkout,1,,,"As a first-time buyer, I want to check out quickly so that I can complete my purchase without friction.",pm@example.com,pm@example.com
Story,To Do,View order summary before purchase,2,1,"Story statement: As a first-time buyer, I want to see my order summary clearly so that I can make an informed decision.

REQ-001: The system shall display all line items and the total on the order summary screen before the user reaches the payment step.

Scenario: Viewing the order summary
  Given the user has added items to their cart
  When they reach the order summary screen
  Then all line items are displayed with their corresponding prices and the total",pm@example.com,pm@example.com
```

---

## Bias guards and quality checks

**Vague personas**
If the input refers to "the user", "customers", or other non-specific personas, the skill will ask for a specific persona before writing any story statements.

**Solution language in story statements**
If a story statement contains feature or solution language (e.g. "I want a dashboard", "I want a button that"), the skill will reframe it as an outcome and flag the reframe.

**Missing edge cases**
If any story has only a happy-path scenario in its acceptance criteria, the skill will flag it and ask for at least one edge case before producing output.

**Untestable requirements**
If a requirement uses "should", "may", "could", or other non-imperative language, it will be rewritten with "shall" and the change noted.

**Invented metrics or OKRs**
The skill will not generate placeholder OKRs, baseline metrics, or definition of completed outcomes. If these are missing from the input, it will ask. Fabricated metrics create false confidence and mislead prioritisation decisions.

**Scope creep in requirements**
If requirements in a story describe functionality that belongs in a different story or is outside the stated scope, the skill will flag this and ask whether to create a new story, defer to a future iteration, or remove the requirement.

---

## Data threshold

If the input is insufficient to write more than one epic — for example, a very brief description with no persona, no OKR context, and no current-state information — the skill will display the following before proceeding:

> **Thin input warning**
> The information provided is not sufficient to produce a complete backlog to standard. Before writing anything, the skill needs: [specific list of what is missing]. Please provide this before continuing.

The skill will not write partial stories or placeholder content to fill gaps.

---

## Saving & integrations

By default I output the stories as a Markdown file plus an import-ready CSV.

If you use a work tracker — Jira, Linear, Asana, Notion, or similar — I'll format the backlog for it. If you already have one connected to Claude, I'll create the epics and stories there directly once you confirm the destination and project. If nothing is connected, I'll give you the CSV plus import steps.

For a Jira CSV import: separate every field with commas; wrap any field containing commas or line breaks in double quotes; include a header row with a required **Summary** column; for the epic→story hierarchy use a **Work item ID** column plus a **Parent** column that references the parent's ID. Import via Jira's external-import (CSV) flow (you'll need site/Jira admin permission). Keep any existing, more detailed CSV column spec this skill already documents.

---

## What this skill does not do

- It does not define scope. If you do not know what you are building, this skill cannot help yet.
- It does not estimate effort. Story points, T-shirt sizing, and sprint assignment are not part of this output.
- It does not replace refinement. The output of this skill is a starting point for team refinement, not a final backlog.
- It does not create sub-tasks. The hierarchy produced is epic → story. Sub-tasks are created in refinement.
- It does not validate technical feasibility. Requirements and acceptance criteria describe intended behaviour — engineering sign-off is a separate step.
- It does not replace human judgement. The PM is responsible for the quality and completeness of the backlog before it enters a sprint.

---

## Quality checklist

Before importing the CSV or sharing the `.md`, confirm:

- [ ] Every epic has a specific persona, a meaningful OKR contribution, and at least two definition of completed outcomes
- [ ] Every story has a story statement, at least two requirements, a happy-path scenario, and at least one edge case
- [ ] No story statement contains solution or feature language
- [ ] All requirements use "shall" — not "should", "may", or "could"
- [ ] The CSV has been opened and spot-checked before import — especially that parent IDs are correct and descriptions have not been truncated
- [ ] Jira fields (status, assignee, labels) are confirmed correct for your project space

---

## Carry-forward

The `.md` output from this skill feeds directly into:
- `interview-prep` — if stories surface open questions that require stakeholder input before refinement
- Jira — via direct CSV import

The CSV is ready to import. No further transformation is needed.
