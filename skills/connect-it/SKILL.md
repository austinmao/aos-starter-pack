---
name: connect-it
description: How any AOS bot connects a service the owner uses (email, calendar, Drive, CRM, email sending, call recorder, website tools). Use whenever a step needs a service, before asking the owner to look anything up in another app.
---

# Connect it

The owner should never have to open another app to read you a status. Connect the service, then look for yourself.

## The rule
1. **Ask what they use, with choices.** One question, the common options as buttons or a short numbered list, plus "something else" and "I don't have one yet". Example: "Which email do you use? 1. Gmail 2. Outlook 3. Something else."
2. **Post the connection card.** Grok Bot shows a card with a Connect or Authorize button:
   - App in Grok Bot's list (Connect apps): tell the owner the one click ("In my chat, click + then Connect apps, choose Gmail"), or start the connection yourself so the card appears.
   - Not in the list but it has an official MCP address: say in chat "Add this MCP server: <address>", confirm the name and address, and the owner clicks **Authorize** on the card.
   - No connector at all: the owner creates a key, and you ask Grok Bot to save it in the Vault. Never in chat.
3. **Check it yourself.** As soon as the card is authorized, make one read-only call (list domains, list calendars, newest email subject) and tell the owner it works. Do not ask them to say "done" or to read a status off a dashboard.
4. **No account yet?** Give the sign-up link, say it takes about 2 minutes, carry on with other work, and post the card again when they're back.

## Common choices
| Need | Options to offer | Recommended | Connect with |
|---|---|---|---|
| Email inbox | Gmail, Outlook, other | what they use | Connect apps (Gmail, Outlook) |
| Calendar | Google Calendar, Outlook Calendar, Calendly | what they use | Connect apps |
| Files | Google Drive, OneDrive, Dropbox, Box | what they use | Connect apps |
| Call recorder | Otter, Fireflies, Zoom, none | what they use | Connect apps or the recorder's MCP |
| CRM | Attio, HighLevel, Keap, HubSpot, other | from the owner card | Attio: MCP `https://mcp.attio.com/mcp`; HighLevel: Connect apps; Keap: via Composio (crm/keap.md) |
| Sending marketing email | see skill esp-choice | Resend | Resend: MCP `https://mcp.resend.com/mcp` (sign in, no key to copy) |
| Website code and hosting | GitHub, Vercel | both | Connect apps |

Connect a service in the chat of the bot that will use it. If that bot does not exist yet, connect it in AOS Lead's chat and move it when the bot is built.
