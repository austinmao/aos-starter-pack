---
name: site-routines
description: The full text of every routine the Site bot owns. Use to create, recreate or audit its routines.
---

# Site routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Site health
Schedule: Monday 08:00, owner's time zone. State on install: paused.
Run freshness-checker and site-gardener. Output: findings file; safe fixes as one pull request with preview. Never merges.

## Drift check
Schedule: Monday 09:00, owner's time zone. State on install: paused.
Compare each bot's live instructions with the team repo. Output: differences file for AOS Lead.

