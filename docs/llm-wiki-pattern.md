# LLM Wiki Pattern

**Source:** Andrej Karpathy, April 2026  
**Reference:** https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

---

## The Core Idea

Instead of RAG (re-deriving answers from raw docs on every query), the agent incrementally builds and maintains a persistent wiki of interlinked markdown files. Knowledge compounds. The agent handles bookkeeping — cross-references, summaries, contradiction flagging. Humans curate sources and ask questions.

The wiki is the shared brain. Every session that learns something useful writes it back. Every future session reads it instead of re-deriving.

## Three Layers

1. **Raw sources** — immutable documents (articles, papers, data, conversation imports)
2. **The wiki** — LLM-generated/maintained markdown pages
3. **The schema** — CLAUDE.md/AGENTS.md with conventions and workflows

## Three Operations

- **Ingest** — process new source, update wiki pages, cross-reference
- **Query** — answer questions from wiki, file reusable answers back as pages
- **Lint** — health-check for contradictions, orphans, gaps

## Why It Beats RAG at This Scale

RAG is powerful for large corpora with millions of docs. For a 1-2 person team with an AI agent, it's overkill and it fails the "team legibility" test — no human can browse a vector store.

The wiki is:
- Git-backed (every change tracked and reversible)
- Human-readable (Obsidian, VS Code, any markdown viewer)
- LLM-readable (just `cat ~/wiki/index.md`)
- Cross-session (persists across restarts, model switches, agent changes)

## How We Implemented It

Structure (at `~/wiki/`):
```
wiki/
  index.md          # catalog of all pages
  log.md            # append-only change log, prefixed by [mira] or [claude]
  projects/         # one page per active project
  infrastructure/   # systems, agents, crons, auth
  research/         # evaluated papers and patterns
  decisions/        # architectural decisions with rationale
  people/           # key people and relationships
  CLAUDE.md         # conventions for the wiki itself
```

Two agents (Mira + Claude Code) write to the same wiki. The log.md prefix `[mira]` vs `[claude]` shows who filed what. Neither can see the other's chat history — but both can see the wiki.

## What We Added vs. Karpathy's Original

**Kept:**
- Git-backed markdown
- Index file as entry point
- LLM-maintained cross-references
- Ingest → query → lint cycle

**Added:**
- `log.md` with agent prefix (coordination between multiple agents)
- Decision pages with explicit rationale capture
- Project pages with current status fields (so agent can pick up mid-flight)

**Skipped:**
- Embedding-based search (index.md + grep is sufficient at our scale)
- Dataview / Marp (overkill)
- Obsidian graph view (useful but not required)

## The One File That Matters Most

`index.md` — the catalog. If you build nothing else, build a well-maintained index. An agent that reads the index can navigate any wiki without being lost.

## Getting Started

1. `mkdir ~/wiki && cd ~/wiki && git init`
2. Create `index.md` with your project/domain list
3. Create `CLAUDE.md` with conventions (naming, link format, update frequency)
4. Create `log.md` with header
5. Commit
6. Add to your agent's session start: "Read ~/wiki/index.md before starting any research task"

The wiki pays off after ~2 weeks of consistent use. Before that it feels like overhead. After that it starts saving you the "wait, what did we decide about X?" conversations.
