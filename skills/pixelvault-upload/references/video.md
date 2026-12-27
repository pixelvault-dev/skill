# PixelVault video workflows

Part of the `pixelvault-upload` skill: read this before uploading, converting or enriching a video.

## Videos (MP4, MOV, WebM, GIF)

Local video uploads require CLI 0.15.0+; public URL imports require 0.16.0+;
private video uploads require 0.17.0+; one-step social-ready upload requires 0.20.0+;
MOV/WebM uploads and `--normalize` require 0.34.0+:

- MP4 uploads store the original bytes unchanged.
- MOV and WebM (and a GIF with `--normalize`) are converted to an H.264/AAC MP4
  with fast start, up to 1920 px, filename ending `.mp4`. This works for clips up to
  60 seconds and 100 MB and spends the video-optimization allowance; longer files fail
  before anything is stored, so convert them locally first. A GIF without
  `--normalize` is uploaded as an image.
- `--normalize` on an MP4 makes it play everywhere: a lossless fast-start fix at any
  length (free), or conversion of HEVC and other codecs up to 60 seconds; otherwise
  the MP4 is kept as uploaded. The CLI prints what happened on stderr, and every
  video's JSON has `normalization` (`converted`/`remuxed`/`unchanged`/`skipped`,
  `from`, and `seconds` or `reason`). Report that instead of claiming a conversion
  that did not happen. A normalized upload is already social-ready.
- A stored 640×360 JPEG poster frame is returned as `poster_url` when generation succeeds.
  Each new poster spends 1 second of the monthly video-optimization allowance
  (refunded if extraction fails). When the allowance is used up, the upload still
  succeeds without a poster: the response has `poster: {status: "skipped", error:
  {code: "optimization_limit_reached", message, used_seconds, limit_seconds}}`. Report
  the video URL plus "no poster: monthly video-optimization allowance used up, resets
  on the 1st"; don't retry. Add the poster later with `pixelvault generate-poster <id>`
  (CLI 0.40.0+; `--json` for the video object), the MCP tool `generate_video_poster`
  if your PixelVault connection offers it, or `POST /v1/videos/:id/poster`. A video that
  already has a poster gets it back at no cost; a new one fails with 402
  `optimization_limit_reached` while the allowance is still used up.
- Upload limits: Free 25 MB, Personal and Studio 100 MB. No plan accepts larger
  video, by upload or by URL import: compress or trim it first.
- The CLI streams local videos.
- For a public HTTP(S) URL, PixelVault fetches the video directly. The source
  must return a valid `Content-Length`.
- `--private`, `--expires`, `--social`, and `--json` are supported. Folder,
  reuse, and metadata are available for images and PDFs; image optimization and
  AI descriptions remain image-only.
- `pixelvault upload <video> --social` preserves the original, creates a
  **separate** H.264/AAC fast-start MP4, waits, and prints its URL. `--json`
  includes both `original_url` and `social_ready_url`.
- Public URLs are permanent CDN links with HTTP range support. Private original,
  poster, and completed social-ready URLs share the requested expiry.
- `pixelvault optimize-video <id>` starts the same conversion for an existing
  hosted video. The source must be at most 100 MB and 60 seconds.
- Monthly video-optimization output: Free 2 minutes, Personal 10, Studio 30, shared by
  social-ready copies, MOV/WebM/GIF conversion and new poster frames (check
  `video_optimization` in `pixelvault usage --json` first). Failed jobs
  refund reserved seconds. Repeating the command reuses a running/completed job.
- **Video in a PR, issue or README.** GitHub won't play an MP4 hosted elsewhere, so never
  paste a bare `<video>` or MP4 link expecting a player. Use `upload --markdown` (CLI
  0.32.0+): the poster links to the video's `pixelvault.dev/i/` share page (a player),
  followed by `▶ [Play …]` and a direct `[MP4]` link. Private (signed) videos link the
  signed file instead. Paste the output as-is.
- **CI test recordings.** In GitHub Actions use `pixelvault-dev/screenshots-action@v1`
  with `video-pattern: "*.webm"`: it converts Playwright recordings to MP4 and posts
  them that way in a sticky PR comment.

## Video enrichment workflow

Use this path when the user asks for transcription, captions, searchable segments,
or a storyboard:

1. Local MP4: run `pixelvault enrich-video <path> --json`. Existing asset: pass its
   `vid_...` asset ID. For a public URL, import it first with `pixelvault upload
   <url> --json`, then use the returned ID.
2. If the work can outlive the current process, add `--no-wait`. Persist and report
   `asset_id` and `job_id` from the JSON immediately.
3. Resume with `pixelvault enrich-video <asset_id> --json`; this reuses a queued,
   running, or complete job. Use `--timeout <seconds>` for a bounded local wait.
4. Handle `queued`, `running`, `complete`, `failed`, and local timeout separately.
   Timeout is not cancellation.
5. Return the original URL plus only existing artifacts. A video with no audio has
   no transcript artifact but can still have a completed storyboard. Videos with
   speech also get `show_notes` and, with 3+ topics, `chapters` (see the audio
   transcription workflow in [audio.md](audio.md) for what they contain).
6. Private artifacts inherit video privacy. Their signed URLs expire; rerun
   `pixelvault enrich-video <asset_id> --json` when a fresh result set is needed.
7. To understand a recording you can't watch (a bug report, a demo, a walkthrough),
   read its digest instead of the separate artifacts: `pixelvault digest <asset_id>`,
   or `enrich-video <path-or-id> --digest` to transcribe and print it in one step. It
   is one Markdown block with the PR-ready video snippet and MP4 link, duration and
   language, the transcript as `[m:ss]` lines (capped at about 20,000 characters,
   with links to the full files) and each storyboard sheet as an image you can view.
   Quote its timestamps when you describe what happens in the video. Over MCP, call
   `get_video_digest` after `enrich_media` completes, if your connection offers it;
   over HTTP, `GET /v1/videos/{id}/digest`.

Enrichment accepts original MP4 video assets only: 1 second through 10 minutes and
at most 100 MB. It does not accept image/PDF inputs, a CDN URL in place of an asset
ID, or non-MP4 containers. It uses the account's existing video-enrichment quota;
quota failure is terminal until the account resets or changes plan.

