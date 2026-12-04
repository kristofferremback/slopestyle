---
name: test
description: Use when behavior changes, or when tests need designing, selecting, running, reviewing, debugging, or proving at the real product surface.
---

# Test

Prove observable behavior at the highest practical layer. Prefer integrations over mocks and real execution over assertions about generated output.

## Choose the radius

- During development, run the smallest test that can fail for the current change. Name the behavior or suspected failure each additional check will prove.
- Before committing, satisfy repository-required checks and run affected lint, type checks, and focused tests. Widen the radius when shared dependencies, configuration, or a specific risk makes narrow checks insufficient.
- Leave the full suite to CI unless risk or repository guidance warrants it locally. A new agent, pass, or handoff alone does not warrant another run.
- Never hide failure with skips, TODOs, changed expectations, or a pre-existing label. Green means observed green.

## Reuse evidence

Carry a compact evidence handoff: exact command, result, tested commit plus any uncommitted changes, relevant environment, and log or artifact location. Missing or unfinished results are not green.

Read the referenced result and inspect the delta since its tested tree. Reuse a passing result when no relevant source, test, dependency, configuration, or environment changed; an unverifiable handoff requires rerunning the focused proof. Independently review claims and run focused probes for gaps or suspected defects; independence does not require repeating every check. After edits, rerun checks whose evidence the edits invalidate. Run checks against a stable tree, not files another pass is editing.

## Coordinate the run

The coordinating agent owns one verification plan across implementers, reviewers, worktrees, and commit hooks.

- Give implementers only slice-local red and green checks. They return the exact commands and results.
- Run each warranted integrated or broad local check once, after the relevant work has converged.
- Treat repository-wide lint, typecheck, build, browser, end-to-end, and worker-pool commands as heavy. Run each through `$HOME/.local/bin/slopestyle-heavy -- COMMAND`. If the guard is unavailable, report it, inspect active processes, and wait until other heavy work finishes.
- Use one worker for local browser and worker-pool checks. CI owns parallel execution.
- When a hook starts heavy checks, run the initiating command through `$HOME/.local/bin/slopestyle-heavy` and let the hook own checks it already runs instead of pre-running them. Exit 75 means the guard timed out waiting for the reported owner, not that the check failed.
- Stop background services and browsers started for verification when the check ends. Never disturb processes another worker owns.

## Run commands

- Set test and typecheck timeouts with enough margin for a slow run to finish.
- Keep iterative output focused and bounded; request the full log only when the failure evidence needs it.

## Design

- Name tests as `should do x when y` so the contract reads in English.
- Assert meaningful outcomes, objects, events, side effects, and errors. Count only when cardinality is the behavior.
- Prefer whole-object comparisons over scattered property assertions.
- Run generated SQL against a real compatible database rather than snapshotting the string.
- Mock only at a real production boundary when practical integration is unavailable.
- Add regression tests for reported regressions or behavior important enough to protect.
- Test what the code decides. A test that restates a config value, a literal, or source text passes by construction, and a test that removed code stays removed guards a change git already records.

## Proof media

When a change is visible in a running product (a UI, a page or document the product renders, or CLI output), its proof includes media of that product running at head:

- a screenshot of each changed state on every surface it affects, desktop and mobile where both apply,
- a recording when the change involves interaction, motion, timing, or a multi-step flow,
- the same capture at the parent for a bug fix, showing the failure, and wherever a before and after shows the change better than head alone.

For CLI output, the media is a captured text transcript, shown as a code block. Capture with test or synthetic data, and keep credentials, personal data, and machine identifiers out of frame. Save media outside the repository and carry the paths in the evidence handoff.

Passing tests and code inspection back the media up; they never stand in for it. Capture with the tools the harness permits. When capture is impossible, the proof says why, and the verdict rests on the remaining evidence.

## Real-product verification

When a repository lacks a scripted path to drive its real UI, CLI, service, or library surface, propose a repository-local `verify-<app>` skill. Create it only after approval. It defines:

- **Launch:** exact isolated startup and readiness signal
- **Doctor:** read-only proof that the instance is ours and usable
- **Drive:** stable user-level controls, selectors, commands, or requests
- **Evidence:** action plus resulting visible and persistent side effects
- **Cleanup:** remove only processes and scratch state created by this run

A scenario is one round trip whether the orchestrator or a delegate drives it: one scripted command performs the actions and captures the evidence at its end. A delegated driver gets the scenario list and evidence contract in its brief.

Capture process identity when launching. Never kill by broad process name, guessed port ownership, or a pattern that can hit the user's running environment. Execute the generated skill end to end once before calling it usable. Report unrelated startup blockers instead of creating hidden fallback scaffolding.

## Report

State exact commands, observed results, failures, skipped proof, and why the selected layer is sufficient. Confidence is not evidence.
