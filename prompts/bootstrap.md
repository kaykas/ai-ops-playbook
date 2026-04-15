# Claude Code Bootstrap Prompt

Paste this into Claude Code at the start of a new project to install the AI Ops Playbook systems. It will create the file structure, adapt the templates to your context, and wire up the self-improvement loop.

---

## The Prompt

```
I want to set up a structured operating system for working with you on this project/codebase. 
Please do the following:

1. CREATE FILE STRUCTURE
Create these directories and files in my project root:
- specs/         (write specs here before starting implementation)
- wiki/          (shared knowledge base)
  - index.md
  - log.md
  - CLAUDE.md    (wiki conventions)
- systems/
  - LESSONS_LEARNED.md
  - SOUL.md
  - AGENTS.md (if multi-agent)

2. ADAPT SOUL.md
Ask me 3 questions, then write SOUL.md:
- How do you prefer I communicate? (terse/detailed, emoji/no emoji, etc.)
- What's the highest-leverage thing I should never do?
- What does "done" mean on this project?

3. SET UP LESSONS_LEARNED.md
Create LESSONS_LEARNED.md with:
- A clear header saying "Read this before starting any task"
- 3-5 template entries based on common AI agent failure modes
- Instructions for adding new entries

4. CREATE WIKI STRUCTURE
Initialize ~/wiki/ (or ./wiki/ in this repo) with:
- index.md: catalog of the project's key domains
- log.md: empty append-only change log with header
- CLAUDE.md: conventions for how the wiki is maintained

5. INSTALL AUTONOMY CLASSIFICATION
Add to your AGENTS.md or session start: the 4-tier autonomy classification system.
Tier 1 = full autonomy (routine, reversible)
Tier 2 = ship + 24h review (visible output)
Tier 3 = approve first (external parties, irreversible)
Tier 4 = human leads (strategic)
Always classify before acting.

6. INSTALL FAILURE→RULE LOOP
After every task where something goes wrong:
- Add an entry to LESSONS_LEARNED.md immediately
- Format: ## [Title] — [Date] / **What happened:** / **Rule:** / **Enforcement:**
- Read LESSONS_LEARNED.md at the start of every session

7. COMMIT
Commit all of this with message: "feat: install AI ops playbook structure"

Then tell me what you created and what questions you have about adapting it to our specific context.
```

---

## What This Installs

After running this prompt, you'll have:

- **SOUL.md** — agent persona and communication rules
- **LESSONS_LEARNED.md** — the self-improvement file that compounds over time
- **AGENTS.md** — fleet configuration and routing rules (if multi-agent)
- **specs/** — directory for pre-implementation specs
- **wiki/** — shared knowledge base

And the agent will be running with:
- Autonomy tier classification before every action
- Failure→rule loop after every mistake
- Spec-first gate before multi-file changes

---

## What to Do Next

**Week 1:** Just use it. Don't optimize.

**Week 2:** Review LESSONS_LEARNED.md. Are the rules actually preventing mistakes? Add enforcement mechanisms for any that aren't.

**Month 1:** Review SOUL.md. Does the agent's communication style match what you wanted? Edit it.

**Month 2+:** The wiki starts doing real work. You'll notice when it catches something — a project state that got correctly preserved, a decision that got recalled from 3 weeks ago. That's the compound interest kicking in.

---

## The One Thing That Makes the Difference

**LESSONS_LEARNED.md.**

Everything else in this playbook is valuable, but this file is the moat. It's what makes your agent different from a default agent. It encodes your specific failure modes, your preferences, and your context. After 2-3 months, it represents hundreds of hours of implicit calibration.

Don't let it rot. Add to it. Review it monthly. Remove rules that no longer apply.
