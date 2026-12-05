# Step B15: Analytics and reporting

Goal: the owner can see visits, leads and sales every Monday, with the source of each number. (Journey week 10: Weekly Reporter; "where leads drop off".)

1. "Open the Analytics chat, Connect apps, Google Analytics, sign in with [Google account]." Then Search Console the same way. Read only.
2. No GA4 property for [DOMAIN]? Walk the owner through analytics.google.com, Admin, Create property ([BUSINESS], their time zone and currency), Web stream for [DOMAIN]. The owner copies the Measurement ID (starts G-) into chat; it is not secret.
3. Engineering adds the tag to the site on a branch (code-change) and shares the preview. The owner opens the preview; Analytics confirms the visit in Realtime. Merge only after the owner's yes.
4. Key events: Analytics lists the ones to mark (form submit, call booked, webinar signup, purchase). The owner marks each in GA4, Admin, Events, Mark as key event. Engineering adds any missing event on a branch.
5. Search Console: add the domain property if missing (DNS TXT record, using the DNS sheet in `dns/`), submit the sitemap.
6. Resend stats and Vercel Analytics: connect read only (Resend key stays with Campaigns; Analytics asks Campaigns for stats in one message).
7. Run analytics-digest once for the last 4 weeks. Show it. Save numbers/<date>.md.
8. AOS Lead's Monday report now reads the numbers file. Routines start paused; B25 starts them.

Done when: GA4 tag live with key events, Search Console verified, first numbers file shown.
