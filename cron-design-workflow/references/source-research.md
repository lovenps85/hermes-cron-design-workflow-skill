# Source Research Notes for `cron-design-workflow`

This note records the source patterns used to refine the Hermes `cron-design-workflow` skill.

## Sources read

- `obra/superpowers` — `skills/brainstorming/SKILL.md`
  - URL: `https://raw.githubusercontent.com/obra/superpowers/main/skills/brainstorming/SKILL.md`
- `obra/superpowers` — `skills/writing-plans/SKILL.md`
  - URL: `https://raw.githubusercontent.com/obra/superpowers/main/skills/writing-plans/SKILL.md`
- `mattpocock/skills` — `skills/productivity/grill-me/SKILL.md`
  - URL: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/productivity/grill-me/SKILL.md`
- `mattpocock/skills` — `skills/engineering/grill-with-docs/SKILL.md`
  - URL: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/grill-with-docs/SKILL.md`
- `mattpocock/skills` — `skills/engineering/domain-modeling/SKILL.md`
  - URL: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/domain-modeling/SKILL.md`
- `garrytan/gstack` — `openclaw/skills/gstack-openclaw-office-hours/SKILL.md`
  - URL: `https://raw.githubusercontent.com/garrytan/gstack/main/openclaw/skills/gstack-openclaw-office-hours/SKILL.md`
- `garrytan/gstack` — `office-hours/SKILL.md`
  - URL: `https://raw.githubusercontent.com/garrytan/gstack/main/office-hours/SKILL.md`

## Key extracted patterns

### Superpowers brainstorming

- Use before creative/design/behavior-change work.
- Inspect existing project context first.
- Ask clarifying questions one at a time.
- Propose 2–3 approaches with trade-offs and recommendation.
- Present design before implementation.
- Write a design/spec doc.
- Self-review for placeholders, contradictions, ambiguity, and scope.
- Transition from spec to implementation plan only after the design is clear.

### Superpowers writing-plans

- Plans should assume the implementer has limited context.
- Include exact files, commands, tests, expected output, and small tasks.
- Avoid placeholders.
- Run self-review against the spec.

### Matt Pocock grill-me

- Interview relentlessly until shared understanding.
- Walk decision branches one by one.
- Ask questions one at a time.
- Provide a recommended answer for each question.
- If codebase/context can answer the question, inspect it instead of asking.

### Matt Pocock grill-with-docs / domain-modeling

- Maintain docs while decisions crystallize, not after the fact.
- Challenge fuzzy or conflicting terms.
- Use concrete scenarios to test the model.
- Create ADRs sparingly: only for hard-to-reverse, surprising, trade-off decisions.

### GSTACK office-hours

- Diagnose the problem before suggesting solutions.
- Ask what the user's goal is; mode depends on goal.
- Force specificity; vague users/markets/problems are not enough.
- Status quo is the real competitor.
- Generate alternatives before final design.
- End with one concrete assignment/action.
- Never start implementation inside the office-hours skill; produce a design doc.

## Hermes cron adaptation

- Replace “project code context” with cron list, scripts, outputs, logs, and user operating rhythm.
- Replace “design approval hard gate” with a low-friction design checkpoint, because the user prefers direct execution on low-risk changes.
- Replace “implementation plan” with script-first/no-agent cron implementation and real `cronjob run` verification.
- Replace “domain glossary” with `CRON_CONTEXT.md` job inventory, alert rules, silent conditions, overlap risks, and decisions.
