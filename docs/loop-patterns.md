# Loop Patterns — Autonomous Work While You Sleep

The fundamental problem with running agents on large tasks: they time out, lose context, or finish half the work and stop. Loop patterns solve this by making each agent invocation stateless — progress lives in files on disk, not in the agent's context window.

## The Core Principle

Every loop follows the same cycle:

```
discover_state → pick_work → do_work → commit → check_done
```

Each invocation:
1. Reads current state from a file on disk
2. Picks the next piece of work
3. Does it
4. Writes updated state back to disk
5. Checks if the overall task is complete

If the agent dies mid-run (timeout, crash, token limit), the next invocation picks up exactly where it left off. No wasted work. No "start over" restarts.

## When to Use a Loop

**Use a loop when:**
- Task has >5 similar items to process
- Work can survive session restarts (state on disk)
- Each iteration is independently verifiable
- You want it to run unattended overnight

**Use a regular agent when:**
- Task is conversational or needs human feedback
- Small, one-shot work (<5 items)

## The 10 Patterns

| Pattern | Use When | Done Check |
|---------|----------|------------|
| **Shaper** | Ambiguous problem → shaped spec | All elements downhill on hill chart |
| **Refiner** | Improve artifact via parallel exploration | All criteria rated 4+/5 |
| **Explorer** | Large territory to map/document | All items covered |
| **Parallel Processor** | Large collection, need throughput | All output files exist |
| **Batch Processor** | Moderate collection, same treatment | All batches processed |
| **Map-Reduce** | Many docs → one coherent narrative | Final synthesis exists |
| **Staged Synthesis** | Large extracted data → structured artifact | All stage outputs exist |
| **Investigator** | Testable hypotheses needing evidence | All hypotheses tested |
| **Builder** | Shaped spec → working software | All scopes built + tests pass |
| **Deployer** | Deploy design to real environment | All phases complete |

## State File Pattern

Every loop needs a state file. Minimal schema:

```json
{
  "task": "Process 847 booth records for geocoding",
  "total": 847,
  "processed": 234,
  "failed": 3,
  "status": "in_progress",
  "last_updated": "2026-04-15T14:30:00Z",
  "history": [
    {"run": 1, "items": 50, "ok": 50, "fail": 0},
    {"run": 2, "items": 50, "ok": 48, "fail": 2}
  ]
}
```

**Critical rules:**
- Always write state at end of each iteration (even if nothing changed)
- Use full overwrite (not partial update) to avoid corruption
- Keep history capped (last 10 entries) to prevent file bloat
- Include a `status` field: `in_progress | complete | failed | paused`

## Real Example: Processing 847 Booths

Without loops: agent times out at booth 300, restart loses progress, manual reconciliation required.

With Batch Processor loop:
- State file tracks `processed: 300`
- Next invocation reads state, picks up at 301
- Runs until done or hits time limit, writes state, exits
- Cron fires again 30 min later, continues from 301
- Total run time: ~3 hours unattended, zero human intervention

## Composition

Loops compose. Need to shape a problem AND build the solution? Chain them:
1. Shaper loop runs → produces SHAPING.md
2. Builder loop reads SHAPING.md → produces working software

Each loop is independently restartable. The SHAPING.md is the handoff artifact.

## Implementation Notes

The simplest loop runner is a shell script:

```bash
#!/bin/bash
while true; do
  result=$(claude --print "Read state.json. Pick next item. Do work. Write state.json. If done, output LOOP_COMPLETE.")
  if echo "$result" | grep -q "LOOP_COMPLETE"; then
    break
  fi
  sleep 2
done
```

This is unimpressive looking and extremely reliable. The state file does all the work. The shell loop just keeps invoking the agent.

The "smart" version adds: progress logging, cost tracking, failure detection, and a done check that's harder to fake.
