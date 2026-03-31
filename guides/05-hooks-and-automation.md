# Hooks & Automation

Hooks run shell commands at specific points in Claude Code's lifecycle. They're how you automate behaviors that Claude can't trigger on its own.

## Essential Hooks

### 1. Date/Time Injection (SessionStart)
Prevents Claude from ever getting the day of the week wrong.

```json
{
  "type": "command",
  "command": "NOW=$(TZ=America/Chicago date +\"%A %B %d %Y %I:%M %p %Z\"); echo \"{\\\"hookSpecificOutput\\\":{\\\"hookEventName\\\":\\\"SessionStart\\\",\\\"additionalContext\\\":\\\"CURRENT DATE/TIME: $NOW — Use this for ALL date references.\\\"}}\"",
  "statusMessage": "Checking date/time..."
}
```

Change `America/Chicago` to your timezone.

### 2. Personality File Reminder (SessionStart)
Reminds Claude to read and update personality files every session.

```json
{
  "type": "command",
  "command": "echo '{\"hookSpecificOutput\":{\"hookEventName\":\"SessionStart\",\"additionalContext\":\"SESSION START REMINDER: Read and check these files NOW — emotional_state.md, session_log.md, opinions.md. Update them throughout this session.\"}}'",
  "statusMessage": "Loading personality state..."
}
```

## Where to Put Hooks

In `.claude/settings.local.json` (project-level, gitignored):

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          { "type": "command", "command": "...", "statusMessage": "..." },
          { "type": "command", "command": "...", "statusMessage": "..." }
        ]
      }
    ]
  }
}
```

## Hook Events

| Event | When It Fires |
|-------|---------------|
| SessionStart | When Claude Code session begins |
| Stop | When Claude finishes responding |
| PreToolUse | Before a tool runs |
| PostToolUse | After a tool completes |
| UserPromptSubmit | When you send a message |
| PreCompact | Before context compression |

## Hook Output Format

Hooks return JSON to inject context:
```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "Text injected into Claude's context"
  }
}
```

Or to block an action:
```json
{
  "continue": false,
  "stopReason": "Blocked because..."
}
```

## Example: Auto-Format After Edits

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "jq -r '.tool_response.filePath // .tool_input.file_path' | { read -r f; prettier --write \"$f\"; } 2>/dev/null || true"
      }]
    }]
  }
}
```
