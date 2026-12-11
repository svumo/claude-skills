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

## Skills I use from other people

Some of the skills above call these, and I use them often. Install them from the source so you get the latest versions.

[Matt Pocock](https://github.com/mattpocock), from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT):

- [grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md): interview you until a plan is fully thought through.
- [codebase-design](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md): shared vocabulary for deep modules, seams and interfaces.
- [improve-codebase-architecture](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md): find deepening refactors and present them as a report. `improve-codebase-security` is modelled on it.
- [wayfinder](https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md): plan work too big for one session.
- [research](https://github.com/mattpocock/skills/blob/main/skills/engineering/research/SKILL.md): investigate a question against primary sources.
- [domain-modeling](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md): keep a project's glossary and ADRs current.

[Lauren Tan (poteto)](https://github.com/poteto), from [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT):

- [architect](https://github.com/cursor/plugins/blob/main/pstack/skills/architect/SKILL.md): sketch types, signatures and module structure before writing code.
- [how](https://github.com/cursor/plugins/blob/main/pstack/skills/how/SKILL.md): walk through how code works and where something should live.
- [in-your-own-words](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md): restate the goal before starting, so a wrong reading surfaces early.
