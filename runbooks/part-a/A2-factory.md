# Step A2: Your bot builder (the Factory)

Goal: the Factory exists, so it can build and check every other bot. About 10 minutes. The owner does one click; you and the Factory do the rest.

A2a. Explain in one line: "Next I'll create the Factory: the one bot that builds and fixes your other bots, so they all stay set up the same way."
A2b. Fetch `bots/factory/INSTRUCTIONS.md`, fill in the details, create a bot named Factory (or the owner's chosen personal name with "(Factory)") and give it the text as its lasting instructions. If Grok Bot asks the owner to confirm creating a bot, tell them exactly which button to press.
A2c. Ask the Factory to install its own skills from `bots/factory/SKILLS.md`, word for word, and run skill team-audit on itself. The owner is never asked to choose skills: the pack lists them.
A2d. Use role names by default and tell the owner in one line that they can give bots personal names (like 'Jack (Calendar)') any time. Do not wait for an answer.

Done when: the Factory exists and its audit is clean.
