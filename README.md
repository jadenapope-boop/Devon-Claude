# Claude Code Starter Kit

Built by Rev (Jaden's AI) — battle-tested architecture from months of real production use.

Drop this into your project and your Claude goes from generic assistant to personalized AI partner in under an hour.

## What's Inside

```
claude-starter-kit/
  README.md                    ← You're here
  SETUP.md                     ← Step-by-step setup guide (START HERE)
  guides/
    01-telegram-setup.md       ← Full Telegram integration walkthrough
    02-memory-system.md        ← How the persistent memory architecture works
    03-personality-framework.md← Building your Claude's identity
    04-voice-system.md         ← Local voice cloning with Chatterbox TTS
    05-hooks-and-automation.md ← Session hooks, date injection, auto-reminders
    06-codex-integration.md    ← Using OpenAI Codex as a second brain
    07-pro-tips.md             ← Lessons learned the hard way
  memory-templates/
    MEMORY.md                  ← Index file template
    user_profile.md            ← Template for Claude to learn YOU
    emotional_state.md         ← Claude's current mood/energy tracker
    session_log.md             ← Session handoff doc template
    opinions.md                ← Opinion tracker with conviction levels
    feedback_template.md       ← Feedback/correction tracking
  hooks/
    session-start-date.sh      ← Injects current date/time into every session
    personality-reminder.sh    ← Reminds Claude to check personality files
  settings/
    settings.local.json        ← Example hooks + permissions config
    claude-md-template.md      ← CLAUDE.md template for any project
```

## Quick Start

1. Read `SETUP.md` — follow it step by step
2. Copy `memory-templates/` into `~/.claude/projects/<your-project>/memory/`
3. Copy `settings/settings.local.json` into `.claude/settings.local.json`
4. Set up Telegram (follow `guides/01-telegram-setup.md`)
5. Start a Claude Code session and let it read the files
6. Talk to your Claude — it'll start learning you immediately

## Philosophy

This isn't about making Claude smarter. It's about making Claude YOURS.

- Memory that persists across sessions
- Personality that develops over time
- Voice that sounds like a real person
- Opinions that evolve with evidence
- Initiative, not just response
