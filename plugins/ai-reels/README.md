# ai-reels

Claude plugin for [AI Reels](https://aireels.co): vertical reels for Instagram Reels, TikTok and
YouTube Shorts from your photos or a long video, plus simple edits of a video you have.

- **Connector:** `.mcp.json` points at `https://aireels.co/mcp` (Streamable HTTP, OAuth sign-in).
- **Skills:** `ai-reels` (router), `ai-reels-setup`, `ai-reels-plan-reel`, `ai-reels-create-reel`,
  `ai-reels-repurpose`, `ai-reels-trends`, `ai-reels-variants`, `ai-reels-edit-video`.

After installing, sign in under *Connectors* (claude.ai, Desktop) or `/mcp` (Claude Code). New
accounts get free credits. Every reel shows its price before anything is spent; a failed render
gives its credits back.

Install in Claude Code:

```
/plugin install ai-reels --marketplace ai-reels/ai-reels-marketplace
```

Support: hello@aireels.co · Privacy: https://aireels.co/privacy · Terms: https://aireels.co/terms
