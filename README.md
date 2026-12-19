# AI Reels for Claude

Short-form video that performs, right in Claude:

- **Repurpose** a podcast, webinar or talk (up to 60 min) into several captioned 9:16 clips.
- **Trend formats**: proven hooks and scene structures for short-form video.
- **A/B variants**: render 2–4 versions of a reel (hook, cover, length) in one go.
- **Reels from photos** for Instagram Reels, TikTok and YouTube Shorts, with captions and a brand
  end card.
- **Quick edits** of a video you have: trim, cut and reorder, reframe to 9:16, burn in subtitles,
  join clips, add music, clean up sound and colour, add a logo, save still frames (1 credit per edit, frames free).

Every price is shown in credits before anything is spent. New accounts get free credits; no card
needed.

The connector is listed in Claude's connector directory:
[claude.ai/directory/ai-reels](https://claude.ai/directory/ai-reels).

This repository is the Claude plugin: a connector to the hosted AI Reels MCP server
(`https://aireels.co/mcp`) and the skills that teach Claude to use it. The rendering engine runs on
AI Reels' servers.

## Install

**Claude Code / paid Claude plans**

```bash
claude plugin marketplace add ai-reels/ai-reels-marketplace
claude plugin install ai-reels@ai-reels-marketplace
```

Then sign in: in Claude Code run `/mcp`, pick `ai-reels` and authenticate; in claude.ai or Claude
Desktop open *Settings → Connectors* and click *Connect* next to AI Reels.

**Free Claude plan**

1. Open [AI Reels in Claude's connector directory](https://claude.ai/directory/ai-reels) and click
   *Connect* (or *Settings → Connectors → Add custom connector*, URL `https://aireels.co/mcp`).
2. Download the skill ZIPs from the [latest release](https://github.com/ai-reels/ai-reels-marketplace/releases/latest)
   and upload them in *Settings → Capabilities → Skills*.

Step-by-step guide: https://aireels.co/connect

**Other MCP clients**

Any client that supports remote MCP servers with OAuth (Streamable HTTP, OAuth 2.1 with PKCE and
dynamic client registration):

```json
{
  "mcpServers": {
    "ai-reels": { "type": "http", "url": "https://aireels.co/mcp" }
  }
}
```

Clients without remote servers can go through `mcp-remote`:
`npx -y mcp-remote https://aireels.co/mcp`. Cursor, Grok Build and Codex have their own plugin:
[ai-reels/ai-reels-plugins](https://github.com/ai-reels/ai-reels-plugins). Setup notes for AI
agents (Cline and others): [llms-install.md](llms-install.md). Developer reference:
https://aireels.co/docs/mcp

## Skills

| Skill | Use it for |
|---|---|
| `ai-reels` | Router: general requests, account, credits, library |
| `ai-reels-setup` | Connecting, signing in, out of credits |
| `ai-reels-plan-reel` | Hook, storyboard, captions before rendering (free) |
| `ai-reels-create-reel` | A finished reel, from photos to MP4 |
| `ai-reels-repurpose` | Captioned clips from a podcast, webinar or long video |
| `ai-reels-edit-video` | Trim, cut and reorder, reframe, subtitles, join clips, music, cleaner sound and colour, logo, still frames |
| `ai-reels-trends` | A reel in a format that works now |
| `ai-reels-variants` | A/B variants of hooks, covers and lengths |

## Development

```bash
node scripts/validate-skills.mjs          # frontmatter, names, versions
claude plugin validate ./plugins/ai-reels # plugin manifest
claude plugin validate .                  # marketplace manifest
scripts/version-sync.sh 0.2.0             # bump the version everywhere
scripts/build-skill-zips.sh               # dist/*.zip for the free-plan path
```

Try a local server: `claude mcp add --transport http ai-reels-dev http://localhost:4000/mcp`.

## License

Apache-2.0. See [LICENSE](LICENSE). Privacy: https://aireels.co/privacy · Terms: https://aireels.co/terms
