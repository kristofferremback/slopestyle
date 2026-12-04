---
name: beg-for-reviews
description: Use when the user asks to beg for reviews or manage reviewer notification preferences.
---

When Kris asks to beg for reviews, including with `$beg-for-reviews`, send the requests for the PRs in scope. This authorizes composing and sending routine notifications through the applicable routes.

1. Resolve this skill's directory from the loaded `SKILL.md` location. Run `bun <skill-directory>/scripts/preferences.ts --help`, then `bun <skill-directory>/scripts/preferences.ts list` to find saved reviewers and scopes.
2. Match each requested reviewer and work context to a saved preference. A scope is a work context such as a GitHub organization or repository; reuse existing scope/person keys. Use a stable person identifier when known. If several preferences fit and disagree, ask Kris which applies.
3. Complete every available route in the saved preference or current request. If the preference says to skip existing requests, check before sending. Send Slack review requests through `use-slack` and use `use-github` or `use-linear` for GitHub review requests (which may propagate to Linear) or direct Linear actions. If no preference exists, use Slack in a channel like #reviews unless otherwise specified. Report a blocked route before substituting another.
4. Keep Slack messages brief, mention the reviewers, link the PRs, and include agent credit.
5. In your final reply, give each route's confirmed request or message link, the existing request that covers it, or the specific blocker.

One: @user could you :eyes: #1, please? Fixes retries.

Many: @user, could you :eyes: these, please?
- #1 Fixes retries
- #2 Speeds tests

## Preferences

When Kris gives or changes a preference, save it with `set`, which replaces that reviewer's instruction in that scope. Use `delete SCOPE PERSON` to forget it. Store the whole instruction as ordinary text: channels, mentions, GitHub usernames, order, and multiple routes can all live in the string. The current request takes precedence over stored preferences.

Example write with synthetic identities:

```sh
bun <skill-directory>/scripts/preferences.ts set <<'JSON'
{"scope":"github.com/example","person":"github:alex-example","preference":"Request review from alex-example on GitHub so it propagates to Linear, then mention <@U-example> in #reviews on Slack."}
JSON
```

Actual preferences live only in `~/.local/state/slopestyle/beg-for-reviews/preferences.sqlite`, outside Git with private filesystem permissions. They persist until changed or deleted. The helper has JSON input/output and no network access; `--db PATH` selects a scratch database. Keep per-person facts in the database and supported behavior in this skill.
