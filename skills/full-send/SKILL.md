---
name: full-send
description: Use when the user says "full send".
---

# Full Send

"Full send" means Kris is away and wants the work carried, unattended, from its current state to a merged change running in production. Run `full-stop` to its ready verdict, then `deploy`.

## The approval

The request is the explicit approval `deploy` requires to merge the PRs this task produced or carried and roll them out through the repository's standard release path. Split-off PRs still waiting on their gate are reported as waiting, not carried. Before merging, check whether the rollout runs a destructive data operation; that, a manual production change, or promotion beyond the standard path needs its own answer from Kris.

## From ready to live

Here a ready verdict is not a handoff: it ends `full-stop`'s auto-merge guard, and `deploy` owns merging from there, including re-enqueueing after a fix. A verdict of waiting on required human approval or blocked stops with `full-stop`'s report. Merge through branch protection as configured, never an admin bypass.

Stay awake through the merge and rollout: keep a watcher armed until GitHub reports the PR merged (in T3, call `watch_pull_request` again with `until: "merged"` to extend the existing watch), then follow `deploy` through `monitor`.

Report the PR link, merge commit, deployed revision, what monitoring saw, proof, decisions, and remaining risks.
