---
name: empathy-mapper
stage: Discover
activity: Customer need identification
version: 1.0
tone: Analyst — precise, dry, evidence-only
outputs: Human-readable .md + SVG empathy map
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# empathy-mapper

A skill for translating synthesised data into a structured empathy map — what a customer thinks and feels, sees, hears, says and does, and the pains and gains that drive them. Outputs a filled `.md` and a ready-to-share SVG.

---

## Purpose

Need statements and themes tell you what is happening. An empathy map tells you what it is like to be the person experiencing it. This skill takes the outputs of upstream synthesis and produces a structured empathy map grounded in the evidence — not in assumptions about how customers feel.

Each section of the map is populated directly from the data. Where the data is silent, the skill marks the section as unfilled rather than inferring. The output is a working document, not a polished deliverable — it is designed to be corrected, challenged, and carried forward.

---

## When to use

Use this skill when you have synthesised data from one or more upstream sources and need to:
- Build a shared picture of the customer experience before stakeholder interviews or hypothesis development
- Ground a team in what the data says about customer context, not just what customers need
- Produce a visual artefact suitable for a research readout, design kick-off, or async share

Do not use this skill on raw, unprocessed data. If you have not yet run `qual-synthesiser`, `quant-interpreter`, or `need-mapper`, do that first. An empathy map built on unsynthesised data produces a plausible-looking fiction, not a useful tool.

---

## Accepted input formats

**1. AI-ready `.md` outputs from upstream skills**
The preferred input. Paste the carry-forward `.md` from `qual-synthesiser`, `quant-interpreter`, or `need-mapper`. The skill will populate the map sections directly from the structured data.

**2. Pasted synthesis summary**
If you don't have the AI-ready `.md`, paste a summary of your findings. The skill will infer where it can and flag where it cannot.

**3. Both qual and quant outputs**
If you have both, provide both. The skill will draw on each source for the sections it best supports — qual typically informs Think & Feel, Hear, and Say & Do; quant typically informs See and Pains & Gains.

---

## How to use

### Step 1 — Provide your upstream outputs
Paste the relevant upstream `.md` files or synthesis summary. The skill will not begin until it has seen the data.

### Step 2 — Confirm inferred context
The skill will present the following for confirmation before proceeding:

- **Persona** — the customer segment being mapped; if multiple segments appear in the data, you will be asked which to focus on
- **Source(s)** — which upstream outputs have been detected
- **Evidence volume** — number of themes and data points available

Correct what is wrong. Confirm what is right.

### Step 3 — Review and correct the map
The skill populates each section from the data and presents the filled map for your review. Each entry is tagged with its evidence source. You can:
- Remove entries that don't hold up on inspection
- Add entries the data supports but the skill missed
- Mark entries as inferred where the data implies rather than states

The map is not final until you confirm it.

### Step 4 — Request outputs
Once confirmed, request the outputs explicitly:
- *"Give me the `.md`"* — produces the structured markdown file
- *"Give me the SVG"* — produces the empathy map as a shareable SVG
- *"Give me both"* — produces both in sequence
- *"Save it to my tracker/workspace"* — routes the output to a connected work tracker or workspace (see **Saving & integrations** below)

---

## Map sections

| Section | What goes here |
|---------|---------------|
| **Think & feel** | Inner thoughts, hopes, anxieties, and beliefs the customer holds — often not expressed directly. Drawn primarily from interview data and qualitative verbatims. |
| **See** | What the customer observes in their environment — colleagues, competitors, messaging, market signals. |
| **Hear** | What the customer hears from others — colleagues, managers, peers, media. |
| **Say & do** | Observable behaviours and what the customer says out loud — in interviews, support tickets, NPS comments. |
| **Pains** | Frustrations, blockers, risks, and obstacles. Drawn from high-severity themes in qualitative synthesis and negative signals in quant data. |
| **Gains** | What the customer wants to achieve, what success looks like, what would make things better. |

Each section is populated with evidence-grounded bullet points. Entries inferred from patterns rather than stated directly are marked *(inferred)*.

