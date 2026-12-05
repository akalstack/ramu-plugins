---
name: shortcut-issues
description: "Work on a Shortcut story from Ramu. Use when a thread was started from a Shortcut story in Work → Issues, or the person asks about their Shortcut stories."
---

# Shortcut stories in Ramu

This plugin lists the open Shortcut stories you own in Ramu's Work → Issues, read with the API token and mention name saved on its card in Settings → Plugins. A thread started from a story gets the story's title, link and description in its brief, and once the thread opens a pull request Ramu asks in the thread before adding a comment with the pull request's link to the story.

- The story's number is its key in Work → Issues, and its link opens it in Shortcut.
- Ramu reads Shortcut and writes the link itself. Never ask for the token or call Shortcut's API with it yourself.
- To change a story beyond the link (its state, owners or estimate), tell the person what to change, or use Shortcut's own MCP server if they added it.
