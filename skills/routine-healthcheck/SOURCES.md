# Sources

Checked with find-skills on 2026-12-03 (skills.sh and a web search; the skills CLI is blocked in the build container, so install counts could not be read).

- Candidates: spillwavesolutions/agent-cron `monitoring-jobs`, oimiragieo `scheduled-tasks` and `heartbeat`, openclaw-healthcheck-cron.
- Decision: keep ours. Those check that jobs run. This skill audits routines for waste (frequency, token cost, noise, duplicates, cadence rule) and proposes fixes without editing anything.

skill-creator pass (2026-12-03): the description says when to trigger, the rules keep their reasons, owner-specific names and paths come from the setup file (`OWNER.md` (the owner card)), and test prompts are in `evals/`. No rule was dropped.
