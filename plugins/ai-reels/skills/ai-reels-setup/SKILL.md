---
name: ai-reels-setup
description: Connect AI Reels to Claude and get it working - first run, signing in, the ai-reels tools missing, 401 or "not signed in" errors, and running out of credits. Use when AI Reels tools aren't available or fail on auth or balance. Not for making or planning a reel (use ai-reels-create-reel or ai-reels-plan-reel).
---

# AI Reels setup

## Are the tools there?

The AI Reels tools are `create_project`, `add_assets`, `create_reel`, `get_reel`,
`get_balance` and others from the `ai-reels` connector. If none are available, the connector isn't
added or isn't signed in.

## Connect

- **Claude Code:** the plugin adds the connector. Open the list of MCP servers, pick `ai-reels`,
  choose *Authenticate* and sign in in the browser.
- **claude.ai or Claude Desktop:** *Settings → Connectors*, click *Connect* next to AI Reels.

Signing in opens AI Reels in the browser: sign in with Google (or email), then click *Allow*. A new
account starts with free credits, no card needed. The AI Reels website has a full connection
guide on its Connect page.

## Errors

- **401 / not signed in / token expired:** reconnect (Claude Code: the MCP server list →
  `ai-reels` → re-authenticate; claude.ai: *Connectors* → *Disconnect* → *Connect*).
- **"Not enough credits":** tell the user the price and balance from the error and give the top-up
  link it contains. Don't retry until they've added credits.
- **The user disconnected Claude** in AI Reels account settings: they need to connect again.

After connecting, call `get_balance` to confirm it works and show the user their credits.
