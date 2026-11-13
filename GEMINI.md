
# Showrunner

The `showrunner` MCP server reaches the person's Showrunner workspace. Its `instructions`, sent
when it connects, say how each tool is used; follow them.

- When it matters which workspace or person you act as, call `describe_access` first. One
  connection reaches one workspace; to use another, the person signs in again and picks it.
- If the server shows as needing sign-in, ask the person to run
  `/mcp auth showrunner`. Never ask them for a token or password.
- If a tool is missing for what the person wants, say so plainly rather than working around it.
- Setup and troubleshooting: https://www.showrunner.nyc/mcp
