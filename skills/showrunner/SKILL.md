---
name: showrunner
description: Use when the person mentions Showrunner or asks about their team's chats, notes, tasks, files or transcripts there, or asks you to send a message, write a note or update a task in Showrunner.
---

# Showrunner

The `showrunner` MCP server reaches the person's Showrunner workspace. Its `instructions`, sent
when it connects, say how each tool is used; follow them.

- When it matters which workspace or person you act as, call `describe_access` first. One
  connection reaches one workspace; to use another, the person signs in again and picks it.
- If the server shows as needing sign-in, ask the person to sign in (`/mcp` in Claude Code, or
  Connect in Claude's connector settings). Never ask them for a token or password.
- If a tool is missing for what the person wants, say so plainly rather than working around it.
- Setup and troubleshooting: https://www.showrunner.nyc/mcp
