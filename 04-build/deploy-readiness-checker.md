---
name: deploy-readiness-checker
stage: Build
activity: Technical deployment readiness and rollback planning
version: 1.0
tone: Analytical — structured, risk-aware, release-ready
outputs: Deployment readiness checklist + rollback plan (.md + .docx) + AI-ready .md
integrations: connected work tracker or workspace if available (e.g. Jira, Linear, Notion, Confluence); otherwise file output
---

# deploy-readiness-checker

A skill for confirming a release is technically safe to deploy — and for writing the rollback plan before you need it. Engineering-facing: it checks the mechanics of getting code into production safely (tests, migrations, flags, monitoring, capacity, on-call) and defines exactly how to back out if it goes wrong. Distinct from the go-to-market `launch-readiness-checker`, which asks whether the business is ready to launch.

---

## Purpose

Most failed deployments fail in predictable ways: an untested migration locks a table, a feature flag defaults to the wrong state, monitoring isn't wired up so the team finds out from customers, or capacity isn't there for the traffic the change invites. And when something does go wrong, the rollback is improvised live, under pressure, by whoever is awake — often discovering mid-incident that the migration can't be reversed.

A deployment readiness check turns that from luck into a procedure. It confirms the prerequisites are genuinely met — not assumed — before the deploy starts, and it writes the rollback plan in advance, including the specific signals that should trigger it and the exact steps to execute it. The result is a release that goes out on evidence, a team that knows what "too far gone" looks like, and a way back that was tested before it was needed.

This skill covers the technical, engineering-facing readiness of a deployment. It is distinct from `launch-readiness-checker`, which covers go-to-market readiness — comms, support, enablement, and the business decision to launch. Run this one to confirm the system is safe to ship; run that one to confirm the organisation is ready to announce.

---

## When to use

Use this skill in delivery, when a build has passed testing and a production deployment is being planned — ideally a few days before the deploy, so the open items it surfaces can be closed before the window, not during it.

Do not use this skill when:
- The build has not passed functional testing — readiness presumes a tested build (`test-plan-writer`, `uat-planner`)
- You mean go-to-market launch readiness — that is `launch-readiness-checker`. This skill is engineering-facing and stops at "the system is safely live."
- There is no rollback path at all and you're deploying anyway — the skill will still produce the checklist, but it will flag the absence of a back-out plan as a release risk, not pass over it.

---

## Accepted input formats

1. `runbook-writer` output — the operational runbook (deploy steps, recovery procedures) this check verifies is ready and accurate
2. `nfr-definer` AI-ready `.md` — non-functional targets (availability, capacity, monitoring thresholds) the deployment must not breach
3. `dependency-mapper` output — upstream and downstream dependencies that affect deploy sequencing and rollback safety
4. Pasted release notes, migration scripts, or a description of what is being deployed and how

---

## How to use

### Step 1 — Provide inputs
Paste all available inputs. The skill reads everything before responding.

### Step 2 — Confirm the release shape

> **Release under review**
>
> - **What's deploying:** [Services / components / version]
> - **Deploy strategy:** [All-at-once / staged / canary / blue-green]
> - **Schema or data migration?:** [Yes — reversible? / No]
> - **Feature flags involved?:** [Yes — default state on deploy? / No]
> - **Dependencies in play:** [From dependency-mapper — what this release needs and what depends on it]
> - **Deploy window and on-call:** [When, and who is covering]
>
> Confirm before the readiness check is built.

### Step 3 — Work through the readiness checklist
The skill walks each readiness area, marks it ready / not ready / needs confirmation, and lists what's outstanding. Anything not genuinely confirmed stays open.

### Step 4 — Define rollback triggers and procedure
The skill drafts the specific signals that should trigger a rollback and the step-by-step back-out, then has you confirm the triggers are measurable and the procedure is actually executable (especially for data migrations).

### Step 5 — Request outputs

- *"Give me the readiness checklist"*
- *"Give me the rollback plan"*
- *"Give me everything"*

---

## Output format

