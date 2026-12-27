---
name: ai-reels-repurpose
description: Turn one long video (podcast, webinar, interview, talk, up to 60 min) into several short vertical reels with burned-in captions for Instagram Reels, TikTok and YouTube Shorts. AI Reels transcribes it, you pick the best moments from the timed transcript, and it cuts, reframes to 9:16 and captions each clip. Use when the user has a long recording and wants clips, shorts, highlights or "content from my podcast". Needs a direct link to the user's own file; YouTube or TikTok page links can't be downloaded.
---

# Repurpose a long video

One recording, many reels, with three tools that share a `source_id`: `import_video`,
`get_source_video` and `create_clips`.

## 1. Bring the video in

- Ask for a **direct link to the file** (Dropbox, Google Cloud Storage, a file host; it should
  download an .mp4/.mov). A YouTube, TikTok or Instagram page won't work: say so and ask for the
  original file.
- Tell the user the transcript costs **1 credit per started 10 minutes** (a 45-min podcast: 5
  credits), given back if it fails.
- `import_video` with `video_url` (and a short `title`). Keep the `source_id`.

## 2. Wait for the transcript

Call `get_source_video` with `source_id` every 20–30 s. A one-hour video takes a few minutes. Tell
the user what's happening; never wait inside one call. When `status` is `ready` you get the
transcript as `[start–end] text` lines in seconds. A long one comes in parts: while
`transcript_continues_at` is not `null`, call again with `from_seconds` set to it.

## 3. Pick the moments

Choose **3–5 clips of 20–60 s** that work without context:

- **Open on a strong line**: a claim, a number, a question, a surprise. Not "so, as I was saying".
- **One idea per clip**, ending on a sentence end (use the segment end times).
- Prefer stories, concrete advice and disagreements over introductions and sponsor reads.
- Title: up to 6 words, the clip's promise ("Why we doubled our prices").
- `framing`: `crop` for one person talking to the camera (default), `fit` for slides, screen
  shares or two people side by side.

Show the user a short list: clip, time range, title, the opening line, why it works.

## 4. Price, confirm, render

- `create_clips` with `source_id`, `clips` and `dry_run: true`. Each clip costs 3 credits up to
  15 s, +1 per started 15 s beyond (a 45-s clip: 5). Show the total and the balance; ask for a yes.
- On yes, the same call without `dry_run`, with an `idempotency_key`.
- `get_reel` for each `reel_id` every 15–20 s; share the `video_url` links when done.

## Next

To test a clip's hook, cut the same moment twice with a different title or a different first
sentence (start point) and compare them.
