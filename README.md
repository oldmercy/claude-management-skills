# claude-skills

Reusable Claude Code slash-command skills for session management and project structure.

## Install

Copy any `.md` file into your project's `.claude/commands/` (project-scoped)
or `~/.claude/commands/` (global, available in all projects).

## Skills

| Skill | Invoke | What it does |
|---|---|---|
| `parking-lot` | `/parking-lot [park \| review \| done]` | Park distractions mid-session without breaking flow; review at session end |
| `check-in` | `/check-in` | Start-of-session review: pending agenda, recent log, stale flags, confirm focus |
| `work-log` | `/work-log [type] <description>` | Append a structured log entry (newest at top) |
| `project-structure` | `/project-structure [name]` | Initialize Dashboard + Parking Lot + Log + SessionStart hook in a new project |

## Hook Configuration

The `parking-lot` and `project-structure` skills depend on a SessionStart hook
that auto-rotates the daily Parking Lot file. Add this to `.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python \".claude/hooks/rotate_parking_lot.py\"",
            "statusMessage": "Rotating Parking Lot..."
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "python \".claude/hooks/rotate_parking_lot.py\""
          }
        ]
      }
    ]
  }
}
```

> **Note on PostToolUse fallback**: The `rotate_parking_lot.py` hook is safe to
> run on every Edit — it exits immediately if the date already matches today.
> Adding it to PostToolUse Edit means the Parking Lot rotates even if you never
> fully restart the Claude Code session.

## Log Entry Format

```markdown
> [!log]
> **YYYY-MM-DD HH:MM** · `type`
>
> - change description
```

Renders as a callout in Obsidian. Still readable as plain markdown elsewhere.
