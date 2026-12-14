---
name: vercel-deploy
description: "Deploy a project to Vercel and check its deployments, logs, domains and environment variables with the Vercel CLI. Use when the project has vercel.json or .vercel, or the person asks to deploy or debug on Vercel."
---

# Deploying to Vercel

Run the Vercel CLI through `platform_cli` with `platform: "vercel"`, signed in with the token on the Vercel connector in Customize → Connectors. Never run `vercel` in a shell yourself, pass `--token`, or run `vercel login`. Reads (`whoami`, `ls`, `inspect`, `logs`, `env ls`, `domains ls`) run straight away; anything else asks the person, and a production deploy asks with its own card.

1. **After Deliver, Ramu deploys for you.** When the project's `ramu.json` has a deploy stage with `"target": "vercel"` under `deliver.after`, each landed commit is deployed to preview or production and health-checked, and a failed production deploy can be rolled back from its card. Suggest adding it when the person deploys by hand often:

   ```json
   { "deliver": { "after": [{ "target": "vercel", "env": "preview" }, { "target": "vercel", "env": "production", "approve": true }] } }
   ```

2. **Link first.** `["ls"]` shows recent deployments the token reaches. A folder without `.vercel/` isn't linked: `["link", "--yes", "--project", "<name>"]` (asks first) links it; commit nothing from `.vercel/`.
3. **Preview, then production.** `["deploy", "--yes"]` makes a preview and prints its address. Check it (open it, or `["inspect", "<url>"]` and `["logs", "<url>"]`) before `["deploy", "--prod", "--yes"]`.
4. **Environment variables.** `["env", "ls"]` lists names per environment. `["env", "add", "NAME", "production"]` asks first; never echo a value or write one into the repository, and don't run `env pull` into a tracked file.
5. **When a deploy fails,** read the build output it printed, then `["inspect", "<url>", "--logs"]`. Fix the cause in the code; a production rollback is `["rollback", "<deployment url>"]` (asks first).
6. Vercel's MCP server (`vercel`) reads projects, deployments and docs without a project folder. Some clients can't sign in to it yet; the CLI does everything above without it.
7. Vercel's own `vercel-cli` skill comes with this plugin. Follow its references, but run every `vercel` command it gives through `platform_cli` as above, and don't install the CLI or sign in yourself.
