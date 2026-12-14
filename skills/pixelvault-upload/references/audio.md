# PixelVault audio workflows

Part of the `pixelvault-upload` skill: read this before hosting or transcribing audio.

## Original audio hosting and transcription

Audio hosting requires CLI 0.24.0+; transcription requires 0.25.0+:

- Accepted container/codec combinations: MP3; PCM integer or IEEE-float WAV; AAC
  in M4A; Opus or Vorbis in OGG. PixelVault inspects bytes and rejects renamed or
  MIME-spoofed files.
- `pixelvault audio upload <path-or-public-url>` stores original bytes unchanged.
  `pixelvault audio enrich <path-or-public-url-or-aud_id>` also starts/resumes
  transcription. Authenticated URL sources must be downloaded locally first.
- `--private` fails closed. Original and transcript URLs share `--link-expires`;
  `--delete-after` removes the asset and transcript artifacts. Neither setting
  implies the other.
- `--idempotency-key` is owner-scoped and replay-safe for the upload/import step.
  Reuse it only for the same source, privacy, TTL, metadata, folder, and collection.
- Responses include stable `aud_...` asset IDs and `aen_...` job IDs, MIME type,
  bytes, duration, codec, sample rate, channels, privacy, organization, and expiry.
- Completed enrichment may include plain text, WebVTT, timestamped JSON, show
  notes Markdown and chapters JSON. Do not invent missing URLs. Audio has no storyboard.
- Audio and video share the existing enrichment allowance: 2/2/30 monthly
  minutes on Free/Personal/Studio. Audio enrichment accepts up to 10 minutes and
  25,000,000 bytes.
- Public originals and transcripts are stable. Private URLs are bearer links;
  refresh all available URLs with `audio sign` without changing privacy or TTL.
- Public and signed-private originals support byte ranges. Audio transforms,
  editing, conversion, HLS/DASH, promo copy, and storyboards are intentionally
  unsupported.
- Use `audio get`, `list`, `update`, `sign`, and `delete` for lifecycle management.

## Audio transcription workflow

Use this path for podcast transcripts, captions, searchable timestamped segments,
accessibility text, show notes, or YouTube/podcast chapters:

1. Local/public source: run `pixelvault audio enrich <path-or-url> --json`. Existing
   asset: pass its `aud_...` ID. Authenticated URL sources must be downloaded first.
2. If work can outlive the current process, add `--no-wait`. Persist and report
   `asset_id` and `job_id` immediately.
3. Resume with `pixelvault audio enrich <asset_id> --json`; queued, running, and
   complete jobs are reused. A failed job can be retried and receives a new job ID.
4. Handle queued, running, complete, failed, and local timeout separately. Timeout
   stops polling only; it does not cancel server work.
5. On completion, return `original_audio` plus only existing `transcript_text`,
   `transcript_vtt`, `transcript_segments`, `show_notes`, and `chapters` URLs (CLI
   0.33.0+ lists the last two as artifacts; older versions expose them only as
   `enrichment.transcript.notes_url` / `chapters_url`). Audio never has storyboard URLs.
   - `show_notes` is Markdown in the spoken language: a title, a 2-4 sentence
     summary, key points and chapter lines (`0:00 Intro`) that become YouTube
     chapters when pasted into a description. Fetch it to show or paste the notes.
   - `chapters` is JSON (`chapters: [{start_seconds, end_seconds, title}]`), only for
     recordings of 2+ minutes with 3+ topics (YouTube's rules: first at 0:00, each
     at least 10 seconds). `enrichment.transcript.chapter_count` is 0 otherwise.
   - Both are best effort: absent with very little speech (~60 words) or when
     generation failed, while the transcript is still complete. Say so instead of
     writing notes yourself and presenting them as PixelVault's. They are
     AI-written; tell the user to check names and numbers before publishing.
6. Private transcripts inherit source privacy and signed expiry. Run
   `pixelvault audio sign <asset_id> --expires <duration> --json` for fresh original
   and transcript URLs without changing privacy or deletion TTL.

Audio enrichment accepts hosted MP3/WAV/M4A/OGG originals up to 25,000,000 bytes
and 10 minutes. Audio and video share the existing enrichment allowance: Free and
Personal 2, Studio 30 minutes per month. Expiry or deletion removes the original and
transcripts; deleting an active job fails it and refunds reserved seconds. Audio
editing/conversion, storyboards, and promo copy (social posts, newsletters) are
intentionally unsupported. Use the transcript or show notes as input to a separate
content workflow for those rather than claiming PixelVault generated them.

