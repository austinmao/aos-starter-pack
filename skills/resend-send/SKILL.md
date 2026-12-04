---
name: resend-send
description: How the Campaigns bot sends through Resend.
---

# Resend send

See email/resend.md in the pack. Single emails: POST /emails with from "[BUSINESS] <hello@mail.[DOMAIN]>", reply_to from setup notes, headers List-Unsubscribe. Broadcasts: to a segment, with the built-in unsubscribe link. Record every message or broadcast ID on the contact (Resend contact ID field) and in the send log. Check the send log before any routine send so nothing goes twice.
