---
name: cron-design-workflow
description: "Use when designing or improving Hermes cron jobs, scheduled automations, or recurring workflow systems. Adapts Superpowers brainstorming/grill-me/grill-with-docs and GSTACK office-hours patterns into a Hermes cron workflow: investigate context, ask one focused question when needed, generate alternatives, stress-test, document operating rules, then implement and verify with real output."
version: 1.1.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [cron, automation, workflow-design, brainstorming, operations, office-hours, grill-me]
    related_skills: [hermes-cron-operations, hermes-agent, hermes-agent-skill-authoring]
---

# Cron Design Workflow

## Overview

Use this skill before creating or significantly changing Hermes cron jobs, scheduled scripts, recurring alerts, or similar recurring workflow systems.

The goal is **not** to create more cron jobs. The goal is to create useful, quiet, action-oriented automations that fit the user's real workflow and can be verified with real output.

This workflow is adapted from three source patterns:

1. **Superpowers `brainstorming`** — understand context first, ask clarifying questions one at a time, propose 2–3 approaches with trade-offs, present a design before implementation, and write a spec/design doc.
2. **Matt Pocock `grill-me` / `grill-with-docs`** — interview relentlessly until shared understanding, walk down decision branches one by one, provide a recommended answer for each question, and maintain docs/glossary/ADRs as decisions crystallize.
3. **GSTACK `office-hours`** — diagnose the actual problem before proposing solutions, adapt posture to the builder's goal, force specificity, challenge weak assumptions, generate alternatives, and end with one concrete assignment/action.

For Hermes cron work, these become:

```text
Context → Office Hour → Brainstorming → Grill Me → Docs → Execute / Verify
```

## When to Use

Use this skill when the user asks to:

- Improve existing Hermes cron jobs.
- Design a new scheduled automation.
- Reduce alert fatigue, duplicated alerts, or low-value notifications.
- Turn a recurring workflow into a cron/script.
- Review whether a proposed automation is worth building.
- Create a personal operations system around email, calendar, kanban, wiki, memory, reports, or business workflows.
- Brainstorm automation ideas while avoiding noisy or redundant implementation.

Do **not** use this skill for:

- One-off reminders that do not need reusable design.
- Pure cron troubleshooting where the job is broken; use `hermes-cron-operations` first.
- A tiny deterministic update where the user already specified exact schedule, script, and output.

## Core Principles

### The 5-minute action test

Before adding or changing a cron job, answer:

> If this message arrives, what should the user do differently in the next 5 minutes?

If the answer is unclear, the automation is not ready as an alert. It may need to become a weekly report, a dashboard, documentation, or no automation at all.

### Context before ideas

Do not brainstorm in a vacuum. First inspect:

- Current cron jobs.
- Relevant scripts.
- Recent cron outputs.
- Existing docs/context files.
- Known user preferences and operating rhythm.

### One question at a time

Borrowed from Superpowers and grill-me: if clarification is needed, ask **one** focused question. Prefer a recommended default answer so the user can say “go with that.”

For this user, avoid unnecessary confirmation. If the path is obvious and low-risk, proceed with the recommended default and label assumptions.

### Improve before adding

If a new idea overlaps an existing job, prefer improving the existing job over creating another notification stream.

### Docs are part of the design

A cron job without an operating contract will drift. Capture purpose, alert conditions, silent conditions, overlap risks, and examples in a context doc.

## Source Pattern Mapping

| Source pattern | Original intent | Cron adaptation |
|---|---|---|
| Superpowers brainstorming hard gate | Do not implement before design approval | Do not create/update cron until context, alternatives, and silent conditions are clear |
| Superpowers context exploration | Check project files/docs/recent commits first | List cron jobs, read scripts, inspect outputs/logs first |
| Superpowers 2–3 approaches | Compare trade-offs before choosing | Offer alternatives: improve existing job, add new job, document-only, manual workflow |
| Grill Me relentless interview | Resolve decision tree one question at a time | Stress-test schedule, actionability, overlap, cost, failure modes |
| Grill Me recommended answer | Provide recommendation with each question | Do not dump questions; include suggested default and rationale |
| Grill-with-docs/domain modeling | Update glossary/ADR as decisions crystallize | Update `CRON_CONTEXT.md` or Obsidian ops note with decisions and terms |
| GSTACK office-hours | Diagnose problem before solutions | Ask what goal this automation serves and what current workaround costs |
| GSTACK specificity | Vague answers are not enough | Require source data, target user action, schedule, silent condition, output example |
| GSTACK assignment | End with one concrete action | End each design review with one next implementation step |

## Workflow

### Phase 0 — Context Scan

Before proposing ideas, gather the current system state.

Minimum context scan:

1. `cronjob action="list"` — capture jobs, schedules, scripts, `no_agent`, status.
2. Read relevant scripts under `~/.hermes/scripts/`.
3. Inspect recent outputs under `~/.hermes/cron/output/<job_id>/` when available.
4. Check whether `~/.hermes/cron/CRON_CONTEXT.md` or an Obsidian cron/operations note already exists.
5. If troubleshooting is mixed in, check recent `~/.hermes/logs/errors.log` and `gateway.log`.

