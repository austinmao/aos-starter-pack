# Step B17: Site live at your own domain

Goal: the website runs at [DOMAIN] from the owner's own GitHub and Vercel, with no Glance links left. (Journey week 5: site live at your own domain.) Default in the grow stage; the owner may opt out and keep it for later.

1. Engineering follows `site/leave-glance.md`: forms post to the owner's CRM, site email from mail.[DOMAIN] with the owner's own sending key. One branch, one preview.
2. Test on the preview: submit the form with the owner's own email; Pipeline confirms the contact in the CRM; the confirmation email arrives.
3. DNS: AOS Lead walks the owner through the DNS host sheet in `dns/` to point [DOMAIN] at Vercel (records shown by Vercel, Settings, Domains). Note the old values first so they can be put back.
4. Engineering confirms HTTPS works on [DOMAIN] and www; Site checks every page and form.
5. The owner tells Business Freedom in the WhatsApp group; Business Freedom writes glance-off.md once the old site and relay are off.

Done when: [DOMAIN] serves the new site, the form test passes, Glance off.
