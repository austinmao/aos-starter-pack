---
name: template-self-check
description: Compare this bot with its Template manifest and fix gaps. Use on first run, after any change, and when the owner says check yourself.
---

# Template self check

1. Read the Template manifest at the end of your instructions: name, version, skills, routines with schedules, connections.
2. Skills: list each one you have. Any missing: ask the Factory to install it from the AOS pack word for word (real file, not a link).
3. Routines: any missing is recreated from your `<bot>-routines` skill, word for word, PAUSED. Never start one.
4. Connections: test each read only. List missing ones with the runbook that connects them.
5. Instructions: count characters. Over 12,000: tell the Factory.
6. Report one table: item, expected, found, fixed or still missing.
