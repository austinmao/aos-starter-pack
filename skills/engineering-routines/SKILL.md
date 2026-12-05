---
name: engineering-routines
description: The full text of every routine the Engineering bot owns. Use to create, recreate or audit its routines.
---

# Engineering routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Team backup
Schedule: Daily 23:00, owner's time zone. State on install: paused.
Run team-backup. Commit only if something changed. Scan for secrets first; skip and report any file that has one.

## Drift check
Schedule: Monday 09:00, owner's time zone. State on install: paused.
Compare each bot's saved instructions, skills and routines with the team repo. Report differences to AOS Lead in one table. Change nothing.
