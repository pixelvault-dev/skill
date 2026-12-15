# Private files, visibility, share links and QR codes

Part of the `pixelvault-upload` skill: read this before making a file private or public, sharing it with a password, or making a QR code.

## Private uploads

Use `--private` when the image, PDF, or video shouldn't be publicly guessable —
an internal document, mockup, CI screenshot, review clip, or anything you only
want to share via the link itself. The returned URL is a **signed** URL: it works
for anyone who has the full link and stops working when it expires. Video `poster_url`
values are signed to the same expiry.

- `--private` alone → default lifetime (7 days).
- `--private --expires <duration>` → custom lifetime. Accepts `30m`, `12h`,
  `7d`, or a number of seconds. Min 60s, max 30d.
- Requires a **secret** API key (the default from `pixelvault login` / setup);
  publishable keys can't create private uploads.
- `--expires` only applies together with `--private`.
- Need a resized, converted, or watermarked link to a private raster image? Mint a
  signed transform URL with `pixelvault sign-url <id> --expires 1h -t "w=800&fmt=auto"`
  (CLI 0.29.0+). Never append query params to an existing signed URL — tampering
  invalidates the HMAC signature (`403`). PDFs and SVGs reject transform signing.

## Change an image's visibility

An image or PDF that is already uploaded can switch between public and private
(CLI 0.28.0+, secret key):

```bash
pixelvault visibility img_xyz private
# → https://img.pixelvault.dev/proj_abc/cp/i/img_xyz.png?token=…&expires=…
pixelvault visibility img_xyz public
pixelvault visibility img_xyz private --json   # image object: id, url, visibility, signed_expires
```

stdout is only the new URL. For private files it is signed for 1 hour; run
`pixelvault get <id>` later for a fresh one. Changing visibility moves the file to
a new URL:

- **Confirm with the user before making a public file private.** The old public URL
  stops working right away (resized and converted versions within about a minute),
  so every page, README, or message that embeds it breaks. Copies already
  downloaded or cached elsewhere cannot be recalled.
- Making a file public turns off its password share links. Making it private again
  does not bring them back.
- A file loses its folder on a private → public round trip.
- Asking for the visibility it already has changes nothing. Id, metadata, and AI
  description stay the same.
- Images and PDFs only: videos and audio keep the visibility they were uploaded
  with, and files in a collection share the collection's visibility. Upload again
  instead.
- Making a file private counts toward the Free plan's 100 private assets.

## Password-protected share links

A share link sends one private image or MP4 video to a person: they open
`https://pixelvault.dev/s/shr_…`, type the password, and see the media. Use it when
the user wants to share something privately with a password; use a signed URL when
a program or page needs the file. Needs CLI 0.28.0+ and a secret key. Free allows 3
active links of up to 7 days; Personal and Studio allow unlimited links of up to 90
days. Public files, audio, and PDFs cannot get share links; make an image private
first only if the user agrees.

```bash
# Password piped from an environment variable: stays out of shell history and process listings
printf '%s\n' "$SHARE_PASSWORD" | pixelvault share-link create img_xyz --password-stdin --expires 7d
# → https://pixelvault.dev/s/shr_abc123def456

pixelvault share-link list                      # id, status, asset, expiry, URL
pixelvault share-link list --asset img_xyz --json
pixelvault share-link revoke shr_abc123def456   # idempotent; the link stops opening
```

- Password: 8–128 characters, used as sent. Prefer `--password-stdin`;
  `--password <p>` is visible in shell history and process listings. With neither
  flag the CLI prompts on a terminal and fails in a headless run.
- `--expires`: `1h`, `1d`, `7d` (default), `30d`, or `90d`.
- `create` prints only the link on stdout; `--json` returns `id`, `url`,
  `asset_id`, `status`, and `expires_at`.
- **Keep the password secret.** Never put it in chat logs, commit messages, PR or
  issue comments, log output, or anywhere public, and never next to the link. Have
  the user put it in an environment variable, or run `create` themselves so the CLI
  prompts. PixelVault stores only a hash and never shows it again.
- Give the user the link and tell them to send the password to the recipient
  separately, through a different channel.
- Revoking, deleting the asset, or making it public turns a link off.

## QR codes for print

Every public hosted file has a QR code: an SVG (sharp at any size, best for print)
or a PNG. Use it when the user wants to put a hosted file on a menu, flyer, poster,
slide, business card or packaging. Needs `pixelvault-cli` 0.41.0+:

```bash
pixelvault qr img_xyz                       # prints the URL the code opens; draws it in a terminal
pixelvault qr img_xyz -o qr.svg             # SVG for print; -o qr.png for a 1024 px PNG (--size 128-4096)
pixelvault qr img_pdf --share -o menu.svg   # PDF: opens its viewer page instead of downloading
pixelvault qr vid_xyz --share --json        # url, expires_at, svg, png_base64
```

- **What it opens:** by default the file itself, on the project's custom domain when
  one is ready. `--share` opens the `pixelvault.dev/i/` share page instead: a player
  for images, video and audio, and a viewer for PDFs. **Always use `--share` for a
  PDF:** the CDN serves PDFs as downloads, so a code for the file downloads it on the
  phone. SVG images have no share page (`qr_share_page_unavailable`: drop `--share`).
- **It never expires on its own** and has no scan limit. It stops working only if the
  file is deleted or made private, or, for a temporary upload (one with a deletion
  time, e.g. `expires_in` or `--delete-after`), when that file is deleted: if the
  output warns about `expires_at`, tell the user before they print.
- **Private files have no QR code** (`qr_private_media`, 409): their signed URLs expire.
  Make the file public first, or use a password-protected share link instead.
- Tell the user to scan a printed proof with an iPhone and an Android phone before a
  full print run, and to keep the white border around the code.
- Without the CLI: `GET /v1/images/:id/qr` (images and PDFs), `/v1/videos/:id/qr`,
  `/v1/audio/:id/qr` with `?target=share`, `?format=json|svg|png`, `?size=`. Among
  PixelVault's MCP tools it is `get_qr_code`, when your connection offers it.

