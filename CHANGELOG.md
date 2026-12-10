# Changelog

One line per change: `bot or skill: what changed`. The Factory reads this each Monday.

## v0.6.1
- Drive share fix (Austin, 8 Dec): Business Freedom's Drive folder share for brand files (B3c) now goes to austin@getglance.com. team@mail.getglance.com is not a Google account, so Drive could not share with it. The handoff email in B2 is unchanged.

## v0.6.0
- updates arrive by themselves: new VERSION file. AOS Lead checks it on every "continue", at each sitting and on each keep-going run (skill pack-updates, rewritten); it updates itself between sub-steps and Factory updates the other bots (snapshot, update, team-audit). Finished steps are never redone; the owner gets one line.
- one step list: steps/STEPS.json is the single source; scripts/build_steps.py generates handoffs/TASKS.md, handoffs/HAVE-THESE-READY.md, the runbooks/README.md step table and dashboard/steps.js. Each step carries the matching step of the Grok Bot Team Program letter (eric_step).
- have these ready: handoffs/HAVE-THESE-READY.md lists the accounts for Part A and Part B; A1h shows Part A as "todo" connection rows on the dashboard.
- test run: tests/SETUP-TEST.md, a pre-cohort run with pass rules (no done-waits, no read-a-status asks, a cut-off run resumes in 15 minutes, a VERSION bump updates the team) and a report table.
- support status (opt-in): A1i asks once; skill support-status sends Business Freedom a short daily status (step, stuck items) only if the owner said yes. Never content, contacts or keys; the first one is shown before sending.
- usage guard: skill usage-guard keeps a daily tally of bot-to-bot messages and long runs; when high, the keep-going routine runs hourly and non-essential checks pause. Usage shows on the dashboard.
- from the Grok Bot Team Program letter: comfort levels (hand-held, coached, self-serve) with two ways through every technical step (plain-talk, A1d); A1g asks about existing bots and A2e has Factory review them (keep, merge, retire, leave outside); A1j map of jobs (one writer per system, protected time); A5c adds a Private folder and calls Drive the readable "digital brain"; A8b2 optional personalities and voices.

