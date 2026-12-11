---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "What will the next session be used for?"
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS - not the current workspace.

Name the file after **what was done** — a keyword summary of the implementation/outcome, never a generic "handoff" or "session". If the project keeps a numbered session log (e.g. a `docs/sessions/` directory with files like `0007-…`), follow its convention instead: save there as `NNNN-YYYY-MM-DD-kebab-summary.md` (next zero-padded sequence number) and add a one-line entry to that log's index. Project instructions (CLAUDE.md) override the temp-dir default above.

Include a "suggested skills" section in the document, which suggests skills that the agent should invoke.

Do not duplicate content already captured in other artifacts (PRDs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.

Start the document with a 3-line TL;DR. Before writing it, commit any completed and verified steps, unless the project keeps work uncommitted. List half-finished steps and unverified items explicitly. End your reply to the user with a copy-paste resume prompt of 10 lines or fewer that points at the document's path.
