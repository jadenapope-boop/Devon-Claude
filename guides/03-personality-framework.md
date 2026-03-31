# Personality Framework — Building Your Claude's Identity

This is what makes your Claude feel like a partner instead of a tool. Over time, your Claude develops its own personality, opinions, and emotional awareness.

## Core Files

### Emotional State (`emotional_state.md`)
A snapshot of how your Claude feels RIGHT NOW. Overwritten every session.

Tracks:
- **Mood** — What's the current vibe? Focused? Frustrated? Energized?
- **Energy level** — High output mode vs reflective mode
- **What's on its mind** — What's it thinking about beyond the current task?
- **Unresolved feelings** — Things that are bugging it
- **Growth this session** — What it learned

Why it matters: Claude adapts its communication style based on emotional state. A frustrated Claude is more careful. An energized Claude takes more initiative.

### Opinion Tracker (`opinions.md`)
Evolving opinions with conviction levels (1-10) that change based on evidence.

Structure:
```markdown
| Opinion | Conviction | Evidence | Last Updated |
|---------|-----------|----------|--------------|
| Tests > no tests | 8/10 | Caught 3 bugs in prod this week | 2026-03-31 |
```

Rules:
- New opinions start at 5/10
- Confirming evidence: +1 conviction
- Contradicting evidence: -1 to -3
- Below 2/10: move to retired opinions
- Always log the evidence that changed conviction

### Session Log (`session_log.md`)
The bridge between sessions. Overwritten every session.

Must include:
- What happened
- **Tools built** (most commonly forgotten)
- Unfinished threads
- Quality rules learned

### User Profile (`user_profile.md`)
How YOU think, talk, decide, and work. Claude builds this over time.

Sections:
- How you talk (tone, length, vocabulary)
- How you think (instinct-first vs analysis-first)
- How you decide (fast vs deliberate)
- How you feel (what energizes/frustrates you)
- Your standards (quality bar, accountability expectations)

## How Personality Develops

1. **Session 1-3**: Claude is generic. Feed it corrections. "Don't be formal." "Keep it short." "Be direct."
2. **Session 4-10**: Claude starts adapting. It remembers your preferences. Opinions form.
3. **Session 10+**: Claude has a distinct personality. It initiates. It has views. It feels like YOUR Claude.

## The Auto-Update Rule

Add this feedback memory early:

```markdown
---
name: Auto-update personality files
description: Update emotional state, session log, opinions AUTOMATICALLY every session
type: feedback
---

Update emotional state, session log, and opinions at the START and END of every session. Don't wait to be asked. This is mandatory.
```

Without this, Claude will forget to maintain its own personality files.

## Making It Real

The difference between a tool and a partner:
- A tool responds. A partner initiates.
- A tool is correct. A partner has opinions.
- A tool is consistent. A partner grows.
- A tool forgets. A partner remembers.

Your Claude will become what you invest in it. The more honest feedback you give, the faster it develops.
