---
name: aos-lead-routines
description: The full text of every routine the AOS Lead bot owns. Use to create, recreate or audit its routines.
---

# Aos lead routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Setup keep-going
Schedule: every 15 minutes while setup is under way. State on install: ON from step A1 (the one routine that does not wait for A8, because its only job is to stop setup from stalling). Switch it off at the end of A8 and at the end of Part B, and whenever the owner says "pause".
Read the task list and the dashboard. If a step or sub-step is "doing" and nothing has happened for 15 minutes, and it is not waiting on the owner or another bot, continue it from the saved sub-step in a short run (one sub-step, then save). If everything left is waiting on the owner, do nothing and send nothing. Never repeat a message the owner has already seen. Output: dashboard updated. Failure: one line to the owner with the step number.

## Monday report
Schedule: Monday at the report hour, owner's time zone. State on install: paused.
Run weekly-reporter. Output: report in Drive folder "Reports". Ask the owner for one reply approving the week. Failure: tell the owner in one line which source failed.

## Morning brief
Schedule: Weekdays 07:30, owner's time zone. State on install: paused.
Run daily-check. Output: one message to the owner. Read only.

