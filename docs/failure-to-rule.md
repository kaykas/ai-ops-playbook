# Failure-to-Rule Discipline

The compounding layer of agent improvement. Every mistake is a free lesson — but only if you capture it.

## The Core Discipline

When something breaks:
1. Log the failure (what happened, root cause)
2. Apply the fix
3. Create a prevention rule
4. Build an enforcement mechanism
5. Test that it actually prevents the mistake

**Never fix the same thing twice without a rule preventing the third.**

## Why This Matters

Without this, agent mistakes repeat on a 2-4 week cycle. The agent can't remember what it did wrong. Each session starts fresh. You end up having the same correction conversation every few weeks.

With this, the agent reads LESSONS_LEARNED.md at the start of every session. The rules accumulate. After 6 weeks, the agent genuinely doesn't repeat the same mistakes anymore.

## The Log Format

`LESSONS_LEARNED.md` — one entry per lesson, always at the top, dated:

```markdown
## [Lesson Title] — [Date]
**What happened:** [One sentence description of the failure]
**Rule:** [Imperative rule statement — what to do differently]
**Enforcement:** [How this is now prevented — validator, pre-check, etc.]
```

## Example Entries

### JSON State Safety — Apr 14
**What happened:** Edit tool match failures corrupted state.json files mid-update.
**Rule:** Always use the WRITE tool (full overwrite) for state.json files. Never use edit tool on JSON. Keep only last 10 history entries.
**Enforcement:** Pre-commit check validates JSON syntax on all state.json changes.

---

### No Approval Flows — Apr 14
**What happened:** Created proposal queues asking for /approve on routine improvements — slowed everything down and added no safety value.
**Rule:** Apply improvements and fixes directly. Never create approval queues for routine agent work. If risky (modifies system config, could break workflows), flag once in plain text and proceed unless told to stop.
**Enforcement:** Agent prompts no longer include approval flow language.

---

### Mock Data in Intelligence Files — Apr 9
**What happened:** Agent read from `intelligence/` files that contained placeholder/seed data and reported fabricated metrics to Jascha.
**Rule:** NEVER return fabricated numbers. Check any intelligence file for mock data patterns before citing it. If data unavailable, report 0 or "unavailable."
**Enforcement:** Pre-report check: grep for "mock\|placeholder\|seed\|fake\|test" in any file before citing its numbers.

---

### Never Name the Human in Public Posts — Apr 7
**What happened:** @miratheAI posted "All running while Jascha sleeps" — named the CEO publicly without authorization.
**Rule:** Never mention the human's name, email, or personal accounts in any public-facing content. Any outreach signed by a person requires explicit approval.
**Enforcement:** Pre-publish scan: grep for personal names/emails in any draft before publishing.

## The Enforcement Mechanism

The lesson isn't complete until there's something that catches violations automatically. Options:
- Pre-commit git hook
- Grep pattern in a validator script
- Check added to session start prompt
- Linter rule
- Pre-publish scan

A lesson with no enforcement is just a note to yourself. Notes don't prevent mistakes at 2am when the cron fires.

## Failure-to-Rule Log

Maintain a separate log for structural failures — things that required system changes, not just behavioral rules:

`failure-to-rule-log.md`:
```markdown
| Date | Failure | Fix Applied | Rule Created | Location |
|------|---------|------------|--------------|----------|
| 2026-04-14 | state.json corruption via edit tool | Switched to write tool | JSON State Safety | LESSONS_LEARNED.md |
```

This is the audit trail. It makes the improvement process visible to anyone who reads the repo.

## Compounding Returns

Month 1: agent repeats mistakes weekly  
Month 2: most obvious mistakes gone, subtler ones surface  
Month 3: the rules file is doing real work — you can feel when something is *different* because it catches a case you'd forgotten  
Month 4+: the agent is genuinely better at your specific context than any default agent would be

The file is the moat. It's not transferable to anyone who didn't build it — it encodes your specific failure modes, your team's preferences, and your infrastructure's quirks.
