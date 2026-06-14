---
name: customer-validator
stage: Design
activity: Run customer validation sessions
version: 1.0
tone: Researcher — structured, participant-centred, bias-aware
outputs: Session guide + observer framework + AI-ready .md, .docx
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# customer-validator

A skill for producing a tailored customer validation session guide. Asks how the session will be run, then produces a format-specific guide — moderated in-person, moderated remote, or unmoderated — with task scripts, probing questions, an observation framework, and timing. Takes the concept prototype and screener output as context.

---

## Purpose

Customer validation sessions produce the findings that determine whether a concept proceeds to Design. The quality of those findings depends almost entirely on how the session is run — what the facilitator says, what they don't say, how they introduce the prototype, and how they respond when a participant struggles.

A poorly structured session produces confirmation. A well-structured session produces truth. The difference is usually preparation — having the right questions, in the right order, with the right probes ready, before the participant enters the room.

This skill produces that preparation. It does not script the session to the point that it becomes an interview — it gives the facilitator a structured framework they can work from while staying genuinely responsive to what the participant does and says.

---

## Before we start: your context

I don't assume anything about your industry. Tell me:

1. **Industry / domain** — e.g. e-commerce, healthcare, fintech, B2B SaaS, public sector
2. **Product or service** — what it is, in a line
3. **Target users** — who they are and the situation they're in
4. **What's being validated** — the concept or prototype these sessions will test
5. **Who you're validating with** — the participants and how they were recruited

If you don't know an answer, say "skip" and I'll use neutral placeholders.

---

## Tailor this skill to your world

If you work in one fixed industry, I can rewrite this skill around it — regenerating every example, default, and placeholder around your product, users, and terminology — and save it as a personalized copy (e.g. `customer-validator--[industry].md`) you can reuse. This assumes a single, fixed industry.

Reply **"tailor it"** to generate the personalized copy, or **"use as-is"** to run the generic version now.

---

## When to use

Use this skill when:
- A validation prototype has been produced (through `concept-prototype-prompter` or otherwise)
- Participants have been or are being recruited (through `screener-writer` or otherwise)
- The facilitator needs a session guide before the first session runs

Use it before the first session — not during or after. A guide written mid-series will be influenced by what was heard in earlier sessions, which introduces bias into the remaining sessions.

---

## Accepted input formats

**1. Upstream skill outputs (preferred)**
Paste the AI-ready `.md` from:
- `concept-prototype-prompter` — prototype tasks, screens, and scope (shapes task order and prompts)
- `screener-writer` — participant qualifying criteria and profile (shapes context-setting and consent framing)
- `user-profile-definer` — user context, goals, frustrations (shapes observation framework)
- `pov-test-designer` — if a PoV test is running in parallel, the primary metrics inform what to observe

**2. Description of prototype and participants**
Describe what the prototype covers, who the participants are, and what the research is trying to learn. The skill will ask clarifying questions before producing the guide.

---

## How to use

### Step 1 — Provide your inputs
Paste upstream outputs or describe the session context. The skill reads everything before responding.

### Step 2 — Choose session format

> **How will you run the sessions?**
>
> | Format | Description |
> |--------|-------------|
> | **Moderated — in person** | Facilitator and participant in the same room. Participant uses the prototype on a device. Facilitator observes directly. |
> | **Moderated — remote** | Facilitator and participant on a video call. Participant shares their screen or uses a shared prototype link. Facilitator observes via screen share. |
> | **Unmoderated** | Participant completes tasks independently using a platform (e.g. Maze, UserTesting). No facilitator present. Observations come from recordings, click paths, and completion data. |
>
> The guide structure, introduction script, task prompts, and observation framework differ by format. Select one before the skill proceeds.

### Step 3 — Confirm session parameters

> **Session parameters — please confirm**
>
> - **Session length:** [e.g. 60 minutes — will be asked if not provided]
> - **Number of tasks:** [From prototype brief — inferred or asked]
> - **Recording:** [Will the session be recorded? Yes / No / Participant consent required]
> - **Note-taker:** [Will there be a separate note-taker, or does the facilitator take notes?]
> - **Observer(s):** [Will any stakeholders be observing? Yes / No — affects how the observer framework is structured]
> - **Incentive:** [Will participants be compensated? Details if yes — affects closing section]

### Step 4 — Review the session guide