Sections with insufficient data are marked **Unfilled — insufficient evidence** rather than left blank or populated with assumptions.

---

## Output format

### Human-readable `.md`

```markdown
# Empathy map — [Persona name]

**Data sources:** [upstream inputs listed]
**Evidence volume:** [n themes / data points]
**Produced:** [date]

---

## Think & feel
- [Entry — evidence source]
- [Entry — evidence source]
- *(inferred)* [Entry]

## See
- [Entry — evidence source]
- **Unfilled — insufficient evidence** *(if applicable)*

## Hear
- [Entry — evidence source]

## Say & do
- [Entry — evidence source]

## Pains
- [Entry — evidence source]

## Gains
- [Entry — evidence source]

---

## Evidence gaps
- [Section] — [what the data cannot tell us about this section and why]

---

## Carry-forward notes
- [What this map establishes that should be probed in stakeholder interviews]
- [What remains open and requires validation]
```

---

### SVG empathy map

A structured 680px-wide SVG laid out as follows:

- **Top row:** Think & Feel (left) | See (right)
- **Middle row:** Hear (left) | Say & Do (right) — with persona icon centred between the four quadrants
- **Bottom strip:** Pains (left) | Gains (right)

Each section uses a distinct colour ramp. Unfilled sections are visually marked as empty. The persona name is displayed at the centre.

The SVG is suitable for embedding in documents, sharing as an image, or importing into Figma.

Request this output with: *"Give me the SVG"*

---

## Bias guards

**Projection**
If the data contains solution language or PM framing (e.g. "users want X feature"), the skill will reframe it as an experience statement before placing it in the map. It will note the reframe.

**Treating inferred entries as stated**
All entries derived from patterns rather than direct statements are marked *(inferred)*. The skill will flag if inferred entries are being treated as evidence.

**Persona collapse**
If the data contains signal from multiple customer segments, mapping them to a single persona loses the distinction. The skill will flag this if detected and ask whether to map segments separately or acknowledge the conflation explicitly.

**Confirmation bias**
If prior analysis is present and the map aligns with it entirely, the skill will note this and ask whether upstream framing may have shaped what was surfaced.

**HiPPO bias**
If any entry is traceable to a single senior stakeholder rather than customer data, it will be weighted as a single data point and flagged.

---

## Data threshold warning

If the upstream synthesis contains fewer than 5 themes or data points, the skill will display the following before proceeding:

> **Low signal volume warning**
> The upstream data contains [n] themes or data points. The empathy map produced from this volume should be treated as a directional sketch — not a validated representation of the customer. Do not use this output to make resourcing, roadmap, or prioritisation decisions without corroborating evidence.

The map will still be produced. The warning will be repeated in the `.md` header.

---

## Saving & integrations

By default I output a Markdown file and an SVG empathy map you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## What this skill does not do

- It does not validate the map. An empathy map built from synthesised data is a structured hypothesis about the customer experience — not a confirmed account of it.
- It does not replace stakeholder interviews. The map is an input to interview preparation, not a substitute for direct customer contact.
- It does not form a hypothesis. That happens later in the PDLC.
- It does not recommend solutions. The map describes experience, not resolution.
- It does not replace human judgement. The PM is responsible for deciding what the map means and what to do next.

---

## Quality checklist

Before carrying this map forward, confirm:

- [ ] Each entry is grounded in the data — not in what you expected to find
- [ ] Inferred entries are marked as inferred and not treated as stated
- [ ] Unfilled sections are acknowledged — you know where the evidence runs out
- [ ] No solution language has crept into the experience framing
- [ ] If multiple segments exist in the data, the persona scope is explicit
- [ ] Pains and Gains reflect the data — not your interpretation of what matters most

---

## Carry-forward

The outputs from this skill feed directly into:
- `interview-prep` — to generate interview guides that probe and validate the empathy map entries, particularly inferred sections
- `interview-synthesiser` — to cross-reference map entries against what stakeholders surface directly
- `need-mapper` — if not already run, the empathy map surfaces where need statements require more grounding
- `hypothesis-generator` — (later in the PDLC) to form a problem hypothesis grounded in a complete picture of the customer experience
