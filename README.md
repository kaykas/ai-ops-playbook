# AI Ops Playbook

The systems, patterns, and source material behind running a persistent AI agent fleet in production.

This is a living document compiled from ~4 months of building Mira — an AI chief of staff running on [OpenClaw](https://openclaw.ai) — for a CEO at a $33M ARR company. The fleet spans 11 specialized agents handling SEO, content production, YouTube, infrastructure, revenue ops, legal research, and executive briefings.

**What this is:** The actual frameworks, files, and prompts we use. Not theory.

**What this isn't:** A tutorial. This assumes you're already running Claude Code or a similar AI coding agent and want to make it more reliable, faster to improve, and less likely to do something unexpected.

---

## The Core Problem This Solves

AI agents are fast and capable but they fail in predictable ways:
- They forget what they've learned between sessions
- They repeat the same mistakes
- They act on ambiguous instructions and do the wrong thing
- They can't be held accountable because there's no audit trail
- They're hard to hand off between models or sessions

This playbook is about fixing all of that systematically.

---

## Contents

### `/docs` — Frameworks and Concepts

| File | What It Is |
|------|-----------|
| `harness-engineering.md` | The 7-layer framework for making agent work reliable and auditable |
| `autonomy-tiers.md` | When agents act autonomously vs. check first — the decision flowchart |
| `spec-first-rule.md` | Why "no spec = no implementation" prevents the most expensive mistakes |
| `loop-patterns.md` | 10 patterns for autonomous unattended work (the "while you sleep" layer) |
| `llm-wiki-pattern.md` | Karpathy's pattern for persistent agent memory — how we adapted it |
| `failure-to-rule.md` | The discipline of turning every failure into a prevention rule |

### `/systems` — Ready-to-Use Files

| File | What It Is |
|------|-----------|
| `SOUL.md` | Persona + communication rules for your agent |
| `AGENTS.md` | Multi-agent fleet: roles, routing, privacy boundaries |
| `LESSONS_LEARNED.md` | The live rules file your agent reads before every task |
| `autonomy-tiers.md` | Full decision flowchart for classify-before-act |
| `spec-first-rule.md` | The enforceable gate: when specs are required |

### `/patterns` — Loop Pattern Schemas

The 10 autonomous loop patterns. Each one describes a reusable work cycle for unattended execution.

### `/prompts` — Claude Code Bootstrap Prompt

`bootstrap.md` — A single prompt you paste into Claude Code to adopt this whole system. It installs the frameworks, creates the file structure, and sets up the self-improvement loop.

---

## Source Material

Everything here was built on top of these:

**Harness Engineering**
- https://developers.redhat.com/articles/2026/04/07/harness-engineering-structured-workflows-ai-assisted-development
- https://escape.tech/blog/everything-i-learned-about-harness-engineering-and-ai-factories-in-san-francisco-april-2026/

**LLM Wiki Pattern**
- https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f (Andrej Karpathy, Apr 2026)

**Shape Up (spec methodology)**
- https://basecamp.com/shapeup (37signals / Basecamp)

**Autonomy + AI Safety framing**
- Anthropic's model specification: https://www.anthropic.com/news/claude-s-constitution

---

## How to Use This

1. Read `docs/harness-engineering.md` first — it's the conceptual spine
2. Run the bootstrap prompt in `/prompts/bootstrap.md` inside your Claude Code project
3. Adapt `systems/SOUL.md` to your agent's role and your communication preferences
4. Start logging failures to `LESSONS_LEARNED.md` — the file compounds over time

The single highest-leverage thing: **the LESSONS_LEARNED.md file**. It's what prevents your agent from making the same mistake twice. Most people don't have one.
