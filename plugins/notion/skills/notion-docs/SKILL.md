---
name: notion-docs
description: "Search, read and write Notion pages and databases through Notion's MCP server. Use when a task needs a spec, notes or a decision kept in Notion, or the person asks to write something to Notion."
---

# Notion

Notion's hosted MCP server is connected as `notion`, signed in with the person's Notion account through the server's own sign-in (Customize → MCP servers in Ramu, `/mcp` in Claude Code). It reaches only the pages the person shared with it. Never ask for a token.

1. **Search, then fetch.** Search with the words the page would use, then fetch the page you need and read it in full. If nothing turns up, ask whether the page is shared with the integration, rather than guessing.
2. **Cite.** When a spec or decision from Notion shapes your work, name the page and link it in your reply or pull request.
3. **Writing changes the team's docs.** Draft new pages and edits, show them, and write only after the person confirms. Add to a page rather than rewriting it, and never delete pages or database rows unless asked by name.
4. **Databases.** Read a database's properties before adding a row, and fill them with the values it already uses (status names, people, dates) instead of inventing new ones.
5. Keep Notion's Markdown simple: headings, lists, checkboxes, code blocks and links all come through; complex layouts may not.
6. Notion's own knowledge capture and meeting preparation skills come with this plugin. Follow them for those tasks; the confirmation rules above still apply.
