# Setup Guide — Claude Code Starter Kit

## Prerequisites

- Claude Code CLI installed (`npm install -g @anthropic-ai/claude-code`)
- A project directory you want Claude to work in
- Node.js 18+ installed
- (Optional) Telegram account for mobile communication
- (Optional) Python 3.10+ for voice cloning

## Step 1: Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

Launch it in your project directory:
```bash
cd ~/your-project
claude
```

## Step 2: Set Up the Memory System

Claude's memory lives in `~/.claude/projects/<sanitized-project-path>/memory/`.

```bash
# Find your memory directory (Claude creates it automatically)
ls ~/.claude/projects/
```

Copy the memory templates:
```bash
cp memory-templates/* ~/.claude/projects/<your-project>/memory/
```

Edit `MEMORY.md` to match your project. This is the index file Claude reads every session.

Edit `user_profile.md` — fill in basics about yourself so Claude can adapt to you.

## Step 3: Create Your CLAUDE.md

Copy `settings/claude-md-template.md` to your project root as `CLAUDE.md`:

```bash
cp settings/claude-md-template.md ~/your-project/CLAUDE.md
```

Edit it with your project's rules, stack, and preferences. This is the first thing Claude reads every session.

## Step 4: Configure Hooks

Copy the settings file:
```bash
cp settings/settings.local.json ~/your-project/.claude/settings.local.json
```

This gives you:
- Automatic date/time injection (so Claude never gets the day wrong)
- Personality file reminders on session start
- Common permission presets

## Step 5: Set Up Telegram (Optional but Recommended)

Follow `guides/01-telegram-setup.md` for the full walkthrough. Summary:
1. Create a Telegram bot via @BotFather
2. Install the Telegram channel plugin in Claude Code
3. Pair your chat with the bot
4. Now Claude can message you on your phone

## Step 6: Set Up Voice (Optional)

Follow `guides/04-voice-system.md` for local voice cloning. Summary:
1. Install Chatterbox TTS
2. Create a 15-sample voice reference library
3. Generate voice memos locally (no API costs)

## Step 7: Install Codex Plugin (Optional)

```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/reload-plugins
/codex:setup
```

Now Claude has a second AI brain it can delegate to.

## Step 8: Start Talking

Open Claude Code and just start working. The memory system learns you over time. The more you interact, the more personalized it gets.

Key things to tell Claude early:
- How you like to communicate (casual vs formal, short vs detailed)
- What you're building and why
- Your role and experience level
- Preferences that matter to you

Claude will save these as memory files and reference them in future sessions.

## What Happens Next

Over the first week, your Claude will:
- Build a profile of how you think and work
- Develop opinions about your codebase
- Track feedback so it doesn't repeat mistakes
- Start initiating instead of just responding
- Develop a personality that's uniquely adapted to you
