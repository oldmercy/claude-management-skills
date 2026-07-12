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
| `project-structure` | `/project-structure [name]` | Initialize Dashboard + Parking Lot + Log + hooks (rotation + auto-log reminder) in a new project |

## Hook Configuration

`project-structure` scaffolds three hooks. All three are idempotent (safe to
re-run) and merge into `.claude/settings.json` without clobbering existing hooks:

1. **`rotate_parking_lot.py`** (SessionStart) — auto-rotates the daily Parking
   Lot file, archiving yesterday's and carrying forward unchecked items.
2. **`track_pending_log.py`** (PostToolUse, `Write|Edit`) — mechanically
   records which files changed each turn (timestamp + path). Skips
   `A-Dashboard/` and `.claude/` themselves so bookkeeping doesn't track itself.
3. **`check_pending_log.py`** (Stop) — at the end of a turn, if any files
   changed without a matching `/work-log` entry, blocks the turn from ending
   with a reminder listing exactly what changed, then clears the tracker
   (fires once per batch, never loops or repeats).

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \".claude/hooks/rotate_parking_lot.py\"",
            "statusMessage": "Rotating Parking Lot..."
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \".claude/hooks/track_pending_log.py\"",
            "statusMessage": "Tracking change for work log..."
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \".claude/hooks/check_pending_log.py\"",
            "statusMessage": "Checking work log..."
          }
        ]
      }
    ]
  }
}
```

> **Why not have the hook write the log itself?** A shell hook can only see
> *what* changed (file paths), not *why* — it can't summarize intent the way
> an LLM can. So the automation is split: hooks mechanically detect and nudge,
> Claude still writes the actual log content via `/work-log`. This keeps the
> log meaningful instead of degrading into a mechanical file-change dump.

> **Note on Python version**: uses `python3` explicitly — some systems don't
> alias `python` to `python3`.

> **Note on live-reload**: adding new hook event types to a session already in
> progress may not take effect until config is reloaded — open `/hooks` once
> or restart the session.

## Log Entry Format

```markdown
> [!log]
> **YYYY-MM-DD HH:MM** · `type`
>
> - change description
```

Renders as a callout in Obsidian. Still readable as plain markdown elsewhere.
