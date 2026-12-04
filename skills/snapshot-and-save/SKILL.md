---
name: snapshot-and-save
description: Factory: snapshot before a change and back up after it. Use for every create, edit, merge or retire of a bot, skill or routine.
---

# Snapshot and save

1. Before: ask Engineering to save the bot's current instructions, skills, routines (with live state) and a 10-line memory brief to `snapshots/<date>/<bot>/` in the team repo. No snapshot, no change.
2. Change it. Copy safety, approval and consent rules word for word.
3. Re-read the saved instructions. Confirm an exact match and record the character count.
4. Ask Engineering to commit the new text to `bots/<bot>/` with message `bot(<bot>): <what changed> (owner: "<owner's words>")`. A change is not finished until it is backed up.
5. Retiring a bot: never delete. Replace its instructions with three lines ("Moved to <bot> on <date>. Forward any request there. Do nothing else."), pause its routines, and ask the owner to hide it.
