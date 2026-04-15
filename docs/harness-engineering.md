# Harness Engineering

> "When implementation gets cheaper, bad strategy gets more expensive."

Harness engineering is the discipline of wrapping AI agents in structured workflows so they produce reliable, verifiable output. Instead of hoping the agent figures it out, you build a harness that constrains it toward correct behavior. The harness makes agent work auditable, repeatable, and self-improving.

**External references:**
- https://developers.redhat.com/articles/2026/04/07/harness-engineering-structured-workflows-ai-assisted-development
- https://escape.tech/blog/everything-i-learned-about-harness-engineering-and-ai-factories-in-san-francisco-april-2026/

---

## The 7 Layers

### Layer 1: Intent Capture
Turn freeform requests into structured tasks with acceptance criteria before execution starts.

**Minimum viable intent:**
- What (task)
- Why (purpose)
- Done-when (acceptance criteria)

**Rule:** Don't start a multi-step task from a one-line message without confirming what "done" looks like.

**In practice:** When a Telegram/Slack message arrives, the agent extracts task + acceptance criteria and writes it to a coordination log before touching any files.

---

### Layer 2: Spec Framing
Write a spec before executing any task that modifies infrastructure, creates something new, or has ambiguous success criteria.

**Lightweight spec format:**
```
## Task: [one line]
## Current State: [what exists now]
## Proposed Change: [what will be different]
## Acceptance Criteria:
- [ ] criterion 1
- [ ] criterion 2
## Rollback Plan: [how to undo if it breaks]
## Verification: [how to confirm it worked]
```

**When to skip:** Routine automated tasks that run unchanged (daily content production, health checks, memory ops).

**Why this matters:** Fast execution amplifies bad decisions. The spec is the only place you catch bad strategy before it becomes an expensive deployment.

See also: `spec-first-rule.md`, Shape Up methodology (https://basecamp.com/shapeup)

---

### Layer 3: Context Loading
Load relevant context at session start. Do not rely on what the agent "remembers" from previous sessions.

**What to load:**
- Recent work history (last 5-10 diary/log entries)
- Active tasks file (don't restart finished work)
- Relevant lessons (LESSONS_LEARNED.md)
- Project-specific state files

**Pattern:** A shared wiki (`~/wiki/`) that both Claude Code and the production agent read/write. Eliminates the "Claude Code built it but Mira doesn't know what it is" problem.

See also: `llm-wiki-pattern.md`

---

### Layer 4: Execution Patterns
Structured work cycles for autonomous execution. The 10 loop patterns cover most scenarios:
- **Shaper** — ambiguous problem → shaped spec
- **Explorer** — large territory to map/document
- **Batch Processor** — large collection, same treatment for each item
- **Builder** — shaped spec → working software
- **Investigator** — testable hypotheses needing evidence

See `../patterns/` for full schema.

**Key principle:** Each invocation is stateless. Progress lives in files, not memory. Every iteration reads state from disk. This means the loop survives session restarts, model switches, and partial failures.

---

### Layer 5: Verification Gates
Nothing ships without verification. The gate depends on work type:

| Work Type | Verification |
|-----------|-------------|
| Infrastructure | Baseline → change → re-measure |
| Code | `npm run build` + lint + 200 OK after deploy |
| SEO | Log URL+fix, check GSC 48h later |
| Content | Spot-check rendered output |
| Memory | Benchmark before + after |

**Anti-pattern:** Shipping based on "it looks right" without running the check.

---

### Layer 6: Isolation Boundaries
Separate concerns so failures don't cascade.

**In practice:**
- One agent = one deliverable. Compound tasks cause timeouts.
- Privacy boundaries enforced at the agent level (not just prompting). Some agents literally cannot access certain data.
- Git-backed state: every change is reversible.
- Quarantine repos with 2+ failures in 48h.

---

### Layer 7: Feedback Loops
Every failure becomes a prevention rule. This is the compounding layer.

**The discipline:**
1. Something breaks → log to `LESSONS_LEARNED.md` immediately
2. Create an enforcement mechanism (validator, check, pre-hook)
3. Test that the enforcement actually prevents the mistake
4. Never fix the same thing twice without a rule preventing the third

**What this produces over time:** An agent that gets measurably better. Our LESSONS_LEARNED.md went from ~5 rules to 20+ in 6 weeks, each representing a category of mistake the agent no longer makes.

See: `failure-to-rule.md`

---

## Scoring Your System

Rate each layer 1-10. Our current score when we started systematic harness work: **5.6/10**.

Lowest-scoring layers first = highest leverage improvements.

Common gaps:
- No structured intent capture (freeform messages go straight to execution)
- No spec enforcement gate
- No LESSONS_LEARNED.md
- No autonomy tier classification
- No failure→rule loop
