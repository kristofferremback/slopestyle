# Provenance

This skill is adapted from Theo Browne's tstack [`full-send`](https://github.com/t3dotgg/tstack/tree/main/skills/full-send), reviewed at commit `680a65b151827c0844366a1aa03ef419d977dacf`.

Slop(e)style inverts the upstream layering: `full-stop` owns the unattended workflow, and `full-send` adds the merge approval and hands off to `deploy` and `monitor`, so the request covers rollout through the repository's standard release path.

The upstream work is Copyright (c) 2026 Theo Browne and licensed under the bundled MIT `LICENSE`.
