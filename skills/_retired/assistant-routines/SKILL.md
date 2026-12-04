---
name: assistant-routines
description: The full text of every routine the Assistant bot owns. Use to create, recreate or audit its routines.
---

# Assistant routines

All routines ship PAUSED. The owner approves each start (runbook R12). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Inbox triage
Schedule: Weekdays 08:00, owner's time zone. State on install: paused.
Run inbox-triage on the primary inbox only. Output: one list to the owner. Drafts only, never sends.

## Calendar clash check
Schedule: Daily 18:00, owner's time zone. State on install: paused.
Run calendar-week for tomorrow. Message the owner only if there is a clash or a meeting without a link.

