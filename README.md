# Ramu plugins

The index of plugins for [Ramu](https://getramu.dev). One install adds a service's connectors, skills, MCP servers, safe CLI commands, routine templates and deploy targets for every agent provider. Browse them in Ramu under **Customize → Browse**, or at [getramu.dev/plugins](https://getramu.dev/plugins).

`.claude-plugin/marketplace.json` lists every plugin: official ones by their folder here, others by repository and pinned commit. The same file works as a Claude Code marketplace:

```sh
claude plugin marketplace add akalstack/ramu-plugins
```

## Ramu official

Akalstack maintains these plugins in [`plugins/`](plugins), signs them with its key, and Ramu shows them as **Ramu official**:

| Plugin | Category | Adds |
| --- | --- | --- |
| [fly-cli](plugins/fly-cli) | Deploy | A Fly.io connector, flyctl through `platform_cli` (reads run without asking) and a deploy skill |
| [vercel](plugins/vercel) | Deploy | A Vercel connector, the Vercel CLI, a **Vercel** deploy target for `deliver.after` (preview and production, with rollback), Vercel's MCP server and a deploy skill |
| [cloudflare](plugins/cloudflare) | Deploy | A Cloudflare connector, Wrangler, a **Cloudflare** deploy target for `deliver.after` (versions upload for preview, deploy for production, with rollback), Cloudflare's API and docs MCP servers and a Workers skill |
| [sentry](plugins/sentry) | Monitoring | A Sentry connector, the sentry CLI, Sentry's hosted MCP server, a triage skill and a **Morning Sentry triage** routine template |
| [grafana-data](plugins/grafana-data) | Monitoring | Grafana's hosted MCP server for Grafana Cloud and `mcp-grafana` for any Grafana, and a skill for metrics, logs and alerts |
| [amplitude-data](plugins/amplitude-data) | Data | Amplitude's hosted MCP server (US and EU) and a product analytics skill |
| [slack](plugins/slack) | Productivity | A Slack connector signed in through your workspace's own Slack app, Slack's MCP server, a skill and a **Post my standup to Slack** routine template |
| [notion](plugins/notion) | Productivity | Notion's hosted MCP server, a skill and a **Weekly changelog to Notion** routine template |
| [figma](plugins/figma) | Design | Figma's remote MCP server and a design-to-code skill |
| [higgsfield-media](plugins/higgsfield-media) | Media | Higgsfield's hosted MCP server for video, images, speech, music and sound effects, and a skill for its tools and credits |
| [meshy](plugins/meshy) | Media | Meshy's hosted MCP server and a game assets skill |
| [tripo](plugins/tripo) | Media | Tripo's MCP tools from `tripo-cli` and a game assets skill |
| [godot](plugins/godot) | Development | The `godot` command through `platform_cli` (checks run without asking, exports ask) and a Godot projects skill |

[salesforce-data](plugins/salesforce-data) is kept but unlisted until Salesforce's hosted MCP servers can be added by a plugin; see its [note](plugins/salesforce-data/NOTE.md).

GitHub, GitLab and Bitbucket have no plugins: Ramu's Git hosting already covers them.

Every plugin passes `ramu plugin check`, which prints the permissions Ramu asks for before installing it: connectors and the secrets they keep, MCP servers, network domains, commands that run without asking, deploy targets, skills and routine templates.

## Community plugins

Plugins from other authors stay in their own repositories. Their entries here pin a commit signed by the author's key, and Ramu lists them as **Community** until a maintainer reviews them, then as **Verified**. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Adding a plugin

Open a pull request that adds one entry to `.claude-plugin/marketplace.json`; see [CONTRIBUTING.md](CONTRIBUTING.md). Start a new plugin from [akalstack/ramu-plugin-template](https://github.com/akalstack/ramu-plugin-template) or with `ramu plugin new <name>`.

## Signatures

Every commit in this repository is signed with Akalstack's key, which ships in Ramu: a clone whose commit that key did not sign is refused before anything in it is read. A plugin in its own repository names its author's signing key in its entry, and Ramu installs only a pinned commit signed by that key.
