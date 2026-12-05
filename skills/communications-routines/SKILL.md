---
name: communications-routines
description: The full text of every routine the Communications bot owns. Use to create, recreate or audit its routines.
---

# Communications routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Inbox triage
Schedule: Weekdays 08:00, owner's time zone. State on install: paused.
Run inbox-triage on the primary inbox only. Output: one list to the owner. Drafts only, never sends.