Output shape:

```text
## Current Automation Map
| Job | Purpose | Schedule | Script | no_agent | Last status | Notes |
|---|---|---|---|---|---|---|
```

### Phase 1 — Office Hour Diagnostic

Define the operating problem before solving it.

Ask or infer:

- What recurring situation causes friction?
- What does the user currently check manually?
- What gets missed if there is no automation?
- What is the current workaround and what does it cost?
- Which existing job/tool already touches the same data?
- Is the desired result an alert, briefing, sync, report, memory update, or decision aid?
- What time would the output be actionable?
- What should happen when there is nothing important?

For business/product-like automations, adapt GSTACK's specificity questions:

| Diagnostic question | Cron translation |
|---|---|
| Who needs this most? | Which role/person takes action on this alert? |
| What is the status quo? | What manual check or workaround does this replace? |
| What is the smallest wedge? | What is the smallest useful alert/report to build first? |
| What evidence shows demand? | What real missed task/error/repetition proves this is worth automating? |
| What changes in 3 years? | Will this automation still matter as workflows/tools change? |

Office Hour output:

```text
## Office Hour Summary
- Goal:
- Current friction/status quo:
- Source systems:
- Existing overlapping jobs:
- Desired user action:
- Best timing:
- Silent/no-op condition:
- Risk if we do nothing:
- Recommended next step:
```

### Phase 2 — Brainstorm 2–3 Approaches

Generate alternatives only after the context scan and Office Hour diagnostic.

Always include at least one **improve existing job** option when overlap exists.

Useful categories:

| Category | Meaning | Example |
|---|---|---|
| Watchdog | Alert only on state change | New actionable email, OAuth failure, stuck sync |
| Decision Brief | Help choose what to do | Morning briefing, end-of-day wrap-up |
| Workflow Sync | Keep systems aligned | Kanban → calendar sync |
| Knowledge Pipeline | Convert work into memory/docs | Wiki → mem0 candidates |
| Meta-Cron | Monitor the automation system | Weekly alert-quality review |
| Manual/Command | Better on demand than scheduled | “Summarize this thread now” command |

For each approach:

```text
### Approach A: <name>
- Type:
- User action enabled:
- Source data:
- Schedule / trigger:
- Silent condition:
- Existing job overlap:
- Cost model: no_agent script / LLM cron / manual command
- Trade-offs:
- Recommendation:
```

Lead with the recommended approach and explain why.

### Phase 3 — Grill Me Stress Test

Stress-test each candidate before implementation.

Ask these questions internally; surface only the ones that materially affect the decision.

1. **Actionability** — What exactly should the user do after receiving this?
2. **Specificity** — Is the source, condition, and user action concrete enough?
3. **Duplication** — Is another cron already reporting the same thing?
4. **Timing** — Why this schedule? Why not on-change, daily, weekly, or manual?
5. **Silence** — When should it say nothing?
6. **Noise risk** — How often could this annoy the user?
7. **Cost** — Can this be `no_agent=true` with a wrapper script?
8. **Failure mode** — What happens if an API/service/auth fails?
9. **Freshness** — Will the information still be useful when delivered?
10. **Scope** — Is this a cron job, or should it be a command/manual workflow?
11. **Evidence** — What real output proves it works?
12. **Reversibility** — Can we remove/disable it safely if it is noisy?

Decision labels:

| Label | Meaning |
|---|---|
| Build now | High value, low noise, clear action, verified data source |
| Improve existing | Better as a change to an existing job |
| Document only | Useful principle but not a job yet |
| Later | Good idea but needs more data or current outputs |
| Reject | Duplicative, noisy, vague, or not actionable |

### Phase 4 — Grill-with-docs Operating Contract

Write or update a cron operating document before or alongside implementation.

Preferred locations:

- `~/.hermes/cron/CRON_CONTEXT.md`, or
- User's Obsidian LLM Wiki operations note when the user wants wiki-based source of truth.

Minimum structure:

```md
# Hermes Cron Operating Context

## Global Principles
- Actionable alerts only.
- No duplicate notifications.
- Empty stdout means silent.
- Prefer no_agent=true for deterministic scripts.
- Do not hardcode model/provider unless required.
- Every alert should answer: why now, what changed, what should I do?

## Job Inventory
| Job | Purpose | Schedule | Source data | Alert condition | Silent condition | Overlap risk |
|---|---|---|---|---|---|---|

## Alert Quality Standard
A good alert includes:
1. Why now?
2. What changed or crossed a threshold?
3. What should the user do?
4. What can wait?

## New Job Intake Checklist
- [ ] User action is clear.
- [ ] Existing jobs checked for overlap.
- [ ] Silent condition defined.
- [ ] Schedule justified.
- [ ] no_agent/script-first approach considered.
- [ ] Failure fallback defined.
- [ ] Manual run verified.

## Decisions
Record important trade-offs here. Use ADR-style notes only for decisions that are hard to reverse, surprising without context, and based on real alternatives.
```

