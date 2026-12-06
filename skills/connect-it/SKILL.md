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

## What it is (say this before asking them to sign up or connect)
Email, calendar and Drive need no explanation. Anything else gets two plain lines first: what it is, why they need it, then cost and time to sign up. Never just a name or a link.

| Tool | What it is, in plain words | Why the owner needs it | Sign up |
|---|---|---|---|
| GitHub | Where your website's files live, like a Google Drive for your website, with every change saved. | Your website belongs to you, and your Engineering bot can fix and improve it safely. You never need to use it yourself. | github.com/signup, free, about 3 minutes |
| Vercel | The service that puts your website on the internet and keeps it fast. | Every change your bots make shows up as a preview link before it goes live. | vercel.com/signup, "Continue with GitHub", free plan |
| Resend | A sending service for newsletters and email sequences. | Bulk email from your own address lands in inboxes and doesn't put your normal inbox at risk. | resend.com/signup, free plan to start |
| Attio | Your contact list app (CRM): everyone you know, where they came from, what they bought. | Your bots follow up with the right people at the right time. | attio.com, free plan to start |
| HighLevel or Keap | Your existing contact list and marketing app. | Your bots read and update it instead of you. | already have it |
| Composio | A connector service that lets your bots talk to Keap. | Keap has no direct connector. | composio.dev, free plan |
| Your DNS host (Cloudflare, Hostinger, Hostnet...) | The settings for your web address, like the address book for your domain. | Email sending and your website need a few lines added there. | already have it (where you bought your domain) |
| Google Analytics and Search Console | Google's free tools that count visitors and show how people find you. | Your weekly report shows real numbers. | free, sign in with Google |
| Otter, Fireflies or Zoom recordings | Apps that record and transcribe calls. | Every call turns into tasks and follow-ups automatically. | optional |
| WhatsApp through wacli | A helper that lets your bot read WhatsApp and draft replies. | Replies drafted in your voice; you approve every send. | optional, scan one QR code |

GitHub has two parts: the connector (Connect apps) lets a bot read repositories; changing a website also needs Engineering's own sign-in with the GitHub CLI (step B4f), done with a one-time code on github.com/login/device.