```markdown
# Deployment readiness — [Release name / version]
[Date] · Deploy lead: [Name] · Window: [Date/time] · Strategy: [Canary / staged / blue-green / all-at-once]

---

## Readiness checklist

| Area | Check | Status | Owner | Notes |
|------|-------|--------|-------|-------|
| Tests | All automated tests green on the release build; functional + regression passed | ☐ Ready ☐ Not ready ☐ Confirm | | |
| Migrations | Migration tested on a production-like dataset; reversible, or forward-fix documented; run-time/locking impact known | ☐ | | |
| Feature flags | New behaviour behind a flag; default state on deploy is correct; flag tested in both states | ☐ | | |
| Monitoring & alerting | Dashboards and alerts in place for the new paths; thresholds set; alerts route to on-call | ☐ | | |
| Runbook | Deploy and recovery runbook is current and matches this release | ☐ | | |
| Dependencies | Upstream dependencies available; downstream consumers notified; deploy order sequenced | ☐ | | |
| Capacity | Infrastructure sized for expected load incl. launch spike; auto-scaling verified; quotas/limits checked | ☐ | | |
| Config & secrets | Environment config and secrets present and correct in production; no staging values leaking | ☐ | | |
| Backups | Recent backup verified and restorable before deploy (especially ahead of a migration) | ☐ | | |
| On-call & comms | On-call confirmed for the window; stakeholders know the deploy is happening and where status will be posted | ☐ | | |
| Rollback | Rollback plan written, triggers defined, procedure executable (below) | ☐ | | |

**Open items blocking deploy:** [List every Not-ready / Confirm item with owner and by-when. If any remain open at the window, the deploy does not proceed.]

---

## Rollout plan

**Strategy:** [e.g. "Canary to 5% of traffic for 30 minutes, then 25%, then 100% — pausing at each step to check the rollback triggers below."]

| Stage | Scope | Hold for | Proceed if | Roll back if |
|-------|-------|----------|------------|--------------|
| 1 | [e.g. 5% traffic] | [30 min] | [Error rate and latency within thresholds] | [Trigger breached] |
| 2 | [25%] | […] | […] | […] |
| 3 | [100%] | — | [Stable] | [Trigger breached] |

---

## Rollback plan

**Rollback triggers** — roll back if any of these occur after deploy. Each is specific and observable, so the call isn't a judgement made under pressure:

- [e.g. "Error rate exceeds [X%] for [N] minutes on the affected service"]
- [e.g. "P95 latency exceeds [Nms] sustained for [N] minutes"]
- [e.g. "Any data-integrity error in the new write path"]
- [e.g. "A core flow ([name]) fails post-deploy verification"]
- [e.g. "Alert [name] fires and isn't a known false positive"]

**Decision owner:** [Who makes the rollback call] · **How long to decide:** [e.g. within 15 minutes of a trigger]

**Rollback procedure** — steps, in order:
1. [e.g. "Flip feature flag [name] to off — fastest path; reverts behaviour without redeploy"]
2. [e.g. "If flag-off is insufficient, redeploy previous version [tag/build] via [pipeline/command]"]
3. [Data migration handling — the dangerous case:]
   - **If the migration is reversible:** [run the down-migration [script]; verify data state]
   - **If it is not reversible:** [the documented forward-fix — do NOT delete data; how to neutralise the change without data loss]
4. [Notify on-call and stakeholders; post status to [channel]]
5. [Confirm the system is stable on the previous version via post-rollback verification]

**Rollback tested?** [Yes — how and when / No — flagged as a risk]

---

## Post-deploy verification

Run immediately after deploy (and after each canary stage) to confirm success, not just absence of alerts:
- [ ] [Smoke check: core flow [name] works end-to-end in production]
- [ ] [New behaviour behaves as specified behind / in front of the flag]
- [ ] [Key metrics (error rate, latency, throughput) within thresholds]
- [ ] [Migration verification: [specific data check confirming the migration applied correctly]]
- [ ] [No unexpected alerts; logs clean of new errors]
- [ ] [Dependencies still healthy; downstream consumers unaffected]

**Sign-off to consider the deploy complete:** [Who confirms, against what evidence.]
```

---

## Bias guards

**Assumed-ready checks**
A checklist where everything is ticked because it's "probably fine" is theatre. The skill keeps each area open until it is genuinely confirmed — tests actually green on this build, migration actually tested on production-like data, alert actually routing to a person — and lists what's still assumed rather than verified.

**The unreversible migration**
The most dangerous deploy is one that changes data in a way that can't be undone, paired with a rollback plan that assumes it can. The skill treats data migrations as a distinct rollback case and requires either a tested down-migration or a documented forward-fix that does not lose data — never a silent assumption that rolling back the code rolls back the data.

**Vague rollback triggers**
"Roll back if it looks bad" guarantees the call gets made too late or never. Every trigger is specific and observable — a threshold, a duration, a named failure — so anyone on-call can act on it without a debate.

**Untested rollback**
A rollback procedure that has never been exercised is a hypothesis. The skill asks whether the rollback has been tested and flags an untested back-out as a release risk rather than letting it pass as "ready."

**Monitoring the new paths only after they break**
Deploying a new code path with no alerting on it means the first signal is a customer complaint. The skill checks that monitoring and alerting cover the paths this release introduces — before deploy, not after the first incident.

---

## What this skill does not do

- It does not execute the deployment or the rollback — it confirms readiness and writes the plan.
- It does not cover go-to-market launch readiness — comms, support enablement, and the business decision to launch are `launch-readiness-checker`.
- It does not write the runbook — it verifies the runbook from `runbook-writer` is current and matches this release.
- It does not perform the load or capacity testing itself — it confirms the results exist and meet the `nfr-definer` targets.
- It does not replace an incident process — if a trigger fires post-deploy, the team's incident response takes over from the rollback steps here.

---

## Quality checklist

Before the deploy window, confirm:

- [ ] Every readiness area is genuinely confirmed, not assumed — open items have an owner and a by-when
- [ ] Migrations are tested on production-like data and are reversible or have a documented forward-fix
- [ ] Feature flags exist where appropriate and default to the correct state on deploy
- [ ] Monitoring and alerting cover the new paths and route to confirmed on-call
- [ ] A recent backup is verified and restorable before any migration
- [ ] Rollback triggers are specific and observable; the decision owner is named
- [ ] The rollback procedure is executable and, ideally, has been tested
- [ ] Post-deploy verification confirms success, not just the absence of alerts
- [ ] On-call and stakeholders are confirmed for the window

---

## Carry-forward

The readiness checklist and rollback plan feed directly into:
- `launch-readiness-checker` — technical deploy-readiness is an input to the broader go-to-market launch decision
- Post-launch monitoring — the rollback triggers and post-deploy checks become the early baseline for what to watch after release
- Incident response — the rollback triggers and procedure are the first line of defence if the deploy degrades in production
