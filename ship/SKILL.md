---
name: ship
description: Take finished work all the way to production — verify locally, commit, PR, wait for CI, merge, changelog/version bump/tag, then confirm the deploy is actually live. Use when the user says "ship it", "release", "merge and release", "cut a release", "raise the PR and merge".
argument-hint: "[what to ship, e.g. 'agent 0.8.8' or 'PR #240']"
---

Defer to the project. Its CLAUDE.md, `.claude/commands/` (e.g. `/deploy`, `/ship-agent`), runbooks and memory (merge authorization, one PR rather than split, etc.) override every step below.

1. **Verify locally.** Find the touched languages with `git diff --name-only <base>...`. Run the project's checks for each one (or the defaults in the global CLAUDE.md) and fix failures. Never open a PR for Rust that you haven't compiled.
2. **Commit and PR.** Stage specific files, never `.env` or secrets. Write a clear message that says why. Push and open a PR with `gh pr create`. If a PR already exists, use that one.
3. **CI.** Check with short one-shot `gh pr checks <n>` calls, or run the watch in the background. Don't sit in a long blocking loop. If CI fails, fix it and push. If CI itself is broken, say so and follow the project's rule for merging on local verification.
4. **Merge.** Merge only if the project's memory or the user authorizes it. Resolve CHANGELOG conflicts by keeping both entries.
5. **Release** (only if asked or the project always releases). Update CHANGELOG, bump the version where the project keeps it, tag it in the project's format (e.g. `agent-vX.Y.Z`) and push the tag.
6. **Confirm it's live.** Check that prod is running the new commit or version (health/version endpoint, release workflow status, deploy log). Never just assume the deploy worked. If auto-deploy is pending, say when it will happen, or force it with the project's deploy command if that's allowed.
7. **Report.** A TL;DR of 3 lines or fewer: PR or merge, version or tag, live status. Add one line for anything you couldn't verify.
