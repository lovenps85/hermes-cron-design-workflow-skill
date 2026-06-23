# Hermes Cron Design Workflow Skill

A reusable Hermes Agent skill for designing and improving cron jobs, scheduled automations, recurring alerts, and personal operations workflows.

It adapts patterns from:

- Superpowers `brainstorming` / `writing-plans`
- Matt Pocock `grill-me` / `grill-with-docs` / `domain-modeling`
- GSTACK `office-hours`

into a Hermes cron workflow:

```text
Context → Office Hour → Brainstorming → Grill Me → Docs → Execute / Verify
```

## Install

### Option A: clone/copy install, recommended because it preserves references

```bash
git clone https://github.com/lovenps85/hermes-cron-design-workflow-skill.git
mkdir -p ~/.hermes/skills/devops
cp -a hermes-cron-design-workflow-skill/cron-design-workflow ~/.hermes/skills/devops/
```

Then start a new Hermes session and load:

```bash
hermes -s cron-design-workflow
```

or inside Hermes:

```text
/skill cron-design-workflow
```

### Option B: direct SKILL.md install

This may install only `SKILL.md` depending on your Hermes version, so Option A is safer if you want the `references/` file too.

```bash
hermes skills install https://raw.githubusercontent.com/lovenps85/hermes-cron-design-workflow-skill/main/cron-design-workflow/SKILL.md
```

## Contents

```text
cron-design-workflow/
├── SKILL.md
└── references/
    └── source-research.md
```

## When to use

Use when designing or improving:

- Hermes cron jobs
- scheduled scripts
- recurring alerts
- automation briefings
- watchdogs
- workflow syncs
- knowledge pipelines
- alert-quality reviews

## Core principle

Before adding or changing a cron job, answer:

> If this message arrives, what should the user do differently in the next 5 minutes?

If the answer is unclear, the automation is not ready as an alert.
