# Step B7: Campaigns email

Goal: Campaigns can send from mail.[DOMAIN] and three tests pass.

1. Connect the sending service in the Campaigns chat (skill connect-it; for Resend the MCP card from B1, Authorize). Campaigns checks it itself by listing domains.
2. Campaigns reads mail.[DOMAIN]'s status itself. Not verified: recheck the records against B1; still pending, mark "waiting on DNS", move on, and recheck each sitting. Never ask the owner to look it up.
3. Campaigns fetches `email/resend.md` (or the chosen tool's notes). A Resend API key is needed only later, for the website's own emails in B17.
4. Campaigns syncs Opted in contacts from the CRM into Resend: one segment per audience and language. Counts first; wait for OK.
5. Tests, each shown to the owner:
   1. A single email to the owner from hello@mail.[DOMAIN] with reply-to set.
   2. A broadcast to a one-person segment (the owner).
   3. The owner unsubscribes from test 2; Pipeline shows the CRM says Unsubscribed. The owner resubscribes.

Done when: connected, verified, three tests pass.
