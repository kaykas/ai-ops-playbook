# Spec-First Rule

## The Rule
No implementation work begins without a spec.

This is not a suggestion. It's the gate that makes fast execution safe.

## Why

When AI agents are fast and cheap, the bottleneck shifts from execution to strategy. A bad decision implemented in 30 minutes at low cost is still a bad decision — and now it's live. The spec is the only intervention point before bad strategy becomes deployed code.

"When implementation gets cheaper, bad strategy gets more expensive." — Harness Engineering

## What Counts as a Spec

Any of these qualifies:
- A Shape Up breadboard (affordances, rabbit holes, no-gos)
- Progressive Spec L3+ (user stories with acceptance criteria)
- A written task description with: goal, acceptance criteria, constraints, done-check
- A loop-shaper output (SHAPING.md)

## What Does NOT Count

- "Just do it" (unless Tier 1 — routine automated task)
- A Slack/Telegram message without acceptance criteria
- A verbal description with no written constraints
- "You know what I mean"

## When to Skip

- **Tier 1 tasks**: daily content production, cron maintenance, memory operations — these have implicit specs baked into their pipelines
- **Emergency fixes**: gateway down, site broken → fix first, write spec retroactively
- **Explicit skip**: "skip the spec, just do it" from the human

## Minimum Viable Spec

For most tasks, this is sufficient:

```markdown
## Task
[One line: what are we building/changing]

## Current State
[What exists now]

## Proposed Change
[What will be different after]

## Acceptance Criteria
- [ ] [measurable outcome 1]
- [ ] [measurable outcome 2]

## Done Check
[How to verify it worked — specific command, URL, or observation]

## Rollback
[How to undo this if it breaks]
```

Write this to `specs/YYYY-MM-DD-task-slug.md` before starting.

## Enforcement

Add to pre-execution check in your agent:
```
Before starting any multi-file change or infrastructure modification:
1. Check for a spec file in specs/
2. If none exists, write one first
3. Reference the spec in the git commit message
```

## The Compounding Effect

Each spec you write becomes a reference for the next similar task. After a few months, you have a library of "how we do X" documents that new agents, new models, and new team members can load as context. The specs are better documentation than documentation written for documentation's sake — they were written under the pressure of actual work.
