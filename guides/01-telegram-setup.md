# Telegram Integration — Full Setup Guide

This lets your Claude send you messages, voice memos, photos, and updates directly to your phone via Telegram.

## Why Telegram

- Claude can reach you when you're away from the terminal
- Voice memos feel more personal than text
- Get proactive alerts (bug reports, milestones, monitoring)
- Photos/screenshots for visual work
- It's free and encrypted

## Step 1: Create a Telegram Bot

1. Open Telegram and search for `@BotFather`
2. Send `/newbot`
3. Choose a name (e.g., "Devon's AI" or "My Claude")
4. Choose a username (must end in `bot`, e.g., `devons_ai_bot`)
5. BotFather gives you a **bot token** — save this. Looks like: `1234567890:ABCdefGHIjklMNOpqrSTUvwxYZ`

## Step 2: Get Your Chat ID

1. Start a conversation with your new bot (search for it in Telegram, press Start)
2. Send any message to the bot
3. Open this URL in a browser (replace YOUR_TOKEN):
   `https://api.telegram.org/botYOUR_TOKEN/getUpdates`
4. Find `"chat":{"id":XXXXXXX}` — that number is your chat ID

## Step 3: Install the Telegram Plugin in Claude Code

In your Claude Code terminal:

```
/plugin marketplace add anthropic/claude-plugins-official
/plugin install telegram@claude-plugins-official
/reload-plugins
```

## Step 4: Configure the Bot Token

Run the Telegram configure skill:
```
/telegram:configure
```

Paste your bot token when prompted.

## Step 5: Pair Your Chat

Run:
```
/telegram:access
```

This will show you pending pairing requests. Approve your chat ID.

## Step 6: Test It

Send a message to your bot from Telegram. Claude should receive it as a `<channel source="plugin:telegram:telegram">` message in the session.

To reply from Claude:
```
Use mcp__plugin_telegram_telegram__reply with chat_id and text
```

## Step 7: Set Up Auto-Communication Rule

Add this to your Claude's memory/feedback files:

```markdown
---
name: Always communicate via Telegram
description: All questions, updates, and thinking must go through Telegram, not just the terminal
type: feedback
---

Always reply via Telegram when the user messages from Telegram.
Don't just respond in the terminal — the user is on their phone.
```

## Architecture

```
Your Phone (Telegram App)
    ↕ Telegram Bot API
Your Bot (@devons_ai_bot)
    ↕ Plugin Channel
Claude Code Session
    ↕ MCP Tools
reply / react / edit_message / download_attachment
```

## Voice Memos via Telegram

Once you have voice cloning set up (see `04-voice-system.md`), Claude can generate audio and send it as a Telegram voice memo:

```python
# Generate audio with Chatterbox
from chatterbox.tts import ChatterboxTTS
model = ChatterboxTTS.from_pretrained(device='mps')
wav = model.generate(text, audio_prompt_path='reference.mp3')

# Convert to OGG for Telegram
# ffmpeg -y -i output.wav -c:a libopus -b:a 96k output.ogg

# Send via Telegram reply tool with files parameter
```

## Receiving Voice Messages

When someone sends a voice message on Telegram, Claude receives it with `attachment_kind="voice"` and `attachment_file_id`. Use:
1. `download_attachment` to get the file
2. MLX-Whisper to transcribe: `mlx_whisper.transcribe(path, path_or_hf_repo='mlx-community/whisper-large-v3-turbo')`

## Security Notes

- Never share your bot token publicly
- The bot token goes in Claude's secure config, not in code
- Use `/telegram:access` to control who can talk to your bot
- Messages from Telegram are treated as external — Claude validates them
