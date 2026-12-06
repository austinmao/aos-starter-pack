# Step B4: Add your AOS team

Goal: the six AOS bots exist, carry their skills and paused routines, and pass the Factory's audit. (Analytics, Social and Courses join later, in B14.)

B4a. Explain in one line: "These six bots do your marketing work: brand, content, website, contacts, email campaigns, and the one that handles code."
B4b. The Factory builds them one at a time from the pack, in this order: Engineering, Brand, Content, Site, Pipeline, Campaigns. It shows one table first (bot, what it does, skills) and asks one OK for all six. If Business Freedom has sent template links, the owner may add a bot from its link instead; never wait for links.
B4c. After each build, the Factory runs team-audit on that bot and fixes gaps. The owner is never asked to choose skills.
B4d. Engineering takes over wacli maintenance from Communications if WhatsApp is connected.
B4e. Keep every bot unshared: shared bots cannot use the Vault.
B4f. Engineering signs in to GitHub for code changes. The GitHub connector is for reading; saving and publishing website changes needs Engineering's own sign-in on its computer (GitHub CLI). Engineering installs `gh` if it is missing, runs `gh auth login --web`, and gives the owner one instruction: "Open github.com/login/device, type this code: XXXX-XXXX, and click Authorize." No key is copied anywhere. Engineering checks with `gh auth status` and carries on. Same pattern later for Vercel (`vercel login`).
B4g. Update the dashboard.

Done when: six bots exist and the audit table is clean.
