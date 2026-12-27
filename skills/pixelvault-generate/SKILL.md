---
name: pixelvault-generate
description: Generate an image from a text prompt and host it on PixelVault, getting a CDN URL back. By default it uses PixelVault's built-in generation (one command, only your PixelVault key, monthly credits) with FLUX, SDXL, Leonardo, Nano Banana (Gemini) and GPT Image 2 models; for any other OpenRouter model, or to bill your own OpenRouter account, it falls back to OpenRouter. Use when you need to CREATE an image and then embed it somewhere durable - a blog hero, an OG/social card, a README diagram, a docs illustration - and a temporary model URL or a base64 blob won't do. Prompt in, https://img.pixelvault.dev/... URL out.
args:
  - name: prompt
    description: What image to generate (e.g. "flat vector blog hero, a robot writing at a laptop, soft gradient, no text")
    required: true
  - name: model
    description: Optional. Built-in path - a PixelVault model id (default flux-1-schnell; sdxl-lightning, sdxl-base, lucid-origin, phoenix-1.0, nano-banana-2-lite, nano-banana-2.1, nano-banana, nano-banana-3, nano-banana-2, nano-banana-pro, gpt-image-2). OpenRouter path - an OpenRouter image-model slug (default google/gemini-3.1-flash-image)
    required: false
---

# PixelVault Generate

Generate an image, then host it on PixelVault so what you embed is a **stable
CDN URL** - not a model link that expires in an hour, and not a base64 blob you
have to carry around.

**When it triggers:** "make a hero image for this post and host it", "generate an
OG card", "create a diagram and give me a URL", or any task that needs a *new*
image at a durable link. For sound effects, loops or
music, use `/pixelvault-generate-audio`.

## Pick a path

| | **Path A: built-in (default)** | **Path B: OpenRouter** |
|---|---|---|
| Needs | Your PixelVault key (secret key, verified email) | `OPENROUTER_API_KEY` + your PixelVault key |
| One command | `pixelvault generate "<prompt>"` | several steps (generate, decode, upload) |
| Models | FLUX.1 schnell (default), SDXL, Leonardo, Nano Banana (Gemini), GPT Image 2 | Any other OpenRouter image model |
| Cost | Plan credits: Free and Personal 10 a month, Studio 300 | Your OpenRouter spend |
| Good at | Illustrations, hero images; Nano Banana / GPT Image 2 for text in images and photoreal | Whatever the chosen model is best at |

**Use Path A unless** the user names a model only OpenRouter has, wants the
spend on their own OpenRouter account, or Path A is out of credits (or on Free or
Personal, which only get `flux-1-schnell`) and the user has an OpenRouter key. If you
are unsure, try Path A first: it is one command and a failed call is refunded.

## Brand style (both paths)

A PixelVault project can store a **brand style**: up to 600 characters describing
the look (medium, palette, mood, what to avoid) that goes in front of every
generation prompt in the project. With one saved, write prompts that describe
only the subject, and every image in the project still looks the same.

```bash
PV_KEY="${PIXELVAULT_API_KEY:-$(jq -r '.api_key // empty' ~/.pixelvault/config.json 2>/dev/null)}"

# Read the current project's style (empty output: none set)
curl -fsS https://api.pixelvault.dev/v1/projects -H "Authorization: Bearer $PV_KEY" \
  | jq -r '[.data[] | select(.current)][0].brand.style // empty'
```

