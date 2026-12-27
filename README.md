---
tags:
  - image hosting
  - image hosting for agents
  - video hosting
  - audio hosting
  - CDN
  - screenshots
  - image management
  - diagrams
tools:
  - PixelVault
  - PixelVault CLI
  - PixelVault MCP
  - Claude Code
  - Codex
  - Cursor
  - Cloudflare R2
  - Cloudflare CDN
companies:
  - Cloudflare
dependencies:
  - Node.js
---
# PixelVault — Media Hosting for AI Agents

Agent skills for hosting images, MP4 videos, and MP3/WAV/M4A/OGG audio,
creating social-ready video copies, running resumable video transcript/storyboard
enrichment, and transcribing audio to text/WebVTT/timestamped JSON.

[PixelVault](https://pixelvault.dev) is agent-first media hosting for developers
and AI coding agents. These skills let an agent upload screenshots, diagrams,
mockups, generated images, MP4 videos, and audio; get instant globally cached
original URLs, plus optional transcript artifacts, without a manual dashboard. Under the hood they call the [image hosting API](https://pixelvault.dev/image-hosting-api/).

**When it triggers:** "screenshot this and host it", "upload this image and give
me the URL", "host this MP4", "give me a URL for this audio", "transcribe this
podcast", "make captions for this audio", or any task needing hosted media.

## Why PixelVault for agents

- **Just an API key** — no crypto wallet, no per-upload payment. A permanent free tier, not a trial.
- **Permanent, global URLs** — served from Cloudflare's edge CDN with zero egress fees.
- **Built for discovery** — ships a Claude Code skill, a remote **MCP server**, `llms.txt`, and an OpenAPI 3.1 spec so any agent can find and call it.
- **Works with any agent** — Claude Code, Codex, Cursor, Gemini CLI, or paste `SKILL.md` into custom instructions.

## Skills

| Skill | Description |
|-------|-------------|
| `/pixelvault-upload <file-or-url>` | Upload images or video, or host/transcribe MP3/WAV/M4A/OGG audio; save an AI output link (Replicate, fal, OpenAI, Runway) before it expires, any file type (`pixelvault-cli` 0.31.0+); get public/signed CDN URLs; manage lifecycle; switch an image or PDF between public and private; create password-protected share links (3 active on Free, unlimited on Personal/Studio); or run video optimization/enrichment |
| `/pixelvault-host-image` | Zero-install: host a file or URL with one `curl`, no signup (keyless, 30-day links; get a key with an emailed code for links with no fixed expiry). Published on ClawHub for OpenClaw |
| `/pixelvault-setup` | Install the CLI and get an API key with an emailed code (`pixelvault login --email`, creates the account if needed; needs `pixelvault-cli` 0.30.0+) |
| `/pixelvault-list` | List recently uploaded images, search them by AI description or tag, and describe an already-uploaded image (alt text, OCR, tags; needs `pixelvault-cli` 0.13.0+ for tags/describe) |
| `/pixelvault-optimize` | Compress and resize local images (no account needed): `pixelvault optimize` |
| `/pixelvault-transform` | Resize, Retina DPR, trim, flatten animations, convert, remove backgrounds, apply effects/watermarks/text overlays, manage custom named presets & strict mode, or mint signed transforms for private images |
| `/pixelvault-ecommerce-catalog <folder or URLs>` | Turn product photos into catalog variants (marketplace white squares, listing/PDP sizes, thumbnails, cut-outs, watermarks) and verify each one before reporting URLs |
| `/pixelvault-generate <prompt>` | Generate an image from a prompt and host it. Built-in by default (`pixelvault generate`, only your PixelVault key, monthly credits); OpenRouter for other models |
| `/pixelvault-generate-audio <prompt>` | Generate sound effects, packs of variations, ambience loops or music from a prompt or an image, and save the WAV files in the project (beta; needs `pixelvault-cli` 0.45.0+; Studio, or one free pack per account) |
| `/pixelvault-email-images` | Host the local images in an email template (Resend, react-email) and rewrite them to permanent CDN URLs |
| `/pixelvault-migrate-website <url>` | Move a website's images to PixelVault: scan a page or site, import only the images the user selects (after they confirm rights), then replace the exact old URLs in the repo from the migration mapping (needs `pixelvault-cli` 0.37.0+) |
| `/pixelvault-desktop` | Get a local screenshot/clipboard image into a remote/cloud agent as a URL (via the PixelVault desktop app) |
| `/pixelvault-account` | Check quota/usage before bulk uploads; see how often your files were viewed and where; get your referral link (both sides earn extra storage); list, create, rotate, and revoke API keys; create and update publishable browser keys; start a Personal or Studio upgrade or open the billing portal (needs `pixelvault-cli` 0.6.0+, 0.7.0+ for billing, 0.35.0+ for views, 0.36.0+ for publishable keys, 0.38.0+ for upgrade, 0.43.0+ for referral) |

## Quick Start

```bash
npx skills add pixelvault-dev/skill
```

Then, inside your agent:

1. Run `/pixelvault-setup` to configure your API key
2. Upload media with `/pixelvault-upload screenshot.png`, `/pixelvault-upload demo.mp4`, `/pixelvault-upload episode.ogg`, or a public media URL. Ask it to manage or transcribe an `aud_...` asset, or enrich a local MP4/existing `vid_...` asset.

## Use it from any agent

- **skills.sh (any agent)** — `npx skills add pixelvault-dev/skill` installs the skill folders for Claude Code, Codex, Cursor, and more.
- **Claude Code plugin** — `/plugin install pixelvault --marketplace pixelvault-dev/skill` installs these skills and the remote MCP server at `https://mcp.pixelvault.dev/mcp/oauth` (OAuth sign-in on first use). Or copy the folders in [`skills/`](./skills) into `.claude/skills/` (project) or `~/.claude/skills/` (user).
- **Cursor plugin** — this repo is a Cursor plugin ([`.cursor-plugin/plugin.json`](./.cursor-plugin/plugin.json)) bundling these skills and the remote MCP server at `https://mcp.pixelvault.dev/mcp/oauth` ([`mcp.json`](./mcp.json)). Install it from the Cursor Marketplace once listed (submitted for review), or clone this repo into `~/.cursor/plugins/local/pixelvault` and reload Cursor. Cursor opens PixelVault's sign-in (your email and a six-digit code) the first time it connects, so there is no key to configure; the skills that run the CLI still need `/pixelvault-setup`.
- **GitHub Copilot (VS Code and Copilot CLI)** — this repo is also an [Agent Plugin](https://agent-plugins.org) ([`plugin.json`](./plugin.json) and the same [`mcp.json`](./mcp.json)). In VS Code run **Chat: Install Plugin from Source** and enter `https://github.com/pixelvault-dev/skill`; in Copilot CLI run `copilot plugin install pixelvault-dev/skill`. The MCP server signs in with OAuth the first time it connects; the skills that run the CLI still need `/pixelvault-setup`.
- **Gemini CLI** — `gemini extensions install https://github.com/pixelvault-dev/skill` adds these skills and the same remote MCP server ([`gemini-extension.json`](./gemini-extension.json)). Gemini CLI opens PixelVault's sign-in the first time it connects.
- **OpenClaw** — `openclaw skills install pixelvault-host-image` (from [ClawHub](https://clawhub.ai)). Needs only `curl`. Guide: https://pixelvault.dev/integrations/openclaw
- **Remote MCP server** — point any MCP-capable agent at `https://mcp.pixelvault.dev/mcp` (bearer auth with your API key). No local install required. It lists the everyday hosting, sharing, account and generation tools by default; add toolsets such as `video`, `audio`, `migration` or `admin` with `?toolsets=default,video` ([toolsets](https://pixelvault.dev/docs/mcp/#tools)).
- **Any other agent** — paste a `SKILL.md` from [`skills/`](./skills) into your custom instructions, or hand the agent the OpenAPI spec below.

## How It Works

The skill wraps the [PixelVault CLI](https://www.npmjs.com/package/pixelvault-cli).
When you or an agent uploads media:

1. A local file is read by the CLI, or PixelVault securely imports a public media URL.
2. It is stored on Cloudflare R2 and served globally through Cloudflare CDN.
3. You get a URL such as `https://img.pixelvault.dev/proj_abc/img_xyz.png`,
   `https://img.pixelvault.dev/proj_abc/vid_xyz.mp4`, or
   `https://img.pixelvault.dev/proj_abc/aud_xyz.ogg`.
4. For social publishing, the agent can create a separate H.264/AAC fast-start
   copy without changing the original (up to 100 MB and 60 seconds).
5. For transcript/storyboard enrichment, the agent exposes the asset and job IDs immediately, waits with a bounded timeout, and can resume later without another upload.

## Requirements

- Node.js 20+
- A PixelVault account. Free tier: **200 MB storage, 500 uploads/month, 1 GB bandwidth, 5 MB per image, and 25 MB per MP4 video or audio file**. No credit card or trial expiry. Paid plans: **Personal** ($5/month: 5 GB, 5,000 uploads/month, 25 GB bandwidth) and **Studio** ($15/month: 25 GB, 25,000 uploads/month, 100 GB bandwidth, 3 custom domains, webhooks, full AI allowances). Both raise the per-file limits to 10 MB per image and 100 MB per video or audio file; no plan accepts larger video or audio.
- Audio enrichment (transcription) sources are limited to **25,000,000 bytes** on every plan.
- Audio enrichment accepts up to **10 minutes** and shares the existing media-enrichment allowance with video.

## Examples

```
> /pixelvault-upload screenshot.png
Uploaded: https://img.pixelvault.dev/proj_abc/img_xyz.png

> /pixelvault-upload *.png --folder diagrams
Uploaded: https://img.pixelvault.dev/proj_abc/img_001.png
Uploaded: https://img.pixelvault.dev/proj_abc/img_002.png

> /pixelvault-upload demo.mp4
Uploaded: https://img.pixelvault.dev/proj_abc/vid_xyz.mp4

> /pixelvault-upload https://media.example.com/demo.mp4
Uploaded: https://img.pixelvault.dev/proj_abc/vid_xyz.mp4

> /pixelvault-upload episode.ogg
Uploaded: https://img.pixelvault.dev/proj_abc/aud_xyz.ogg

> Make that uploaded video social-ready
Optimized: https://img.pixelvault.dev/proj_abc/vid_xyz.social.mp4

> Enrich that video and return its transcript and storyboard; don't wait forever
Enrichment queued: asset vid_xyz, job ven_xyz
Completed: original MP4 + text/VTT/JSON transcript + storyboard index/sheets

> Transcribe that podcast; return captions and save IDs so I can resume
Enrichment queued: asset aud_xyz, job aen_xyz
Completed: original audio + text/VTT/timestamped JSON transcript

> /pixelvault-list --json
[{ "id": "img_xyz", "url": "https://...", "size": 45200, ... }]
```

## Agent discovery

PixelVault is designed to be found and used by agents without a human in the loop:

- **MCP server** — `https://mcp.pixelvault.dev/mcp`
- **llms.txt** — [pixelvault.dev/llms.txt](https://pixelvault.dev/llms.txt)
- **OpenAPI 3.1 spec** — [api.pixelvault.dev/openapi.json](https://api.pixelvault.dev/openapi.json)
- **API catalog (RFC 9727)** — [pixelvault.dev/.well-known/api-catalog](https://pixelvault.dev/.well-known/api-catalog)

## Links

- [PixelVault](https://pixelvault.dev) — Landing page
- [API Docs](https://pixelvault.dev/docs/) — Full API reference
- [CLI](https://www.npmjs.com/package/pixelvault-cli) — CLI on npm
- [JavaScript/TypeScript SDK](https://www.npmjs.com/package/@pixelvault-dev/sdk) and [Python SDK](https://pypi.org/project/pixelvault/) — for code that calls the API directly
- [OpenAPI Spec](https://api.pixelvault.dev/openapi.json) — Machine-readable API spec

## License

MIT
