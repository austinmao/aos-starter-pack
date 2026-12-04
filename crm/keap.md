# Keap

Keap has no official Grok Bot app.

1. Preferred: Composio's Keap toolkit, added as a custom connection in the Pipeline bot's chat. The owner signs in to Composio and Keap.
2. Fallback: a Keap API key (Keap, Settings, API, Keys), saved in the Grok Bot Vault when Pipeline asks. Pipeline calls the Keap REST API from its computer.

Shape: Stage values as a pipeline (Keap Pipeline) or as tags "AOS: New" and so on; contract fields as custom fields.

The website's forms already post to Keap: nothing changes there.

Read-only test: list tags and the 10 newest contacts.
