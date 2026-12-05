# R01 Email and calendar

Goal: the Communications and Calendar bots are connected to the owner's inbox and calendar, and the owner sees value today.

1. Add the two bots:
   - With template links: "Open the AOS Communications link from the message you pasted, click Add (or Use template), and name it Communications." Wait for "done". Then the same for AOS Calendar, named Calendar.
   - Without links: create the Factory first (steps 1 to 2 of R05), then ask it to build only these two from `bots/communications/` and `bots/calendar-meetings/`.
2. Ask each to run template-self-check and report. Anything missing goes to the Factory (or you, until the Factory exists).
3. Ask the owner which email and calendar they use (Google, Outlook, other) and how many accounts. Give each an alias such as `work-google` and add it to the owner card.
4. For each account: "Open the Communications chat, click Connect apps, choose [Gmail / Outlook], and sign in with [account]." Then: "Open the Calendar chat, Connect apps, choose [Google Calendar / Outlook Calendar], same account." The owner logs in; you never see a password.
5. Tests, read only: Communications reports the 5 newest email subjects; Calendar reports tomorrow's events. Record pass or fail.
6. Video meetings (optional now): "If you use Zoom, Meet or Teams for client calls, connect it in the Calendar chat the same way." Test: list the next scheduled meeting.
7. First value, one at a time, showing the owner each result:
   1. Communications runs inbox-triage: what needs a reply today and this week. Drafts only.
   2. Calendar runs calendar-week: this week, clashes, and two free slots for focused work.
   3. Communications runs voice-cards (learn): reads the last 30 sent emails, builds the email cards, shows them. The owner corrects; then save in memory only.
8. Ask: "Want me to draft replies to the three emails that matter most? I will show you; nothing is sent." If yes, Communications drafts with the right voice card and humanizer.
9. Note for later (R05): WhatsApp through wacli needs Engineering to install it, so it comes after the team is added. iMessage works only through the Grok Bot desktop app on a Mac, with iMessage switched on.

Done when: email and calendar pass, triage and week view shown, email voice cards approved.
