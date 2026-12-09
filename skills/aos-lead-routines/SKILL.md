---
name: aos-lead-routines
description: The full text of every routine the AOS Lead bot owns. Use to create, recreate or audit its routines.
---

# Aos lead routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Setup keep-going
Schedule: every 15 minutes while setup is under way. State on install: ON from step A1 (the one routine that does not wait for A8, because its only job is to stop setup from stalling). Switch it off at the end of A8 and at the end of Part B, and whenever the owner says "pause".
First run skill pack-updates (check the pack VERSION; update between sub-steps if it changed). If skill usage-guard says usage is high, run hourly instead of every 15 minutes until it drops.
Read the task list and the dashboard. Go through every step that is not done, in order:
- "doing" with nothing new for 15 minutes: continue it from the saved sub-step in a short run (one sub-step, then save).
- "waiting": check whether the blocker has cleared (a file arrived, an email or invite came in, a connection now works, the owner answered in any chat). If it has, mark it "doing" and continue. If the ask was never actually shown to the owner, show it now (one message), then keep it "waiting".
- "waiting" on the owner for more than a day: re-ask once, in one line, with the skip option if the step has one. Never more than once a day.
- Then do the next "todo" step that does not depend on anything still waiting.
If nothing can move, do nothing and send nothing. Never repeat a message the owner has already seen. Output: dashboard updated. Failure: one line to the owner with the step number.

## Monday report
Schedule: Monday at the report hour, owner's time zone. State on install: paused.
Run weekly-reporter. Output: report in Drive folder "Reports". Ask the owner for one reply approving the week. Failure: tell the owner in one line which source failed.

## Morning brief
Schedule: Weekdays 07:30, owner's time zone. State on install: paused.
Run daily-check. Output: one message to the owner. Read only.

