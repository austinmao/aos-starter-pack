# Shared CRM data contract

Every AOS tenant's CRM gets these, whatever the CRM, so one set of skills works everywhere. Pipeline shows the owner this list and waits for one OK before adding anything. Existing fields, tags and automations stay as they are.

| Field | Type | Values or use |
|---|---|---|
| Stage | Pipeline stage or status | New, Engaged, Booked, Client, Cold |
| Lead source | Select | Opt-in, Chat, Webinar, Referral, Outreach, Other |
| Lead score | Number | 0 to 100, set by lead-spotter |
| Email consent | Select | Opted in, Transactional only, Unsubscribed |
| Language | Select | One option per language in [LANGUAGES]; empty means the first one |
| Last touch | Date | Updated on every send or reply |
| Next action | Text | One line, set by Pipeline |
| Resend contact ID | Text | Links the record to Resend |

Also: one tag or list per offer in offer.md, and one per webinar.

## Rules
- Email consent comes only from a form with a consent box, an existing opt-in in the CRM, or the owner. Never set Opted in by guessing.
- Unsubscribes and bounces in Resend override the CRM. Pipeline writes them back on each check.
- Language comes from the form's language or the site page the contact signed up on. If unknown, leave empty.
