---
name: verifiable-handoff
description: Use whenever you finish a unit of work that produced or changed something and are about to report it done or hand it off (closing out a task, opening a pull request, relaying a sub-task's result, or claiming something is fixed, passing, or complete). Hands the reviewer the actual result plus the shortest way to confirm it themselves, so they verify instead of redoing your work. Triggers even when no one asked for "evidence." Not for pure Q&A or conversation that produced no artifact.
---

# Verifiable Handoff

## The goal

Make confirming your work cheap.

The expensive failure is not being wrong. It is that the reviewer has to re-run, re-read, or redo what you just did to find out whether you were right. A "done" is a hypothesis until someone can confirm it without redoing your work.

**Do not hand over a claim. Hand over the proof, and the shortest path to check it.**

## Three principles

### 1. Evidence: hand over the actual result, not a summary of it

Not "tests pass" but the line that shows they did; not "the page works" but the screenshot of it working. When behavior changed, show before and after.

**Test:** is what you are showing raw output from this round, tied to the exact thing you are handing off? "Last run" or "it's in there somewhere" fails.

**On failure:** if re-verifying is genuinely too expensive (a long integration suite), say which round the evidence came from and what changed since. If you have no evidence at all, that is the headline, not a footnote. "I can't show evidence" usually means "it isn't actually done," and the reviewer needs to know which case they are in before trusting anything else you wrote.

### 2. Path: give the reviewer the shortest way to check it themselves

A link to click, a command to paste, or a couple of steps. They may want to verify regardless of your proof; that is healthy. Do not make them figure out how.

**Test:** could they confirm in under a minute, without asking you a single follow-up question?

**On failure:** if under a minute is genuinely impossible, say so, then give the shortest honest path.

### 3. Gaps: state what you did NOT verify

Assumptions, paths not exercised, edge cases skipped, anything you are unsure about. This tells the reviewer exactly where to spend attention instead of trusting everything equally. A hidden gap is what collapses "read the proof" back into "redo the whole thing to be safe."

**Test:** is this section empty? On real work it almost never honestly is.

## Scope

This applies when you produced or changed something: code, a file, a config, a deployment, a document. It does not apply to pure Q&A, read-only exploration, or conversational turns with no artifact. Do not bolt an evidence section onto an answer.

Relaying a sub-agent's or sub-task's success is a handoff too: look at what it actually did before reporting it.

There is no required template. Evidence, path, gaps: present and easy to find, in whatever shape reads naturally. Keep it short; a handoff the reviewer has to wade through is its own kind of babysitting.

## Rationalizations

| Excuse | Reality |
|---|---|
| "It obviously works" | Then showing it is quick. Show it. |
| "I can't really show it" | Say why out loud. "No proof" is usually "not done." |
| "They can figure out how to check" | That figuring-out is the babysitting you were supposed to remove. |
| "Listing what I didn't check makes me look unsure" | It makes you reviewable. Hidden gaps are what break trust. |
