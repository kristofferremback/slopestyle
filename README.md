# Slop(e)style

Kris's cross-machine collaboration contract and reusable skills for coding agents.

## Runtime and development checkouts

Each machine uses two separate checkouts:

- `~/.local/share/slopestyle` is the stable runtime. It stays on `main` and backs the installed Pi, Claude Code, Codex, and Hermes Agent symlinks.
- A checkout under `~/dev/` is for branches, commits, and pull requests. Development branches never change active agent guidance.

The installer and synchronizer refuse to run from a development checkout. Automation requires the Bun version in `.bun-version` or a newer compatible release on every machine. Thin `.sh` wrappers remain only so machines running the previous scheduler can hand off to the TypeScript entry points.

## Bootstrap a machine

Clone the stable runtime:

```bash
git clone https://github.com/kristofferremback/slopestyle.git "$HOME/.local/share/slopestyle"
cd "$HOME/.local/share/slopestyle"
```

Review existing global guidance and skills, then install:

```bash
./scripts/install.ts
```

The machine must match a host in `hosts.json`. See [host selection](#host-selection) when registering or renaming a machine.

The installer automatically backs up and migrates the known unmodified external `unslop` installation. It refuses modified copies and other existing files or skill directories. After reviewing an ordinary installation conflict, allow a one-time backup and replacement with:

```bash
./scripts/install.ts --replace
```

Install periodic synchronization:

```bash
./scripts/schedule-sync.ts install
```

Linux uses a systemd user timer. macOS uses a LaunchAgent. Both run after login and every 30 minutes.

### Migrating from the shell release

Install the Bun version from `.bun-version` before pulling this release. Run `./scripts/sync.sh` once from an interactive shell so the compatibility wrapper can hand off with the current `PATH`. The installer rewrites an existing timer or LaunchAgent to invoke Bun and `sync.ts` directly.

Raise the minimum Bun version only after every machine can run it. CI reads the same `.bun-version` file.

## Synchronization behavior

`scripts/sync.ts` keeps the runtime checkout identical to `origin/main`. Before changing the runtime, it validates the fetched commit in a temporary worktree, renders this host's guidance, and checks local installation conflicts. It then checks out `main` at that commit, removes untracked files that are not ignored, reconciles local links, and checks installed state.

The runtime is a mirror, not a workspace. Sync discards local edits, untracked files, and local commits, switches a detached HEAD or another branch back to `main`, and logs what it replaced to `sync.log`. Replaced commits remain in the reflog. Ignored files such as `node_modules/` survive. A fetched commit that fails validation leaves the runtime unchanged.

A SQLite transaction prevents concurrent runs and releases automatically after a crash. Failures return a nonzero status, write `~/.local/state/slopestyle/status`, and append details to a bounded `~/.local/state/slopestyle/sync.log`. Failures that need intervention request a desktop notification when the platform supports one. Fetch failures notify only after four consecutive attempts and recover silently when the network returns.

`origin/main` is a full-trust boundary because validation executes its checked-in scripts. Pull request review and passing CI are the controls before merge. Point the runtime remote only at the canonical repository.

Run or inspect synchronization manually:

```bash
./scripts/sync.ts
./scripts/schedule-sync.ts status
tail -f "$HOME/.local/state/slopestyle/sync.log"
```

Remove the scheduler without removing guidance or the checkout:

```bash
./scripts/schedule-sync.ts uninstall
```

Start fresh Pi, Claude Code, Codex, and Hermes Agent sessions after an update. Existing sessions retain the guidance loaded at startup.

## Experimental reviews

Invoke `review-experimental` by name to try the experimental review workflow. It adds independent product-behavior review, adversarial checks, and captured proof of the behavior a change claims. Ordinary review requests continue to use `review`.

The variant has not passed a repeated full-suite benchmark, and its cost is not established. It can run focused tests and application probes when the repository environment supports them; it does not provision an application sandbox itself.

## Daily work check-in

Invoke `daily-check-in` manually to review work commitments across projects, discuss priorities, and publish a private laptop HTML report. The skill and its Bun helper live in `skills/daily-check-in/`. Version 1 snapshots are immutable numbered directories under `~/.local/share/galdera-check-in`, each with `report.json` and `index.html`; the local server provides a calendar and `/days/YYYY-MM-DD/` views. Each date shows its latest published update, with earlier revisions retained. Rerun the skill for fresh source research during the day, then reload the dated page to see progress. The workflow has no scheduler and does not change source systems.

Before post-merge sync installs this managed skill, move the existing standalone `~/.codex/skills/daily-check-in` directory intact to a backup location **outside both** `~/.codex/skills` and `~/.agents/skills`. Codex discovers managed skills through the `.agents/skills` link; leaving the standalone copy creates duplicate discovery. `--replace` does not solve that shadowing case. Do not run the installer from a development checkout.

## Daily work tools

`use-slack`, `use-linear`, and `use-github` are laptop-only skills shared across all managed harnesses, including Claude Code and Codex through T3 Code. They use existing authenticated tools. Slack keeps an agent-updated, incomplete directory of verified people and channels in `~/.local/state/slopestyle/slack/cache.sqlite`; its Bun helper has no network client or scheduler. Cached identity never grants permission to send a message.

## Code and coding style review

`review` gives fresh reviewers independent correctness, product-behavior and coding-style passes for code and PRs, then reports every actionable finding ranked by severity, an approve or hold verdict, and a low, moderate or high risk for what the change costs if it is wrong anyway. Style uses the project's `CODINGSTYLE.md` and keeps at most five findings. Invoke just `$review`; an explicit one-pass request still limits the scope.

`coding-style-review` remains a standalone entry point into the same canonical workflow under `skills/review/references/`. Its worksheet covers significance, comments, direct fixes to Kris's own PRs and optional cherry-pick commits for other authors. This standalone entry remains laptop-only through `hosts.json`; the combined workflow ships with `review` on every host that installs it.

Before the first managed installation on that machine, move the standalone `~/.codex/skills/coding-style-review` directory intact to a backup outside all skill discovery directories. The managed Codex link lives under `~/.agents/skills`; leaving the standalone copy creates duplicate discovery. Install from the stable runtime after the change reaches `main`.

## Host selection

`hosts.json` registers `kristoffer-mbp-galdera`, `homelab`, and `kristoffer-devbox`, using stable machine IDs. The installer matches the local OS hostname against those IDs and their aliases, ignoring case and a trailing dot. It does not contact Tailscale. The laptop uses the static macOS hostname `kristoffer-mbp-galdera`. Its previous macOS names remain aliases so sync can install this configuration before the machine is renamed. The devbox mirrors the laptop's selections and matches its hostname `devbox-kristoffer` as an alias.

To assign a machine explicitly, write a registered ID to `~/.config/slopestyle/host`:

```bash
mkdir -p "$HOME/.config/slopestyle"
echo homelab > "$HOME/.config/slopestyle/host"
```

The pin takes precedence over hostname matching and applies to scheduled sync too. An unknown hostname or invalid pin stops installation, installed-state checks, and sync preflight before links change. Add the machine to the registry or correct its pin, then rerun sync. Source-only checks validate the registry without requiring CI machines to be registered.

The registry's `skills` and `subagents` maps restrict managed entries by name. An omitted entry is shared across registered hosts. An empty list disables it everywhere. For example:

```json
{
  "skills": {
    "datadog": ["kristoffer-mbp-galdera"]
  },
  "subagents": {
    "opus-high": ["homelab"]
  }
}
```

This example shows the two restriction maps. The checked-in registry restricts Datadog to the laptop and devbox, and slopshare to homelab. Its `hosts` map defines machine IDs and their `aliases`. Unknown skill, subagent, slot, or host names and ambiguous aliases fail validation.

### Guidance slots

A line `<!-- slot: NAME -->` in `agents/AGENTS.md` marks where host-specific guidance goes. Its content lives in `agents/slots/NAME.md`, or `agents/slots/NAME.sops.md` when encrypted. The registry's `slots` map selects hosts with the same rules as skills, so `"threa-access": ["homelab"]` keeps Threa credentials guidance on homelab. The installer renders each host's guidance into `~/.local/state/slopestyle/guidance/` (owner-only) and links Pi, Claude Code, and Codex there. Every marker needs exactly one slot file, and every slot file and registry entry needs a marker.

Encrypted slots hide their content from this public repository. They are `agents/slots/NAME.sops.md` files encrypted with [SOPS](https://github.com/getsops/sops) to one shared [age](https://github.com/FiloSottile/age) key, whose public half is in `.sops.yaml`. This is not access control: every machine with the key can read every slot, and `slots` only decides which guidance each host loads. Rendering runs `sops decrypt` only for encrypted slots selected for the host, so other hosts need neither `sops` nor the key. A selected host without them fails install and sync preflight before its guidance changes. `check.ts` requires every `.sops.md` file to be a SOPS envelope, so committed plaintext fails validation without the key.

The private key lives in Kris's password manager. To give a host access, install `sops` and paste the key where SOPS looks for it: `~/.config/sops/age/keys.txt` on Linux, `~/Library/Application Support/sops/age/keys.txt` on macOS, or a file named by `SOPS_AGE_KEY_FILE`. From the repository root, plaintext only travels through pipes, never into the checkout:

```bash
slot=agents/slots/work.sops.md
printf '## Work\n\n...\n' | sops encrypt --filename-override "$slot" --output "$slot" /dev/stdin   # create or replace
sops decrypt "$slot"                                                                                 # read
text=$(sops decrypt "$slot") && printf '%s\n' "$text" | sed 's/old/new/' | sops encrypt --filename-override "$slot" --output "$slot" /dev/stdin   # edit
```

Editing decrypts into a variable first, so a failed decrypt never encrypts empty text over the slot. A new slot also needs its marker in `agents/AGENTS.md`, on its own line between blank lines.

Installation, preflight, and `check.ts --installed` use the same host selection. Sync removes excluded Slopestyle symlinks and installs newly enabled entries. Unrelated local files, vendor skills, unslotted global guidance, and command-line tools remain outside these restrictions. Host selection controls discovery through managed installations, not filesystem access to skill sources.

## Usage dashboard

`scripts/usage.ts` installs as `~/.local/bin/slopestyle-usage`. It indexes Claude Code transcripts under `~/.claude/projects` and active and archived Codex transcripts under `~/.codex` into `~/.local/state/slopestyle/usage.sqlite`. Claude requests use API list prices as a subscription proxy. Codex requests use the [OpenAI pricing documentation](https://learn.chatgpt.com/docs/pricing) credit rate card. The dashboard shows the corresponding API-equivalent dollars first and raw credits second. Credit purchase prices vary by plan, so the dollar figure is a comparison rather than an invoice. Limit events in the Codex transcripts supply the real shared allowance percentage and reset time.

```bash
slopestyle-usage serve                 # page on a slopestyle-ports port, bound to 127.0.0.1
slopestyle-usage report --provider claude --since 13:00
slopestyle-usage report --provider codex --since 13:00
```

The page switches between Claude Code and Codex. It shows attributed usage and input and output tokens per session over a range, defaulting to today, with subagents rolled into their parent, cache share, session context growth, compactions, current plan limits, and rule-based insights. Codex also breaks usage down by reasoning effort. The page reloads every 10 seconds while visible, and Refresh re-indexes both providers and polls Claude limits right away. Drag across any chart to zoom into that span; the arrow above the chart steps back out. `slopestyle-ports serve usage` exposes it over Tailscale. The `quota` skill points agents at the same `report --json` output and `/api` routes.

Keep the server running in the background:

```bash
slopestyle-usage service install    # LaunchAgent on macOS, systemd user service on Linux
slopestyle-usage service status
slopestyle-usage service uninstall
```

The service starts at login and restarts after a crash. The installer restarts it after every sync so it serves the current code. On macOS it runs in the login session, which is what the Keychain needs for the limit percentages.

## Actions dashboard

`scripts/actions.ts` installs as `~/.local/bin/slopestyle-actions`. It shows the GitHub Actions runs of chosen workflows in one repository, one lane per workflow, because GitHub's Actions tab mixes every workflow and event together. `~/.local/state/slopestyle/actions.json` names the repository and its pipelines:

```json
{ "repo": "example/app", "pipelines": [{ "name": "Dev", "workflow": "deploy.yaml" }, { "name": "Prod", "workflow": "promote.yaml" }] }
```

```bash
slopestyle-actions serve       # page on a slopestyle-ports port, bound to 127.0.0.1
slopestyle-actions snapshot    # poll once and print the page's JSON
slopestyle-actions service install    # keep serve running: LaunchAgent on macOS, systemd user service on Linux
```

The server polls GitHub with the `gh auth token` at most every 15 seconds, and only while the page is open in a visible tab, so a server left running as a service spends none of the rate limit while nobody looks. It keeps nothing on disk. The installer restarts the service after every sync so it serves the current code. Each lane lists the 20 most recent runs, active ones first. A run folds its jobs into the reusable workflows that called them, plots them on the run's timeline, and links failing jobs to their logs. A run still in progress with a failed job shows as failing. Active runs load first and older runs fill in over the next few polls. When GitHub fails to list a run's jobs, the card says so and keeps the jobs it last saw. Runs in different lanes that built the same commit link to each other.

For `release/YYYY-MM-DD.RUN_NUMBER` tags, the viewer links a release-triggered `promote.yaml` run to the `app_deploy.yaml` run with the matching commit, run number, and Stockholm creation date. When the promotion lane is immediately to the right of the dev lane, an elbow arrow connects the two cards.

## Local development ports

`scripts/ports.ts` installs as `~/.local/bin/slopestyle-ports`. It leases aligned blocks of ten ports from the managed range `20000`-`29999` so every checkout keeps one stable set of numbers, and so a browser origin is never reused by a different application.

Claim once per checkout and read the ports it prints:

```bash
slopestyle-ports claim frontend api
```

Or bind them straight into the shell that starts the servers:

```bash
ports="$(slopestyle-ports claim --format=sh frontend api)" \
  && eval "$ports" \
  && bun run dev --port "$SLOPESTYLE_PORT_FRONTEND"
```

The assignment runs before `eval`, so a failed `claim` stops the chain instead of
being swallowed by `eval` and starting the server with an empty `--port`.

`slopestyle-ports show` prints this checkout's lease, `show --all` prints every lease on the machine, and `release` gives the block back.

All linked worktrees of one repository share an app identity and its service offsets, so `frontend` keeps the same offset everywhere, while each worktree gets its own block. Outside a Git worktree, pass `--app NAME` to group checkouts manually.

Lifetime is explicit. A block ever assigned to an app stays owned by that app on this machine, so a released block can only ever come back to the same app. A live checkout keeps its lease until `release`, even while nothing is running. A block is active while any of its ports has a local listener or a Tailscale Serve route; `claim` and `release` report the conflict and exit nonzero rather than allocating a second block or dropping a live one. Nothing is ever killed or rewritten on your behalf.

Servers must bind `127.0.0.1`. The Tailscale HTTPS port equals the local port, which keeps one number to remember and one origin per service:

```bash
slopestyle-ports serve frontend
slopestyle-ports unserve frontend
```

`serve` requires a listener bound to `127.0.0.1:PORT` exactly, since that is the address Tailscale proxies to, so a wildcard, IPv6-only, or `127.0.0.2` bind is refused. It leaves any route that is not the exact route for that service alone. `unserve` removes the port only when it carries the exclusive shape this CLI creates: one HTTPS entry with a single `/` handler proxying to `http://127.0.0.1:PORT`. Because `tailscale serve --https=PORT off` deletes the whole port, any extra path or host entry sharing it is reported and left untouched. Claim and show print the future Tailscale URL as reserved; it becomes live only after `serve`. Without the Tailscale CLI local allocation still works and these two commands fail with installation guidance. State lives in `~/.local/state/slopestyle/ports.sqlite`, and concurrent allocations serialize through a SQLite transaction. Run `slopestyle-ports --help` for the full contract.

## Heavy local checks

The installer links `slopestyle-heavy` into `~/.local/bin`. It holds a user-wide SQLite lock while the wrapped command runs, so agents and worktrees under the same account queue resource-heavy local checks instead of exhausting memory. If a wrapper crashes, its recorded workload keeps successors waiting until that workload exits. Catchable termination signals propagate to guarded commands and, for non-interactive runs, their process groups. Waiting exits with status 75 after 30 minutes by default.

```bash
"$HOME/.local/bin/slopestyle-heavy" -- bun test path/to/focused.test.ts
"$HOME/.local/bin/slopestyle-heavy" --label "commit hooks" -- git commit -m "..."
```

Use the wrapper for repository-wide lint, typecheck, build, browser, end-to-end, and worker-pool commands. Nested wrapper calls reuse the active owner's token; inherited tokens stop bypassing the lock after their owner exits. CI remains responsible for full suites unless repository guidance or a named risk requires local proof.

## Development

Use a separate checkout:

```bash
git clone git@github.com:kristofferremback/slopestyle.git "$HOME/dev/slopestyle"
cd "$HOME/dev/slopestyle"
```

Repository layout:

- `agents/`: shared global guidance loaded by Pi, Claude Code, and Codex, with host-selected `slots/`. Hermes Agent gets skills only, so its `SOUL.md` stays its own.
- `hosts.json`: registered machines and restrictions for managed skills, subagents, and guidance slots
- `skills/`: canonical Slop(e)style skills and their target manifest. Hermes Agent skills install under `$HERMES_HOME/skills`, or `~/.hermes/skills` when `HERMES_HOME` is unset.
- `subagents/`: generated Claude Code subagent definitions, one per model and effort
- `scripts/install.ts`: safe runtime installation
- `scripts/heavy-check.ts`: user-wide serialization for resource-heavy local commands
- `scripts/sync.ts`: validated mirror synchronization
- `scripts/schedule-sync.ts`: Linux and macOS scheduler management
- `scripts/check.ts`: source and installed-state validation
- `scripts/ports.ts`: persistent local and Tailscale port allocation
- `scripts/subagents.ts`: regenerate `subagents/` from the matrix in `scripts/lib/subagents.ts`
- `scripts/lib/`: shared TypeScript primitives
- `scripts/*.sh`: compatibility handoff only; no workflow logic
- `tests/`: synchronization and port allocation integration tests

Install pinned development dependencies and validate changes with:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run check
bun test
```

GitHub Actions runs the same commands on Linux and macOS. Run `./scripts/check.ts --installed` from the stable runtime when checking active installation.

Unmodified vendor skills remain external dependencies. Patched skills live here as managed local forks with pinned provenance and a `PATCH.md` explaining every intentional delta. Seer stays a small pointer to its hosted skill.

## Thread communication

Inside T3 Code, use its native thread tools to find conversations, read context, and send authorized messages. The [t3code-context skill](skills/t3code-context/SKILL.md) also provides a read-only local thread reader.

## Local work service

`bun scripts/work.ts serve --config /absolute/private/work.json` runs one loopback service. GitHub reads the existing PR watcher's status API. Slack uses verified ChatGPT managed reads and explicitly followed threads. Collection continues while T3 is closed. `poll` collects once without dispatching. The service never owns PR review automation or starts implementation work.

Keep configuration and SQLite state outside this public repository. This synthetic example uses absolute paths that must be replaced locally:

```json
{
  "statePath": "/private/work/state.sqlite",
  "watcherUrl": "http://127.0.0.1:43100",
  "promptRoot": "/opt/slopestyle/prompts/work",
  "skillRoot": "/opt/slopestyle/skills",
  "poll": { "githubMs": 60000, "slackMs": 300000 },
  "slack": {
    "email": "person@example.com",
    "workspace": "TEXAMPLE",
    "user": "UEXAMPLE",
    "discoveryQuery": "to:me",
    "codexPath": "/opt/bin/codex"
  },
  "t3": {
    "modulePath": "/opt/pr-watcher/t3-client.ts",
    "configPath": "/private/pr-watcher/config.json",
    "threadId": "configured-existing-thread",
    "projectId": "configured-existing-project"
  },
  "schedule": { "time": "08:00", "timezone": "Europe/Stockholm", "weekdays": [1, 2, 3, 4, 5] }
}
```

Use a distinct `statePath` when configuring a different GitHub or Slack source identity; a state file belongs to one source identity.

Slack and T3 are optional. T3 reuses the configured module's `withT3Client`, reads `t3Wake.baseDir` and `t3Wake.appPath` from the watcher's private config, and overrides its target with this service's explicit thread/project. Delivery requires ChatGPT login and an existing Codex thread. Busy or snoozed targets defer delivery. No credentials are read from disk by this service.

The weekday schedule follows the configured timezone through daylight saving changes and catches up after 08:00 on the same day. One undelivered morning run survives restarts and subsequent days. Prompts and referenced workflow Markdown reload while preparation is pending, then freeze before the first delivery attempt. Retries retain the exact prompt, turn request, and command/message ID. Dispatched runs remain visible until explicit completion. An uncompleted dispatched run does not prevent the next day's report, and its changes remain unacknowledged.

Commands all require `--config PATH`: `status`, `prompts TYPE`, `prepare TYPE`, `complete ID`, `follow CHANNEL TS`, and `unfollow CHANNEL TS`. Prompt types are `morning`, `pr-triage`, and `slack-follow-up`. `prepare` snapshots instructions without waking T3. `complete` acknowledges the run's captured change sequence. The default port uses `slopestyle-ports show/claim --app slopestyle-work`; `serve --port N` overrides it. Preparation outside a running service uses the allocated default port in the handoff.

The installer links `slopestyle-work` alongside `slopestyle-usage`. `slopestyle-work service install --config /absolute/private/work.json` manages a login-session LaunchAgent or systemd user service. Install/refresh validate configuration and require the stable runtime checkout. A private file at `~/.local/state/slopestyle/work-service-config-path` remembers only the config path, with mode 0600. `service refresh` reuses that path; an explicit `--config PATH` replaces it after a successful refresh. Sync refreshes an already installed work service without activating an uninstalled one. `service status` and `service uninstall` work without configuration, including after its file has disappeared. Installation is an explicit rollout action, separate from running or testing the source. macOS logs go to `~/.local/state/slopestyle/work.log`; Linux logs use `journalctl --user -u slopestyle-work.service`.

Local API:

- `GET /api/status`: source records, independent source health, followed threads, latest sequence, bounded run summaries, and runtime delivery gap.
- `GET /api/changes?consumer=NAME&after=N&limit=N&through=N`: read changes without consuming them. Omit `after` to use that consumer's cursor. `nextCursor` advances only through returned facts, capped at stored sequence. `through` optionally bounds a run's captured sequence.
- `POST /api/ack` with `{ "consumer": "NAME", "expected": 0, "through": 1 }`: compare-and-swap acknowledgement, returning 409 if another reader advanced the cursor.
- `GET /api/prompts/TYPE` and `GET /api/runs/ID`: inspect exact instruction bundles, source paths, hashes, and run state.
- `POST /api/follow` or `/api/unfollow` with `{ "channel": "CEXAMPLE", "rootTs": "1700000000.000001" }`: change explicit Slack thread subscriptions.
- `POST /api/refresh` with `{}`: collect sources. `POST /api/prepare` with `{ "type": "morning" }`: prepare without dispatch.
- `POST /api/runs/ID/complete` with `{}`: explicitly complete a dispatched run and advance only its run consumer.

POST requests require JSON and same-origin browser access. The API binds to loopback, rejects foreign Host/Origin headers, exposes no CORS permission, and returns sanitized errors. Treat source bodies as untrusted data. Missing source reads retain prior evidence and expose a gap rather than claiming fresh coverage.
