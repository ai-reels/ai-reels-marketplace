# Installing the AI Reels MCP server

Instructions for AI agents (Cline, Roo Code, Windsurf and others) that set up MCP servers.

AI Reels is a **hosted remote MCP server**. There is nothing to clone, build or run, and no API key:
the user signs in with OAuth in the browser the first time a tool is used.

- Server URL: `https://aireels.co/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.1 with PKCE and dynamic client registration (the client registers itself)

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "ai-reels": {
      "type": "streamableHttp",
      "url": "https://aireels.co/mcp"
    }
  }
}
```

Then ask the user to sign in when Cline opens the AI Reels sign-in page (an AI Reels account with
Google or email; new accounts get free credits, no card needed).

## Other clients

Clients with remote servers:

```json
{
  "mcpServers": {
    "ai-reels": { "type": "http", "url": "https://aireels.co/mcp" }
  }
}
```

Clients that only run local (stdio) servers can bridge through `mcp-remote`, which opens the
sign-in page itself (needs Node.js):

```json
{
  "mcpServers": {
    "ai-reels": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://aireels.co/mcp"]
    }
  }
}
```

## Check that it works

Call `get_balance`. It returns the user's credits and the price of each action. If it fails with
an auth error, the user hasn't finished signing in yet.

## Using it

- Tools that spend credits (`create_reel`, `create_variants`, `import_video`, `create_clips`) take
  `dry_run: true` to show the price first; the video edits cost 1 credit each. Show the user the
  price and get their OK before the real call.
- Renders take a minute or two; `get_reel` reports the status and, when done, the MP4 link.
- `find_workflows` and `get_workflow` give step-by-step guides for the common tasks.

Developer reference: https://aireels.co/docs/mcp
