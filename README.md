# Showrunner MCP

Use your [Showrunner](https://www.showrunner.nyc) workspace from Claude, Gemini CLI and any other
MCP client: search and read chats, notes, tasks, files and transcripts, and send messages, write
notes and manage tasks as you.

The server is remote, at `https://api.typo.inc/mcp/me` (Streamable HTTP). It signs in with OAuth in
your browser, so there's no token or API key to set up. Full setup guide for every app:
https://www.showrunner.nyc/mcp

## Claude Code plugin

```
/plugin marketplace add Bylines/showrunner-mcp
/plugin install showrunner@showrunner
```

Then run `/mcp` and choose Showrunner to sign in. The plugin adds the server and a `showrunner`
skill with usage guidance.

## Gemini CLI extension

```
gemini extensions install https://github.com/Bylines/showrunner-mcp
```

Then run `/mcp auth showrunner` to sign in.

## Disconnecting

Removing the plugin or extension only forgets the server on that computer. To end access, disconnect
the app in Showrunner under Settings › Agents › Showrunner MCP.

## Support

team@typo.inc · [Privacy policy](https://www.showrunner.nyc/privacy) · [Terms](https://www.showrunner.nyc/terms-of-service)
