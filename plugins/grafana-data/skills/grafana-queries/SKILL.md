---
name: grafana-queries
description: "Read metrics, logs, traces and dashboards from Grafana through Grafana's MCP servers. Use when the person asks what a metric is doing, wants to investigate an alert or incident, or needs a PromQL, LogQL or SQL query that runs in Grafana."
---

# Grafana

Two of Grafana's own MCP servers come with this plugin; use whichever one is signed in:

- **`grafana-cloud`** (`https://mcp.grafana.com/mcp`), for Grafana Cloud: signed in with the person's Grafana account through the server's own sign-in. The stack needs Grafana Assistant turned on.
- **`grafana`** (`mcp-grafana`, run with `uvx`), for any Grafana, self-hosted included. It reads `GRAFANA_URL` and `GRAFANA_SERVICE_ACCOUNT_TOKEN`: in Ramu the person saves them on the `grafana` server in Customize → MCP servers (a service account with the Viewer role is enough to read); in Claude Code they come from the environment. It needs `uv` installed.

If neither answers, say which one fits the person's Grafana and where to sign in or add the values. Never ask them to paste a token into the chat.

1. **Find the data source first.** List data sources and use the uid of the right one; search dashboards for an existing panel on the question before writing a query from scratch.
2. **Query narrowly.** Start with a short time range (the last hour or day) and aggregate (`sum by (service) (rate(...[5m]))`, `count_over_time` for logs). Widen only when needed: big ranges and high-cardinality labels are slow and costly.
3. **Show your query.** Quote the PromQL, LogQL or SQL you ran with its time range, so the person can paste it into Grafana, and link the dashboard or Explore view when the tools give one.
4. **Incidents.** For an alert, read the alert rule and its recent state, then the related metrics and logs around when it fired, and line them up with recent deploys in this project's history before suggesting a cause.
5. **Read-only by default.** Creating or changing dashboards, alert rules or annotations asks the person first.
6. Grafana's own `grafana-mcp-tools` skill comes with this plugin and lists what the `grafana` server can do.
