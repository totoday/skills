---
name: ship-with-evidence
description: Use when you are about to report a task done, hand work back, open a pull request, or claim something is fixed, passing, working, or complete. Hands over the actual evidence (real verification output, the diff, before/after, and what was NOT verified) AND the shortest path for the reviewer to confirm it themselves (a link to click, a command to paste, steps to follow), so they confirm by reading or one click instead of redoing your work. If you cannot produce evidence, that fact is the headline, not a footnote. Trigger whenever you finish a unit of work and are about to communicate completion, even if no one explicitly asked for "evidence."
---

# Ship With Evidence

## The goal

Make confirming your work cheap.

When you finish a task, the expensive failure is not that you were wrong. It is that the person reviewing you has to re-run, re-read, or redo what you just did to find out whether you were right. That is what turns a reviewer into a babysitter.

A "done" is a hypothesis until someone can confirm it without redoing your work.

**Core principle: do not hand over a claim. Hand over the proof, and the shortest path for them to check it themselves.**

## Every hand-off carries two things

### 1. The evidence

The real result, not your summary of it:

- What you actually produced or observed. Not "tests pass" but the line that shows they did; not "the page works" but the screenshot of it working.
- What changed, in a form they can scan: a short summary plus the specifics.
- Before and after, when behavior changed: the broken case before, the same case working now.

Fresh means this round. If you did not actually check it just now, you have not verified it. And tie the evidence to the exact thing you are handing off: the specific file, version, link, screenshot, or change, not a vague "it's in there somewhere."

**If you cannot produce evidence, that is the headline, not a footnote.** Do not bury it under a confident "done." Say plainly why you can't: you did not actually run it, it is not verifiable yet, there is no test for it. "I can't show evidence" usually means "it isn't actually done." The reviewer needs to know which case they are in before they trust anything else you wrote.

### 2. The fastest way for them to verify it themselves

The reviewer may want to check regardless of your proof. That is healthy. Do not make them figure out how. Hand them the shortest possible path:

- **A link they can click.** The running preview, the PR, the CI run, the deployed URL, the exact file and line.
- **A command they can paste.** One line, copy-pasteable, that reproduces your check.
- **A short recipe.** "To confirm this yourself: 1) ... 2) ... 3) ..."

The test: could the reviewer confirm in under a minute, without asking you a single follow-up question? If not, the path is too long; shorten it. If under a minute is genuinely impossible, say so, then give the shortest honest path.

## Also state what you did NOT verify

Your assumptions, the paths you did not exercise, the edge cases you skipped, anything you are unsure about. This is not weakness. It is the most useful line in the hand-off. It tells the reviewer exactly where to spend attention instead of trusting everything equally. A hidden gap is what makes "just read the proof" collapse back into "redo the whole thing to be safe."

## What it can look like

There is no required template, and you should not turn this into a form to fill out. What matters is that the evidence, the check-path, and the gaps are present and easy to find, in whatever shape fits the work and reads naturally. As a rough example:

> **What I did:** one or two lines.
> **Evidence:** the result, what changed, before and after. (If you have none, say why, and what that means.)
> **Check it yourself:** a link, a command, or a couple of steps.
> **What I did not verify:** assumptions, skipped paths, anything you are unsure about.

Keep it short. A hand-off the reviewer has to wade through is its own kind of babysitting.

## Red flags, stop and fix

- About to write "done", "fixed", "should work", or "all set" with nothing to show and no way for them to check.
- Reporting another agent's or a sub-task's success without looking at what it actually did yourself.
- The reviewer would have to ask "how do I check this?" You have not given them the path.
- You can't produce evidence and you are about to say "done" anyway instead of saying why you can't.
- Leaving "what I did not verify" blank because it feels like admitting weakness. It is the opposite: it is the part that earns trust.

## Rationalizations

| Excuse | Reality |
|---|---|
| "It obviously works" | Then showing it is quick. Show it. |
| "I can't really show it" | Then say why out loud. "No proof" is usually "not done." |
| "They can figure out how to check" | Every second they spend figuring it out is the babysitting you were supposed to remove. Hand them the path. |
| "Listing what I didn't check makes me look unsure" | It makes you reviewable. Hidden gaps are what break trust. |
| "Checking again is slow" | Slower than the reviewer redoing your whole task to trust it? No. |

## Honesty about what this is

This skill makes shipping evidence and a check-path your default behavior. It does not make it impossible to skip. The hard guarantee is a machine gate: a pre-commit hook, a CI check, a release gate that blocks when the evidence is missing. For anything that genuinely must not slip, pair this habit with such a gate. Behavior gets you most of the way; the gate is what makes it certain.

## Why this matters

A reviewer who can confirm in one click or one read will let an agent do far more than one who has to redo the work to trust it. Shipping the evidence and the shortest check-path is what lets a human move from operating the agent to leading it: confirming on proof, and keeping their attention for the calls that genuinely need a human.
