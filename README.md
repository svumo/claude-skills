# claude-skills

Personal [Claude Code](https://docs.claude.com/en/docs/claude-code) skills.

## Install

Copy a skill folder into `~/.claude/skills/` (or clone this repo there), then type `/<skill-name>` in Claude Code.

## Skills

| Skill | What it does |
| --- | --- |
| [improve-codebase-security](improve-codebase-security/SKILL.md) | Scan a codebase for places where a security rule is scattered, show hardening candidates in an HTML report, grill the one you pick, prove the hole with a failing test, fix it and open a PR. |
| [stale-docs](stale-docs/SKILL.md) | Find stale docs, memory files and code comments, review them with you a round at a time, delete what you confirm. |
| [ship](ship/SKILL.md) | Take finished work to production: verify, commit, PR, CI, merge, release, confirm the deploy is live. |
| [ui-check](ui-check/SKILL.md) | Verify a UI/CSS change in a real browser at the project's target widths and fix what fails. |
| [grill-handoff](grill-handoff/SKILL.md) | Interview you about the session to keep what matters, then write a handoff document. |
| [tldr](tldr/SKILL.md) | A 2-4 line status of the current task. |

Some skills call others (`grilling`, `codebase-design`, `domain-modeling`, `handoff`) from [mattpocock/skills](https://github.com/mattpocock/skills).
