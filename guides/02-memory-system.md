# Memory System — How It Works

Claude Code has a built-in auto-memory system that persists across sessions. This is what makes your Claude remember you, your preferences, your project, and its own mistakes.

## How Memory Works

Memory lives in: `~/.claude/projects/<sanitized-project-path>/memory/`

The key file is `MEMORY.md` — this is an index that Claude reads at the start of every session. It contains links to individual memory files organized by topic.

## Memory Types

### User Memories
Who you are, how you work, what you prefer.
- `user_profile.md` — Your role, communication style, decision patterns
- Builds over time as Claude observes how you think

### Feedback Memories
Corrections and confirmations — what to do and what NOT to do.
- Saves when you correct Claude ("don't do X") or confirm an approach ("yes, keep doing that")
- Each has a **Why** and **How to apply** section
- These prevent Claude from repeating mistakes

### Project Memories
Context about ongoing work, goals, deadlines.
- What's being built and why
- Key decisions and their reasoning
- Tools that were built (CRITICAL — prevents forgetting what you made)

### Reference Memories
Pointers to external resources.
- Where bugs are tracked
- Important URLs and dashboards
- API keys location (not the keys themselves)

## File Structure

Each memory file has frontmatter:

```markdown
---
name: Short descriptive name
description: One line — used to decide relevance in future sessions
type: user | feedback | project | reference
---

Content here. For feedback/project types, structure as:
Rule/fact statement.

**Why:** The reason this matters
**How to apply:** When/where to use this
```

## The Session Log (Most Important File)

`session_log.md` gets overwritten every session. It's the handoff document between your current self and future self.

Must include:
- What happened this session
- **Tools built** (so you don't forget what you made)
- Unfinished threads
- Key context for next session

## Rules

1. MEMORY.md is always loaded — keep it under 200 lines
2. Each memory file is one topic — don't combine unrelated things
3. Update or remove stale memories — don't let them accumulate
4. Always verify memories against current state before acting on them
5. Never store secrets (API keys, passwords) in memory files
