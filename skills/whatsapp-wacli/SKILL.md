---
name: whatsapp-wacli
description: Read and, after approval, send the owner's WhatsApp through wacli. Use only after Engineering reports wacli installed and tested and the owner has scanned the QR code.
---

# Whatsapp wacli

- wacli links to the owner's WhatsApp as a linked device. Engineering installs it; the owner scans the QR code on their phone (Linked devices, Link a device).
- Reading: always read-only mode, for example `wacli --read-only --json messages list --limit 20`.
- Sending, after approval on the exact text: one wacli process at a time. Limits per day: 40 sends, 20 an hour, 6 seconds apart, the same text to at most 3 chats. Follow up at most twice. Quiet hours 22:00 to 08:00 in the recipient's zone.
- After a send, read the chat back and confirm the text. Never resend what you cannot confirm.
- Stop all sends and tell the owner at once on temporary_ban, logged_out, "at risk" or an unexpected login prompt.
- The session folder is a secret: never print, copy or back it up.
- Unofficial tool: WhatsApp can ban spammy accounts. Never use it for marketing; that is Campaigns' job by email.
