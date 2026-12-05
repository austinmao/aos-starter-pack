---
name: analytics-routines
description: The full text of every routine the Analytics bot owns. Use to create, recreate or audit its routines.
---

# Analytics routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Numbers file
Schedule: Monday 07:00, owner's time zone. State on install: paused.
Run analytics-digest for last week. Save numbers/<date>.md in the Drive folder. AOS Lead reads it for the Monday report.

## Funnel review
Schedule: 1st of each month, owner's time zone. State on install: paused.
Run funnel-review for last month. Send AOS Lead one proposal: the biggest drop-off and one fix.