## v0.5
- no stuck waits (Austin's run stalled at B3c, 7 Dec): Business Freedom's addresses now live in handoffs/BUSINESS-FREEDOM.md (handoff and Drive share: team@mail.getglance.com), so bots never ask the owner for them; B3 prepares the share for a yes, offers "skip, I'll add brand files myself" and never blocks. The keep-going routine now rechecks "waiting" steps (blocker cleared, ask never shown, re-ask once a day) and moves on to independent steps; a step is marked waiting only after its ask was shown.
- plain tool explanations and GitHub (Austin, live run, 6 Dec): connect-it gains a "What it is" table; every tool beyond email, calendar and Drive is explained in two plain lines before any sign-up. B2 rewritten: explain GitHub, sign up, connect the GitHub connector, read the username, draft an email to team@mail.getglance.com with it (sent after a yes); no more creating repos or pasting links. B4f: Engineering signs in with the GitHub CLI (one-time device code) because the connector is for reading; pushing site changes needs that sign-in.
- proactive bots (Austin approved the list, 6 Dec): new skill new-bot-ideas. After each new bot passes its check-up, AOS Lead seeds it; the bot replies with three ideas matched to what it sees (alone, with a teammate, a daily or weekly helper), shown to the owner without pausing setup. Existing bots offer one joint idea when a teammate joins. Helpers start at A8 or B25; declined ideas never return.
- connections (Austin, after B1 asked him to read Resend's dashboard): new skill connect-it. Ask which service with choices and a recommendation, post the connection card, check it yourself; never ask the owner to read a status from another app. New skill esp-choice: Resend (recommended, with why) vs the CRM's own email vs a newsletter tool already paid for. B1 and B7 now connect Resend through its official MCP server (https://mcp.resend.com/mcp, sign-in card, no key) and read domain status themselves.
- no stalls (Austin, after his run stopped at A7): A7 never waits for a voice note (installs voice-to-tasks, tells the owner how to use it, moves on; runs whenever a note arrives); no searching Drive or other bots for recordings. New rules in runbooks/README.md: one sub-step per run, save progress after each, batches of about 50 items, never wait inside a run for another bot's reply, never block on something the owner might send later. New "Setup keep-going" routine (on from A1, off after A8; back on for Part B) resumes a stopped run from the saved sub-step.
- setup runs on its own (Austin, after his own run): no more "say done" between steps. AOS Lead stops only for owner-only actions (sign in, Connect, QR code) or a yes on send, publish, delete, booking or payment, checks for itself that the action worked and carries on. Defaults are used and named in one line (talk style, bot names, buffers); approvals wait on the dashboard while work continues. Changed: the prompt, plain-talk, runbooks/README.md, A1, A2, A3, A4, A6, A7, AOS Lead instructions.
- skills: 75 proven skills added from a working Grok Bot team, with credit in skills/SOURCES.md: Matt Pocock's grill-me, grilling, wait-what, teach, handoff and engineering skills (MIT); Corey Haines' marketing skills, latest versions (MIT); Anthropic's skill-creator (Apache-2.0); OpenClaw's wacli (MIT); ghostwriter (mblode, MIT) with voice-learning; a stronger humanizer (v4, MIT; the old AOS humanizer is kept in skills/_retired); sensitive-personal-data; find-skills (search only); routine-healthcheck and transcript-healthcheck.
- bots: each bot's SKILLS.md now loads the matching new skills (for example grill-me on AOS Lead and Factory, ghostwriter and voice-learning on Communications, copywriting and lead-magnets on Content, seo-audit and cro on Site).
- skills/CATALOG.md: which skills each bot loads, and the on-request shelf that Factory installs from when the owner asks for something new.
- team-audit: checks skills against skills/CATALOG.md.
- skills: hallmark (Nutlope, MIT) design skill. Engineering uses it for every design change (standing rule in its instructions, code-change and page-builder point to it); Brand writes design.md in the form Hallmark reads; the dashboard is never restyled by tenants' bots.
- promise check: Brand gains offers and pricing (offer.md and product.md promise); churn-prevention moved off Pipeline to the on-request shelf (it is written for software subscriptions).

## v0.4 (draft, not released)
- non-technical pass: plain-talk gets a message shape (result first, one ask, where to click in the sidebar, end-of-step offer) and a words-to-swap glossary; dashboard wording made plain; Part A steps invite several email, calendar and Drive accounts.
- proactive: new skill did-you-know (ideas matched to what the bot sees; one per step, at most one a day, three on Mondays, ledger so declined ideas never return); AOS Lead standing instruction; daily-check ends with one idea; team-rules "Openings"; dashboard "Ideas for you".
- dashboard: pre-built interactive dashboard in AOS design tokens (progress ring, status bar, KPI tiles, expandable steps with filters, inbox/calendar/Drive charts with hover and table view, team audit meters, wins, activity, copy). AOS Lead fills only the STATE JSON; design rules in dashboard/DESIGN.md.
- setup: two parts in one prompt. Part A (A1 to A8): AOS Lead, Factory, Communications, Calendar, Files, optional Concierge; quick wins (inboxes, calendar, Drive tidy, WhatsApp drafts, voice notes to tasks); ends with a checkpoint. Part B (B1 to B26, was R02 to R27): connect AOS, then grow. Old runbooks kept in runbooks/_retired.
- setup: the Factory builds every bot; template links optional, never waited on. The owner never chooses skills.
- skills: plain-talk (why, what, how, example; talk-style preference; step numbers), get-to-know-you (reads the owner's website), dashboard, team-audit, inbox-cleanup, drive-backup, voice-to-tasks, errands, concierge-routines, part-b-start (replaces session-2-start).
- dashboard/DASHBOARD.html: progress dashboard shown as a Grok artifact, Google Doc fallback.
- all bots: plain-talk; bots may have personal names with the role in brackets. Files runs a nightly Drive backup in Part A; GitHub backup moves to B10.
- team: Concierge added (optional, Part A).

## v0.3 (draft, not released)
- team: fourteen bots. Zero Human core added: Engineering (only code bot; Site now hands code to it), Files, and the Assistant split into Communications and Calendar (Assistant retired, kept in bots/_retired). Session 2 bots: Analytics, Social, Courses.
- setup: two sessions. Session 2 runbooks R15 to R27 (runbooks/SESSION-2.md): analytics, offer and lead magnet, site live, lead capture, welcome sequence, webinar, pipeline stages, newsletter and social, course, first campaign and funnel optimization, routines, 90-day plan.
- JOURNEY-MAP.md: every journey promise mapped to a session, runbook and bot.
- skills: code-change, files-keeper, lead-magnet, analytics-digest, funnel-review, experiment-log, social-scheduler, course-builder, course-launch, session-2-start, and routines skills for each new bot. assistant-routines retired.

## v0.2 (draft, not released)
- team: eight bots. New Assistant (inbox, chats, calendar, meetings, WhatsApp; Zero Human core). Email renamed Campaigns.
- setup: starts with email and calendar (R01); 15 runbooks R00 to R14; bots arrive as template links, Factory builds as fallback.
- all bots: instructions in the standard section order with a Template manifest; template-self-check; routines as <bot>-routines skills, shipped paused.
- skills: team-rules (was aos-rules), owner-card, tasks, daily-check, inbox-triage, voice-cards, calendar-week, meeting-setup, whatsapp-wacli, snapshot-and-save, routine-ledger; SOURCES.md for every skill.

## v0.1 (draft, not released)
- setup: one-prompt setup; 14 runbooks in runbooks/, task list and handoffs in handoffs/.
- all: keys live in the Grok Bot Vault; custom connections and bots creating bots confirmed by Austin.
- campaigns: Campaigns bot (was Email) holds a full-access Resend key (broadcasts need it); approvals unchanged.
- all: first draft for testing in a test Grok Bot account.
