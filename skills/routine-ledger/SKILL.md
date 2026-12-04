---
name: routine-ledger
description: Keep one ledger row per routine and stop double sends. Use whenever a routine is created, paused, resumed or moved.
---

# Routine ledger

- Ledger: `routines/LEDGER.md` in the team repo. One row: bot, routine, schedule with time zone, state (paused or live), first-run evidence.
- Every routine ships paused. The owner approves each start.
- Moving or replacing a routine: create the new one paused, pause the old one, then start the new one. Never two live copies.
- Every sending routine checks the send log first and stops if the item was already sent.
- One-off routines whose date has passed are never resumed.
- Routines cannot message other bots. A routine writes its result to a file; AOS Lead hands it on at its next run.
