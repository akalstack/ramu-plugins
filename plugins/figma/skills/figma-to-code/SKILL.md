---
name: figma-to-code
description: "Build UI from a Figma design with Figma's MCP server: read a frame's design context, variables and screenshot, and match the project's own components. Use when the person shares a Figma link or asks to build or match a design."
---

# Figma to code

Figma's remote MCP server is connected as `figma`, signed in with the person's Figma account through the server's own sign-in. Only clients in Figma's MCP catalog can sign in; if the sign-in fails, Figma's desktop app also serves it at `http://127.0.0.1:3845/mcp` (Dev or Full seat, turned on in the app's Dev Mode), and the person can add that as an MCP server instead.

1. **Start from a link to a frame.** Ask for a link to the exact frame or layer (`?node-id=` in the URL), not the whole file. Large frames cost a lot of context: work one section at a time.
2. **Read before you build.** Get the frame's design context (structure, layout, text), its screenshot, and the variables it uses (colours, spacing, type). Look at the screenshot: the context alone misses visual intent.
3. **Use the project, not the output.** The generated code is a reference. Rebuild it with the project's own components, tokens and styling approach (Tailwind, CSS modules, the design system), and map Figma variables to the project's tokens instead of hard-coding values. Where Code Connect links a Figma component to code, use that component.
4. **Assets.** Download images and icons the frame uses into the project's asset folder; don't hot-link Figma's URLs, which expire.
5. **Check it.** Run the app and compare with the screenshot at the frame's width, then at a phone width. Say what differs on purpose (responsive behaviour, states Figma doesn't show).
6. Writing to the Figma canvas needs a Full seat outside the person's drafts. Change designs only when asked.
