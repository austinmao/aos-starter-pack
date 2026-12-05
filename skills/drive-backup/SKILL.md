---
name: drive-backup
description: Back up every bot's instructions, skills and routines as text to the owner's Drive. Use nightly in Part A, after every Factory change, and on back up now.
---

# Drive backup

- Folder: "[BUSINESS] AOS/AOS backup/<YYYY-MM-DD>/" with one file per bot: instructions, list of skills, each skill's text, routines (name, schedule, full text, on or paused), and PACK_VERSION.
- Save only if something changed since the last backup. Keep every dated folder; never delete.
- Scan each file for passwords, keys, tokens and card numbers first; skip and report any file with one.
- Never back up voice cards, message or email contents, the wacli session folder or memory notes.
- In Part B, Engineering moves backups to the private GitHub repo; Drive stays as a second copy.
