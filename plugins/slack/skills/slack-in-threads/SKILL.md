---
name: slack-in-threads
description: "Search, read and post in Slack as the person through Slack's MCP server. Use when a task needs what was said in Slack (a decision, a bug report, a thread with context) or asks to post an update there."
---

# Slack

Slack's MCP server is connected as `slack`, signed in as the person through their workspace's own Slack app on the Slack connector in Customize → Connectors. Never ask for a token. If the tools say the sign-in is missing, tell the person to sign in there.

1. **Find before you read.** Search first (`search:read.*` tools) with the words the person would have used, a channel (`in:#channel`), a person (`from:@name`) or a date (`after:2026-12-01`). Then read the thread the hit belongs to, not only the message, so you have the replies.
2. **Quote and link.** When you use something from Slack, say who said it and when, and link the message. Don't paste long private conversations into files or pull requests; summarise and link.
3. **Posting speaks for the person.** Every message goes out under their name. Draft it, show it, and post only after they confirm, in the channel or thread they chose. Reply in the thread when answering one. Keep it short; put long output in a file, canvas or pull request and link it.
4. **Private places stay private.** Read direct messages and private channels only when the person asked for them by name, and never move what's in them into a public channel.
5. Slack's tools also read users, files and canvases. Use them to put names to user IDs and to open a file someone shared.
