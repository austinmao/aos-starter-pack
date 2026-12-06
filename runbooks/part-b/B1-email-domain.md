# Step B1: Email sending (start in the first sitting)

Goal: the service that sends newsletters and sequences is chosen and connected, and the DNS records for mail.[DOMAIN] go in today so they verify before you need them. The owner's normal inbox does not change.

B1a. Run skill esp-choice: one question with the options and Resend recommended. Save the choice in the owner card.
B1b. Connect it (skill connect-it). For Resend: "Add this MCP server: https://mcp.resend.com/mcp", the owner clicks Authorize and signs in. No account yet: give the sign-up link, carry on with B2, and post the card again when they're back. Never ask the owner to open Resend and read a status to you.
B1c. Check for yourself: list the domains. If mail.[DOMAIN] is there, read its status and records. If not, add it yourself (region closest to their clients) and read the records Resend gives (two TXT, one MX).
B1d. DNS. Look up the nameservers for [DOMAIN] to find the DNS host yourself (don't ask). Fetch `dns/<host>.md` (cloudflare, hostinger, hostnet or other) and walk the owner through adding each record: type, name, value, priority for MX. On Cloudflare: DNS only (grey cloud). If the host adds the domain itself, enter only the part before it. Records that already exist and match: say so and skip them.
B1e. Look up `_dmarc.[DOMAIN]`. If there is none: add TXT `_dmarc` with `v=DMARC1; p=none;`.
B1f. Ask Resend to verify (through the connector). It can take up to 72 hours; B7 rechecks it. Carry on with B2 without waiting.
B1g. "Change nothing else at your DNS host. Your website moves later, in B17."

Another sending tool chosen: B1c to B1f follow that tool's own domain setup, checked through its connector.

Done when: the sending service is connected and every record is added. Mark B7 "waiting on DNS" until it verifies.
