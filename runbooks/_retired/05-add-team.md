# R05 Add the team

Goal: all eleven Session 1 bots exist, carry their skills and paused routines, and pass self-check. (Analytics, Social and Courses come in Session 2, runbook R15.)

1. The Factory comes first.
   - With a template link: "Open the AOS Factory link, click Add, name it Factory."
   - Without: fetch `bots/factory/INSTRUCTIONS.md`, fill in the details, show the owner its first line, ask "OK to create the Factory?", then create a bot named Factory and send it the text as its lasting instructions.
2. Ask the Factory to run template-self-check and install any of its skills that are missing, word for word from the pack.
3. The rest, in this order: Engineering, Files, Brand, Content, Site, Pipeline, Campaigns (Communications and Calendar exist from R01).
   - With links: give the owner each link in turn: "Open the AOS <Name> link, click Add, keep the name <Name>." One at a time; wait for "done".
   - For any link that fails: the Factory builds that bot from `bots/<folder>/` (one table first, one OK for all of them, then one at a time).
4. Message the Factory once: "Every Session 1 bot now exists. For each, in batches of at most 5: fill in the owner details where a [PLACEHOLDER] is left, run template-self-check, install any missing skill word for word from the pack, recreate any missing routine PAUSED from its routines skill. Re-read each saved instruction and record its character count. Report one table."
5. Ask each bot, one message each: "In two lines, what do you own and what will you never do?" Compare with TEAM.md. Anything wrong goes back to the Factory.
6. "Install the Grok Bot phone app (App Store or Google Play) and sign in with the same account, so you can approve from your phone."
7. WhatsApp (optional): "Do you want Communications to read your WhatsApp?" If yes: Engineering installs wacli on the team computer and tests it; the owner opens the computer view from the Communications chat, and on the phone opens WhatsApp, Linked devices, Link a device, and scans the QR code. Use Wi-Fi: the first sync downloads chat history. Then Communications learns the chat voice cards (voice-cards) and shows them.
8. Keep every bot unshared: shared bots cannot use the Vault.

Done when: eleven bots exist, the Factory's table shows no gaps (or each gap is flagged), and each bot answered correctly.
