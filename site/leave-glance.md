# Leaving Glance (Session 2)

The website copy still has two links to Glance: forms post to Glance's lead relay, and site emails go out from a Glance sending domain. Engineering fixes both on one branch.

1. Forms: replace the lead relay call in each form route with a direct write to the CRM.
   - Go High Level: create or update the contact with the same tags the form used before.
   - Attio: assert a Person and add them to the Leads list, using an Attio token limited to record writes, stored as a Vercel environment variable.
   - Keap: no change, forms already post to Keap.
   Set Lead source, Language and Email consent (Opted in only if the form's consent box was ticked).
2. Site email: switch the sender to `mail.[DOMAIN]` and the Resend key to the owner's own (a sending key, set by the owner in Vercel environment variables).
3. Search the code for `getglance.com` and list every remaining reference.
4. Open one pull request. In the preview, submit a test form and show the contact in the CRM and the email in the inbox.
5. After the owner's yes: merge, add [DOMAIN] and www.[DOMAIN] to the Vercel project, show the DNS changes, and check until the domain serves the new site over HTTPS.
