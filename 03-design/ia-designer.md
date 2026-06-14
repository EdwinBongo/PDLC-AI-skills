---
name: ia-designer
stage: Design
activity: Create information architecture
version: 1.0
tone: Analyst — structured, precise, design-ready
outputs: Sitemap (Mermaid + diagramming-tool-ready) + navigation model + content inventory + labels list + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# ia-designer

A skill for producing the information architecture for a solution at the start of Design. Builds from the journey map and confirmed user needs — producing a sitemap, navigation model, content inventory, and plain-language labels list. Handles both greenfield IA and extensions to an existing product. Runs a structured validation check before finalising output.

---

## Purpose

IA decisions made at the whiteboard get locked in at the wireframe stage and are expensive to reverse during build. A label chosen informally becomes a navigation item, then a database field, then a customer-facing term that appears in four places. A navigation pattern chosen by convention rather than user need produces an experience that is structurally confusing from the first screen.

This skill makes the IA decision explicit and grounded before wireframing starts. It takes the journey stages, in-scope touchpoints, confirmed user needs, and solution requirements from upstream — and produces a structure the design team can wireframe directly from, with the navigation model, content inventory, and labelling already decided.

---

## When to use

Use this skill after `journey-mapper` has produced a confirmed journey map, and before `screen-state-mapper` begins wireframing. The IA is the foundation wireframes are built on — producing it after wireframing has started means retrofitting structure onto screens that were designed without it.

Can also be used independently if a journey map is not available — the skill will ask for what it needs.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `journey-mapper` — journey stages, in-scope touchpoints, solution requirements per stage, gap analysis (primary input)
- `user-needs-documenter` — confirmed user needs and constraints (ensures every need has a home in the IA)
- `validation-synthesiser` — concept refinement recommendations (ensures validated changes are reflected in the IA)
- `user-profile-definer` — user context and use cases (shapes navigation model and labelling decisions)

**2. Existing IA or product structure (if extending an existing product)**
If this initiative adds to or modifies an existing product, provide the existing IA. Accepted formats:
- Uploaded sitemap image, PDF, or diagramming-tool export — the skill will describe what it sees and confirm before proceeding
- Pasted text outline of existing pages and navigation
- A page hierarchy from your workspace or wiki — paste the structure
- Description of the current product structure in plain language

The skill will map new IA decisions against the existing structure and flag any conflicts or inconsistencies.

**3. Description only**
Describe the solution, the user, and what the product needs to contain. The skill will ask structured clarifying questions before producing the IA.

---

## How to use

### Step 1 — Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what it is, in a line
3. **Target users** — who they are and the situation they're in
4. **Content, objects, and sections** — what the product needs to contain and organise (e.g. products and categories; patient records and appointments; accounts and transactions)

If you don't know an answer, say "skip" and I'll use neutral placeholders.

### Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `ia-designer--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

### Step 2 — Provide your inputs
Paste upstream outputs or describe the solution. The skill reads everything before responding.

### Step 3 — Confirm greenfield or extension

> **Is this IA greenfield or an extension of an existing product?**
>
> | Type | What it means |
> |------|--------------|
> | **Greenfield** | This is a new product area, new flow, or new section with no existing structure to map to. The IA is produced from scratch from the journey and user needs. |
> | **Extension** | This initiative adds to or modifies an existing product. The new IA must fit within or extend the current structure. |
>
> If **Extension**: please provide the existing IA now — upload a sitemap, paste a page hierarchy, or describe the current structure. The skill will not proceed until it has reviewed the existing structure.

### Step 4 — Confirm IA type

Based on the journey map and solution concept, the skill identifies the appropriate IA pattern and asks for confirmation:

> **Proposed IA type: [Pattern name]**
>
> | Pattern | What it means | When it fits |
> |---------|--------------|-------------|
> | **Linear flow** | A defined sequence of steps with a clear start and end. Users move forward (and sometimes back) through a prescribed path. | Transactional journeys — checkout, sign-up, onboarding, application submission. No branching navigation; the IA is the sequence of steps. |
> | **Hub and spoke** | A central home or dashboard with sections radiating outward. Users navigate from the hub to a section and return to the hub. | Self-serve portals, account management, dashboards. Users need to access different areas of their account without a prescribed sequence. |
> | **Flat with filters** | A single-level list or catalogue of items, navigable by filter, search, or sort. | Product catalogues, document libraries, notification feeds. No hierarchy — the organisation is through filtering, not structure. |
> | **Nested hierarchy** | Multiple levels of pages — top-level sections, sub-sections, and content pages within them. | Large product areas with many distinct content types — e.g. an enterprise SaaS suite with multiple modules and record types. |
> | **Hybrid** | A combination of patterns — e.g. a hub and spoke dashboard with a linear flow for specific tasks. | Most real products — the hub is navigated freely; specific tasks (checkout, payment) use a linear flow. |
>
> Confirm this pattern or select an alternative. If unsure, describe what the product feels like to navigate and the skill will recommend a pattern.

