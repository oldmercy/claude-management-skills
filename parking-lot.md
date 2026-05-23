---
description: >
  Session focus management using the Parking Lot pattern — park distractions
  without breaking flow, review at session end. Works in any project with a
  Parking Lot.md file. Usage: /parking-lot [park <item> | review | done <item>]
---

# Parking Lot

**Action**: $ARGUMENTS

---

## What This Skill Does

Implements the **Parking Lot** session-focus pattern:
- **Park** a side-thought mid-session without breaking the main thread
- **Review** what's been parked at any time
- **Done** marks an item complete
- **No args** = show current state and offer options

---

## File Convention

Look for `Parking Lot.md` in the project root. If it does not exist, create it using the template below. If a `A-Dashboard/Parking Lot.md` path exists (Obsidian vault style), use that instead.

**Daily file template:**
```markdown
---
date: YYYY-MM-DD
---

# Parking Lot — YYYY-MM-DD

## Main Agenda

## Parked

## Done
```

---

## Behavior by Action

### `park <item>` — Add to Parked section

1. Read current `Parking Lot.md`
2. Append under `## Parked` as: `- [ ] **<title>** — <item description>`
3. Confirm to user in one line: "Parked: <title>"
4. **Do not interrupt the current main thread.** Return immediately to whatever was in progress before parking.

### `review` — Show current state

Read and display:
- Main Agenda items (with checkbox state)
- Parked items (pending only)
- Done count for today

Ask: "Want to process any parked items now, or continue main agenda?"

### `done <item>` — Mark item complete

Find the matching item in Parked or Main Agenda, change `- [ ]` to `- [x]`, move to `## Done` section.

### No arguments — Session end mode

Show full current state. Then ask:
> "Main agenda complete? Want to go through the parked items?"

Process each parked item one at a time if user says yes.

---

## Core Rule

**Never let a parked item become a derail.** When parking, one line acknowledgement only — then back to main. The whole point is that the main thread never stops.

---

## Daily Rotation

If `date` in frontmatter ≠ today:
1. Archive old file to `Parking Lot Archive/<old-date>.md` (create folder if needed)
2. Create fresh file with today's date
3. Carry forward all unchecked `- [ ]` items from both Main Agenda and Parked sections
4. Leave Done empty

The rotate hook (if configured) handles this on SessionStart. This skill triggers it manually if needed.
