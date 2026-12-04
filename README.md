# AOS starter pack

The Agentic Operating System (AOS) team for Grok Bot: fourteen bots that run the 19 AOS teammates and the rest of the AOS journey for one business, across two sessions.

This repo is read by the prompts in the AOS Setup Guide. You do not need to clone it. Your bots fetch files from it by link, fill in your details, and keep their own copies.

## The team

Fourteen bots, one per role: eleven set up before Session 1, three added for Session 2. See `bots/TEAM.md`.

| Bot | Session | Owns |
|---|---|---|
| AOS Lead | 1 | Talks to you. Routing, approvals, task list, owner card, weekly report, campaigns, 90-day plan |
| Communications | 1 | Your inbox and chats. The only one-to-one sender |
| Calendar | 1 | Your calendars and video meetings. The only calendar writer |
| Factory | 1 | The only bot that creates or changes bots, skills and routines |
| Engineering | 1 | Code, GitHub, Vercel, tool installs, team backup. The only bot that writes code |
| Files | 1 | Your Drive folder, file search, photos |
| Brand | 1 | Brand files and the on-brand check every published draft passes |
| Content | 1 | Drafts: blog, newsletter, webinar, lead magnet |
| Site | 1 | What your website says and how it performs |
| Pipeline | 1 | Your CRM: scores, stages, notes, win-backs, greeter (off) |
| Campaigns | 1 | The only bulk and sequence email sender, through your Resend account |
| Analytics | 2 | Numbers, funnel review, experiments. Read only |
| Social | 2 | Social posts from approved content |
| Courses | 2 | Your course: outline, lessons, platform, launch |

Bots arrive as private template links from Business Freedom. The Factory builds any bot from this pack if a link fails.

## Layout

- `bots/<bot>/INSTRUCTIONS.md`: the bot's lasting job and rules (under 12,000 characters)
- `bots/<bot>/SKILLS.md`: which skills from `skills/` the bot loads
- `bots/TEAM.md`: build order and ownership
- `runbooks/`: R00 to R14 (Session 1 setup) and R15 to R27 (Session 2, see `runbooks/SESSION-2.md`), run in order by AOS Lead from the one setup prompt
- `JOURNEY-MAP.md`: every AOS journey promise and the session, runbook and bot that delivers it
- `handoffs/`: the setup task list template and the handoff files between Business Freedom, the owner and the bots
- `skills/<skill>/SKILL.md` and `SOURCES.md`: one procedure each, generic, with where it came from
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
