---
name: improve-codebase-security
description: Scan a codebase for hardening opportunities, present them as a visual HTML report, grill through the one you pick, then prove the hole with a red test, fix it and open a PR.
disable-model-invocation: true
---

# Improve Codebase Security

Surface places where a security rule is **scattered** and propose **hardening** refactors: changes that move the rule into one **chokepoint** so a whole class of bug can no longer be written. The aim is code where the safe path is the only path, not a list of individual bugs.

Arguments: `$ARGUMENTS`, optionally a direction (a module, a subsystem, a worry like "file uploads").

## Vocabulary

Use these terms exactly in the report and the grilling. For module structure, call the Skill tool with "codebase-design" and use its terms too (**module**, **interface**, **depth**, **seam**, **adapter**, **leverage**, **locality**): a chokepoint is a deep module that owns a security rule behind its interface.

- **Trust boundary**: where data or control crosses from less trusted to more trusted (request into handler, tenant A into shared table, CI fork into secrets, LLM output into a shell).
- **Source**: where untrusted input enters. **Sink**: where it does damage (SQL, shell, filesystem path, HTML, redirect, deserialiser, outbound URL, `eval`, a privileged API).
- **Rule**: one security property the code must hold ("every file read is scoped to the session user", "no user string reaches a shell").
- **Scattered**: a rule enforced by every call site remembering to do it. Count the sites: that count is the **scatter count**.
- **Chokepoint**: the one place the rule lives, which every path to the sink must pass through.
- **Bypass test**: could a new call site reach the sink without passing the check, using only the existing interfaces? Yes means the rule is scattered and the code is a candidate. This is the security twin of the deletion test.
- **Unrepresentable**: the strongest hardening: a type or interface that cannot hold the unsafe state (a `SafeHtml` type, a query builder with no raw string, a `UserScopedRepo` with no unscoped method).
- **Ambient authority**: code that can do something dangerous because of where it runs (a global admin DB handle, a token in the environment) rather than because it was handed the right.
- **Blast radius**: what an attacker gets if this one rule fails once.
- **Defect**: a concrete exploitable bug at one location. Not a candidate: defects get their own list.

## Process

### 1. Scope

Decide *where* to look before you look:

- If the user named a direction, take it and skip the inference below.
- Otherwise find hot spots: walk back a good stretch of `git log --oneline --name-only` and weight the files that keep changing, plus anything that touches auth, sessions, tenancy, file paths, uploads, shell/process calls, SQL, templates, deserialisation, outbound HTTP, secrets, and CI/deploy config.

Then read what is already decided:

- **Threat model**: if `~/Documents/threat-models/<slug>/model.yaml` exists (`<slug>` = repo name, lowercase), read it. Its controls with status `missing` or `partial` are your leading candidates; carry their `C` ids and the `T` ids they answer into the cards. Note the commit it was made at and what has changed since. If none exists, do a light trust-boundary map yourself (no full STRIDE walk) and say in the report that `/threat-model` would sharpen it.
- **Domain language**: `GLOSSARY.md` or `CONTEXT.md`, whichever the repo has.
- **ADRs** in `docs/adr/` (or `.agents/adr/`): decisions this skill does not re-litigate.

### 2. Explore

Spawn a sub-agent to walk the scoped code. Brief it with the vocabulary above and these questions, and have it return file:line evidence for every claim:

- What are the trust boundaries, and which sources reach which sinks?
- For each sink, where is the rule enforced? How many sites? What is the scatter count?
- Run the bypass test on each rule: name a concrete call path that skips the check, or say why none exists.
- Where is there ambient authority that a narrower handle would remove?
- Which rules could be made unrepresentable by a type or a narrower interface?
- Which rules have no test that would go red if a call site forgot the check?
- Any defects spotted along the way (location, what an attacker gets).

Check the sub-agent's evidence yourself on the candidates you keep: open each cited file:line. A candidate rests on a bypass path you have seen in the code.

The step is done when every sink in scope has a stated rule, a scatter count, and a bypass test result.

### 3. Present candidates as an HTML report

Write one HTML file to the OS temp directory so nothing lands in the repo: `%TEMP%` on Windows, else `$TMPDIR`, else `/tmp`, as `<tmpdir>/security-review-<repo>-<timestamp>.html`. Open it (`start` on Windows, `open` on macOS, `xdg-open` on Linux) and give the user the absolute path. The report names live weaknesses: keep it local, never publish or upload it.

Each candidate gets a card with: **Files**, **Rule**, **Bypass** (the concrete path that skips the check today, with file:line), **Hardening** (where the chokepoint goes, and whether the unsafe state becomes unrepresentable), **Wins**, **Before / After diagram**, **Blast radius**, **Recommendation strength** (`Strong`, `Worth exploring`, `Speculative`), and the threat model ids if any.

After the candidates: a **Defects** section (location, what an attacker gets, severity) and a **Top recommendation**: the candidate you would harden first and why (weigh blast radius against scatter count and how hot the code is).

**ADR conflicts**: surface a candidate that contradicts an ADR only when the risk is real enough to reopen it, and mark it in the card.

See [HTML-REPORT.md](HTML-REPORT.md) for the scaffold, diagram patterns and tone.

Do NOT design the chokepoint's interface yet. After the file is written, ask: "Which of these would you like to harden?" If a defect is critical (remote, unauthenticated, or leaks secrets), say so above the question.

### 4. Grill

Once the user picks a candidate, call the Skill tool with "grilling" to walk the decision tree: which rule exactly, where the chokepoint sits, what the interface looks like, how existing call sites migrate, what breaks for legitimate callers, how to stop new code from going around it (lint rule, type, removing the raw handle), and which test proves it.

Side effects as decisions settle; call the Skill tool with "domain-modeling" to keep the domain model current:

- **Naming the chokepoint after a concept not in the glossary?** Add the term.
- **User rejects the candidate with a load-bearing reason** (accepted risk, mitigated elsewhere)? Offer an ADR: _"Want me to record this as an ADR so future security reviews don't re-suggest it?"_ Skip ephemeral reasons.
- **Want alternative interfaces for the chokepoint?** Call the Skill tool with "codebase-design" and use its design-it-twice pattern.

The step is done when the user has agreed the rule, the chokepoint's location and interface, and the proving test.

### 5. Prove it red, harden it, open a PR

1. Branch from the default branch (`security/<short-name>`); use a worktree under `C:\wt\<short-name>` if the checkout is dirty.
2. Write the **red** test first: it exercises the bypass path through the public interface and fails on today's code because the attack works. Run it and see it fail for that reason.
3. Build the chokepoint, move every call site behind it, and remove or narrow the raw handle so the bypass path no longer compiles or no longer exists. Rerun the bypass test from step 2 against the new code.
4. Red test goes green; run the project's full test suite and type/lint checks.
5. If a threat model exists, update the control's `status` and `evidence` in `model.yaml` and rerun its validator.
6. Open the PR (use the repo's PR template if any). The body states the rule, the chokepoint, and how the test proves it. **On a public repo, stop before pushing and ask**: a PR that describes an exploitable hole discloses it; suggest a private security advisory or a vaguer title instead.

Never merge. Final reply: TL;DR, PR link, test result, anything not verified.

Defects are not fixed in this PR. Offer each one as its own small red-test-then-fix PR.