### Step 5 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Solution:** [What is being designed]
> - **User:** [Who the IA is for]
> - **IA type:** [Pattern confirmed in Step 4]
> - **In-scope sections:** [Inferred from journey stages — the top-level areas the IA needs to cover]
> - **Out-of-scope:** [What is explicitly not part of this IA — neighbouring product areas, other teams' sections]
> - **Existing IA:** [Confirmed / Not applicable — greenfield]
> - **User needs to address:** [List of confirmed needs from user-needs-documenter — will be checked against the IA in Phase 3]

### Step 6 — Review the IA draft

The skill produces the complete IA for review before finalising. You can:
- Restructure sections — merge, split, or rename
- Adjust the navigation model for a specific section
- Add content types the skill missed
- Correct labels the skill got wrong

The IA is not final until you confirm it.

### Step 7 — Request outputs

- *"Give me the sitemap"* — Mermaid diagram + diagramming-tool-ready outline
- *"Give me the navigation model"* — navigation pattern per section with entry and exit points
- *"Give me the content inventory"* — content types per section
- *"Give me the labels list"* — all proposed labels with plain language ratings and jargon flags
- *"Give me the IA issues log"* — Phase 3 validation output
- *"Give me the AI-ready .md"* — structured output for `screen-state-mapper`
- *"Give me everything"*

---

## Pipeline phases and output format

---

### Phase 1 — IA scope and approach

Confirms the IA type, in-scope sections, and — for extensions — how the new sections map to the existing structure.

**For extensions only:**

> **Existing IA review**
>
> The skill reviews the existing structure provided and produces:
>
> | Existing section | Status | Action |
> |-----------------|--------|--------|
> | [Section name] | Unchanged / Modified / Replaced | [What changes and why] |
> | [New section] | New | [Where it sits in the existing structure and why] |
>
> **Conflicts identified:**
> [Any cases where the new IA decision conflicts with the existing structure — e.g. a new navigation pattern that contradicts the existing hub-and-spoke model, or a new label that duplicates an existing term with a different meaning]
>
> Conflicts must be resolved before the IA proceeds. The skill will ask how each conflict should be resolved.

---

### Phase 2 — Content and navigation model

The IA itself. Produced in three formats: structured markdown (for the AI-ready output), Mermaid diagram (for visualisation), and a plain-text outline (for the designer to build into a diagramming tool).

---

#### Sitemap — Mermaid diagram

```mermaid
graph LR
  A["[Product / feature name]"]
  A --> B["[Section 1]"]
  A --> C["[Section 2]"]
  A --> D["[Section 3]"]
  B --> B1["[Sub-section 1.1]"]
  B --> B2["[Sub-section 1.2]"]
  C --> C1["[Sub-section 2.1]"]
  D --> D1["[Step 1 — linear flow]"]
  D1 --> D2["[Step 2]"]
  D2 --> D3["[Step 3]"]
  D3 --> D4["[Confirmation]"]
```

Sections that use a linear flow pattern are shown as a chain. Sections that use hub-and-spoke are shown radiating from a parent node. Flat sections are shown as siblings at the same level.

---

#### Sitemap — plain-text outline

Plain text hierarchy for pasting into a diagramming tool or any team journey/IA template. Indentation indicates hierarchy level.

```
[Product / feature name]
  [Section 1]
    [Sub-section 1.1]
    [Sub-section 1.2]
  [Section 2]
    [Sub-section 2.1]
  [Section 3 — linear flow]
    Step 1: [Step name]
    Step 2: [Step name]
    Step 3: [Step name]
    Confirmation: [Step name]
```

---

#### Navigation model

For each top-level section, the navigation model defines: the pattern used, how users enter, how they move through, and how they exit.

```markdown
## Navigation model

---

### [Section 1] — [Pattern: Hub and spoke / Linear flow / Flat with filters / Nested hierarchy]

**Entry points:**
- [How the user gets here — e.g. "From the account dashboard via the 'My orders' link" / "Direct URL from email notification" / "From the linear flow step 2 back button"]

**Navigation within section:**
- [How the user moves around inside this section — e.g. "From the orders hub, users navigate to individual order detail pages. Each detail page returns to the hub via breadcrumb. No cross-navigation between order detail pages."]

**Exit points:**
- [Where the user goes when they leave this section — e.g. "On task completion: returns to the account dashboard" / "On abandon: user-initiated — returns to wherever they came from via browser back or explicit cancel"]

**Back navigation:**
- [Whether back navigation is supported and what it does — e.g. "Back navigation is supported within the linear flow. Step 3 back returns to Step 2 with previously entered data preserved. No back navigation from the confirmation screen."]

**Dead ends:**
- [Any screens with no forward or back navigation — e.g. "Error screen with no resolution path — link to contact support only"]
- [If none: state explicitly — "No dead ends in this section"]

---

[Repeat for each section]
```

---

#### Content inventory

For each section and sub-section, what content lives there and why.

```markdown
## Content inventory

---

### [Section 1] — [Section label]

**Purpose:** [What the user can do in this section — one sentence]
**User need addressed:** [Which confirmed need from user-needs-documenter this section satisfies]

| Content item | Type | Required? | Source | Notes |
|-------------|------|-----------|--------|-------|
| [Content item name] | [Heading / Body text / Form field / Data display / CTA / Status indicator / Error message / Image / Document] | Required / Optional / Conditional | [Where it comes from — e.g. account system / user input / static copy / dynamic data] | [Any constraints — e.g. "Must display in the user's selected locale" / "Character limit: 120"] |

**What is not in this section:**
[Content that might be expected here but is explicitly excluded — and where it lives instead. E.g. "Full account settings are not shown here — they appear on the settings page, not within the checkout flow, to avoid decision-making distraction at purchase time."]

---

[Repeat for each section and sub-section]
```

---

#### Labels list

Every proposed label in the IA — section names, sub-section names, navigation labels, CTA labels, status labels — reviewed for plain language and jargon risk.

```markdown
## Labels list

| Label | Type | Plain language rating | Jargon flag | Proposed alternative | Notes |
|-------|------|--------------------|-------------|---------------------|-------|
| [Label as proposed] | [Section name / Navigation item / CTA / Status / Error] | ✓ Clear / ⚠ Ambiguous / ✗ Jargon | [Yes / No] | [Alternative if flagged] | [Any regulatory or legal constraint on this label — e.g. "A required disclosure term may need to be used verbatim and cannot be simplified — note this and keep supporting plain-language copy alongside it"] |
```

**Plain language rating definitions:**
- **✓ Clear** — unambiguous to a customer with no domain background. No jargon. Meaning is obvious from the label alone.
- **⚠ Ambiguous** — might be understood differently by different users, or requires context to interpret correctly. Consider revising or adding supporting copy.
- **✗ Jargon** — domain, legal, or technical term that a general customer would not recognise. Must be replaced unless regulatory or legal constraints require the specific term.

**Regulatory label constraints:**
Where a label is flagged as jargon but cannot be changed due to regulatory or legal requirements, the skill will note this explicitly and recommend supporting plain-language copy alongside the required term rather than replacing it.

---

### Phase 3 — IA validation check

Before the IA is finalised, the skill runs four checks:

**Check 1 — User needs coverage**
Every confirmed user need from `user-needs-documenter` must have a clear home in the IA. The skill maps each need to the section(s) that address it:

| User need | Addressed in | Confidence |
|-----------|-------------|------------|
| [Need statement] | [Section name] | ✓ Fully addressed / ⚠ Partially addressed / ✗ Not addressed |

Any need marked ✗ Not addressed is flagged as a gap that must be resolved before wireframing begins.

**Check 2 — Journey continuity**
Every stage from the `journey-mapper` output must map to at least one section in the IA. The skill checks for journey stages with no IA home:

| Journey stage | Maps to IA section | Status |
|--------------|-------------------|--------|
| [Stage name] | [Section name] | ✓ Mapped / ✗ No home — gap |

**Check 3 — Navigation dead ends**
The skill checks for screens or sections with no clear exit path — places where a user could get stuck. Any dead end is flagged with a recommended resolution.

**Check 4 — Label consistency**
The skill checks for labels that are used inconsistently across the IA — the same concept referred to by two different names, or the same label used for two different concepts. Inconsistent labelling at the IA stage becomes a content problem during build.

**IA issues log:**

| # | Issue | Type | Section | Severity | Recommended action |
|---|-------|------|---------|----------|--------------------|
| 1 | [Issue description] | Needs gap / Journey gap / Dead end / Label inconsistency | [Section] | High / Medium / Low | [Specific action] |

Severity:
- **High** — blocks wireframing or creates a structural problem that will be expensive to fix later
- **Medium** — should be resolved before wireframing but does not block it
- **Low** — note for the design team; can be addressed during wireframing

---

## Bias guards

**Convention over user need**
Navigation patterns are often chosen by convention — "we always use a hub and spoke" — rather than because they fit the user's journey. The skill recommends a pattern based on the journey structure and user goals, not on what's familiar. If the recommended pattern differs from the existing product's pattern, it will say so explicitly and explain why.

**IA as a feature list**
Information architecture should be organised around user goals, not product features or internal team structures. If the proposed section names map to internal teams (e.g. "Operations", "Fulfilment Ops") rather than user tasks (e.g. "My orders", "Track delivery"), the skill will flag this and propose user-centred alternatives.

**Jargon normalisation**
Domain jargon becomes invisible to teams that use it daily. The plain language check in Phase 3 is applied regardless of how familiar the labels feel internally. If a label would not be immediately clear to a customer with no domain background, it is flagged.

**Premature granularity**
An IA that specifies every field and every interaction is not an IA — it is a wireframe spec without the wireframes. The content inventory covers content types and purposes, not individual fields or copy. If the skill is being asked to specify at field level, it will redirect to `screen-state-mapper`.

**Orphaned sections**
Sections that appear in the sitemap but have no entry point from the journey map are flagged in Phase 3. A section no user can find is a section that doesn't need to exist.

---

## Data threshold warning

If no upstream outputs are provided and the description of the solution is very high-level — less than enough to identify what content the product needs to contain — the skill will display:

> **Insufficient context for IA**
> The information provided is not sufficient to produce a grounded IA. An IA built without knowing what content the product needs to contain and what user needs it must address will produce structure without purpose. Before proceeding, provide at least one of: the journey map from `journey-mapper`, the user needs from `user-needs-documenter`, or a description specific enough to identify the content the product must contain and the tasks users must be able to complete.

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

The Mermaid diagram can be added to most wikis and workspaces natively — paste the diagram code into a Mermaid macro or code block.

---

## What this skill does not do

- It does not produce wireframes. That is `screen-state-mapper`.
- It does not write copy or finalise labels. It proposes plain-language labels and flags jargon — the UX writing team refines them using `plain-language-reviewer`.
- It does not design the visual layout of any screen. IA is structure and organisation — visual design happens in wireframing and beyond.
- It does not replace a card sorting or tree testing exercise for complex or contested IA decisions. For large product areas where the right organisation is genuinely uncertain, user research into IA is worth doing before this skill is run.
- It does not produce a full content audit. The content inventory covers content types and purposes — a full content audit (cataloguing every existing piece of content) is a separate exercise.

---

## Quality checklist

Before carrying the IA into wireframing, confirm:

- [ ] Every confirmed user need has a home in the IA — Phase 3 Check 1 is clean
- [ ] Every journey stage maps to at least one IA section — Phase 3 Check 2 is clean
- [ ] No navigation dead ends exist — or all dead ends have a documented resolution
- [ ] All labels are either ✓ Clear or flagged with a plan to resolve before wireframing
- [ ] Regulatory label constraints are documented — the design team knows which labels cannot be simplified
- [ ] For extensions: all conflicts with the existing IA are resolved — no new section contradicts an existing pattern or label
- [ ] The IA issues log has been reviewed — High severity issues are resolved before wireframing begins
- [ ] The content inventory specifies what type of content lives in each section — not blank rows

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `screen-state-mapper` — the IA sections, navigation model, and content inventory become the input for defining screens and their states
- `plain-language-reviewer` — the labels list, particularly flagged items, feeds into copy review
- `a11y-annotator` — navigation model and content types inform accessibility annotation requirements
- `design-critique-facilitator` — the IA is a primary reference for the design critique, alongside the wireframes
