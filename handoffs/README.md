# Handoffs

Handoffs are short files that pass work between Business Freedom, the owner and the bots. They make setup resumable: whoever picks up a task reads the handoff instead of asking again.

| File | Written by | Read by | Says |
|---|---|---|---|
| OWNER.example.md | pack | AOS Lead | Template for the owner card (OWNER.md) |
| TASKS.md (template below) | AOS Lead | AOS Lead, owner | Every setup task and its state |
| Template links message | Business Freedom, in the AOS WhatsApp group (never in this public repo) | AOS Lead | The private links for the thirteen "AOS <Name>" template bots (ten for Session 1 plus Communications and Calendar, three for Session 2) |
| website-ready.md | Business Freedom, in the owner's site repo | Engineering | Repo copied, what was removed, build notes |
| brand-files-ready.md | Business Freedom, in the owner's Drive folder | Brand | Which brand files are there, with dates |
| glance-off.md | Business Freedom, in the owner's Drive folder | AOS Lead | Date the old Glance team was switched off |

Where the task list lives: AOS Lead's memory from the start; also the file `AOS setup tasks` in the owner's Drive folder once Drive is connected (R05), and `SETUP-TASKS.md` in the team repo once it exists (R10). The Drive file is the one the owner can open.

## TASKS.md template

```
# AOS setup tasks for [BUSINESS]
Pack version: [from CHANGELOG.md]
Started: [date]   Session 1: [date]

| ID | Task | State | Note |
|---|---|---|---|
| R00 | Start | todo | |
| R01 | Email and calendar | todo | |
| R02 | Email domain records | todo | start today |
| R03 | Website handoff | todo | start today |
| R04 | Accounts | todo | |
| R05 | Add the team | todo | needs template links from Business Freedom |
| R06 | Google | todo | |
| R07 | CRM | todo | |
| R08 | Campaigns email | todo | needs R02 verified |
| R09 | Website preview | todo | needs website-ready.md |
| R10 | Brand | todo | needs brand-files-ready.md |
| R11 | Backup | todo | needs R09 |
| R12 | Routines | todo | |
| R13 | Homework | todo | needs R06 to R10 |
| R14 | Final check | todo | |

## Session 2 (added by session-2-start)
| R15 | Session 2 start | todo | needs Session 2 template links |
| R16 | Analytics | todo | |
| R17 | Offer and lead magnet | todo | |
| R18 | Site live at own domain | todo | default on; owner may opt out |
| R19 | Lead capture end to end | todo | needs R17, R18 or preview |
| R20 | Welcome sequence | todo | needs R19 |
| R21 | Webinar | todo | |
| R22 | Pipeline stages | todo | |
| R23 | Newsletter and social | todo | |
| R24 | Course | todo | optional, can be "later" |
| R25 | First campaign and funnel | todo | needs R20, R23 |
| R26 | Session 2 routines | todo | |
| R27 | 90-day plan | todo | |
```
States: todo, doing, waiting (on someone else, say who), blocked (say why), done.
