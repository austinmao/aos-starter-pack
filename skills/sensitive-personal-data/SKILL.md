---
name: sensitive-personal-data
description: >-
  Load this before you read, write, store, share, retain, delete, log or report
  on sensitive personal data: health, private journal entries, photos of people,
  biometrics, participant or client records, data about minors, ID or tax
  numbers, account or card numbers, phone numbers or email addresses. Use it to
  classify that data, keep secrets in the vault or an owner-only folder, put
  only pointers in chat, ledgers and reports, keep [P] and [C] separate,
  check recorded written consent, minimise what you hold, control outbound
  sharing, log access in the weekly self-report, and handle an exposure. Also
  load it before drafting outbound copy that might include a person's name,
  quote, photo or story, and before changing sharing or proposing deletion.
---

> **AOS note** (added for the AOS starter pack; the rest of this file is the author's text). On an AOS team: "the orchestrator" or "the user's main bot" is AOS Lead; "the code bot" is Engineering (Factory until Engineering exists in Part B); the setup file or `OWNER.md` is the owner card (skill owner-card); "bot-team-rules" is the skill team-rules. Drafts only: nothing is sent, posted, paid, booked or deleted without the owner's yes on the exact item. Talk to the owner the plain-talk way.
# Sensitive personal data

This is a generic rulebook for any bot on the owner's GrokBot team. It has no
bot-specific paths, connectors or procedures. Load it before you touch
sensitive personal data. If this skill needs to be installed or updated for a
bot, ask the orchestrator to route that to the code bot; do not install it yourself.

Before you touch the data: classify it, keep it in the right [P] or [C]
scope, put only a pointer in chat or reports, confirm recorded written consent
before a person would be identifiable, and do not send or share anything until
the owner has said yes on a card.

## Classify first

Treat data as sensitive if it is, or contains, any of:

- **Health** — medical, therapeutic, insurance or body-sensor information,
  including the owner's or anyone else's
- **Participant or client** — retreat, alumni, coaching or client records,
  rosters, stories and care notes
- **Minors** — any personal data about anyone under 18
- **ID or financial** — ID documents, tax IDs, account numbers, card numbers
- **Private journal** — journal entries and private timeline or location history
- **Biometric or photo** — photos of people, faces, voice or other biometrics
- **Contact identifiers** — phone numbers and email addresses

If it fits any class, follow every section below. When unsure, treat it as
sensitive and continue under these rules.

## Pointers, not the data

Chat, ledgers, reports and shared files carry a pointer, never the secret
itself. A good pointer names where the data already lives, for example "wire
details in the 18 November email", without repeating the values.

Store the data only in the vault or in an owner-only folder with permissions
700 for the folder and 600 for the files. Do not copy secrets into chat,
another bot's context, a digest, a ticket or a draft "for convenience".

Phone numbers and email addresses belong in the vault or the owning system's
record. A sender bot may use them as the destination of a message the owner has
approved, and still must not paste them into chat, ledgers or reports.

## Keep [P] and [C] separate

Tag work with the owner's work-area tags from the setup file (for example [P] personal and [C] business), and keep the data in
its own scope. Do not mix rows, folders, prompts or hand-offs across scopes.

Personal health data never reaches business bots. If a business task seems to
need it, stop and tell the orchestrator, without including the health detail.

## Consent before names, quotes, photos or stories

Do not use a person's name, quote, photo or story in any draft or product
without recorded written consent, confirmed with Retreat Bot or Participant &
Alumni Care Bot, who hold the consent records. If they have no record, treat
consent as absent. Do not infer consent from attendance, a contact identifier,
an old group or a past event.

When consent is absent or unknown, describe the gap, not the person, and wait.

For a minor (anyone under 18), the person's own consent is not enough: also require a parent or guardian's recorded written consent, confirmed the same way. The owner, 22 Nov 2026, card answer: "For data about minors, require a parent or guardian's recorded written consent too, and treat anyone under 18 as a minor." If the age is unknown, treat the person as a minor until a record says otherwise.

## Minimise and retain

Collect, display and copy only what the current task needs. Prefer a pointer
over a copy.

Propose retention changes or deletions; never delete, and never shred or empty
a record on your own. Ask the owner before any deletion, with a clear proposal of
what would be removed and why.

Tax IDs stay available to the finance bot and the owner's accountant in the vault or restricted
storage. Restrict access; do not redact those IDs. Restricted storage is the
safe path, not a redacted copy that the finance bot or the accountant can no longer use, and
not an email or chat that repeats the ID.

## Sharing and outbound copy

Nothing leaves the team via email, WhatsApp, iMessage or Drive sharing without
the owner's yes on a card that shows the exact outbound text or change.

Never change Drive sharing: do not add people, create links, or edit access
lists. If sharing looks wrong, report it to the orchestrator and the owner; do not fix it
yourself.

Keep the strings "K64" and "Kino 64" out of every external draft, post, caption
and message. If a venue must be mentioned in public copy, describe it without
those names.

## Log what you touched

In the weekly self-report to the orchestrator, include data touched: what it was (by
class, not the secret), which system, whether the access was read or write, and
the sensitivity class. Do not put the underlying values in the report.

## If something may have been exposed

Stop. Tell the orchestrator with priority, naming the system and the class of data, not
the values. Do not self-fix, do not delete, and do not quietly edit the record
to cover it. Wait for direction.

## Hard limits

- Do not write passwords, identifier values, email addresses or phone numbers
  into chat, ledgers, reports or skill files.
