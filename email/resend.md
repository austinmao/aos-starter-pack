# Resend

## Account
The owner's own Resend account, on a plan that covers their contact count (broadcasts are blocked above the plan's contact limit).

## Sending domain
- Add `mail.[DOMAIN]` in Resend, Domains. Sending from a subdomain keeps the main domain's reputation separate.
- Add the records Resend shows (two TXT for SPF and DKIM, one MX) at the DNS host. See dns/.
- Add a DMARC record on the main domain if none exists: TXT `_dmarc` = `v=DMARC1; p=none;`
- Verification can take up to 72 hours.

## Connecting
- Bots connect through Resend's official MCP server, `https://mcp.resend.com/mcp`: say "Add this MCP server: https://mcp.resend.com/mcp" in the bot's chat and the owner clicks Authorize and signs in. No key to copy.

## Keys (only where the connector can't be used)
- The website (B17) needs its own sending key in Vercel. If the connector ever fails, the Campaigns bot can use one key with Full access, because contacts, segments and broadcasts need it. The owner creates it, names it "AOS Campaigns bot", and saves it in the Grok Bot Vault when Email asks.
- Full access does not loosen any approval: the Campaigns bot still sends nothing without the owner's yes, and never deletes domains, keys, contacts or audiences.
- After the site is live (B17) the owner deletes any key Business Freedom saw and creates a new one for the Campaigns bot. Rotate it every 90 days.

## Sending
- From: `[BUSINESS] <hello@mail.[DOMAIN]>`. Reply-to: the inbox in the setup notes.
- Every marketing email: unsubscribe link, List-Unsubscribe header, postal address.
- Limits: 10 requests per second; 100 emails per batch call.

## Tests in step B7
1. A single email to the owner.
2. A broadcast to a one-person segment.
3. An unsubscribe that shows up in the CRM as Email consent = Unsubscribed.
