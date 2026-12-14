---
name: amplitude-analytics
description: "Answer product questions from Amplitude: event counts, funnels, retention, charts and user lookups, through Amplitude's MCP server. Use when the person asks how a feature is used, how many users did something, or for an Amplitude chart."
---

# Amplitude

Amplitude's hosted MCP server comes in two regions: `amplitude` (`https://mcp.amplitude.com/mcp`) and `amplitude-eu` (`https://mcp.eu.amplitude.com/mcp`) for organisations whose data is in the EU. The person signs in to the one their organisation uses with their Amplitude account, through the server's own sign-in; the other can be turned off. Never ask for API keys.

1. **Find the exact event names.** Search events and properties before querying: a misspelled event returns nothing rather than an error. When several look alike (`Sign Up`, `signup_completed`), ask or check which one the existing charts use.
2. **Reuse charts and dashboards.** Search saved charts first; an existing chart already has the right filters and definitions. Link it in the answer.
3. **Say what you measured.** Give the metric (uniques or totals), the date range, the interval and any filters with every number, and round sensibly. Compare to the previous period when it helps.
4. **Funnels and retention.** Name the steps in order and the conversion window. Note when a step's event changed name or started recently, which can make a drop look real.
5. **People's data.** Look up individual users only when the person asks for a specific user, and don't copy personal data into files or pull requests.
6. Creating or changing charts, dashboards or cohorts asks the person first.
7. Amplitude's own `analyze-chart` skill comes with this plugin. Follow it to explain why a chart moved.
