# AOS setup steps

AOS Lead runs these from one pasted prompt, in order and on its own: it goes from step to step without asking the owner to confirm or say "done", and shows the dashboard after each step. It stops only for what only the owner can do (sign in, click Connect, scan a QR code) or for a yes on a send, publish, delete, booking or payment, and carries on by itself once it sees that the owner has done it. Questions with a sensible default use the default. Drafts and plans waiting for a yes go on the dashboard's approvals list while the work continues. The owner can say "pause" any time and "continue" later.

## Part A: your AI team and quick wins (about 2 hours, a few sittings)
No website, domain, GitHub or CRM. Just a small team that saves time from day one.

| Step | File | Bot | What the owner gets |
|---|---|---|---|
| A1 | part-a/A1-meet-your-chief-of-staff.md | AOS Lead | A chief of staff that knows their business and how they like to be spoken to; the dashboard |
| A2 | part-a/A2-factory.md | Factory | The builder that makes and checks every other bot |
| A3 | part-a/A3-email.md | Communications | Every inbox sorted; clean-up plan; drafts in their voice |
| A4 | part-a/A4-calendar.md | Calendar | The week laid out, clashes found, focus time |
| A5 | part-a/A5-files.md | Files | Drive mapped and tidied; nightly backup |
| A6 | part-a/A6-messages.md | Communications | WhatsApp drafts in their voice (optional) |
| A7 | part-a/A7-voice-notes.md | AOS Lead | Voice notes and recorded calls turned into tasks |
| A8 | part-a/A8-checkpoint.md | Factory, AOS Lead | Everything checked, routines on, celebration, choose what's next |

## Part B: connect AOS, then grow (only if the owner chooses)
| Step | File | Step | File |
|---|---|---|---|
| B1 | part-b/B1-email-domain.md | B14 | part-b/B14-grow-start.md |
| B2 | part-b/B2-website-handoff.md | B15 | part-b/B15-analytics.md |
| B3 | part-b/B3-accounts.md | B16 | part-b/B16-offer-and-lead-magnet.md |
| B4 | part-b/B4-add-aos-team.md | B17 | part-b/B17-site-live.md |
| B5 | part-b/B5-google.md | B18 | part-b/B18-lead-capture.md |
| B6 | part-b/B6-crm.md | B19 | part-b/B19-welcome-sequence.md |
| B7 | part-b/B7-campaigns-email.md | B20 | part-b/B20-webinar.md |
| B8 | part-b/B8-website-preview.md | B21 | part-b/B21-pipeline-stages.md |
| B9 | part-b/B9-brand.md | B22 | part-b/B22-content-engine.md |
| B10 | part-b/B10-backup-to-github.md | B23 | part-b/B23-course.md |
| B11 | part-b/B11-routines.md | B24 | part-b/B24-first-campaign.md |
| B12 | part-b/B12-first-real-work.md | B25 | part-b/B25-routines-2.md |
| B13 | part-b/B13-check-in.md | B26 | part-b/B26-ninety-day-plan.md |
B1 to B13 connect the website, CRM and email campaigns. B14 to B26 are the grow stage (analytics, lead magnet, site on own domain, welcome emails, webinar, newsletter and social, course, first campaign, 90-day plan). B1 and B2 start the same day because DNS and Business Freedom take days.

## How every step works
- Fetch it fresh from `https://raw.githubusercontent.com/austinmao/aos-starter-pack/main/runbooks/<file>` when you start it, never from memory.
- Mark it "doing" on the dashboard and work through it on your own. When the owner must act, follow skill plain-talk: one instruction, the step number first (such as "A3c"), why, what, exact clicks, an example. Then check for yourself that it worked and carry on; never ask them to say "done".
- After each connection, test it read only and mark pass or fail.
- A step is marked "waiting" only after its ask has actually been sent or shown, and the note says on whom and for what (for example "waiting on Business Freedom: brand files in the Drive folder"). The keep-going routine rechecks waiting steps.
- If a step must wait on someone, mark it "waiting on [who]" and go to the next step that does not depend on it. Never ask for something the owner has not been sent.
- If a step fails twice, mark it "blocked", give the owner one line with the step number to post in the AOS WhatsApp group, and move on.
- After every bot is built or changed, the Factory runs team-audit. The owner never chooses skills.
- End every step the plain-talk way: what they now have, one idea from skill did-you-know, then go straight on to the next step (unless the owner said "pause").
- Owner-only moments (sign in, click Connect, scan a QR code) are the only stops. Drafts, voice cards and tidy plans that need a yes go on the dashboard as "waiting on [owner name]" and the work continues; act on them when the owner answers.
- Never stall. Grok Bot ends a long run on its own ("The agent stopped before the request was done"), so work in small pieces: one lettered sub-step (A3c) per run of work, then save progress (task list and dashboard: step, sub-step, what is next) before starting the next one. Never think for minutes in one go; split big jobs (a whole inbox, a whole Drive) into batches of about 50 items and save after each batch.
- Never wait inside a run for another bot's reply. Hand the job over in one message with a file name for the result, mark the sub-step "waiting on [bot]", and go on with the next sub-step that does not need it. Pick the result up when it arrives.
- Never block on something the owner might send later (a voice note, a file, a recording). Say how to send it, mark the step "ready when you are", and move on.
- Setup keep-going routine: during setup, AOS Lead runs the routine "Setup keep-going" (skill aos-lead-routines). If a run stopped part-way, it picks up from the saved sub-step without the owner typing anything. It is switched off at the end of A8 and again at the end of Part B.
- Connecting a service: skill connect-it. Ask which one they use (choices, recommendation first), post its connection card, then check it yourself. Never ask the owner to open another app and read you a status.
- After every new bot passes team-audit, AOS Lead seeds it with skill new-bot-ideas: three ideas shown to the owner without pausing setup.
- Nothing is sent, published, deleted, booked or paid without the owner's yes.
