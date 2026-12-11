---
name: ai-reels-setup
description: Get AI Reels working in Claude - first run, signing in, the ai-reels tools missing, 401 or "not signed in" errors, and running out of credits. Use when AI Reels tools aren't available or fail on auth or balance. Not for making or planning a reel (use ai-reels-create-reel or ai-reels-plan-reel).
---

# AI Reels setup

## Are the tools there?

The AI Reels tools are `create_project`, `add_assets`, `create_reel`, `get_reel`, `get_balance` and
others from the `ai-reels` connector. If none are available, the connector isn't signed in yet.

## Sign in

Ask the user to connect AI Reels in Claude's connector settings and sign in with their AI Reels
account (Google or email), then allow access. A new account starts with free credits, no card
needed.

## Errors

- **401 / not signed in / token expired:** ask the user to disconnect and connect AI Reels again in
  Claude's connector settings.
- **"Not enough credits":** tell the user the price and their balance from the error, and that
  credits are added in their AI Reels account. Don't retry until they've added credits.
- **The user disconnected Claude** in their AI Reels account settings: they need to connect again.

After signing in, call `get_balance` to confirm it works and show the user their credits.