Save or change it only when the user asks for a consistent look across images.
The dashboard has it under Settings → Brand style. Among PixelVault's MCP tools it
is `update_project`, when your connection offers it (OAuth connections don't).
Over HTTP:

```bash
PROJECT_ID="$(curl -fsS https://api.pixelvault.dev/v1/projects -H "Authorization: Bearer $PV_KEY" \
  | jq -r '[.data[] | select(.current)][0].id')"
curl -fsS -X PATCH "https://api.pixelvault.dev/v1/projects/$PROJECT_ID" \
  -H "Authorization: Bearer $PV_KEY" -H "Content-Type: application/json" \
  -d "$(jq -n --arg s "flat vector illustration, deep navy background, teal and orange accents, minimal, no text" '{brand:{style:$s}}')"
# {"brand":{"style":null}} removes it
```

- **Path A** applies it on the server automatically; `--json` shows
  `generation.style_applied`. Style and prompt together must fit in 2,000
  characters, or the call fails with `validation_error` before any credit is used.
- **Path B** doesn't go through PixelVault's generator, so step 3 below reads the
  style and puts it in front of the prompt itself.

## Path A: built-in generation (default)

Needs `pixelvault-cli` 0.10.0 or newer, configured with a **secret** key whose
account has a verified email.

1. **Preflight** - fail early, before spending a credit:

   ```bash
   command -v pixelvault >/dev/null || npm install -g pixelvault-cli@latest
   pixelvault generate --help >/dev/null 2>&1 \
     || { echo "pixelvault-cli is older than 0.10.0 - run: npm install -g pixelvault-cli@latest"; exit 1; }
   pixelvault whoami --json >/dev/null 2>&1 \
     || { echo "PixelVault not authenticated - run /pixelvault-setup"; exit 1; }
   pixelvault usage   # the "AI images" ("AI images & audio" from 0.45.0) line shows credits left this month
   ```

2. **Generate.** stdout is only the hosted URL; the credits used and left go to
   stderr, so capture stdout. If the project has a brand style, describe only the
   subject: PixelVault adds the style.

   ```bash
   URL="$(pixelvault generate "flat vector blog hero, a robot writing at a laptop, soft gradient, no text")"
   echo "$URL"
   # -> https://img.pixelvault.dev/proj_abc/img_xyz.jpg
   # stderr: Generated with flux-1-schnell: 1 credit used, 9 left this month.
   ```

   Options: `--model <id>`, `--aspect-ratio <w:h>` (CLI 0.44.0+; see
   [Shape](#shape-aspect-ratio)), `--folder <name>`, `--optimized` (print the WebP/AVIF
   URL, usually far smaller, best for pages and emails), `--delete-after 1h`
   (auto-delete the image), `--private` (signed link, with `--expires 12h`), `--json`
   (full response, including `preview_url`: the image 640 px wide as WebP/AVIF;
   fetch that, not the original, to check the result before using it).

   A wide hero in one call (Studio, or top-up credits):

   ```bash
   URL="$(pixelvault generate "flat vector blog hero, a robot writing at a laptop, no text" \
     --model sdxl-lightning --aspect-ratio 16:9)"
   # stderr: Generated with sdxl-lightning at 16:9: 1 credit used, 299 left this month.
   ```

3. **Report** the URL. Need an OG card or a smaller inline hero? Add transform params
   to the same URL, no re-upload: `...img_xyz.jpg?size=social&fmt=auto` (1200×630 card),
   `...img_xyz.jpg?w=1600&fmt=auto&q=85` (hero). See `/pixelvault-transform` for a
   `blog-hero` preset that makes the small version the one people paste.

### Models and credits

| Model | Credits per image | Plans |
|---|---|---|
| `flux-1-schnell` (default) | 1 | All, including Free and Personal |
| `sdxl-lightning`, `sdxl-base` (beta) | 1 | Studio |
| `lucid-origin`, `phoenix-1.0` (Leonardo) | 20 | Studio |
| `nano-banana-2-lite` (Nano Banana 2 Lite) | 30 | Studio |
| `nano-banana-2.1` (Nano Banana 2.1) | 30 | Studio |
| `nano-banana` (Nano Banana, Gemini 2.5 Flash Image) | 35 | Studio |
| `nano-banana-3` (Nano Banana 3, Google's newest) | 35 | Studio |
| `nano-banana-2` (Nano Banana 2) | 60 | Studio |
| `nano-banana-pro` (Nano Banana Pro) | 115 | Studio |
| `gpt-image-2` (GPT Image 2) | 190 | Studio |

On Free and Personal, top-up credits also unlock the Studio-only models.

Most models take ~3-15 s; `gpt-image-2` takes ~90 s,
so allow ~2 minutes. **Never retry a timed-out generate** (it is not idempotent);
if the client disconnects, the credits are refunded within the hour. Google models
run on zero-data-retention endpoints and `gpt-image-2` on no-training endpoints.

### Shape (aspect ratio)

Images are square (1024×1024) unless you ask for another shape: `--aspect-ratio`
on the CLI (0.44.0+), `aspect_ratio` on `POST /v1/images/generate` and the MCP
`generate_image` tool. Values: `1:1` (default), `2:3`, `3:2`, `3:4`, `4:3`, `4:5`,
`5:4`, `9:16`, `16:9`, `21:9`. Every ratio costs the same credits as a square.

| Model | Shapes |
|---|---|
| `flux-1-schnell`, `gpt-image-2` | 1:1 only (another ratio: `400 aspect_ratio_unsupported`) |
| `sdxl-lightning`, `sdxl-base`, `lucid-origin`, `phoenix-1.0` | Every ratio, fitted inside 1024×1024 on a 64 px grid (16:9 is 1024×576, 21:9 is 1024×448) |
| `nano-banana*` | Every ratio, exact, at about 1 megapixel |

Pick the shape of the slot the image goes into: 16:9 or 21:9 for a blog hero or
banner, 9:16 for a story, 4:5 for a feed post. Don't stretch a square into a wide
box with CSS. For a box between ratios, generate the nearest one and crop the
URL (`?size=social` for a 1200×630 card).

**Free and Personal** only get `flux-1-schnell`, which is square. Generate the
square and fit it into the box with blur fill: the padding is a blurred copy of
the image, so there are no bars and nothing is cropped:

```
https://img.pixelvault.dev/proj_abc/img_xyz.jpg?w=1200&h=640&fit=pad&background=blur&fmt=auto
```

Credits reset on the 1st of each month (UTC). A failed generation is refunded,
deleting an image does not give its credit back, and a generated image also counts
toward your normal upload and storage limits.

### Errors (Path A)

| Error | Action |
|-------|--------|
| `command not found: pixelvault` / unknown command `generate` | `npm install -g pixelvault-cli@latest` (needs 0.10.0+) |
| `generation_credits_exhausted` (402) | Out of credits until the 1st. **Do not retry.** Tell the user, offer a top-up pack or Studio (only Studio raises the allowance, to 300 a month), or switch to Path B |
| `model_requires_paid_plan` (402) | Free and Personal can only use `flux-1-schnell`; drop `--model`, buy top-up credits, or upgrade to Studio |
| `aspect_ratio_unsupported` (400) | The model makes 1:1 only (`flux-1-schnell`, `gpt-image-2`). Pick a model from the error message, or generate 1:1 and use blur fill (see [Shape](#shape-aspect-ratio)). Nothing was charged |
| `--aspect-ratio must be one of` / unknown option `--aspect-ratio` | Use a listed ratio; on an older CLI, `npm install -g pixelvault-cli@latest` (needs 0.44.0+) |
| `email_verification_required` (403) | The account must verify its email first (`/pixelvault-setup`) |
| `generation_forbidden` (403) | A publishable key was used; generation needs a **secret** key |
| `prompt_rejected` (422) | Prompts that clearly ask for adult content are refused, and the model's own safety filter can refuse too; reword |
| `rate_limit_exceeded` (429) | 60 generations per hour per account, 1,000 credits a day per account on the premium models (Nano Banana, GPT Image 2), or the day's capacity: wait for `Retry-After` |
| `generation_failed` / `generation_unavailable` (502/503) | The credit is refunded; safe to retry once (after `Retry-After` if present) |
| `generation_timeout` (504) / client timeout | **Do not retry** (not idempotent); credits are refunded within the hour. Tell the user |
| `401` / not authenticated | Run `/pixelvault-setup` or set `PIXELVAULT_API_KEY` |

The first result is a draft: models do not follow every instruction literally, so
re-run or reword the prompt when it matters. Keep the prompt in version control so
the art is reproducible. Each model has its own license, so check the terms before
using output commercially (Cloudflare's model catalog lists them).

## Path B: OpenRouter (other models)

Use this for an OpenRouter image model Path A doesn't offer, or when the user wants
to pay with their own OpenRouter key. Nano Banana and GPT Image 2 no longer need it.

```
OpenRouter (image model)  ->  base64  ->  PixelVault  ->  https://img.pixelvault.dev/...
```

### Prerequisites

1. **`OPENROUTER_API_KEY`** — for image generation. Get one at
   <https://openrouter.ai/keys> and export it in the environment.
2. **PixelVault CLI, configured** — for hosting. If `pixelvault` isn't installed,
   run `npm install -g pixelvault-cli`; if no key is configured, run
   `/pixelvault-setup` or set `PIXELVAULT_API_KEY`.
3. **`jq`, `base64`, `curl`** — used to build the request safely and decode the image.

These are **authoring-time** credentials — they belong in your shell/`.env`, never
in a deployed site or client bundle. What ships is only the resulting CDN URL.

### Steps

Run these in order. Each step fails loudly so an agent never proceeds with a
missing key or a broken file.

1. **Preflight** — verify tools + auth *before* spending a generation call:

   ```bash
   : "${OPENROUTER_API_KEY:?set OPENROUTER_API_KEY — https://openrouter.ai/keys}"
   for t in curl jq base64 pixelvault; do
     command -v "$t" >/dev/null || { echo "missing required tool: $t"; exit 1; }
   done
   pixelvault whoami --json >/dev/null 2>&1 \
     || { echo "PixelVault not authenticated — run /pixelvault-setup"; exit 1; }
   ```

2. **Pick a model.** Only image-*output* models work (OpenRouter routes image
   generation through the chat API's `modalities`). The default,
   `google/gemini-3.1-flash-image`, is fast and cheap; `google/gemini-3-pro-image`
   ("Nano Banana Pro") is higher fidelity. Slugs change — list current ones with:

   ```bash
   curl -fsS https://openrouter.ai/api/v1/models \
     | jq -r '.data[] | select(.architecture.output_modalities // [] | index("image")) | .id'
   ```

3. **Generate.** Build the request body with `jq` so the prompt is always
   JSON-safe (quotes, apostrophes, and newlines in art prompts won't break it),
   fail on HTTP errors (`-fsS`), and extract the image with `jq -er` so a missing
   image is caught instead of silently decoding to garbage:

   ```bash
   MODEL="${MODEL:-google/gemini-3.1-flash-image}"
   PROMPT="a flat vector blog hero, a robot writing at a laptop, soft gradient, 16:9, no text"

   # Same look as Path A: put the project's brand style (if any) in front of the prompt
   PV_KEY="${PIXELVAULT_API_KEY:-$(jq -r '.api_key // empty' ~/.pixelvault/config.json 2>/dev/null)}"
   STYLE="$(curl -fsS https://api.pixelvault.dev/v1/projects -H "Authorization: Bearer $PV_KEY" \
     | jq -r '[.data[] | select(.current)][0].brand.style // empty')" || STYLE=""
   if [ -n "$STYLE" ]; then PROMPT="$STYLE"$'\n\n'"$PROMPT"; fi

   body="$(jq -n --arg m "$MODEL" --arg p "$PROMPT" \
     '{model:$m, modalities:["image","text"], messages:[{role:"user", content:$p}]}')"

   resp="$(curl -fsS https://openrouter.ai/api/v1/chat/completions \
     -H "Authorization: Bearer $OPENROUTER_API_KEY" \
     -H "Content-Type: application/json" \
     -d "$body")" || { echo "OpenRouter request failed"; exit 1; }

   # -e makes jq exit non-zero when the path is absent/null (i.e. an error response)
   data_url="$(printf '%s' "$resp" | jq -er '.choices[0].message.images[0].image_url.url')" \
     || { printf '%s\n' "$resp" | jq -r '.error.message // "no image in response"'; exit 1; }

   # Decode to a temp file (no clobbering the CWD) and confirm it's non-empty
   img="$(mktemp -t pv-gen).png"
   printf '%s' "$data_url" | sed 's/^data:image\/[^;]*;base64,//' | base64 -d > "$img"
   test -s "$img" || { echo "decoded image is empty — aborting"; exit 1; }
   ```

   > `base64 -d` reads stdin on both GNU and macOS/BSD. If an older BSD build
   > rejects `-d`, use `-D`.

4. **Host** it on PixelVault (reuses `/pixelvault-upload`):

   ```bash
   pixelvault upload "$img"
   # → https://img.pixelvault.dev/proj_abc/img_xyz.png
   ```

5. **Report** the permanent URL. Need an OG card or a thumbnail? Add transform
   params to the same URL — no re-upload: `…img_xyz.png?size=social&fmt=auto`
   (social card), `…img_xyz.png?w=1600&fmt=auto&q=85` (hero). See
   `/pixelvault-transform`.

### Error handling

| Error | Action |
|-------|--------|
| `OPENROUTER_API_KEY` unset | Get a key at openrouter.ai/keys and export it |
| `curl` fails / non-200 from OpenRouter | Inspect `$resp` for `.error.message`; check the key and the model slug |
| jq `-e` exits non-zero (no image in response) | Model returned no image — verify the slug is image-output (step 2); read the printed error |
| `404 No endpoints found for <model>` | Slug is stale or not image-capable — pick one from the step-2 list |
| decoded image empty (`test -s` fails) | Decode failed — on older BSD `base64`, use `-D`; re-check the response |
| `command not found: pixelvault` | `npm install -g pixelvault-cli` |
| PixelVault `401` / not authenticated | Run `/pixelvault-setup` or set `PIXELVAULT_API_KEY` |
| PixelVault `413 Payload Too Large` | Image is over your plan's cap (5 MB on the free plan) — downscale it |
| PixelVault `400 invalid_file` | Decoded file isn't a supported image — the generation step likely failed |

### Notes

- **Prompts are non-deterministic.** The same prompt yields a different image each
  run. Keep the prompt in version control (frontmatter, a manifest, a comment) so
  the art is reproducible.
- **Provenance metadata.** Some models embed content credentials (C2PA) or XMP in
  the PNG. The plain URL keeps them byte for byte. To drop them, link a transform
  with `metadata=none` (e.g. `?fmt=auto&q=85&metadata=none`).
- **Attribute correctly.** Record which model produced an image if it matters —
  `gemini-3.1-flash-image` and `gemini-3-pro-image` are different looks.
- **`MODEL` respects the `model` arg** — set `MODEL=<slug>` before running, or it
  falls back to the default.
- For OpenAI's `gpt-image-2`, prefer Path A (`--model gpt-image-2`).
