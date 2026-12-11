---
name: stale-docs
description: Find stale docs, Claude memory files and code comments in the current repo, grill the user on them a round at a time with evidence and a verdict, then delete what they confirm. Use when the user types /stale-docs or asks to clean out stale docs.
disable-model-invocation: true
---

Stale docs send agents off the rails: an agent reads "not built yet" or a path that moved, and treats it as current fact. This skill finds them, puts each to the user with evidence, and **deletes** what the user confirms. Git history is the archive, so nothing gets archived or rewritten. A doc that is only partly stale loses its stale lines; the rest stays as it is.

Optional argument: a path that limits the review (for example `/stale-docs docs/`). With no argument, review the whole repo.

This skill's questions **do** carry a verdict, even where a memory or instruction says grilling questions should not. The user asked for verdicts in this skill.

## 1. Inventory (read-only)

Build three lists:

- **Repo docs**: `git ls-files` filtered to `*.md`, `*.txt`, `*.rst`, `docs/**`, README*, CLAUDE.md, AGENTS.md, CONTEXT.md, plan and notes files.
- **Memory files**: `~/.claude/projects/<cwd-slug>/memory/*.md` and its `MEMORY.md` index. The slug is the absolute cwd with `:`, `\`, `/` and spaces replaced by `-`. If the folder isn't there, list `~/.claude/projects/` and match it.
- **Code comments**: in tracked source files, TODO / FIXME / XXX / HACK notes, `@deprecated`, and doc-blocks or comments that name a file, function, class, flag, option or version.

Skip anything vendored or third-party (`vendor/`, `node_modules/`, `dist/`, build output, lock files) and anything a project CLAUDE.md or AGENTS.md puts out of bounds.

If there are more than about 40 docs (or many comments), fan the evidence work in step 2 out to Explore sub-agents, one per slice. Ask each one to return, per item, the evidence lines with `file:line`.

## 2. Evidence (the agent's job, never the user's)

Run mechanical checks. Every claim of staleness must point at something concrete:

- **Dead references**: paths, functions, classes, constants, flags, CLI commands, options, URLs or table names the item names that no longer exist. Check with `git ls-files` or grep.
- **Claims git contradicts**: "uncommitted", "not pushed", "not built", "pending", "TODO", "next step", "on branch X", "waiting for". Check with `git log`, `git branch -a`, `git status`, and grep for the thing that was supposedly not built.
- **Behind the code**: version numbers, DB or schema versions, counts or defaults that differ from what the code says now.
- **Superseded**: a newer doc covers the same topic and contradicts it, or says it replaces it.
- **Drift**: the doc was last touched long ago (`git log -1 --format=%cs -- <doc>`) while the paths it describes have changed a lot since (`git log --since=<that date> --oneline -- <paths> | wc -l`). This is supporting evidence only, never enough on its own.
- **Memory index**: the `MEMORY.md` line disagrees with its memory file, or points to a file that's missing. Memory files that nothing links to.

Guardrails:

- **Age alone never makes something stale.**
- **Dated history is kept**: changelogs, ADRs, dated log entries (BUILD-NOTES-style "on 3 Nov we…"), meeting notes, compliance and legal docs, and specs or briefs from the owner or client. Flag them only if they state something false *in the present tense*, and then flag only those lines.
- User preferences and feedback memories (how to work, tone, rules) are stale only if a later instruction replaced them.
- Comments: only the comment can be deleted, never code. A TODO is stale only when it is done or the code it refers to is gone.
- If you can't find concrete evidence, the item is **Keep**. Don't ask about it.

## 3. Grill rounds

Ask about 8 items per round, worst evidence first, repo docs and memory before comments. Use this format:

```
❓ **Q1** - `docs/foo.md` (whole file)
Evidence: names `src/old-router.php` (gone since a1b2c3d); says "booking not built", but `includes/booking/` holds 14 files; superseded by `docs/20-NAV.md`.
➡️ Delete whole file

---

❓ **Q2** - `README.md:40-52` ("Current status")
Evidence: says v0.3.1 and DB 40; the plugin header says 0.3.7 and DB 44.
➡️ Delete lines 40-52
```

Verdicts are one of: **Delete whole file**, **Delete lines X-Y**, **Delete comment** (`file:line`), **Delete memory** (file + index line). Word each question so "yes" accepts the verdict. The user can answer per number ("1 yes, 2 keep, 3 only 45-50") or "all yes".

At the end of each round, list the items checked and kept, one line each, without asking about them. Then wait for answers before the next round. Each answer can change later questions: if a doc is kept, a doc that only duplicates it may be stale now.

The review is done when every item with evidence has an answer. Before you change anything, show the final list of deletions and get one last "go".

## 4. Apply (only after "go")

- **Repo docs**: whole file with `git rm <file>`; lines with Edit. After a line deletion, leave no orphaned heading or empty list.
- **Memory**: delete the file, remove its line from `MEMORY.md`, and remove or reword `[[name]]` links to it in other memory files.
- **Comments**: delete the comment lines only. Then run the language's syntax check on each touched file (`php -l`, `npx tsc --noEmit`, `python -m py_compile`, `cargo check`, and so on). If one fails, restore that file and report it.
- **Dangling links**: grep the repo and the memory folder for the names of deleted files (index files, READMEs, CLAUDE.md, AGENTS.md, docs indexes) and remove those links or lines.

## 5. Commit and report

- If on the default branch, create a branch first (`stale-docs-<date>`), unless the project says to work on that branch.
- Make one commit, `Remove stale docs: <n> files, <n> sections, <n> comments`, with a body listing what was removed and why in one line each. Don't commit if the project says to leave work uncommitted. Memory files live outside the repo, so they get no commit.
- Don't push unless the user asks.
- Report with a 2-4 line TL;DR: counts deleted per kind (docs, sections, memories, comments), the commit hash, and anything skipped or that failed a check.
