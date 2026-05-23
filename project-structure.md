---
description: >
  Initialize a project with Dashboard + Parking Lot + Log structure and the
  SessionStart rotation hook. Run once in a new project to set up the
  session-management scaffolding. Usage: /project-structure [project-name]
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
    │   └── rotate_parking_lot.py   ← SessionStart rotation hook
    └── settings.json               ← hook registration (created/updated)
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

---

## Step 3 — Register hook in `.claude/settings.json`

Read existing `.claude/settings.json` if present. Add or merge:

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
    ]
  }
}
```

If `settings.json` already has hooks, merge — do not overwrite existing entries.

---

## Step 4 — Confirm and suggest next steps

Tell the user:
1. Structure created
2. `/check-in` to start sessions
3. `/parking-lot park <item>` to park distractions mid-session
4. `/work-log [type] <description>` to log changes
5. The rotation hook fires on every new Claude Code session
