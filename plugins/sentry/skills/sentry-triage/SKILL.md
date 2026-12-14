---
name: sentry-triage
description: "Find, read and fix Sentry issues: stack traces mapped to the code, releases, and what regressed. Use when the person mentions an error from Sentry, pastes a Sentry link, or asks what's breaking in production."
---

# Sentry triage

Two ways in, both read-only until the person asks for more:

- **Sentry's MCP server** (`sentry`), signed in with the person's Sentry account: search issues in plain words, open an issue with its latest event and stack trace, and use Seer's analysis when the person's plan has it.
- **The sentry CLI** through `platform_cli` with `platform: "sentry"`, signed in with the auth token on the Sentry connector in Customize → Connectors: `["issue", "list"]`, `["issue", "view", "<id>"]`, `["release", "list"]`, `["project", "list"]` run straight away. Never run `sentry` in a shell or pass a token yourself.

1. **Start from the issue.** For a link or ID, open the issue and its latest event. Note the release, environment, how many users and events, and when it was first and last seen.
2. **Map the stack to this checkout.** Take the top in-app frames, open those files at those lines, and check the code matches the release (it may have changed since). Read the breadcrumbs and tags before guessing a cause.
3. **Reproduce, then fix.** Write a failing test from the event's inputs when you can, then fix the cause, not the symptom. Say in the pull request which Sentry issue it fixes and link it.
4. **Don't change Sentry on your own.** Resolving, ignoring, assigning or deleting issues, and creating releases, ask the person first. `Fixes <SHORT-ID>` in a commit message resolves the issue when the release ships, if the project has Sentry's commit integration.
5. **Releases.** When the project uploads source maps or creates releases in CI, read that setup before changing it; `["release", "list"]` shows what Sentry knows.
6. Sentry's own `sentry-debug-issue` skill comes with this plugin. Follow it for one issue's investigation; the approval rules above still apply.
