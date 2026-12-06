# Step B8: Website preview

Goal: the owner's own copy of the site builds on their own Vercel project.

1. Check through the GitHub connector for the website repository Business Freedom shared (from B2) and its website-ready.md. Not there yet: mark "waiting on Business Freedom" and move on. Never ask the owner for its name or link.
2. "Open the Engineering bot's chat, Connect apps, GitHub (allow only the website and team repositories), then Vercel." Engineering's own GitHub CLI sign-in from B4f is what lets it save changes.
3. Engineering reads website-ready.md and the repo and tells the owner in five lines what the site is and which pages it has.
4. Engineering creates a Vercel project: root directory site/, production branch main, no domain. Environment variables: list names only and ask the owner to add values in Vercel, Settings, Environment Variables.
5. Engineering shares the preview link; the owner opens it on the phone and says if it looks right.
6. Engineering confirms [DOMAIN] itself is unchanged.

Done when: preview link works and the owner has seen it.
