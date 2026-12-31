---
name: ai-reels-edit-video
description: Edit a video the user already has with AI Reels - trim it, cut several moments into one video (reordered, faster or slower, with fades), reframe it to 9:16, 1:1, 4:5 or 16:9, burn in subtitles, join several clips, put music under it, clean up its sound and colour, put a logo on it, or save still frames as photos. Works on a finished reel, a long video imported for clips, or a direct link to the user's own file. Use when the user says cut, shorten, trim, keep these parts, speed up, slow motion, make vertical, crop, add captions or subtitles, join, combine, add music, fix the sound, too quiet, background noise, better colours, add my logo, watermark, or wants a frame or thumbnail from a video. Not for picking highlights from a long recording (ai-reels-repurpose) or making a reel from photos (ai-reels-create-reel).
---

# Edit a video

Eight tools edit a video the user already has, with no AI generation involved: `trim_video`,
`cut_video`, `scale_video`, `add_subtitles`, `merge_media`, `polish_video`, `add_logo` and
`extract_frames`. Each tool's description gives its current limits.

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
| Several moments of one video, in any order, faster or slower | `cut_video` | `parts` `[{start, end, speed}]` in playing order, `speed` 0.5–2 (default 1); `transition` `cut` (default) or `fade` |
| Vertical, square or another ratio | `scale_video` | `ratio`; `mode` `blur` (whole frame over a blurred copy, safe default), `crop` (fills the frame; one person in the middle), `fit` (black bars) |
| Subtitles | `add_subtitles` | `captions` `[{start, end, text}]`, or `from_transcript: true` for a `src_…`; videos up to 15 s for now; `position` `bottom`/`middle`/`top` |
| Clips joined, music added | `merge_media` | `videos` in order; `audio` (link to .mp3/.m4a/.wav or a `rel_`/`src_`), `audio_mode` `mix` or `replace`, `audio_volume` 0–2 |
| Clearer sound, fresher picture | `polish_video` | `sound` `clean` (speech with background noise, default), `level` (music, or only too quiet) or `keep`; `look` `natural` (default), `vivid`, `warm` or `keep`. Videos up to 3 min |
| Their logo on the video | `add_logo` | `logo` as an `ast_…` from `list_library` or a direct link to the image (left out: the brand kit's logo); `position` (default `top-right`), `size` 5–50 (% of the width, default 18), `opacity` |
| A still, a cover, photos for a reel | `extract_frames` | `times` or `count` (up to 10) |

Caption lines: up to about 6 words each, timed to the speech, in the language of the video. Write
only what is said; for a `src_…` take the words from `get_source_video`.

`cut_video` instead of a chain: several moments of one video are one `cut_video` call (one
credit), not a `trim_video` per moment plus `merge_media`. A part plays for at least 0.5 s
(0.8 s with `fade`); `speed` 2 halves a part's length, 0.5 doubles it. The sound keeps its pitch.

`polish_video` makes noise quieter and evens out the loudness; it can't remove loud voices or
music behind speech, and it adds no detail or resolution. Promise a cleaner, more even sound,
not studio quality.

Logos: a PNG with a transparent background looks best; a JPEG shows its box. The bottom corners
of a 9:16 video sit under the platforms' buttons and captions, so keep the logo at the top unless
the user asks otherwise.

Music: only tracks the user owns or has the rights to. Under speech, `mix` with `audio_volume`
about 0.3; for a silent montage, `replace` with 1.

## 3. Price, confirm, run

- Each of `trim_video`, `cut_video`, `scale_video`, `add_subtitles`, `merge_media`,
  `polish_video` and `add_logo` costs **1 credit**, given back if it fails. `extract_frames` is free. Say the price (the total for a chain of edits) and
  get a yes first.
- Call the tool with an `idempotency_key`; keep the `reel_id`.
- `get_reel` every 10–15 s until `done`, then share the `video_url` (valid 7 days).
- A `failed` edit says why (a link that doesn't download, a result over 10 minutes, a video
  with no sound to clean) and has already given its credit back. Fix the input and try again.

## Chains

The result of an edit is a `rel_…`, so edits chain. A typical one for a landscape recording:
`cut_video` (the good moments) → `polish_video` → `scale_video` with `ratio: "9:16"` →
`add_subtitles` → `add_logo`. Cut first, so the later edits work on the short version, and put
subtitles and the logo last, on the final frame. Run them one after another, waiting for each
`done`, and say the total price of the chain once.

`extract_frames` adds the stills as numbered photos to the video's project (or the `project_id`
given), so `create_reel` can use them as scenes or a cover right away.
