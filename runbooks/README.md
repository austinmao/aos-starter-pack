# AOS setup runbooks

These are Session 1 (setup, before the first live session). Session 2 runbooks R15 to R27 are listed in SESSION-2.md and start when the owner says "start session 2". JOURNEY-MAP.md shows which journey promise each delivers.

AOS Lead runs these in order from one pasted prompt. Each is a long, step-by-step session: it walks the owner through every click, waits for them, tests each connection, and records progress in the setup task list. The owner can stop at any step and say "continue" later.

Setup starts with the owner's own email and calendar, so the first sitting ends with something useful: an inbox triage and a view of the week.

| ID | Runbook | Run by | Owner needs | Done when |
|---|---|---|---|---|
| R00 | 00-start.md | AOS Lead | The template links message | AOS Lead built, owner card and task list made |
| R01 | 01-email-calendar.md | AOS Lead, Communications, Calendar | Email and calendar login | Inbox triage and week view delivered, voice cards approved |
| R02 | 02-email-domain.md | AOS Lead | DNS login | Records added at the DNS host |
| R03 | 03-website-handoff.md | AOS Lead | GitHub | Empty repo made, Business Freedom invited |
| R04 | 04-accounts.md | AOS Lead | Vercel, Resend, Google | Accounts exist in the owner's name |
| R05 | 05-add-team.md | AOS Lead, Factory | Template links | Eleven Session 1 bots exist and pass self-check |
| R06 | 06-google.md | Brand, Files, Content, Site | Google login | Drive, Docs, Analytics, Search Console pass |
| R07 | 07-crm.md | Pipeline | CRM login | Connected, contract fields added, consent rule confirmed |
| R08 | 08-campaigns-email.md | Campaigns | Resend login | Domain verified, key in Vault, 3 tests pass |
| R09 | 09-website.md | Engineering | GitHub, Vercel | Preview link works |
| R10 | 10-brand.md | Brand | 20 minutes of answers | Business explained back and corrected |
| R11 | 11-backup.md | Engineering, Factory | Nothing | Team repo saved, pack version recorded |
| R12 | 12-routines.md | Factory | Choose times | Routines reviewed and started |
| R13 | 13-homework.md | AOS Lead | Nothing | Session 1 list ready |
| R14 | 14-final-check.md | AOS Lead | 5 minutes | Summary posted in the AOS WhatsApp group |

R02 and R03 start in the first sitting because DNS can take up to 72 hours and Business Freedom copies the website for the owner.

## How every runbook works
- Fetch it fresh from `https://raw.githubusercontent.com/austinmao/aos-starter-pack/main/runbooks/<file>` when you start it, never from memory.
- Mark the task "doing", follow the steps in order, one instruction per message, exact clicks, wait for "done".
- After each connection, test it read only and record pass or fail. Add the account's alias to the owner card.
- If a runbook must wait (DNS, Business Freedom, a missing file), mark it "waiting on [who]" and go to the next one that does not depend on it. Recheck waiting tasks at the start of each sitting.
- If a step fails twice, mark it "blocked" with one line on why, give the owner that line to post in the AOS WhatsApp group, and move on.
- At the end of each runbook, show the task list and start the next one unless the owner said pause.
- Every bot loads team-rules. Nothing is sent, published, deleted or paid without the owner's yes.
