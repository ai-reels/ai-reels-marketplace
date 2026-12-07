# AI Reels for Claude

Short-form video that performs, right in Claude:

- **Repurpose** a podcast, webinar or talk (up to 60 min) into several captioned 9:16 clips.
- **Trend formats**: hooks and structures that work now, kept up to date on the server.
- **A/B variants**: render 2–4 versions of a reel (hook, cover, length) in one go.
- **Reels from photos** for Instagram Reels, TikTok and YouTube Shorts, with captions and a brand
  end card.
- **Quick edits** of a video you have: trim, reframe to 9:16, burn in subtitles, join clips, add
  music, save still frames (1 credit per edit, frames free).

Every price is shown in credits before anything is spent. New accounts get free credits; no card
needed.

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

1. *Settings → Connectors → Add custom connector*, URL `https://aireels.co/mcp`, then *Connect*.
2. Download the skill ZIPs from the [latest release](https://github.com/ai-reels/ai-reels-marketplace/releases/latest)
   and upload them in *Settings → Capabilities → Skills*.

Step-by-step guide: https://aireels.co/connect

## Skills

| Skill | Use it for |
|---|---|
| `ai-reels` | Router: general requests, account, credits, library |
| `ai-reels-setup` | Connecting, signing in, out of credits |
| `ai-reels-plan-reel` | Hook, storyboard, captions before rendering (free) |
| `ai-reels-create-reel` | A finished reel, from photos to MP4 |
| `ai-reels-repurpose` | Captioned clips from a podcast, webinar or long video |
| `ai-reels-edit-video` | Trim, reframe, subtitles, join clips, music, still frames |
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
