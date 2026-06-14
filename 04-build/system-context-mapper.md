---
name: system-context-mapper
stage: Build
activity: Define system components and boundaries
version: 1.0
tone: Analyst — precise, technical, architecture-ready
outputs: C4 Level 1 and Level 2 diagrams (Mermaid) + system boundary definition + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# system-context-mapper

A skill for producing a C4-style system context and container diagram for a solution at the start of technical architecture work. Produces Level 1 (context — the solution as a black box with users and external systems) and Level 2 (containers — the major deployable units and how they communicate). Both levels are produced as Mermaid diagrams. Also produces a written system boundary definition flagging external dependencies not surfaced in the POC.

---

## Purpose

Architecture conversations start from a shared picture of the system. Without one, every technical discussion rebuilds context from scratch — who the users are, which external systems are involved, where the boundary of this initiative sits relative to existing systems, and what the major moving parts are.

This skill produces that shared picture before detailed technical design begins. It does not replace architecture design — it establishes the system boundary and component structure that architecture design works within. The C4 diagrams it produces are the starting point for technical discussions, not the end of them.

---

## When to use

Use this skill at the start of the technical architecture work in solution design — after a proof-of-concept has confirmed technical feasibility and before detailed technical design begins (`architecture-decision-recorder`, `nfr-definer`). Can also be used earlier, after a technical feasibility assessment, if the team needs a shared system picture before the POC.

---

## Accepted input formats

**1. Proof-of-concept findings (recommended)**
The confirmed architecture option, what was proven technically, and any conditions or open questions. The container diagram is built from the architecture option the POC confirmed.

**2. `handoff-packager` AI-ready `.md` (optional)**
Provides the screen inventory and component list — useful for ensuring the Level 2 diagram includes the front-end containers the design team has specified.

**3. `ia-designer` AI-ready `.md` (optional)**
Navigation model and content inventory — helps identify which front-end containers map to which IA sections.

**4. Description of the solution**
If upstream outputs are not available, describe the solution — what it does, who uses it, which external systems it connects to, and what the major technical components are. The skill will ask structured clarifying questions before producing the diagrams.

---

## How to use

### Step 1 — Provide inputs
Paste upstream outputs or describe the solution. The skill reads everything before responding.

### Step 2 — Confirm cloud hosting

> **Is this solution cloud-hosted?**
>
> | Option | What it means |
> |--------|--------------|
> | **AWS** | The skill uses AWS-canonical names — EC2/ECS, API Gateway, RDS, SQS, etc. |
> | **Azure** | The skill uses Azure-canonical component names — App Service, API Management, SQL Database, Service Bus, etc. |
> | **GCP** | The skill uses GCP-canonical names — Cloud Run, Cloud Endpoints, Cloud SQL, Pub/Sub, etc. |
> | **On-premises / hybrid** | The skill uses generic component names and notes the hosting context. |
> | **Not yet decided** | The skill uses generic component names and flags hosting as an open architecture decision. |

### Step 3 — Confirm system boundary

Before building the diagrams, the skill confirms what is in scope:

> **System boundary — please confirm**
>
> Based on the inputs provided, the following are proposed as in scope for this initiative:
>
> **Users:**
> - [User type 1 — e.g. "End customer — primary user of the digital product"]
> - [User type 2 — e.g. "Support agent — internal user accessing the admin interface"]
>
> **Systems owned by this initiative (new or significantly modified):**
> - [System 1 — e.g. "Customer-facing web application"]
> - [System 2 — e.g. "Order submission API"]
>
> **External systems this initiative connects to (existing, not owned by this initiative):**
> - [External system 1 — e.g. "Account management system — read access to account data"]
> - [External system 2 — e.g. "Fulfilment service — write access to submit new orders"]
> - [External system 3 — e.g. "Identity provider — authentication"]
>
> **Out of scope (existing systems not modified by this initiative):**
> - [System — e.g. "Billing system — referenced but not touched"]
>
> Confirm, adjust, or add before the diagrams are produced. The boundary definition drives both levels of the diagram.

