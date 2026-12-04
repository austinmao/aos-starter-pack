# Go High Level

Connect in the Pipeline bot's chat: Connect apps, the official HighLevel app. The owner signs in and picks only their own sub-account. The app previews every write.

Shape: a pipeline named "AOS" with the Stage values as stages; contract fields as custom fields.

Keep working: existing tags, workflows, forms, calendars and funnels. Pipeline writes the same tags the website already uses, so automations that fire on them still fire. Never rename or delete a tag or workflow.

Email: the bots send bulk and sequence email through Resend, not GHL email. If the owner also sends from GHL, keep each on its own subdomain.

Fallback: a sub-account Private Integration Token, saved in the Grok Bot Vault when Pipeline asks. Rotate every 90 days.

Read-only test: list the sub-account's pipelines and the 10 newest contacts.
