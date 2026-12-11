---
name: grill-handoff
description: Interview the user about the session that just happened to separate valid, relevant information from noise, then invoke the handoff skill to write the document. Use when the user wants a handoff that's been validated by questioning rather than an automatic dump of the whole session.
argument-hint: "What will the next session focus on? (optional)"
---

<what-to-do>

Produce a handoff document, but validate what goes into it by interviewing the user first. Work in three passes.

## 1. Review the session silently

Before asking anything, read back over the current conversation and build your own draft understanding of:

- **What was accomplished** — changes that actually landed, decisions that were settled.
- **What is in-progress or incomplete** — threads left open, things half-done.
- **Dead ends** — approaches that were tried and abandoned, so the next agent doesn't repeat them.
- **What the next session likely needs** — the natural continuation.

Do not show this draft as a wall of text. It is your working model going into the interview.

## 2. Grill the user to separate signal from noise

Interview the user one question at a time, waiting for each answer before continuing — the same style as the `grill-me` skill. For each question, state your recommended answer based on your draft.

A session transcript is noisy: it contains tangents, abandoned approaches, and things that *look* done but were never verified. The point of the interview is to let the user confirm what is actually **valid and relevant** for the handoff. Ask only about what you genuinely cannot determine from the transcript alone. Good targets:

- **Done vs. needs verification** — "The migration ran without error, but was it confirmed against real data, or should the next session verify it?"
- **Which threads matter** — "We touched three things: X, Y, Z. Is the next session continuing all of them, or is only Y live?"
- **Unstated context** — "Is there a constraint or reason behind this choice that never made it into the chat?"
- **Intent for next session** — if the user passed an argument, treat it as the focus and probe it; if not, ask what the next session is for.

Do not re-ask anything the transcript already answers clearly. If a question can be resolved by exploring the codebase, explore instead of asking.

## 3. Hand off

Once you and the user reach shared understanding, invoke the `handoff` skill via the Skill tool. Pass the agreed focus of the next session as its argument. The validated understanding from the interview — what's confirmed done, what's genuinely open, what to avoid — is what the handoff document should be built from, in place of an unfiltered summary of the whole session.

</what-to-do>