### Step 4 — Confirm inferred context

> **Inferred context — please confirm or correct**
>
> - **Solution:** [What is being built]
> - **Cloud hosting:** [Provider / On-premises / Not yet decided]
> - **POC-confirmed architecture:** [From proof-of-concept findings if available]
> - **Users in scope:** [List]
> - **External systems:** [List]
> - **Open dependencies flagged in POC:** [Any conditions from proof-of-concept findings]

### Step 5 — Review the diagrams

The skill produces both levels of diagram for review. You can:
- Add a container the skill missed
- Correct a connection label
- Move a component from in-scope to out-of-scope or vice versa
- Ask for the diagram to use different component names

### Step 6 — Request outputs

- *"Give me the Level 1 diagram"* — context diagram (Mermaid)
- *"Give me the Level 2 diagram"* — container diagram (Mermaid)
- *"Give me the boundary definition"* — written system boundary document
- *"Give me the AI-ready .md"* — structured output for architecture-decision-recorder and nfr-definer
- *"Give me everything"*

---

## Output format

---

### Level 1 — System context diagram

Shows the solution as a single system, with the users who interact with it and the external systems it connects to. No internal detail.

```mermaid
graph TB
  subgraph Users
    U1["[User type 1]\n[Brief description]"]
    U2["[User type 2]\n[Brief description]"]
  end

  S["[Solution name]\n[One-line description of what it does]"]

  subgraph External["External systems"]
    E1["[External system 1]\n[Owner / type]"]
    E2["[External system 2]\n[Owner / type]"]
    E3["[External system 3]\n[Owner / type]"]
  end

  U1 -->|"[Interaction — e.g. 'Uses via web browser / mobile']"| S
  U2 -->|"[Interaction — e.g. 'Manages via admin interface']"| S
  S -->|"[Data flow — e.g. 'Reads account data via API']"| E1
  S -->|"[Data flow — e.g. 'Submits orders via API']"| E2
  E3 -->|"[Data flow — e.g. 'Authenticates users via OAuth 2.0']"| S
```

---

### Level 2 — Container diagram

Opens the solution boundary and shows the major deployable units — web applications, APIs, databases, message queues — and how they communicate. One box per deployable unit or major runtime process.

```mermaid
graph TB
  subgraph Users
    U1["[User type 1]"]
    U2["[User type 2]"]
  end

  subgraph Solution["[Solution name]"]
    WA["[Web application]\n[Technology — e.g. 'React SPA / static web hosting']\n[Responsibility — e.g. 'Delivers the customer-facing UI']"]
    API["[API layer]\n[Technology — e.g. 'Node.js REST API / managed app service']\n[Responsibility — e.g. 'Handles business logic and orchestrates data access']"]
    DB["[Database]\n[Technology — e.g. 'Managed relational database']\n[Responsibility — e.g. 'Stores order submissions and session state']"]
    MQ["[Message queue — if applicable]\n[Technology — e.g. 'Managed message queue']\n[Responsibility — e.g. 'Async event delivery to fulfilment service']"]
  end

  subgraph External["External systems"]
    E1["[External system 1]"]
    E2["[External system 2]"]
    E3["[External system 3]"]
  end

  U1 -->|"HTTPS"| WA
  U2 -->|"HTTPS"| WA
  WA -->|"HTTPS / JSON"| API
  API -->|"SQL / TLS"| DB
  API -->|"HTTPS / REST"| E1
  API -->|"AMQP"| MQ
  MQ -->|"AMQP"| E2
  E3 -->|"OAuth 2.0"| API
```

---

### System boundary definition

