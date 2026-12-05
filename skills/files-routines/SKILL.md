---
name: files-routines
description: The full text of every routine the Files bot owns. Use to create, recreate or audit its routines.
---

# Files routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Nightly backup
Schedule: Daily 23:00, owner's time zone. State on install: paused.
Run drive-backup. Save only if something changed. Report only failures.

## Inbox folder tidy proposal
Schedule: Friday 15:00, owner's time zone. State on install: paused.
List new files in the Drive folder's Inbox subfolder and propose where each goes. Move nothing until the owner says yes.
