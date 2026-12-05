# Step B1: Email domain records (start in the first sitting)

Goal: DNS records for mail.[DOMAIN] are added today, so they verify before you need them. This is for bulk and sequence email from Campaigns; the owner's normal inbox does not change.

1. If the owner has no Resend account yet: "Open https://resend.com/signup and create an account with your business email." Wait.
2. "In Resend, open Domains, click Add domain, type mail.[DOMAIN], pick the region closest to your clients, click Add."
3. "Resend shows three records: two TXT and one MX. Keep that tab open."
4. If the DNS host in the owner card is unknown, look up the nameservers for [DOMAIN] and tell the owner who it is. Fetch `dns/<host>.md` (cloudflare, hostinger, hostnet or other) and give its steps one at a time.
5. Walk each record: type, name, value, priority for MX. On Cloudflare: DNS only (grey cloud). If the host adds the domain itself, enter only the part before it.
6. Look up `_dmarc.[DOMAIN]`. If there is none: add TXT `_dmarc` with `v=DMARC1; p=none;`.
7. "Back in Resend, click Verify DNS records." It can take up to 72 hours; B7 checks it.
8. "Change nothing else at your DNS host. Your website moves later, in B17."

Done when: the owner says every record is added. Mark B7 "waiting on DNS".
