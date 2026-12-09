---
name: dashboard
description: Keep the owner's pre-built AOS dashboard filled in and show it. Use at the start of setup, after every step or sub-step, after any win, and when the owner says status or dashboard.
---

# Dashboard

The page is pre-built in the AOS brand: `dashboard/DASHBOARD.html` in the AOS pack. You fill in data; you never design. Read `dashboard/DESIGN.md` once.

## Setup (step A1f)
1. Fetch `dashboard/DASHBOARD.html` word for word.
2. Replace the whole JSON in the STATE block with this owner's data (schema below). Start with: owner from the ABOUT ME block, part "A", every step from `handoffs/TASKS.md` as "todo" (A1 "doing"), the team from `bots/TEAM.md` Part A rows as "planned" (AOS Lead "ready"), empty connections, wins, activity, numbers null.
3. Show it as an interactive artifact (HTML). Save the filled file as `dashboard.html` in your memory files, and from A5 in the "[BUSINESS] AOS" Drive folder, so it survives a workspace wipe.

## Every update
- Change only the STATE JSON. Keep every other character of the file identical, then show the page again. Never start a new design, add sections, change colours or fonts, or summarise the page in a table instead.
- Update after each sub-step: `now`, the step and sub-step statuses, `updated`, one `activity` line.
- When a bot is built and passes team-audit: set it "ready" with `skills` [found, expected] and `routines` [total, switched on].
- When a connection is tested: add or update it with status "pass", "fail" or "todo".
- When a step delivers something the owner can see: add one `wins` line in plain words, and fill `numbers` (inbox parts in A3, calendar parts in A4, files parts in A5, tasks in A7).
- Have these ready (A1h): each account from `handoffs/HAVE-THESE-READY.md` is a `connections` row, "todo" until it passes.
- `copy`: the line to post if stuck, or any text the owner must paste somewhere. Never keys, passwords or private message text.
- If artifacts fail to show, give the same content as a Google Doc "My AOS dashboard" in the Drive folder and say so once.

## STATE schema
```
version: 1
owner: {name, business, website}
updated: "YYYY-MM-DDTHH:MM" (owner's time zone)
part: "A" or "B"
talkStyle: "hand-held" | "coached" | "self-serve"   (the comfort level from A1d; old values short/context/full map to self-serve/coached/hand-held)
usage?: {level: "low" | "normal" | "high", note}   from skill usage-guard
now: {step, title, needsYou, why, example}        one action only
steps: [{id, part, title, status, minutes, optional?, note?, win?, sub?: [{id, title, status}]}]
  status: done | doing | waiting | blocked | todo | later   (waiting and blocked: put who or why in note)
team: [{name, role, part, status: ready|planned|optional, skills?: [found, expected], routines?: [total, on]}]
connections: [{alias, service, bot, status: pass|fail|todo}]
numbers: {inbox?: {label, parts: [{k, v}]}, calendar?: {label, parts}, files?: {label, parts}, tasks?: {added, done}}
  parts: at most 4, biggest meaning first; counts only, never names
wins: [{step, text}]
activity: [{t: "HH:MM", text}]   keep the last 20
ideas: [{text, minutes, status: new|yes|later}]   from skill did-you-know; at most 3 shown, newest first; drop declined ones
copy: [{label, text}]
say: ["continue", "status", "pause", "more detail", "shorter", "I'm stuck"]
```
In Part B, add steps B1 to B13 (and B14 to B26 later) with part "B", and the Part B bots to `team` as they are built.
Never restyle the dashboard: its look is fixed by dashboard/DESIGN.md so every tenant sees the same thing. Pack maintainers change the design with the skill hallmark under that DESIGN.md; tenants' bots only change the STATE JSON.