The skill produces a complete draft guide for review. You can:
- Adjust timing per section
- Add probing questions for specific areas you want to explore
- Ask for an alternative introduction if the framing doesn't feel right
- Request a note-taker version (condensed, with space for notes inline)

### Step 5 — Request outputs

- *"Give me the session guide"* — full facilitator guide
- *"Give me the observer framework"* — separate sheet for stakeholders observing the session
- *"Give me both"*
- *"Give me the AI-ready .md"* — structured output for `validation-synthesiser`

---

## Output format — moderated session guide (in-person and remote)

The guide is structured in six sections. Timing is suggested throughout — facilitators should treat it as a guide, not a script.

---

```markdown
# Customer validation session guide — [Concept name]
[Date] · Format: [In-person / Remote] · Length: [X minutes]
Facilitator: [Name] · Note-taker: [Name / None]

---

## Before the session — facilitator checklist

- [ ] Prototype is working and loaded on the device / shared link is tested
- [ ] Screen recording is set up and tested (if applicable)
- [ ] Note-taking document is open and ready
- [ ] Observer briefing has been sent (if observers are joining)
- [ ] Consent form is ready (physical or digital)
- [ ] Incentive is confirmed and ready to give at the end

**Remote additional:**
- [ ] Video call link is tested
- [ ] Participant has been sent prototype link and instructions in advance
- [ ] Screen share is working
- [ ] Backup plan if screen share fails — [e.g. participant describes what they see while facilitator follows on their own device]

---

## Section 1 — Introduction and consent [5–8 minutes]

**Purpose:** Make the participant comfortable, set expectations, and get consent. Do not reveal what specifically you are testing.

**Script:**
> "Thank you for joining us today — I really appreciate your time. My name is [name] and I'll be leading our session today. [Note-taker name] is here taking notes so I can focus on our conversation.
>
> Before we start, I want to explain what we're doing today and get your consent. We're a product team at [organisation] and we're in the early stages of exploring some ideas. We're not testing you — we're testing our ideas, and anything you find confusing or difficult is our problem to fix, not yours.
>
> We'll be looking at something we're working on together and I'll ask you to do a few tasks with it. I'm really interested in your honest reactions — what makes sense, what doesn't, what you'd expect to happen. There are no wrong answers and no right answers. If something confuses you, please say so — that's exactly what we're here to learn.
>
> [If recording:] With your permission, I'd like to record our session today — the recording will only be used by our team for research purposes and won't be shared outside the team. You can withdraw consent at any time. Is that okay with you?"

**Consent:** [Obtain verbal or written consent per your organisation's requirements]

**Housekeeping:**
> "A couple of practical things before we start: we have about [X] minutes today. If at any point you'd like to stop or take a break, just say so. And please feel free to think out loud as you work through things — tell me what you're noticing, what you're thinking, what you'd expect to happen next. It really helps us."

---

## Section 2 — Warm-up [5–8 minutes]

**Purpose:** Get the participant talking about their real experience before they see the prototype. Establishes their context and primes honest reactions. Do not show the prototype yet.

**Questions:**

1. "To start, can you tell me a bit about the last time you [relevant experience — e.g. returned something you bought online]? Just walk me through what that was like."

2. "What did you do first? And then what happened?"

3. "Was there anything about that experience that was particularly [easy / frustrating / surprising]?"

4. [Optional — if relevant to prototype:] "When you're doing something like [relevant task] — do you usually do that on your phone, on a computer, or some other way?"

**Facilitator notes:**
- Listen for language the participant uses to describe their experience — note any phrases that come up. These may be useful in synthesis.
- Do not share your own views or reactions. If they ask what you think, redirect: "I'm really interested in your experience — what was your take?"
- Do not rush this section. Warm-up rapport makes the prototype tasks more natural.

---

## Section 3 — Prototype tasks [[X] minutes — scaled to number of tasks]

**Purpose:** Observe the participant using the prototype to complete realistic tasks. The goal is to observe behaviour, not to explain the prototype.

**Prototype introduction:**
> "Okay — I'm going to show you something we've been working on. This is an early version, so some things might not be fully built out yet — but I'd like you to treat it as if it were real and try to use it as you normally would.
>
> [In-person:] I'll hand you the device and ask you to work through a few things. [Remote:] You should be able to see the prototype on your screen now — can you confirm you can see it?
>
> Remember, think out loud as you go — tell me what you're looking at, what you're thinking, what you'd do next."

---

**Task [n]: [Task name]**

*Facilitator context (not read aloud):* [Brief description of what this task tests and why it matters — from prototype brief]

**Task prompt — read verbatim:**
> "[Task prompt — written as a realistic scenario. E.g. 'Imagine you ordered a jacket online and it arrived a size too small. You'd like to return it for a refund. Use what I've shown you to do that.']"

**Timing:** [X minutes]

**What to observe:**
- [ ] Where does the participant look first?
- [ ] Do they hesitate — and where?
- [ ] Do they attempt the right action, a different action, or no action?
- [ ] Do they read the content or scan it?
- [ ] Do they express confusion, confidence, or frustration — and at what point?

**Probing questions — use selectively, not all at once:**
- "What are you thinking right now?"
- "What would you expect to happen if you did that?"
- "Is that what you expected?"
- "What would you do next if this were real?"
- "Is there anything here that's unclear?"
- "What does [specific element] mean to you?"

**Error state prompt (if participant reaches error state):**
> [Do not intervene immediately. Allow the participant to encounter and respond to the error. If they are stuck for more than 30 seconds:] "What are you thinking? What would you do?"

**If the participant is stuck and cannot proceed:**
> "That's really helpful — let's move on. I'm going to [reset / navigate] so we can look at the next part."
*[Do not explain what they should have done. Make a note of the sticking point and move on.]*

**End of task check-in:**
> "Before we move on — what was that like? Was there anything that was particularly clear or unclear?"

---

[Repeat Task section for each task]

---

## Section 4 — Concept reaction [8–10 minutes]

**Purpose:** Get the participant's overall reaction to the concept — now that they've used it — without leading them.

**Questions:**

1. "Now that you've had a chance to use it — what's your overall reaction? What stood out to you?"

2. "Was there anything that worked the way you'd expect? And anything that didn't?"

3. "If this existed — would it be something you'd use? Why or why not?"

4. "Is there anything that's missing — something you'd want that you didn't see here?"

5. "Thinking about the last time you [relevant experience] — would something like this have made a difference? How?"

**Facilitator notes:**
- Let the participant lead. If they go somewhere unexpected, follow them.
- Do not defend the concept. If they criticise something, acknowledge it neutrally: "That's really useful to hear — can you say more about that?"
- Do not explain how the concept works. If they misunderstood something, make a note — misunderstandings are findings.

---

## Section 5 — Closing [5 minutes]

**Purpose:** Surface anything not yet covered, thank the participant, and handle incentive.

**Questions:**

1. "Is there anything else you'd want to tell us — anything you noticed that we didn't ask about?"

2. "Was there anything about today's session that you found surprising — either what we showed you or the questions we asked?"

**Closing:**
> "That's really all our questions — thank you so much for your time today. This has been genuinely useful. [If recording:] The recording will stay within our research team. [Incentive:] We have [incentive details] for you as a thank-you for your time. Do you have any questions for us before we wrap up?"

---

## Section 6 — Debrief notes [immediately after, 5 minutes]

**Purpose:** Capture immediate impressions before the next session. Do not do this in front of the participant.

Immediately after each session, note:

1. **Top 3 things observed** — the most significant moments, in order of importance
2. **Strongest positive reaction** — what worked, and at what moment
3. **Strongest negative reaction / sticking point** — what didn't work, and at what moment
4. **Anything unexpected** — responses or behaviours not anticipated
5. **Confidence in this participant** — were they engaged and genuine? Any quality concerns?

These debrief notes feed directly into `validation-synthesiser`.
```

