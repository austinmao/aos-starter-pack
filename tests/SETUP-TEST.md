# Setup test run (before each cohort)

Run this on a fresh Grok Bot account with a test Gmail, Google Calendar and Drive, and a test domain if Part B is in scope. It takes about 2 hours. A browser-driving session (such as the Grokbot session) can run it, then report every stop.

## Pass rules
- The bot never waits for "done", "next" or "ready". It stops only at sign-ins, codes, QR scans, payments, and a yes on a send, publish, delete, booking or payment.
- The bot never asks the owner to open another app and read a status or a setting.
- Every tool beyond email, calendar and Drive is explained in two plain lines before any sign-up.
- No step is marked "waiting" before its ask was shown. Waiting steps resume by themselves once their blocker clears.
- A run that Grok cuts off ("The agent stopped...") resumes within 15 minutes without anyone typing.
- Every new bot is built by the Factory, passes team-audit, and shows three ideas.
- The dashboard looks identical to dashboard/DASHBOARD.html; only the data changes.

## Script
1. Paste the prompt from the setup page for a test profile ("Someone else"). Time each step.
2. Part A, A1 to A8: let the bot run. Interrupt once mid-step (close the chat for 20 minutes) and check that keep-going resumes.
3. Bump VERSION in a test branch of the pack, say "continue", and check the bot updates itself and says so in one line.
4. Say "I'm stuck" once: support-status sends the summary (to a test address).
5. Part B, B1 to B4 at least: check the ESP choice, connection cards, the GitHub explanation and username email, and the B3 share using handoffs/BUSINESS-FREEDOM.md.

## Report
One table: step, minutes, every stop (with the bot's exact words), pass or fail against the rules above. File each failure as a CHANGELOG fix before the cohort starts.
