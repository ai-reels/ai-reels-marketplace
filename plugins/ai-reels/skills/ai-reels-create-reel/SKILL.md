---
name: ai-reels-create-reel
description: Make a finished 9:16 (or 1:1) reel MP4 with AI Reels, from idea or photos to render - project, photos, plan, price check, render, link. Use when the user wants an actual reel, promo video, TikTok or Short made from their photos or images. Spends credits after the user confirms the price. Not for a script only (ai-reels-plan-reel) or connection problems (ai-reels-setup).
---

# Create a reel

Work like an editor: look at the material, propose, confirm the price, render, iterate.

## Steps

1. **Workflow.** `find_workflows` with the request, then `get_workflow`; follow it. The steps below
   are the usual path.
2. **Material.** Photos the user attached, or public image links. Ask for what's missing (photos,
   purpose, facts) in one short message.
3. **Project.** `create_project` with a short name and a template (`list_templates` if unsure;
   `promo` for a sale or offer, `slideshow` otherwise).
4. **Photos.** `add_assets` with all photos (`url` or `base64`). Tell the user about skipped items.
5. **Look.** `list_assets` and really look at the previews: strongest photo, duplicates, dark or
   blurry shots. Photos are referred to by number (`asset: 3`).
6. **Plan.** 4–8 scenes, hook first (see `ai-reels-plan-reel` for the rules). Captions in the
   user's language, no emoji or hashtags, never invented facts.
7. **Price.** `create_reel` with `dry_run: true`. Show a compact storyboard, the length, the price
   in credits and the balance. Ask for a yes. Never skip this.
8. **Render.** On yes, `create_reel` without `dry_run` and with an `idempotency_key` (any unique
   string), so a retry doesn't charge twice.
9. **Wait.** Rendering takes a minute or two. Call `get_reel` every 15–20 s, telling the user the
   progress in one short line. Never try to wait inside a single call.
10. **Deliver.** When `done`: the `video_url` (valid 7 days; `list_reels` gives a fresh one later)
    and the thumbnail, plus a one-line summary. Suggest a post caption if useful.
11. **Iterate.** Changes = the whole updated plan as a new `create_reel` (dry run first again if
    the price changes).

## Errors

- `Plan invalid: …` - fix exactly what it says and retry without bothering the user.
- `Not enough credits` - tell the user the price and balance, give the top-up link from the error,
  stop.
- `failed` status - the credits were given back automatically; say so and offer to try again.
- Not signed in / 401 - use `ai-reels-setup`.