---

## Observer framework

A separate document for stakeholders observing the session. Observers should not speak during the session, and this framework ensures their observations are structured consistently — making synthesis easier.

```markdown
# Observer framework — [Concept name]
[Date] · Session [n of total]

**Participant ID:** [e.g. P1 — do not use names in observer notes]
**Observer:** [Name]

---

## What to observe

For each task, note:

**Task [n]: [Task name]**

| Observation | Notes |
|-------------|-------|
| First action taken | |
| Hesitation points (where and how long) | |
| Errors or wrong paths attempted | |
| Verbal reactions (what they said, exact words if possible) | |
| Non-verbal reactions (confusion, surprise, satisfaction) | |
| Where they succeeded or failed | |

---

## After the prototype tasks

| | Notes |
|--|-------|
| Overall reaction — positive or negative? | |
| Strongest positive moment | |
| Strongest negative moment or confusion | |
| Anything unexpected | |
| Your single most important observation from this session | |

---

## Do not

- Speak during the session without the facilitator's invitation
- React visibly to participant responses
- Share your observations with other observers until after synthesis
- Take photos or screenshots of the participant
```

---

## Output format — unmoderated guide

For unmoderated sessions, the guide produces a task script formatted for upload to an unmoderated testing platform (Maze, UserTesting, or equivalent), plus an observation checklist for reviewing recordings.

