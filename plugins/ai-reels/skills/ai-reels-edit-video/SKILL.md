---
name: ai-reels-edit-video
description: Edit a video the user already has with AI Reels - trim it, reframe it to 9:16, 1:1, 4:5 or 16:9, burn in subtitles, join several clips, put music under it, or save still frames as photos. Works on a finished reel, a long video imported for clips, or a direct link to the user's own file. Use when the user says cut, shorten, trim, make vertical, crop, add captions or subtitles, join, combine, add music, or wants a frame or thumbnail from a video. Not for picking highlights from a long recording (ai-reels-repurpose) or making a reel from photos (ai-reels-create-reel).
---

# Edit a video

Five tools edit a video the user already has, with no AI generation involved: `trim_video`, `scale_video`,
`add_subtitles`, `merge_media` and `extract_frames`. For the current limits, `get_workflow` with
`edit-video` has the server's version of these steps.

## 1. Find the video

Every tool takes `video` as one of:

- `rel_…`: a finished reel (`list_reels`, `get_reel`), including the result of an earlier edit.
- `src_…`: a long video brought in with `import_video`.
- A **direct link to the user's own file** (.mp4, .mov, up to 500 MB). A YouTube, TikTok or
  Instagram page can't be downloaded: say so and ask for the original file.

## 2. Pick the edit

| The user wants | Tool | Key inputs |
|---|---|---|
| A shorter part | `trim_video` | `start`, `end` in seconds |
| Vertical, square or another ratio | `scale_video` | `ratio`; `mode` `blur` (whole frame over a blurred copy, safe default), `crop` (fills the frame; one person in the middle), `fit` (black bars) |
| Subtitles | `add_subtitles` | `captions` `[{start, end, text}]`, or `from_transcript: true` for a `src_…` up to 10 min; `position` `bottom`/`middle`/`top` |
| Clips joined, music added | `merge_media` | `videos` in order; `audio` (link to .mp3/.m4a/.wav or a `rel_`/`src_`), `audio_mode` `mix` or `replace`, `audio_volume` 0–2 |
| A still, a cover, photos for a reel | `extract_frames` | `times` or `count` (up to 10) |

Caption lines: up to about 6 words each, timed to the speech, in the language of the video. Write
only what is said; for a `src_…` take the words from `get_source_video`.

Music: only tracks the user owns or has the rights to. Under speech, `mix` with `audio_volume`
about 0.3; for a silent montage, `replace` with 1.

## 3. Price, confirm, run

- Each of `trim_video`, `scale_video`, `add_subtitles` and `merge_media` costs **1 credit**, given
  back if it fails. `extract_frames` is free. Say the price (the total for a chain of edits) and
  get a yes first.
- Call the tool with an `idempotency_key`; keep the `reel_id`.
- `get_reel` every 10–15 s until `done`, then share the `video_url` (valid 7 days).
- A `failed` edit says why (a link that doesn't download, a result over 10 minutes) and has
  already given its credit back. Fix the input and try again.

## Chains

The result of an edit is a `rel_…`, so edits chain. A typical one for a landscape recording:
`trim_video` (the good part) → `scale_video` with `ratio: "9:16"` → `add_subtitles`. Run them one
after another, waiting for each `done`.

`extract_frames` adds the stills as numbered photos to the video's project (or the `project_id`
given), so `create_reel` can use them as scenes or a cover right away.
