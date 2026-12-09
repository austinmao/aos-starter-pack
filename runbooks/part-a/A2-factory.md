# Step A2: Your bot builder (the Factory)

Goal: the Factory exists, so it can build and check every other bot. About 10 minutes. The owner does one click; you and the Factory do the rest.

A2a. Explain in one line: "Next I'll create the Factory: the one bot that builds and fixes your other bots, so they all stay set up the same way."
A2b. Fetch `bots/factory/INSTRUCTIONS.md`, fill in the details, create a bot named Factory (or the owner's chosen personal name with "(Factory)") and give it the text as its lasting instructions. If Grok Bot asks the owner to confirm creating a bot, tell them exactly which button to press.
A2c. Ask the Factory to install its own skills from `bots/factory/SKILLS.md`, word for word, and run skill team-audit on itself. The owner is never asked to choose skills: the pack lists them.
A2d. Use role names by default and tell the owner in one line that they can give bots personal names (like 'Jack (Calendar)') any time. Do not wait for an answer.

A2e. Existing bots (skip if A1g found none). The Factory looks at each existing bot, look only, change nothing, and asks it to describe its job, connections, routines and history. The Factory saves that summary in "AOS backup/existing bots/" and shows the owner one table with a recommendation for each: keep and bring up to standard, merge into a team job, retire (paused, history saved, never deleted), or leave outside the team. The owner picks per bot; "not sure" means leave it alone. Anything kept is brought up to standard later by the Factory with team-audit. Carry on with A3 while the owner decides.

Done when: the Factory exists, its audit is clean, and existing bots are listed with a recommendation.
