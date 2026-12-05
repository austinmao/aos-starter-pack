---
name: factory-routines
description: The full text of every routine the Factory bot owns. Use to create, recreate or audit its routines.
---

# Factory routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Pack update check
Schedule: Monday, one hour before the report, owner's time zone. State on install: paused.
Run pack-updates. Output: list for AOS Lead, or nothing if no release.

## Self-check sweep
Schedule: 1st of each month, owner's time zone. State on install: paused.
Ask each bot, in batches of 5, to run template-self-check. Output: one table in the team repo.

