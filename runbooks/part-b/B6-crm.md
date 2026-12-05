# Step B6: CRM

Goal: Pipeline is connected to the CRM and the shared fields exist.

1. Fetch `crm/[crm].md` and `crm/CONTRACT.md`.
2. Walk the connection steps in the Pipeline bot's chat, one at a time. The owner logs in. Any token goes into the Grok Bot Vault, never chat.
3. Pipeline runs the read-only test: number of contacts, newest 10 (names only), existing tags or lists, pipelines.
4. Pipeline shows the fields and stages it will add and anything similar that exists. One OK, then add them and read one contact back.
5. Pipeline shows how it would set Email consent from existing data (opt-in tags, form fields). The owner confirms which tag or field means opted in. Never guess.
6. Tell the owner the contact count so they can pick the right Resend plan.

Done when: connected, fields added, consent rule confirmed.
