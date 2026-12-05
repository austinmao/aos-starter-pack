# Session 2 runbooks

After Session 1 the owner says "start session 2". AOS Lead runs skill session-2-start, which adds these to the same task list. Same rules as Session 1 (runbooks/README.md): fetch fresh, one step per message, test each connection, nothing sent or live without the owner's yes.

| ID | Runbook | Run by | Owner needs | Done when |
|---|---|---|---|---|
| R15 | 15-session-2-start.md | AOS Lead, Factory | Template links for Analytics, Social, Courses | Fourteen bots pass self-check |
| R16 | 16-analytics.md | Analytics, Engineering | Google login | GA4 tag and key events live, first numbers file |
| R17 | 17-offer-and-lead-magnet.md | Brand, Content, Pipeline, Communications | 30 minutes of answers | Offer, 5 outreach messages, lead magnet approved |
| R18 | 18-site-live.md | Engineering, Site, Pipeline | DNS login | [DOMAIN] on the new site, Glance off |
| R19 | 19-lead-capture.md | Site, Engineering, Pipeline | A second email address | Test lead passes end to end, team map |
| R20 | 20-welcome-sequence.md | Content, Campaigns | Approvals | Welcome sequence tested |
| R21 | 21-webinar.md | Content, Calendar, Site, Campaigns | A date | Signup page and reminders tested |
| R22 | 22-pipeline-stages.md | Pipeline, Analytics | Approvals | Stages live, first drop-off view |
| R23 | 23-content-engine.md | Content, Social, Campaigns | Social logins | First newsletter and a week of social approved |
| R24 | 24-course.md | Courses | Platform choice | Outline, module 1, launch plan (or "later") |
| R25 | 25-first-campaign.md | AOS Lead, all | Approvals | Campaign launched, one experiment running |
| R26 | 26-routines-2.md | Factory | Choose times | New routines live |
| R27 | 27-ninety-day-plan.md | AOS Lead | 20 minutes | 90-day plan and comparison, summary posted |

Order: R15 and R16 first. R18 can wait on DNS; work on R17 meanwhile. R19 needs R17 and R18 (or the preview). R20 needs R19. R25 comes after R20 and R23.
