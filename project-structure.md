---
description: >
  Initialize a project with Dashboard + Parking Lot + Log structure, the
  SessionStart rotation hook, and an auto-log reminder (PostToolUse + Stop
  hooks) that nudges Claude to record unlogged changes before ending a turn.
  Run once in a new project to set up the session-management scaffolding.
  Usage: /project-structure [project-name]
---

# Project Structure Init

**Project**: $ARGUMENTS

---

## What Gets Created

```
<project-root>/
├── A-Dashboard/
│   ├── Claude Log.md        ← structured work log (newest at top)
│   ├── Parking Lot.md       ← daily session focus file
│   └── Parking Lot Archive/ ← auto-populated by rotation hook
└── .claude/
    ├── hooks/
    │   ├── rotate_parking_lot.py    ← SessionStart rotation hook
    │   ├── track_pending_log.py     ← PostToolUse: tracks changed files
    │   └── check_pending_log.py     ← Stop: nudges an unlogged-change reminder
    └── settings.json                ← hook registration (created/updated)
```

---

## Step 1 — Confirm before creating

Show the user the list above and ask: "Create this structure in `<cwd>`?"
Do not create anything until confirmed.

---

## Step 2 — Create files

### `A-Dashboard/Claude Log.md`

```markdown
---
title: Claude Log
---

# Claude Log

<!-- Newest entries at top. Format: /work-log -->
```

### `A-Dashboard/Parking Lot.md`

```markdown
---
date: <today>
---

# Parking Lot — <today>

## Main Agenda

## Parked

## Done
```

### `.claude/hooks/rotate_parking_lot.py`

```python
"""SessionStart hook: rotate Parking Lot if date != today."""
import re, sys
from datetime import date
from pathlib import Path

BASE = Path(__file__).resolve().parents[2]
PL_FILE = BASE / "A-Dashboard" / "Parking Lot.md"
ARCHIVE_DIR = BASE / "A-Dashboard" / "Parking Lot Archive"

if not PL_FILE.exists():
    sys.exit(0)

ARCHIVE_DIR.mkdir(parents=True, exist_ok=True)
content = PL_FILE.read_text(encoding="utf-8")

m = re.search(r'^date:\s*(\d{4}-\d{2}-\d{2})', content, re.MULTILINE)
if not m or m.group(1) == date.today().isoformat():
    sys.exit(0)

old_date = m.group(1)
(ARCHIVE_DIR / f"{old_date}.md").write_text(content, encoding="utf-8")

carry = []
section = None
for line in content.splitlines():
    if "Main Agenda" in line: section = "main"
    elif "Parked" in line: section = "parked"
    elif "Done" in line: section = None
    elif section and re.match(r'^\s*-\s+\[ \]', line):
        carry.append(line)

today = date.today().isoformat()
new = [f"---", f"date: {today}", f"---", f"",
       f"# Parking Lot — {today}", f"",
       f"## Main Agenda", f""]
new += carry or [""]
new += ["", "## Parked", "", "", "## Done", ""]
PL_FILE.write_text("\n".join(new), encoding="utf-8")
```

### `.claude/hooks/track_pending_log.py`

PostToolUse hook (matcher `Write|Edit`): mechanically tracks which files changed
this turn, so the Stop hook below can remind you to log them. Doesn't judge
significance or write the log itself — a shell hook can't summarize *why*
something changed the way an LLM can, so it only tracks *what* changed and
leaves the summarizing to Claude.

```python
"""PostToolUse hook (Write|Edit): mechanically track changed files for the Stop-hook reminder."""
import json, sys
from datetime import datetime
from pathlib import Path

BASE = Path(__file__).resolve().parents[1]  # .claude/
PENDING = BASE / "hooks" / ".pending_log_changes"

try:
    data = json.load(sys.stdin)
except Exception:
    sys.exit(0)

file_path = (data.get("tool_input") or {}).get("file_path", "")
if not file_path:
    sys.exit(0)

# Don't track edits to the dashboard/log/hook bookkeeping themselves —
# those are already deliberate acts of logging, not things to be reminded about.
skip_markers = ("A-Dashboard/", ".claude/hooks/", ".claude/settings")
if any(m in file_path for m in skip_markers):
    sys.exit(0)

PENDING.parent.mkdir(parents=True, exist_ok=True)
ts = datetime.now().strftime("%Y-%m-%d %H:%M")
with PENDING.open("a", encoding="utf-8") as f:
    f.write(f"{ts}\t{file_path}\n")
```

### `.claude/hooks/check_pending_log.py`

Stop hook: at the end of each turn, checks whether any tracked files changed
without a corresponding `/work-log` entry. If so, it blocks the turn from
ending with a reminder listing exactly which files changed, and clears the
tracker immediately — so it nudges **once** per batch of changes rather than
nagging every turn or looping if Claude is slow to comply.

```python
"""Stop hook: if files changed this turn without a Claude Log entry, nudge Claude once, then clear.

Fires at most once per batch of changes — clearing the pending file immediately
means it won't re-nag on the next Stop if Claude is slow to comply, and won't
loop if Claude does comply (A-Dashboard/ edits aren't tracked in the first place).
"""
import json, sys
from pathlib import Path

BASE = Path(__file__).resolve().parents[1]  # .claude/
PENDING = BASE / "hooks" / ".pending_log_changes"

if not PENDING.exists() or not PENDING.read_text(encoding="utf-8").strip():
    sys.exit(0)

lines = [l for l in PENDING.read_text(encoding="utf-8").splitlines() if l.strip()]
files = sorted({l.split("\t", 1)[1] for l in lines if "\t" in l})
PENDING.write_text("", encoding="utf-8")

listing = "\n".join(f"- {f}" for f in files)
reason = (
    f"{len(files)} file(s) changed this turn without a Claude Log entry:\n{listing}\n\n"
    "Call /work-log [type] <description> now to record a meaningful summary of "
    "what changed and why, before ending this turn."
)
print(json.dumps({"decision": "block", "reason": reason}))
```

---

## Step 3 — Register hooks in `.claude/settings.json`

Read existing `.claude/settings.json` if present. Add or merge:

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

If `settings.json` already has hooks, merge — do not overwrite existing entries.

> **Note**: after adding new hook event types (`PostToolUse`, `Stop`) to an
> already-running session's `settings.json`, the change may not take effect
> until config is reloaded — open `/hooks` once or restart the session.

---

## Step 4 — Confirm and suggest next steps

Tell the user:
1. Structure created
2. `/check-in` to start sessions
3. `/parking-lot park <item>` to park distractions mid-session
4. `/work-log [type] <description>` to log changes
5. The rotation hook fires on every new Claude Code session
6. The auto-log reminder fires at the end of any turn with unlogged file changes — open `/hooks` once (or restart) to activate it in the current session
