---
name: aos-lead-routines
description: The full text of every routine the AOS Lead bot owns. Use to create, recreate or audit its routines.
---

# Aos lead routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Monday report
Schedule: Monday at the report hour, owner's time zone. State on install: paused.
Run weekly-reporter. Output: report in Drive folder "Reports". Ask the owner for one reply approving the week. Failure: tell the owner in one line which source failed.

## Morning brief
Schedule: Weekdays 07:30, owner's time zone. State on install: paused.
Run daily-check. Output: one message to the owner. Read only.

