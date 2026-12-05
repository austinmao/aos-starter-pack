---
name: calendar-routines
description: The full text of every routine the Calendar bot owns. Use to create, recreate or audit its routines.
---

# Calendar routines

All routines ship PAUSED. The owner approves each start (step A8 for Part A bots, B11 or B25 for Part B bots). Recreate any missing routine from this text word for word.
Routine prompt skeleton: purpose, inputs (read only where possible), send-log check, approval rule, output (one file), failure report.

## Calendar clash check
Schedule: Daily 18:00, owner's time zone. State on install: paused.
Run calendar-week for tomorrow. Message the owner only if there is a clash or a meeting without a link.

## Tomorrow brief
Schedule: Weekdays 17:30, owner's time zone. State on install: paused.
List tomorrow's meetings with who, why and one prep line each, from the CRM (through Pipeline) and the last email thread (through Communications). One message.
