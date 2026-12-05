# Step B10: Backup to GitHub

Goal: the whole team is saved to a private repo, and every later change is saved as it happens. The nightly Drive backup from A5 stays as a second copy.

1. Engineering creates private repo [SLUG]-team (or asks the owner: New repository, Private, no README).
2. The Factory gathers every bot's instructions, skills and routines (with live state, all marked paused in the repo); Engineering saves them under bots/<bot>/, plus PACK_VERSION, OWNER.md, SETUP-TASKS.md and routines/LEDGER.md.
3. Show the owner the file list. Confirm nothing is a key, password, token, voice card or chat.
4. From now on the Factory follows snapshot-and-save: snapshot before a change, backup in the same step.

Done when: the repo exists with every bot saved.
