# Codex Integration — Second Brain

OpenAI's Codex runs as a plugin inside Claude Code. It gives your Claude a second AI to delegate tasks to, get code reviews from, and rescue stuck problems.

## Install

```bash
# Install Codex CLI globally
npm install -g @openai/codex

# In Claude Code:
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/reload-plugins
/codex:setup
```

Requires: ChatGPT subscription (any tier) or OpenAI API key.

## Commands

### /codex:review
Reviews uncommitted changes or branch diffs. Returns structured code review.

### /codex:rescue
Hands off a task to Codex. Use for:
- Debugging a failing test
- Investigating a bug from a different angle
- Getting a second opinion on architecture
- Tasks where Claude is stuck after 3 attempts

## How to Think About It

Claude (your main AI) = the partner who knows your project intimately.
Codex (the helper) = fresh eyes that think differently.

They catch different things because they're different models with different training. Use Codex when:
- You've been going in circles on a problem
- You want adversarial code review (it'll challenge your design)
- You need a task done while Claude works on something else
- Claude's approach failed and you want a fundamentally different angle

## Architecture

```
You
 └→ Claude Code (main session)
      └→ /codex:rescue "fix the transparency bug"
           └→ Codex CLI (GPT-5.4)
                └→ reads files, runs commands, writes fix
           └→ Returns results to Claude
      └→ Claude presents findings to you
```

You never talk to Codex directly. Claude delegates and synthesizes.
