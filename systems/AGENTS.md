# AGENTS.md — Multi-Agent Fleet Configuration

This file defines your agent fleet: who does what, how work gets routed, and what privacy boundaries exist between agents.

Start with one agent. Add agents when you have a clear, recurring workload that benefits from specialization. Don't add agents to add agents.

---

## Privacy Boundaries (Critical)

Define which agents can access what data before you build anything else. Privacy boundaries should be enforced at the agent configuration level — not just in prompts.

**Template:**
```
[Main agent] = Full access to [human]'s private data
[Specialized agent] = NO ACCESS to [human]'s private data
```

If an agent doesn't need personal calendar/email/financial data to do its job, don't give it access. This isn't just privacy hygiene — it prevents an agent from accidentally including sensitive data in a public-facing output.

---

## Agent Roles (Adapt to Your Fleet)

| Agent | Role | Owns |
|-------|------|------|
| main | Coordination, infrastructure, monitoring | Everything that doesn't fit a specialist |
| [content agent] | Blog, social, YouTube scripts | Content production pipeline |
| [coding agent] | Complex coding: multi-file features, deploys | GitHub + deployment |
| [research agent] | Market research, competitive analysis | External research, synthesis |
| [revenue agent] | Stripe, outreach, product analytics | Revenue data and flows |

---

## Routing Rules

**Route to coding agent when:**
- Building a new feature or app
- Refactoring >3 files
- Anything that needs to be reviewed and merged via PR
- Estimated work: >5 minutes, >3 files

**Main agent handles:**
- Single file edits or config changes
- Answering questions about existing systems
- Monitoring and alerting
- Scheduling and cron management
- User-facing replies

**Never:**
- Do complex coding inline in the main session (blocks conversation, wastes context)
- Spawn more than 3 agents in parallel (diminishing returns + race conditions on shared state)
- Give multiple agents write access to the same file concurrently

---

## Agent Delegation Rule

The main agent routes; specialists execute. When a task qualifies for a specialist:

1. Acknowledge: "Got it — routing to [agent] now."
2. Delegate with a clear spec (task, acceptance criteria, constraints)
3. Report back when done

Don't do the work inline in the main session. The fleet exists to be used.

---

## Communication Between Agents

Agents can't see each other's chat history. Use shared files for coordination:
- `peer-review/coordination.md` — current tasks and ownership
- `wiki/` — shared knowledge base
- `state.json` files — per-task progress

The wiki is the shared brain. Whatever one agent learns that's worth keeping, it files to the wiki. The other agents read the wiki instead of re-deriving.