```markdown
# System boundary definition — [Solution name]
[Date] · Cloud hosting: [Provider / On-premises / TBD]

---

## In scope — systems owned or significantly modified by this initiative

| System / Container | Type | Owner | What changes |
|-------------------|------|-------|-------------|
| [Container name] | [Web app / API / Database / Queue / etc.] | [Team] | [New / Significantly modified — brief description] |

---

## External dependencies — systems this initiative connects to but does not own

| System | Owner | Connection type | Data exchanged | Dependency risk |
|--------|-------|----------------|----------------|----------------|
| [External system] | [Team / vendor] | [Sync API / Async event / Batch / etc.] | [What data flows in each direction] | [Low / Medium / High — based on POC findings or assessment] |

**Dependency risks flagged:**
[Any external dependency where the POC found a caveat, or where the connection has not yet been tested]

- [Dependency 1 — risk description and recommended action]
- [Dependency 2]

If no risks: state explicitly — "No dependency risks identified at this stage."

---

## Out of scope — existing systems not modified by this initiative

| System | Why listed | Interaction |
|--------|-----------|-------------|
| [System name] | [Why it is mentioned — e.g. "Referenced in user journey but not touched by this initiative"] | [How it relates — e.g. "Data flows into [external system] which this initiative does connect to"] |

---

## Open architecture decisions

Decisions about the system boundary or container structure that have not yet been made.

| Decision | Options | Recommended | Owner | By when |
|----------|---------|-------------|-------|---------|
| [e.g. "Cloud hosting provider not yet decided"] | [AWS / Azure / On-premises] | [e.g. "AWS — consistent with the organisation's existing infrastructure"] | [Architecture lead] | [Date] |
| [e.g. "Async vs sync for fulfilment service integration"] | [Sync REST / Async via message queue] | [e.g. "Async — confirmed viable in POC, reduces coupling"] | [Engineering lead] | [Date] |
```

---

## Bias guards

**Level creep**
The skill produces Level 1 and Level 2 only. If the description of containers begins to include classes, modules, or internal implementation detail, the skill will flag this and redirect — Level 3 (components within a container) belongs in engineering's own tooling, not in this skill's output.

**Boundary inflation**
If the system boundary includes systems that are not being modified by this initiative, the skill will flag this and ask whether they should be moved to the external systems or out-of-scope sections. A boundary that includes everything is a boundary that defines nothing.

**Undocumented dependencies**
External systems that appear in the container diagram but were not surfaced in the POC or upstream outputs are flagged as potential risks. A dependency the team has not tested is a risk that should be named before technical design proceeds.

**Technology assumption**
If cloud hosting is "Not yet decided", the diagrams use generic names. The skill will not assume a cloud provider — technology stack decisions are architecture decisions that belong in `architecture-decision-recorder`.

---

## What this skill does not do

- It does not produce Level 3 (component) or Level 4 (code) C4 diagrams. Those belong in engineering's tooling.
- It does not make technology stack decisions. Those are documented using `architecture-decision-recorder`.
- It does not define API contracts. That is a separate engineering activity.
- It does not assess security threats. That is handled by InfoSec via `design-sign-off-router`.
- It does not replace a formal architecture review. It produces the starting point for that conversation.

---

## Quality checklist

Before carrying the diagrams into technical design, confirm:

- [ ] Level 1 diagram includes every user type and every external system the solution connects to
- [ ] Level 2 diagram includes every major deployable unit — nothing significant is hidden inside a single container
- [ ] Every connection has a label — protocol, data format, or direction
- [ ] External dependency risks are documented — the team knows which connections have not been tested
- [ ] Open architecture decisions are listed — the team knows what is not yet decided
- [ ] The boundary definition has been reviewed by the engineering lead — not just the PM

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

The Mermaid diagrams render natively in most of these workspaces using their built-in Mermaid support.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `architecture-decision-recorder` — the container structure and open architecture decisions become context for ADR production
- `nfr-definer` — the container list informs which NFR categories are relevant and what the performance, availability, and security requirements apply to
- A follow-up POC brief — if a second POC is needed for an untested dependency, the boundary definition provides the context
