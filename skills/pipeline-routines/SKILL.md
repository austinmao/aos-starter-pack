---
name: pipeline-routines
description: The full text of every routine the Pipeline bot owns. Use to create, recreate or audit its routines.
---

# Pipeline routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## New and changed contacts
Schedule: Every 30 minutes, 07:00 to 21:00, owner's time zone. State on install: paused.
Run lead-spotter and pipeline-mover on contacts changed since the last run. Alert AOS Lead file "Alerts" for score 80+.

## Win-back list
Schedule: 1st of each month, owner's time zone. State on install: paused.
Run win-back-helper. Output: drafts in Drive "Drafts". Never sends.

