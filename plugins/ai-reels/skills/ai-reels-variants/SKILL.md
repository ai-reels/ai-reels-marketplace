---
name: ai-reels-variants
description: Make 2-4 A/B variants of a reel to find out what performs - different hooks (title and first caption), covers (which photo opens the reel and becomes the thumbnail) or lengths (short vs full) - rendered together in one go with AI Reels. Use when the user wants to test, compare, try several versions, pick the best hook or "make a few options". Works from an existing reel or a new plan.
---

# A/B variants

The point is to learn what works, so each test changes **one thing**.

## Pick the test

| Test | What changes | Example |
|---|---|---|
| Hook | `title` (and the first scene's caption) | "3 reasons to try us" vs "Baked at 5 am" |
| Cover | the first scene (`scenes` reordered) | croissant close-up first vs shop front first |
| Length | fewer or shorter scenes | 4 scenes (~10 s) vs 7 scenes (~20 s) |
| Look | `template` | `slideshow` vs `promo` |

Suggest the test that fits the user's goal; hooks matter most for reach.

## Steps

1. Start from an existing reel (`reel_id` from `create_reel` or `list_reels`) or a full
   `base_plan` with `project_id`.
2. Write the variants: `{"label": "A"}` for the unchanged control, then e.g.
   `{"label": "B", "title": "…"}`. Labels are short and say what differs ("short", "promo look").
3. `create_variants` with `dry_run: true`: each variant's price and the total. Show a table
   (label → what's different → seconds → credits) and the balance; ask for a yes.
4. On yes, the same call without `dry_run`, with an `idempotency_key`.
5. `get_reel` for each `reel_id` until done; share the links side by side.

## Testing advice

Post the variants at similar times on similar days, or as separate ads with the same budget.
Compare by 3-second views and watch time, not likes. After a winner, test the next thing.
