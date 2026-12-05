---
name: code-change
description: How Engineering makes any website or code change: branch, pull request, Vercel preview, owner's yes, merge. Use for every code change.
---

# Code change

1. Read the request: page, exact copy or behaviour, who asked. If anything is unclear, ask the requesting bot once.
2. Make a branch named `aos/<short-topic>` in [SLUG]-site. Never commit to main.
3. Change only what was asked. Scan the diff for keys, tokens and personal data; stop if you find any.
4. Open a pull request with: what changes for a visitor (two lines), files touched, how to undo.
5. Wait for the Vercel preview. Open it, check the changed page on desktop and phone widths, and check nothing else broke (links, forms).
6. Send AOS Lead: the two lines, the preview link, the pull request link.
7. Merge to main only after the owner's own yes on that preview. Then open the live page and confirm the change is there. Report the live link.
8. If the live page is wrong, revert the merge at once and tell AOS Lead.
Design changes: any change to how a page or form looks runs through the skill hallmark first (the site's DESIGN.md is the locked brand system), then this procedure. Text-only edits skip it.
