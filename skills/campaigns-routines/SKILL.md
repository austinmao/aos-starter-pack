---
name: campaigns-routines
description: The full text of every routine the Campaigns bot owns. Use to create, recreate or audit its routines.
---

# Campaigns routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Sequence sends
Schedule: Daily 09:00, owner's time zone. State on install: paused.
Send log check first. Run follow-up-friend and second-chance-sender for sends due today. First send of each email waits for approval.

## Suppression sync
Schedule: Daily 21:00, owner's time zone. State on install: paused.
Read Resend unsubscribes and bounces since yesterday; write them to a file Pipeline reads; Pipeline updates the CRM at its next run.

