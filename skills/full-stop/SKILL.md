---
name: full-stop
description: Use when the user says "full stop", including a closing "Full stop." that reads like emphasis.
---

# Full Stop

"Full stop" means Kris is away and wants the work carried, unattended, from its current state to PRs ready for him to merge. Run `build` with the overrides below; they take precedence over `build` and the skills it composes.

## The grant

For this task, the request authorizes:

- **Executing without plan agreement.** State the contract (outcome, scope, slices, proof surface) in one message, then carry it out. Resolve ambiguity toward the smallest change that delivers the requested outcome; for a bug, the case that happened.
- **Every test method the proof needs, without asking first:** running the app or a dev server, browser automation and preview tools, simulators and devices, computer use, screenshots, and recordings. Rules about how to test still apply, and so do harness and system approval prompts.
- **Owning this task's branches:** commit, push, rebase, resolve conflicts, and `--force-with-lease`.

## Keep it off auto-merge

Keep every PR of this task off auto-merge and out of merge queues: clear both before work begins and before each push, including pushes by delegates, and report each change. If an automatic merge cannot be prevented, report that as a blocker before continuing.

## Stay awake

Stay with the work until the handoff. End a turn only with a watcher armed that will wake you: T3's `watch_pull_request`, or `shepherd`'s script fallback. Wait in the foreground only when neither is available. Ask questions in a normal message and keep working on everything they leave unblocked; release the watch only at the handoff or when a question blocks all remaining work, so the thread reads as waiting on Kris.

## Decide and log

Decide everything you can with sensible defaults and log each decision in the [decision trail](../build/references/decision-trails.md). Ask only when:

- a change cannot be proved,
- the ready state cannot be reached and you cannot fix that yourself,
- the next step needs authority beyond the grant: deleting data, touching production, changing things outside the repository, closing a PR, or force-pushing another branch,
- another skill reserves the decision for Kris, such as a contract or scope change, an enabling refactor, or accepting a traced risk,
- the goal is ambiguous in a way that changes the result,
- another PR makes this one obsolete.

## Hand off at ready

The task ends at `shepherd`'s ready state with proof covering the final diff: rerun proof for behavior changes and meaningful conflict fixes made after the verifier ran. Then read each live PR: open, not draft, head, base, checks, reviews, mergeability, and still off auto-merge and out of any queue. If someone else merged it, report that instead.

Report:

- each PR link and final head,
- the verdict: ready to merge, waiting only on required human approval (confirmed as the actual blocker), or blocked with what you tried and what is needed,
- proof, with its media in the PR,
- the decisions from the trail,
- remaining risks,
- that each PR is open and unmerged.
