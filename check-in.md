---
description: >
  Start-of-session check-in — surfaces pending work, reads Parking Lot and
  recent log, then confirms today's agenda before starting. Run at the top of
  every work session. Usage: /check-in
---

# Check-In

---

## Purpose

A 60-second session-start ritual that prevents starting work blind. Reads
current state, surfaces anything that needs attention, and gets explicit
confirmation of today's focus before any work begins.

---

## Steps (run in order, do not skip)

### 1. Read Parking Lot

Find `Parking Lot.md` (check `A-Dashboard/Parking Lot.md` first, then project root).

- If `date` ≠ today → trigger daily rotation (carry forward unchecked items, archive old file)
- Show: unchecked Main Agenda items + Parked items count

### 2. Read Recent Log

Find the project log file: `A-Dashboard/Claude Log.md`, `CHANGELOG.md`, or any
`*Log*.md` at root level. Read the last 3–5 entries.

Surface anything that looks unfinished: items marked TODO, blockers, or entries
from the last session that imply follow-up.

### 3. Check for Stale Items

Flag any of the following:
- Main Agenda items older than 3 days with no progress
- Parked items that have been sitting > 1 week
- Any file with a `next_action:` frontmatter field that references today or earlier

### 4. Confirm Agenda

Present a summary:
```
Session Start — <today's date>

Pending agenda:
  [ ] <item 1>
  [ ] <item 2>

Parked (N items): <brief list>

Stale flags: <any blockers>

What's the main focus today?
```

Wait for user's answer before doing anything else. Do not start working until
the agenda is confirmed.

---

## Rules

- This is orientation, not action. Read-only until agenda is confirmed.
- One question only: "What's the main focus today?" — do not ask multiple things.
- If everything looks clear and the user already has a task in mind, just confirm and get out of the way.
