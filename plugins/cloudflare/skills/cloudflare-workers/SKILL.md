---
name: cloudflare-workers
description: "Build, deploy and inspect Cloudflare Workers (with static assets, D1, KV, R2 and Queues) through Wrangler, and manage the account through Cloudflare's MCP server. Use when the project has wrangler.toml or wrangler.json(c), or the person asks for Cloudflare."
---

# Cloudflare Workers

Run Wrangler through `platform_cli` with `platform: "cloudflare"`, signed in with the API token and account ID on the Cloudflare connector in Customize → Connectors. Never run `wrangler` in a shell yourself, pass a token, or run `wrangler login`. Reads (`whoami`, `deployments list`, `versions list`, `d1 list`, `kv namespace list`, `r2 bucket list`, `secret list`) run straight away; anything else asks the person, and a production deploy asks with its own card.

1. **After Deliver, Ramu deploys for you.** With a deploy stage `"target": "cloudflare"` under `deliver.after` in `ramu.json`, `preview` uploads a new version without sending it traffic (`wrangler versions upload`) and `production` deploys it (`wrangler deploy`). A failed production deploy rolls back to the previous version from its card.
2. **Config.** `wrangler.jsonc` (or `wrangler.toml`) names the Worker, its `main` script, `compatibility_date`, `assets.directory` for a static site, and bindings (`d1_databases`, `kv_namespaces`, `r2_buckets`, `queues`). Keep IDs in the config and secrets out of it.
3. **Deploy by hand.** `["versions", "upload", "--message", "<why>"]` for a preview version, `["deploy", "--message", "<why>"]` for production. Then `["deployments", "list"]` shows which version serves traffic.
4. **Data.** `["d1", "migrations", "apply", "<db>", "--remote"]` applies migrations (asks first; say which database). `["d1", "execute", "<db>", "--remote", "--command", "SELECT …"]` queries it (asks first, as it can write).
5. **Secrets.** `["secret", "put", "NAME"]` asks first and reads the value from the person; list names with `["secret", "list"]`. Never echo a value.
6. **Rollback.** `["rollback", "--message", "<why>"]` returns production to the version before the latest (asks first).
7. **Cloudflare's MCP servers.** `cloudflare` (signed in with the same token) reaches the rest of the account: DNS, zones, Workers settings, analytics. `cloudflare-docs` searches Cloudflare's documentation; read it before using a product you don't know well.
8. Cloudflare's own `wrangler` and `workers-best-practices` skills come with this plugin. Follow their references, but run every Wrangler command they give through `platform_cli` as above.
