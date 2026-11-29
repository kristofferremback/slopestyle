---
name: migrate
description: Use when changing persistent data, database schemas, migrations, backfills, compatibility windows, data repair, or rollout sequencing around stored state.
---

# Migrate

Migrations move forward. Applied migrations are immutable. Create a new migration to correct anything already on main or applied elsewhere. Write migrations without a down step: it is never exercised, so it cannot be trusted, and redeploying an older image does not run it.

## Plan compatibility

- Build so the feature's flag can turn it off: the old path keeps working and stored formats stay backwards compatible, through additive fields the flag-off path ignores or expand and contract. Turning the flag off is the cheap way back.
- Give the switch itself little weight. Avoid trouble in the seconds while two releases overlap or a flag reaches instances unevenly where the design makes that cheap, and otherwise accept it. When the code that manages a rollout or rollback rivals the feature it protects, the design is wrong: that code buys false confidence, and the real incident, which arrives some other way, is harder to fix through it.
- Roll forward. Redeploying an older application image is a last resort that should feel dirty; design, proof and review spend nothing on it.
- Identify old and new readers and writers, and the point where each contract becomes active.
- Expand before switching behavior; contract only after every caller and stored row has moved.
- Derive schema and application types from one authoritative source where practical.
- Keep transient migration workflow state separate from domain entities.
- Avoid long transactions and read-then-write races. Prefer atomic operations, version-guarded optimistic locking, or explicit locks.

## Backfills

A backfill is not shipped because code exists. Ship its activation and observability.

- Start only after compatible code is live.
- Make each unit idempotent, bounded, resumable, and safe under retries or concurrent workers.
- Persist progress and expose throughput, failures, retries, completion, and remaining work.
- Keep transactions short. Read needed state, release scarce resources during slow external work, then reacquire and validate before writing.
- Define containment and restart behavior for partial failure.

## Proof

Load `test`. Prove the feature works with its flag on and off, and that the flag-off path reads what the flag-on path wrote. Verify activation, progress, completion, and cleanup. Repository migration tooling and runbooks own exact commands.
