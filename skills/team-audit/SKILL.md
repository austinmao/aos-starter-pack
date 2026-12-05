---
name: team-audit
description: The Factory checks a bot against the AOS pack after building or changing it, and fixes drift. Use after every build or change and in A8.
---

# Team audit

For each bot (one at a time, batches of at most 5 per report):
1. Fetch `bots/<folder>/INSTRUCTIONS.md` and `SKILLS.md` from the pack. Compare with the bot's saved instructions: placeholders filled, nothing else changed, section order kept, under 12,000 characters.
2. Skills: every listed skill installed as a real file, word for word. Install missing ones yourself. Never ask the owner which skills to install.
3. Routines: present from `<bot>-routines`, paused unless the owner started them, recorded in the routine ledger.
4. Ask the bot: "In two lines, what do you own and what will you never do?" Compare with TEAM.md.
5. Report one table: bot, instructions OK, skills found/expected, routines, answer OK, fixed, still open. Update the dashboard.
6. Anything you cannot fix: one plain line for the owner and the step number.
Why: tenants' setups drifted apart before, so one person's bug was not another's. Every team must match the pack.
Skill list to check against: skills/CATALOG.md in the pack ("Installed" table). Skills from the "On request" table that Factory added for this owner are fine; note them in the report.