**Task script structure per task:**

```
Task [n]: [Task name]

Scenario:
[Task prompt — written as a realistic scenario. Same format as moderated, but written for a participant reading alone with no facilitator.]

Instructions:
[Specific instruction for the platform — e.g. "Please think out loud as you complete this task. Use the prototype below to [specific task]."]

Success condition (internal — not shown to participant):
[Observable completion state — e.g. "Participant reaches the return confirmation screen"]

Questions after this task:
1. [Post-task question 1 — e.g. "How easy or difficult was it to complete that task?" (scale)]
2. [Post-task question 2 — open text — e.g. "Was there anything confusing about that process?"]
```

**Observation checklist for recording review:**

```markdown
# Unmoderated session review — [Concept name]
Participant ID: [n] · Reviewed by: [Name] · Date: [Date]

For each task:
- [ ] Did the participant complete the task? Yes / No / Partial
- [ ] Time on task: [seconds]
- [ ] First click / first action: [where]
- [ ] Error paths taken: [describe]
- [ ] Post-task rating: [score]
- [ ] Post-task open text: [quote]

Overall:
- [ ] Completion rate across all tasks: [n/total]
- [ ] Most common sticking point: [describe]
- [ ] Most common success: [describe]
- [ ] Notable quote: [verbatim]
```

---

## Bias guards

**Leading task prompts**
Task prompts that imply how the prototype should be used, or that signal which features are important, produce sessions where participants confirm rather than reveal. Every task prompt is reviewed for leading language before the guide is produced.

**Explaining the prototype**
The most common facilitator error is explaining something the participant struggled with. The skill includes explicit facilitator notes throughout — "do not explain, observe and note" — and the guide does not include explanatory language that the facilitator would use during tasks.

**Rushing to reaction**
Concept reaction questions asked too early — before the participant has had enough time with the prototype — produce surface reactions based on aesthetics or first impressions, not on use. Section 4 comes after all tasks are complete for this reason.

**Observer contamination**
If observers share their reactions with each other during or between sessions, it introduces bias into the remaining sessions and into synthesis. The observer framework explicitly instructs observers not to share observations until synthesis.

**Single-task prototypes**
A prototype that only supports one task produces sessions where the facilitator is forced to improvise beyond the scope of the guide. The skill will flag if the prototype brief covers only one task and recommend designing at least 2–3 tasks to give the session enough material to work with.

---

## What this skill does not do

- It does not run the session. It prepares the facilitator to run it.
- It does not recruit participants. That is `screener-writer`.
- It does not synthesise findings. That is `validation-synthesiser`.
- It does not replace facilitation experience. The guide gives a less experienced facilitator a strong foundation — it does not substitute for practice.

---

## Quality checklist

Before the first session, confirm:

- [ ] The session guide has been read end-to-end by the facilitator — not skimmed
- [ ] Task prompts have been rehearsed out loud — they should feel natural, not read
- [ ] The observer framework has been sent to all observers with instructions not to speak
- [ ] The prototype is tested on the same device and connection type the participant will use
- [ ] Debrief note template is ready — filled in within 5 minutes of each session ending
- [ ] At least one practice run has been done (with a colleague, not a real participant) if this is the facilitator's first time running this type of session

---

## Saving & integrations

By default I output a Markdown file (and a .docx where this skill notes it) you can save or share.

If you use a work tracker or workspace — Jira, Linear, Asana, Notion, Confluence, or similar — I'll format the output for it. If you already have one connected to Claude, I'll push it there automatically once you confirm the destination. If nothing is connected, I'll give you the formatted content plus quick paste-in steps.

---

## Carry-forward

The AI-ready `.md` from this skill feeds directly into:
- `validation-synthesiser` — the task structure, observation framework, and debrief note format are carried forward as the synthesis framework
