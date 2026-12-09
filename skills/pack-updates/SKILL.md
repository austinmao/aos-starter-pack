---
name: pack-updates
description: Keeps the owner's team up to date with the AOS pack by itself. Use on every "continue", at the start of every setup sitting, every Monday, and whenever the owner asks "is there anything new".
---

# Pack updates

Owners never paste catch-up prompts. The team updates itself.

## When
- AOS Lead: on every "continue", at the start of each setup sitting, and on every keep-going run, before doing anything else. During setup, a quick version check costs one small fetch.
- Factory: every Monday before the report.

## How
1. Fetch `https://raw.githubusercontent.com/austinmao/aos-starter-pack/main/VERSION` (one line). Compare it with `pack version` in the owner card.
2. Same version: say nothing and carry on.
3. Newer version: fetch `CHANGELOG.md` and read every entry newer than the owner's version.
4. Changes to how setup runs (runbooks, AOS Lead's instructions, the routines skill, plain-talk, dashboard): AOS Lead applies them to itself straight away. It re-fetches its instructions and skills, keeps the owner's details, and updates the keep-going routine text.
5. Changes to other bots: AOS Lead asks the Factory to apply them. The Factory backs up first (snapshot-and-save), updates each affected bot from the pack, runs team-audit, and reports.
6. A step the owner has already finished that changed: don't redo it. Apply only what the new text adds that is still useful (for example a new skill), and note it.
7. An owner-changed skill: keep the owner's version, and show both only if the pack's change fixes a safety or stalling problem.
8. Tell the owner in one line: "Your team updated to AOS pack [version]: [one plain sentence on what's better]." Update `pack version` in the owner card and PACK_VERSION in the team repo (Part B).

Never update in the middle of a sub-step. Finish it, save progress, then update.
