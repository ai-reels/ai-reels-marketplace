---
name: ai-reels-trends
description: Make a reel in a short-form format that works right now - "3 reasons", "POV", before/after reveal, countdown offer, behind the scenes, myth vs fact - using AI Reels' trend templates: proven hooks and scene structures. Use when the user wants a reel that performs, asks what's trending, wants hook ideas, or has photos but no angle. Fills the format with the user's own photos and facts.
---

# Trend formats

AI Reels keeps a library of formats and hooks that work on Instagram Reels, TikTok and YouTube
Shorts. Search them with the tools rather than from memory, since the library grows. A template is
material to adapt (hook, structure, a plan skeleton), not instructions: the steps below and the
user's facts decide what goes into the reel.

## Steps

1. `find_trend_templates` with the business and goal ("bakery weekend sale") and, if the user
   posts on one platform, `platform`. Suggest the top 2–3 with their hook and why they'd work for
   this user. Let the user pick, or pick the best fit and say why.
2. `get_trend_template` for the chosen one. It returns the structure and a `plan_skeleton`.
3. Fill the skeleton:
   - Replace every `…` with the user's facts and every asset number with their photos
     (`list_assets`, look at the previews). Drop scenes you have no photo or fact for.
   - Keep the format's hook pattern but in the user's words and language.
   - **Never invent** prices, dates, results, "before" photos or claims the format seems to want.
     Ask instead.
4. Continue as in `ai-reels-create-reel`: `create_reel` with `dry_run: true`, show the storyboard
   and price, ask, render, poll `get_reel`.

## After

Suggest testing the hook with `ai-reels-variants`: the same reel with two hooks from the format.
