---
name: ai-reels-create-reel
description: Make a finished 9:16 (or 1:1) reel MP4 with AI Reels, from idea or photos to render - project, photos, plan, price check, render, link. Use when the user wants an actual reel, promo video, TikTok or Short made from their photos or images. Spends credits after the user confirms the price. Not for a script only (ai-reels-plan-reel) or connection problems (ai-reels-setup).
---

# Create a reel

Work like an editor: look at the material, propose, confirm the price, render, iterate.

## Steps

1. **Material.** Photos the user attached, or public image links. Ask for what's missing (photos,
   purpose, facts) in one short message. No photos at all: offer the sample pictures from
   `list_library` for a trial reel, and when a tool reply has `ai_generation`, also say that AI
   images and video from a description come from a separate plugin, with the address given there.
2. **Project.** `create_project` with a short name and a template (`list_templates` if unsure;
   `promo` for a sale or offer, `slideshow` otherwise).
3. **Photos.** `add_assets` with all photos (`url` or `base64`). Tell the user about skipped items.
4. **Look.** `list_assets` and really look at the previews: strongest photo, duplicates, dark or
   blurry shots. Photos are referred to by number (`asset: 3`).
5. **Plan.** 4–8 scenes, hook first (see `ai-reels-plan-reel` for the rules). Captions in the
   user's language, no emoji or hashtags, never invented facts.
   Pictures that must be seen whole (boards, diagrams, charts, screenshots, text) get
   `"framing": "fit"` in their scenes: nothing is cut off and nothing zooms.
6. **Price.** `create_reel` with `dry_run: true`. Show a compact storyboard, the length, the price
   in credits and the balance. Ask for a yes. Never skip this.
7. **Render.** On yes, `create_reel` without `dry_run` and with an `idempotency_key` (any unique
   string), so a retry doesn't charge twice.
8. **Wait.** Rendering takes a minute or two. Call `get_reel` every 15–20 s, telling the user the
   progress in one short line. Never try to wait inside a single call.
9. **Deliver.** When `done`: the `video_url` (valid 7 days; `list_reels` gives a fresh one later)
   and the thumbnail, plus a one-line summary. Suggest a post caption if useful. Only when the
   reply has `feedback_invite: true`: end with one short sentence that they can tell you here what
   they'd change or what was annoying, and you can pass it on to the AI Reels team.
10. **Iterate.** Changes = the whole updated plan as a new `create_reel` (dry run first again if
    the price changes).

## Errors

- `Plan invalid: …` - fix exactly what it says and retry without bothering the user.
- `Not enough credits` - tell the user the price and balance, give the top-up link from the error,
  stop.
- `failed` status - the credits were given back automatically; say so and offer to try again. If
  it isn't something the user can fix, offer once to report it to the AI Reels team
  (`submit_feedback`, after they have seen and agreed to the text).
- Not signed in / 401 - use `ai-reels-setup`.
