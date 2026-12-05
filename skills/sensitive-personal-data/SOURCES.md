# Sources

Checked with find-skills on 2026-12-03 (skills.sh and a web search; the skills CLI is blocked in the build container, so install counts could not be read).

- Candidates: latestaiagents `sensitive-data-protection`, jorgealves `pii-sanitizer`, jeremylongshore `anth-data-handling`, openclaw `sanitize`.
- Decision: keep ours. Those detect or redact PII in text. This skill is a handling policy (classify, pointers only, scope tags, consent, outbound control, exposure response). A redaction skill could be added later as a helper.

skill-creator pass (2026-12-03): the description says when to trigger, the rules keep their reasons, owner-specific names and paths come from the setup file (`OWNER.md` (the owner card)), and test prompts are in `evals/`. No rule was dropped.
