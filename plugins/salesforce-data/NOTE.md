# salesforce-data is unlisted

This plugin used to add a Salesforce data source for Ramu dashboards. Ramu no longer has dashboard data sources, and it is left out of the index (`.claude-plugin/marketplace.json`) until it can be rebuilt:

- **Salesforce DX MCP** (`@salesforce/mcp`) reached end of life on 2 November 2026 and its repository is archived.
- **Salesforce's hosted MCP servers** (`https://api.salesforce.com/platform/mcp/v1/{server}`) need a server name, and an External Client App with the `mcp_api` and `refresh_token` scopes, set up in each org. A plugin's MCP server and connector addresses are fixed, so it can't name a server per org yet.

Until then, add the org's hosted MCP server in Customize → MCP servers, with the address from Setup. Salesforce's own `salesforce-development` plugin covers building on Salesforce.
