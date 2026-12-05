# AOS starter pack

The Agentic Operating System (AOS) team for Grok Bot: a team of bots for one business: quick wins first (Part A), then the 19 AOS teammates and the rest of the AOS journey (Part B).

This repo is read by the prompts in the AOS Setup Guide. You do not need to clone it. Your bots fetch files from it by link, fill in your details, and keep their own copies.

## The team

Part A builds a small team that saves time from day one: AOS Lead (your chief of staff), Factory, Communications, Calendar, Files, and an optional Concierge. Part B, only if the owner chooses it, adds Engineering, Brand, Content, Site, Pipeline and Campaigns, then Analytics, Social and Courses for the grow stage. See `bots/TEAM.md`.

The Factory builds every bot from this pack and audits it. Template links from Business Freedom are an optional speed-up; setup never waits for them.

## Layout

- `bots/<bot>/INSTRUCTIONS.md`: the bot's lasting job and rules (under 12,000 characters)
- `bots/<bot>/SKILLS.md`: which skills from `skills/` the bot loads
- `bots/TEAM.md`: build order and ownership
- `runbooks/`: Part A steps A1 to A8 and Part B steps B1 to B26 (index in `runbooks/README.md`), run in order by AOS Lead from the one setup prompt
- `dashboard/DASHBOARD.html`: the progress dashboard AOS Lead fills in and shows after every step
- `JOURNEY-MAP.md`: every AOS journey promise and the step and bot that delivers it
- `handoffs/`: the setup task list template and the handoff files between Business Freedom, the owner and the bots
- `skills/<skill>/SKILL.md` and `SOURCES.md`: one procedure each, generic, with where it came from
- `skills/CATALOG.md`: which bot loads which skill, and the on-request shelf. `skills/SOURCES.md`: authors and licences of skills written by others
- `crm/`: the shared data contract and one connection sheet per CRM
- `email/resend.md`: sending domain, keys and consent
- `dns/`: where to add records, per DNS host
- `site/leave-glance.md`: moving forms and site email off Glance

## Placeholders

Bot instructions use these, filled in from the setup prompt: `[YOUR NAME]`, `[BUSINESS]`, `[DOMAIN]`, `[CRM]`, `[LANGUAGES]`, `[SLUG]`. Skills never carry them: they read the owner card (`OWNER.md`, template in `handoffs/OWNER.example.md`).

## Rules that never change

1. Nothing reaches a client, contact or the live website without the owner's yes.
2. Only contacts marked Opted in get marketing email.
3. No bot asks for, types or stores a password. Keys live only in the Grok Bot Vault, never in memory, chat or GitHub.
4. One writer per resource: Communications sends one to one, Calendar writes the calendar, Campaigns sends bulk email, Engineering writes code and GitHub, Factory changes bots, Pipeline writes the CRM.
5. Every routine ships paused. Every change is snapshotted first and backed up in the same step. Nothing is deleted: retired bots get a redirect and are hidden.

## Versions

Releases are tagged `vX.Y`. `CHANGELOG.md` lists each change in one line with the bot it affects. Tenant teams check weekly and apply only what the owner picks.

Licence: MIT.
