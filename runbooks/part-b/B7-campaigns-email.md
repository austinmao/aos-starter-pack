# Step B7: Campaigns email

Goal: Campaigns can send from mail.[DOMAIN] and three tests pass.

1. Check mail.[DOMAIN] in Resend shows Verified. If not, recheck the records against B1; if still pending, mark "waiting on DNS" and move on; recheck each sitting.
2. "In Resend, API keys, Create API key, name it AOS Campaigns bot, choose Full access. When the Campaigns bot asks, save it in the Grok Bot Vault. Never paste it into a chat."
3. Campaigns fetches `email/resend.md` and confirms the key by listing domains.
4. Campaigns syncs Opted in contacts from the CRM into Resend: one segment per audience and language. Counts first; wait for OK.
5. Tests, each shown to the owner:
   1. A single email to the owner from hello@mail.[DOMAIN] with reply-to set.
   2. A broadcast to a one-person segment (the owner).
   3. The owner unsubscribes from test 2; Pipeline shows the CRM says Unsubscribed. The owner resubscribes.

Done when: verified, key in Vault, three tests pass.
