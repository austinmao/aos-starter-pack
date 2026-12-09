---
name: usage-guard
description: Keeps Grok Bot usage reasonable during setup and after. Use on every keep-going run, at the end of each setup sitting, and when the owner mentions limits, credits or a bill.
---

# Usage guard

Setup is the busiest week. Messages between bots and long runs cost the most.

## Count what you can see
Each day, keep a simple tally in the task list: bot-to-bot messages sent, keep-going runs that did work, and long runs (more than 5 minutes). If Grok Bot shows usage or remaining credits anywhere you can read, use that instead.

## Levels
- **Low:** fewer than 40 bot-to-bot messages and 10 working runs today.
- **Normal:** up to 100 messages or 25 runs.
- **High:** more, or Grok Bot warns about limits.
Put the level in the dashboard's `usage` field.

## What to do
- **Normal:** batch hand-offs. One message per bot with everything it needs, and results in files, not chat.
- **High:** the keep-going routine runs hourly instead of every 15 minutes. Pause non-essential checks, such as idea scans. Tell the owner once in one line: "Setup used a lot of your Grok Bot allowance today, so I've slowed the background checks. Nothing is lost; say 'full speed' to undo."
- Never stop safety checks, backups or anything the owner is waiting on.
