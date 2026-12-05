# AOS dashboard design

The dashboard is pre-built. Every tenant gets the same page, in the AOS brand, so Business Freedom can help anyone by looking at it. AOS Lead fills in data only.

## The one rule
Change only the JSON in the STATE block of `DASHBOARD.html`. Never change the CSS, the HTML, the script, the colours, the fonts, the layout or the wording of headings. If something cannot be shown with the fields below, put it in `activity` or `copy`, and tell the Factory so the pack can be updated.

## Brand tokens (from aos.businessfreedom.com)
| Token | Value | Use |
|---|---|---|
| bg | #0a0908 | page |
| bg-elev-1 / 2 / 3 | #121010 / #1a1715 / #221e1b | cards, inner tiles, tracks |
| ink / sub / muted | #f5f0e8 / #a29b92 / #8b8276 | text |
| gold | #f5b544 | the brand accent, "doing now", step numbers |
| live | #6fcf97 | done, working |
| warm | #e8794a | waiting |
| beta | #6bb8d9 | second chart series |
| Fonts | Fraunces 400 (titles), Geist (body), Geist Mono (step numbers) | |
| Radius | 18px cards, 10px tiles | |
Chart series order (fixed, never cycled): gold, beta, warm, live. Checked for colour-blind separation; every chart also has a legend and labels, so colour is never the only cue.

## What the page shows
1. Header: business, owner, website, last update; Part A / Part B switch.
2. "What I need from you": the current step number, one action, why, what to expect.
3. Progress ring and a status bar (done, doing, waiting, blocked, to do) with minutes of the owner's time.
4. Four numbers: steps done, bots ready, connections working, wins.
5. Steps: filterable by status; click a step to open its sub-steps (A3a, A3b...).
6. Charts from `numbers` (inbox breakdown, week, Drive), each with hover counts and a table view.
7. Connections, by alias, with status.
8. The team: each bot, its role, skills installed, daily helpers on.
9. Wins, recent activity, ideas for you (from did-you-know), text to copy, words the bot listens for.

Wording on the page is plain: "team members", "fully set up", "daily helpers", "checked without changing anything". No skills, routines, audits or aliases.

## Interaction
Hover any bar segment for its count. Click Part A / Part B, filter chips, a step row, "Show as table", Copy. Nothing on the page sends or changes anything.
