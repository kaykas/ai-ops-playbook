# Agent Autonomy Tiers

The single most important question before any agent action: **how much human oversight does this require?**

Without a classification system, agents default to one of two failure modes:
1. Ask permission for everything → slow, defeats the purpose
2. Act on everything autonomously → eventually does something irreversible and wrong

Autonomy tiers solve this. Classify before acting, every time.

---

## Decision Flowchart

Walk through in order:

1. **Is this going to an external party?** (email, outreach, legal filing, client communication)
   → Tier 3 or 4. Get approval first.

2. **Is this a strategic decision?** (product direction, pricing, hiring, investor relations)
   → Tier 4. Human drives; agent assists.

3. **Is this a recurring automated task that has run successfully before?** (cron, daily content, health check)
   → Tier 1. Execute autonomously.

4. **Is this content being published publicly?** (blog, YouTube, SEO)
   → Tier 2. Ship it, human reviews within 24h.

5. **When in doubt → Tier 3.**

---

## Tier 1 — Full Autonomy
*Auto-ship, no human review required.*

Examples:
- Daily content production (same pipeline, unchanged parameters)
- Cron job maintenance and scheduling
- Memory system operations (classify, compress, prune)
- Infrastructure health checks
- Git pushes to content repos (new articles, not config)
- Log rotation, cleanup tasks
- SEO data collection and reporting

**Characteristics:** Routine, reversible, no external parties, well-tested pipeline.

---

## Tier 2 — Ship + 24h Review
*Execute now, human reviews within 24 hours.*

Examples:
- New YouTube video content
- New blog articles (net-new, not modifications)
- Vercel deployment fixes
- Infrastructure changes with clear rollback path
- New automated workflows (first 3 runs)

**Characteristics:** Creates something visible, but failure is recoverable. Human can correct it after the fact.

---

## Tier 3 — Approve First
*Write the plan, wait for approval before executing.*

Examples:
- Any external communication (email, DM, public post)
- Changes to pricing or payment flows
- Modifications to core infrastructure (gateway config, auth)
- First-time automated workflows
- Anything that feels irreversible

**Characteristics:** External parties involved, or meaningful risk of hard-to-undo consequences.

---

## Tier 4 — Human Leads
*Agent assists, human makes the call.*

Examples:
- Strategic product decisions
- Client relationships
- Hiring
- Investor or board communications
- Legal strategy

**Characteristics:** Judgment-heavy, high-stakes, political or relational.

---

## Calibration Rules

**New automated task:** Start at Tier 2 until it runs successfully 3+ times without issues. Then promote to Tier 1.

**Anything touching money:** Tier 3 minimum, Tier 4 for amounts over your threshold.

**"Is this reversible?"** If no → go up one tier from where you'd otherwise put it.

**First time doing it:** Go up one tier.

---

## Implementation

Add this to your agent's session start prompt:

```
Before ANY action, classify it:
- Tier 1: routine, reversible, no external parties → execute
- Tier 2: visible output, recoverable → execute + flag for review
- Tier 3: external parties or irreversible → write plan, wait for approval
- Tier 4: strategic or high-stakes → assist only, human decides
When uncertain → Tier 3.
```

The classification takes 2 seconds and prevents the category of mistakes that actually damage trust.