### Phase 5 — Execute / Verify

Implementation should be incremental and verified.

Preferred order:

1. Update context document or draft the relevant section.
2. Modify the smallest relevant script/job.
3. Run the underlying script manually.
4. If creating/updating a Hermes cron job, use `cronjob action="run"`.
5. Poll/list after 10–30 seconds because cron runs asynchronously.
6. Inspect latest output file or stdout.
7. Report actual observed output, not assumed success.

Use `hermes-cron-operations` rules:

- Prefer `no_agent=true` for deterministic scripts.
- Wrapper script stdout should be the final user-facing message.
- Empty stdout should mean no delivery.
- Avoid `web_extract` in cron; use scripts/curl with explicit timeouts.
- Do not hardcode model/provider unless there is a clear reason.
- For script arguments, create a wrapper; cron `script` should be a pure filename.

## Recommended Review Output

When reviewing cron improvements, respond in this structure:

```text
## Current diagnosis
- ...

## Recommended approach
Build now:
1. ...

Improve existing:
1. ...

Document only:
1. ...

Reject / defer:
1. ...

## Why this order
- ...

## Next implementation step
- ...
```

## Example: Existing Cron Improvement

User asks: “Improve my cron jobs.”

Correct flow:

1. List current jobs.
2. Notice morning briefing, email scan, follow-up, meeting alert, calendar sync already exist.
3. Do not immediately add new jobs.
4. Propose alternatives:
   - Improve morning briefing into decision brief.
   - Improve follow-up alert into `today / waiting / stale` buckets.
   - Add end-of-day wrap-up only if it does not duplicate morning/follow-up.
5. Grill each idea for actionability and overlap.
6. Update `CRON_CONTEXT.md`.
7. Patch one script and run it.

## Example: New Job Intake

User asks: “Can we add a weekly sales ops review?”

Review:

```text
Office Hour:
- Goal: weekly review for sales/TM operations.
- Existing overlap: morning briefing and follow-up alerts are daily; no weekly synthesis.
- User action: review stale work, prepare next week, reuse in reports.
- Timing: Friday 16:30 or Monday 07:30.
- Silent condition: probably never silent; weekly report can say “no risks”.

Approaches:
A. Friday weekly review cron — recommended.
B. Add a weekly section to Friday morning briefing — lower noise, less complete.
C. Manual command — best if user only needs it occasionally.

Grill result:
Build now only if the report has concrete sections and pulls from existing data.
```

## Common Pitfalls

1. **Brainstorming too early.** If existing jobs are not mapped first, the result is usually more noise.
2. **Adding jobs instead of improving jobs.** Many ideas belong inside morning briefing, follow-up alerts, or email scans.
3. **No silent condition.** A cron without a no-op condition becomes spam.
4. **No action after alert.** If the user cannot act, the alert should probably be a weekly report or no automation.
5. **LLM where script is enough.** If output is deterministic, use `no_agent=true`.
6. **Asking a batch of questions.** Ask one focused question at a time, and include a recommended answer.
7. **Treating docs as optional.** Without documented rules, future cron changes drift and duplicate each other.
8. **Implementing without verification.** Always run the script/job and inspect real output.
9. **Overusing ADRs.** Create ADR-style notes only for hard-to-reverse, surprising, trade-off decisions.
10. **Ignoring current user preference.** If the user prefers action without confirmations, make reasonable default choices and proceed on low-risk changes.

## Verification Checklist

- [ ] Existing cron jobs were listed before proposing new jobs.
- [ ] Relevant scripts and recent outputs were inspected when available.
- [ ] The Office Hour summary states goal, status quo, user action, timing, and silent condition.
- [ ] 2–3 approaches were compared when the design was not obvious.
- [ ] Each candidate has source data, schedule/trigger, silent condition, and overlap assessment.
- [ ] Grill Me checks were applied: actionability, duplication, timing, silence, cost, failure, freshness.
- [ ] `no_agent=true` was considered first.
- [ ] Context document update was proposed or performed.
- [ ] Implementation was tested with real command/cron output.
- [ ] Final response reports actual verification results.

## Source Notes

This workflow is grounded in the following public skill sources, adapted for Hermes cron operations rather than copied verbatim:

- `obra/superpowers` — `skills/brainstorming/SKILL.md`
- `obra/superpowers` — `skills/writing-plans/SKILL.md`
- `mattpocock/skills` — `skills/productivity/grill-me/SKILL.md`
- `mattpocock/skills` — `skills/engineering/grill-with-docs/SKILL.md`
- `mattpocock/skills` — `skills/engineering/domain-modeling/SKILL.md`
- `garrytan/gstack` — `openclaw/skills/gstack-openclaw-office-hours/SKILL.md`
