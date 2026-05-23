---
description: >
  Append a structured log entry to the project log file (newest at top).
  Uses Obsidian callout format. Usage: /work-log [type] <description>
  Types: add | update | refactor | fix | ingest | note
---

# Work Log

**Entry**: $ARGUMENTS

---

## Purpose

Maintains a consistent, scannable log of significant changes. Always newest
at top. Uses a callout block that renders well in Obsidian and is still
readable as plain markdown.

---

## Log File

Look for the project log in this order:
1. `A-Dashboard/Claude Log.md`
2. `CLAUDE_LOG.md` at project root
3. `CHANGELOG.md` at project root

If none exist, create `CLAUDE_LOG.md` at project root.

---

## Entry Format

```markdown
> [!log]
> **YYYY-MM-DD HH:MM** · `<type>`
>
> - <change 1>
> - <change 2>
```

**Timestamp**: get current system time (`date` command or equivalent). Do not
ask the user for the time.

**Types and when to use them:**

| Type | Use when |
|---|---|
| `add` | New file, feature, or capability created |
| `update` | Existing content changed or improved |
| `refactor` | Structure changed, content equivalent |
| `fix` | Bug, broken link, or error corrected |
| `ingest` | New external content absorbed into the project |
| `note` | Decision, observation, or context recorded |

---

## Behavior

1. Get current timestamp from system
2. Parse `$ARGUMENTS`: first word is type (if it matches the type list), rest is description. If no type given, infer from context or default to `update`.
3. Read the log file
4. Prepend the new entry block **above all existing content** (newest at top)
5. Write back
6. Confirm in one line: "Logged: [type] — <description>"

---

## Auto-Log Trigger

This skill can also be called automatically by hooks after significant file
changes. When called this way, `$ARGUMENTS` is the hook-provided summary.
The behavior is identical; no user confirmation needed for hook-triggered calls.
