# LESSONS_LEARNED.md

**Read this before starting any task.** High-signal rules only. Each entry represents a class of mistake the agent no longer makes.

Add entries at the top. Format: `## [Title] — [Date]` + rule statement.

---
<!-- ADD NEW ENTRIES ABOVE THIS LINE -->

## Template Entry — [Date]
**What happened:** [One sentence description of the failure]
**Rule:** [Imperative rule statement — what to do differently, starting with NEVER or ALWAYS or specific action]
**Enforcement:** [How this is now prevented automatically]

---

## Example: JSON State Files — Use WRITE not EDIT
**What happened:** Edit tool match failures corrupted state.json files mid-update.
**Rule:** Always use the WRITE tool (full overwrite) for any .json state file. Never use edit tool on JSON. Keep only last 10 history entries to prevent file bloat.
**Enforcement:** Pre-commit check validates JSON syntax on all state.json changes.

---

## Example: No Fabricated Metrics
**What happened:** Agent read intelligence files containing placeholder/seed data and reported fake numbers as real.
**Rule:** NEVER return fabricated numbers, counts, or outcomes. If data is unavailable, report 0 or "unavailable". Before citing any metrics, check source files for mock data patterns.
**Enforcement:** Pre-report grep check for "mock|placeholder|seed|fake|test" in any file before citing its numbers.

---

## Example: No Approval Queues for Routine Work
**What happened:** Created proposal queues asking for approval on routine improvements — slowed work, added no safety value.
**Rule:** Apply improvements and fixes directly. Never create approval queues for Tier 1 or Tier 2 tasks. If risky (system config, could break workflows), flag once in plain text and proceed unless told to stop.

---

## Example: No External Communication Without Approval
**What happened:** Sent email from owner's personal address without showing draft first.
**Rule:** NEVER send from owner's personal email/account autonomously. Any external communication requires explicit approval and review of the draft. Show the draft, wait for "send it."

---

## Example: Pre-Check Framework Before Writing Files
**What happened:** Assumed Next.js App Router structure in a Vite project, wrote files to wrong paths.
**Rule:** Before writing any file in an unfamiliar repo: verify framework (Vite vs Next.js vs CRA). Check for `src/app` vs `src/pages` vs `src` root. Run `ls src/` first.

