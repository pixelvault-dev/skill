---
name: pixelvault-account
description: Check PixelVault quota/usage and how often hosted files were viewed, manage API keys, publishable browser keys, custom domains, and signed media lifecycle webhooks, get the referral link that earns extra storage, and start an upgrade or open the billing portal. Use before a bulk upload ("do I have room for 200 images?", "how much storage is left?", "what plan am I on?"), when the user asks "how many views did my images get?", "where is my screenshot being viewed?", "which of my images are most viewed?", "list my API keys", "rotate my PixelVault key", "revoke a key", "create a publishable key for the paste widget", "allow another domain to upload", "use my own media domain", "configure a branded URL", "create a webhook", "notify me when media changes or an asynchronous job finishes", "show webhook failures", "invite a friend to PixelVault", "give me my referral link", "how do I get more free storage?", "upgrade my PixelVault plan", "change or cancel my subscription", or after a quota/limit error on upload.
args:
  - name: action
    description: What to do - usage, views [--days 7|30|90] [--file <id>], referral, keys, keys publishable list/create/update/delete, domains list/add/refresh/delete, webhooks list/create/update/delete/deliveries/rotate-secret, upgrade <personal|studio> [--billing monthly|pass_month|pass_year], or billing
    required: false
---

# PixelVault Account

Check quota, usage and views, manage API keys (secret and publishable), custom domains, and signed media lifecycle webhooks, and start a plan upgrade or open the billing portal.

## Prerequisites

Requires `pixelvault-cli` **0.26.0 or newer** for custom domains and branded URL output, **0.6.0 or newer** for `usage` and `keys`, **0.38.0 or newer** for `upgrade` (the `personal` and `studio` plans) and **0.7.0 or newer** for `billing`, **0.21.0 or newer** for basic `webhooks`, **0.22.0 or newer** for all lifecycle event names, **0.35.0 or newer** for `views`, **0.36.0 or newer** for `keys publishable`, **0.39.0 or newer** for `plans` and the transforms line in `usage`, and **0.43.0 or newer** for `referral` (`pixelvault --help` should list them). Update with `npm install -g pixelvault-cli@latest`. If the CLI is missing or unconfigured, tell the user to run `/pixelvault-setup`.

These endpoints need a **secret** key (`pv_live_...`). Publishable keys get a 403. `upgrade`, `billing`, and custom-domain provisioning need a **live** key: `pv_test_...` keys are refused too. Custom domains and webhooks require Studio.

## Plans

| | Free | Personal ($5/mo) | Studio ($15/mo) |
|---|---|---|---|
| Storage | 200 MB | 5 GB | 25 GB |
| Uploads / month | 500 | 5,000 | 25,000 |
| Bandwidth / month | 1 GB (keeps serving 7 days past it, up to 3 GB, then pauses) | 25 GB, delivery pauses at the limit | 100 GB, never pauses (Peak Overage Protection) |
| Projects / custom domains / webhooks | 1 / 0 / 0 | 1 / 0 / 0 | 3 / 3 / 3 |
| AI generation / edit credits | 10 / 5, default models only | 10 / 5, default models only | 300 / 100, all models |
| AI descriptions | 20 in total | 20 in total | 1,000 / month |
| Transforms / month, presets | 1,000, 5 | 2,500, 10 | 5,000, 25 |
| Video optimization / media enrichment per month | 2 min / 2 min | 10 min / 2 min | 30 min / 30 min |
| Max image / video or audio | 5 MB / 25 MB | 10 MB / 100 MB | 10 MB / 100 MB |

Both paid plans are also sold as one-time passes that never auto-renew: Personal $6 for 30 days or $48 for a year, Studio $16 or $144. No plan accepts video or audio over 100 MB, so an upgrade does not help with a larger file: compress or trim it. No plan charges overage fees. Transforms are counted per account (shared by its projects): a unique transform is a distinct size/effect variant in the month; format and quality changes don't count separately. Video optimization covers social-ready copies, MOV/WebM/GIF→MP4 conversion and each new video poster frame (1 second).

Which plan fixes what:

- **Personal** is the cheapest fix for storage, uploads, bandwidth, private assets, share links, 90-day views and file size (10 MB images, 100 MB video/audio), and raises transforms (2,500) and video optimization (10 min). It suits one personal site, blog or side project.
- **Studio** is the only plan that lifts custom domains, webhooks, extra projects, the AI allowances (credits, models, descriptions, enrichment minutes), and has the most transforms (5,000) and video optimization (30 min); its bandwidth never pauses. It suits client or business work.

### Compare plans from the API

The table can go stale; for current numbers read the public plan catalog instead of scraping the pricing page. It needs no API key and is cached for an hour:

```bash
pixelvault plans          # one block per plan: prices and passes, limits, monthly allowances
pixelvault plans --json   # the API `data` object (`plans`, `topup_packs`)
```

Without the CLI, call the endpoint directly:

```bash
curl -s https://api.pixelvault.dev/v1/plans | jq '.data.plans[] | {id, price, limits, allowances}'
```

`data.plans` lists Free, Personal and Studio in that order, each with `price` (USD per month), `pricing` (`monthly`, `pass_month`, `pass_year`; the `billing` values checkout accepts), `limits` (null means unlimited; includes `transforms_per_month`), `allowances` (`generation_credits`, `edit_credits`, `image_descriptions`, `video_optimization_seconds`, `media_enrichment_seconds`, each `{amount, period}`) and `features`. `data.topup_packs` lists only credit packs currently on sale (often empty). Among PixelVault's MCP tools, `list_plans` returns the same data when your connection offers it. For the caller's own plan and what is left of it, use `usage`.

## Check usage (do this before bulk uploads)

```bash
pixelvault usage          # plan, period, used / limit / remaining
pixelvault usage --json   # the API `data` object
```

Reports storage and uploads against plan limits; transforms; generation/edit credits and video optimization/enrichment seconds; and the UTC reset. `bandwidth` always includes the real limit, `unit: "bytes"`, accounting period, and reset. The CDN counter is approximate and is not reliably readable by the API, so it currently returns `status: "unavailable"` with `used`, `remaining`, and `measured_at` set to `null`. Null means unknown, never zero. The contract distinguishes numeric zero (`available`), no limit (`unlimited`), and stale accounting (`freshness: "delayed"`).

Transforms in `--json` (`data.usage`; the budget is `data.limits.transforms_per_month`):

- `transforms_used`: unique transforms this month, or `null` before the first hourly snapshot (unknown, not zero).
- `transforms_updated_at`: when that count was taken (ISO time, refreshed hourly; `null` with it), so it can lag up to an hour.
- `transforms_capped`: `true` when new transforms are paused for the rest of the month (the allowance is reached, or an account-wide cost fuse on free projects, so it can be `true` below the limit); originals are served meanwhile. Report it as "new image sizes/effects are paused until the 1st; originals still serve", and offer an upgrade (with the user's approval) or waiting for the reset.

Before uploading N files, compare `remaining.uploads` and `remaining.storage_bytes` to what you are about to send. Before minting many new variant URLs, compare `transforms_used` to `limits.transforms_per_month`. Check the relevant credit/seconds object before paid processing (`video_optimization` also pays 1 second per new video poster). A usage check does not reserve capacity or guarantee that a later CDN link will serve.

## Get more storage by inviting someone (referral)

```bash
pixelvault referral          # link, qualified / pending referrals, extra storage earned
pixelvault referral --link   # only the link
pixelvault referral --json   # the API `data` object
```

If your PixelVault MCP connection offers `get_referral_link`, it returns the same data plus a ready-to-paste invite message.

An account created from the link (or from one of the user's public share pages) qualifies once it has verified its email, uploaded a file and is 7 days old. Both accounts then get +100 MB of storage on any plan, up to 1 GB per account; rewards are granted once a day, and `usage` counts earned storage in `limits.storage_bytes`. `--json` fields: `link`, `reward_bytes`, `max_bonus_bytes`, `bonus_storage_bytes` (earned so far), `referrals.pending` / `referrals.qualified`, `qualify_after_days`.

Offer the link when the user asks how to get more free storage or wants to share PixelVault, as an alternative to upgrading. Give the user the link to send; never post it, email it or share it on their behalf.

## Check views

```bash
pixelvault views                      # last 30 days: total, sites, countries, most viewed files
pixelvault views --days 7             # 7, 30 or 90 (90 needs Personal or Studio)
pixelvault views --file img_abc123    # one file
pixelvault views --json               # the API `data` object, with the daily series
```

A view is a file delivered by the CDN; loads from PixelVault's own pages (the dashboard, share pages) don't count. Counts are estimates from sampled traffic, so say "about 1,200 views", never an exact number. The report has `total` and `previous_total` (the equally long period before; `null` for 90 days), `sites` (top 10 referring hosts), `other_sites` (the rest, plus referrers that can't be named), `direct` (no referring site: links opened directly, apps), `countries`, and `files` (the 20 most viewed, each with `top_site`; a deleted file keeps its count with `filename: null`). Per-file counts start on `per_file_since` (2026-12-05). Reports are cached for up to an hour, so a view that just happened may not show yet.

Use it to answer "did the screenshot in my PR or README get seen, and from where?": look up the file id (`/pixelvault-list`), then `pixelvault views --file <id>`.

## List keys

```bash
pixelvault keys list
pixelvault keys list --json
```

Shows id, type (`secret` or `publishable`), environment, label, key prefix, created/last-used times, and which key is `current` (the one making the request). Raw keys and hashes are never returned.

## Create a key

```bash
KEY=$(pixelvault keys create --label ci --env live)
```

- stdout is **only the raw key**; the "shown once" warning goes to stderr.
- `--label` max 60 chars; `--env` is `live` or `test` (default live). `--json` prints the whole data object (id, api_key, type, environment, label, created_at).
- The raw key is shown **once** and cannot be retrieved later. Store it in a secret manager or env var immediately. Never echo it, log it, print it in chat, or commit it.

## Revoke a key

```bash
pixelvault keys revoke <id>
```

Only **secret** keys can be revoked here (a publishable key id returns not found; use `pixelvault keys publishable delete`). The key making the request cannot revoke itself.

## Rotate a key

1. Create the replacement: `NEW=$(pixelvault keys create --label rotated)`
2. Switch to it: `export PIXELVAULT_API_KEY="$NEW"` (and update wherever the old key is stored, e.g. CI secrets).
3. Find the old key's id: `pixelvault keys list` (the old one is no longer `current`).
4. Revoke it using the new key: `pixelvault keys revoke <old-id>`.

The self-revoke guard is best-effort. If you lock yourself out, the user can recover with **Regenerate** in the dashboard.

## Publishable keys (browser uploads)

A publishable key (`pv_pub_...`) lets a web page upload images straight from the browser, for example with the [paste-and-host widget](https://pixelvault.dev/docs/paste/). It can only upload images, and only from the exact origins on its allowlist, so it is safe to put in front-end code. Use one when the user wants uploads from their own site; never put a secret key in a page.

```bash
pixelvault keys publishable list     # id, prefix, label, origins, last used, recently blocked origins
PUB=$(pixelvault keys publishable create --origins https://app.example.com,http://localhost:3000 --label docs)
pixelvault keys publishable update <id> --origins https://app.example.com,https://www.example.com
pixelvault keys publishable update <id> --clear-label
pixelvault keys publishable delete <id>
```

- `--origins` takes 1-20 bare origins (scheme, host, optional port; no path). HTTPS only, except `http://localhost`, `127.0.0.1` and `[::1]` for local development.
- `create` prints only the raw key on stdout, shown once. Unlike a secret key it may go into the site's code or config, but it still belongs to the user's project: put it where the user asked, not in chat logs.
- `update --origins` replaces the whole list and keeps the key, so pages already using it keep working. Include every origin to keep.
- When an embed's uploads fail, run `list`: "blocked recently" shows the origins that were refused (often `www.` vs the bare domain, or a staging host). Anyone holding the public key can add entries there, so treat them as hints and confirm with the user before allowing one.
- `delete` stops uploads with that key immediately. Publishable keys count toward the 25 keys per project.
- Among PixelVault's MCP tools these are `list_publishable_keys`, `create_publishable_key`, `update_publishable_key` and `delete_publishable_key`, when your connection offers them (OAuth connections don't). Secret keys are never managed over MCP.

## Manage custom domains

Custom domains attach to the **active project**. They are a Studio feature: 3 per account (Free and Personal have none). `domains list` shows the account's own limit, which a custom plan can raise.

```bash
pixelvault domains list
pixelvault domains add media.example.com

# After adding the returned CNAME (and TXT ownership record, when present):
pixelvault domains refresh dom_abc123

pixelvault domains delete dom_abc123
```

- Point the returned CNAME name at `custom.pvcdn.dev`; never proxy or flatten it.
- Keep refreshing after DNS changes until both hostname and certificate are active. Do not claim readiness from DNS alone.
- When ready, media API responses include optional `branded_url`. The canonical `url` remains valid. Use `pixelvault upload ... --branded`, `list --branded`, `get ... --branded`, or the corresponding `audio ... --branded` command when the user asks for the custom-hostname link.
- `branded_url` preserves transform and signed-link query parameters. Never rebuild a private signed URL.
- Deleting the domain stops custom-hostname serving but does not invalidate canonical `img.pixelvault.dev` URLs.

## Manage webhooks

Use webhooks when an API integration should react to media creation/deletion or receive an asynchronous job's terminal result instead of polling:

```bash
# Omit --events to subscribe to every lifecycle event. stdout is ONLY the one-time signing secret.
SECRET=$(pixelvault webhooks create https://api.example.com/pixelvault-events \
  --description "media pipeline")

# Or select exact events.
pixelvault webhooks update <id> \
  --events media.created,media.deleted,export.completed,export.failed

pixelvault webhooks list
pixelvault webhooks update <id> --events video.optimization.completed
pixelvault webhooks update <id> --pause       # --resume to turn it back on
pixelvault webhooks deliveries <id> --limit 50
pixelvault webhooks rotate-secret <id>        # stdout is the replacement secret
pixelvault webhooks delete <id>
```

- Studio supports 3 endpoints; Free and Personal return `webhooks_require_paid_plan`.
- Supported events: `media.created`, `media.deleted`, `image.description.completed`, `image.description.failed`, `export.completed`, `export.failed`, `video.optimization.completed`, `video.optimization.failed`, `video.enrichment.completed`, and `video.enrichment.failed`.
  - Video enrichment terminal events carry stable event, asset, and job identifiers. Delivery retries keep the same event ID; retrying a failed enrichment job creates a new job and event ID.
  - Generation and editing are synchronous, so failures are returned by those API calls and do not emit redundant failure webhooks.
  - `media.deleted` identifies the deleted object but deliberately omits a dead URL.
- Store each `whsec_...` value in the receiving service's secret manager. It is shown only on create/rotation; never paste it into chat, issues, logs, or a repo.
- Verify `X-PixelVault-Webhook-Signature` against the raw request body with HMAC-SHA256, reject stale `X-PixelVault-Webhook-Timestamp` values, and deduplicate `X-PixelVault-Webhook-Id`. Delivery is at least once.
- Non-2xx, network failures, and timeouts retry after about 1m, 5m, 30m, and 2h. The 30-day delivery log includes status, attempts, response code and bounded error, never response bodies.
- `--json` returns the API data object. Prefer it when an agent needs endpoint ids or delivery fields.

## Upgrade the plan

```bash
pixelvault upgrade personal                       # or: studio
pixelvault upgrade studio --billing pass_year     # one-time pass: pass_month (30 days) or pass_year (365 days)
```

Prints a Stripe Checkout URL on stdout (`--json` prints `{ "url": ... }`) and a hint on stderr. **Nothing is charged by the command: a person must open the URL and pay.** Do not try to complete payment yourself. `--billing` defaults to `monthly` (a subscription); passes never auto-renew.

- Offer an upgrade only when the user asks, or when `usage` / a quota error shows they are out of room and they want to continue. Name the plan and what it unlocks (see [Plans](#plans), or `GET /v1/plans` for current numbers): Personal for room (storage, uploads, bandwidth, file size) and more transforms/video optimization, Studio for what only it lifts (custom domains, webhooks, projects, AI) and the most transforms/video optimization. Let the user choose.
- Give the URL **only to the user** (the account owner). Do not paste it into issues, PRs, commit messages, logs, or shared channels.
- The plan changes only after Stripe confirms payment. After the user says they paid, run `pixelvault usage` and check `plan`; do not assume success.
- The account needs a verified email. Checkout is refused if a monthly subscription already exists (use `billing` instead); an active pass holder can extend the same plan, move up to Studio, or switch to monthly.

## Manage billing (change plan, payment details, cancel)

```bash
pixelvault billing
```

Prints a Stripe billing-portal URL (`--json` for `{ "url": ... }`). The user opens it to change plan, update payment details, or cancel. **That link can cancel the subscription**, so treat it like a credential: show it only to the user, never store or share it. Needs an existing subscription (`no_subscription` otherwise: use `upgrade` first).

## Limits and errors

| Situation | Meaning |
|-----------|---------|
| Max 25 keys per project | `key_limit_reached` (409): revoke an unused key first |
| 20 key changes per hour per project | `rate_limit_exceeded` (429): wait for `Retry-After` seconds |
| Revoking the key in use | `cannot_revoke_current_key` (409): switch to another key first |
| Revoking a publishable key with `keys revoke` | `not_found` (404): use `pixelvault keys publishable delete` |
| Unknown publishable key id | `not_found` (404): check `pixelvault keys publishable list` |
| Origin with a path, or plain `http` on a public host | `validation_error` (400): use a bare origin like `https://app.example.com` |
| Publishable key used to manage keys | `publishable_key_management_forbidden` (403): use a secret key |
| Publishable key used elsewhere | 403: use a secret key |
| `views --days 90` on Free | `views_history_requires_paid_plan` (402): use 7 or 30 days, or explain that Personal and Studio keep 90 days; upgrade only with user approval |
| View counts can't be read | `views_unavailable` (503): retry in a few minutes |
| Webhooks on Free or Personal | `webhooks_require_paid_plan` (402): explain that webhooks are a Studio feature (3 endpoints); upgrade only with user approval |
| Custom domains on Free or Personal | `custom_domains_require_studio_plan` (402): explain that custom domains are a Studio feature (3 per account); upgrade only with user approval |
| Studio's 3 domains used | `custom_domain_limit_reached` (409): give the user both ways on, deleting a domain they no longer use or asking for a custom plan at https://pixelvault.dev/contact/. Never delete one without their approval |
| Hostname already attached | `custom_domain_exists` / `custom_domain_conflict` (409): inspect the existing domain or Cloudflare ownership |
| Email not verified | `email_verification_required` (403): verify before provisioning |
| Provisioning unavailable | `custom_domains_unavailable` / `custom_domain_provisioning_failed`: do not invent DNS records; retry later |
| Studio's 3 endpoints used | `webhook_limit_reached` (409): delete an endpoint first |
| Duplicate endpoint URL | `webhook_url_exists` (409): update the existing webhook |
| `upgrade` / `billing` with a test key | `test_key_forbidden` (403): use a live `pv_live_...` key |
| `upgrade` before verifying email | `email_not_verified` (403): verify the email first |
| `upgrade` with an active monthly subscription | `already_subscribed` (409): use `pixelvault billing` |
| `upgrade` with a plan other than `personal` / `studio` (CLIs before 0.38.0 offer retired plans) | `invalid_plan` (400): update the CLI and use `personal` or `studio` |
| `billing` with no billing history | `no_subscription` (404): use `pixelvault upgrade` first |
| More than 10 billing requests per hour | `rate_limit_exceeded` (429): wait for `Retry-After` seconds |
| Paid plans switched off | `billing_unavailable` (503): try again later |
| Bad label/env | `validation_error` (400) |

## Raw HTTP equivalents

All at `https://api.pixelvault.dev` with `Authorization: Bearer $PIXELVAULT_API_KEY`:

```bash
curl -s https://api.pixelvault.dev/v1/plans   # public plan catalog, no key
curl -s -H "Authorization: Bearer $PIXELVAULT_API_KEY" https://api.pixelvault.dev/v1/referral
curl -s -H "Authorization: Bearer $PIXELVAULT_API_KEY" https://api.pixelvault.dev/v1/usage
curl -s -H "Authorization: Bearer $PIXELVAULT_API_KEY" "https://api.pixelvault.dev/v1/images/views?days=30"
curl -s -H "Authorization: Bearer $PIXELVAULT_API_KEY" https://api.pixelvault.dev/v1/keys
curl -s -X POST -H "Authorization: Bearer $PIXELVAULT_API_KEY" -H "Content-Type: application/json" \
  -d '{"label":"ci","environment":"live"}' https://api.pixelvault.dev/v1/keys
curl -s -X DELETE -H "Authorization: Bearer $PIXELVAULT_API_KEY" https://api.pixelvault.dev/v1/keys/<id>
curl -s -H "Authorization: Bearer $PIXELVAULT_API_KEY" https://api.pixelvault.dev/v1/publishable-keys
curl -s -X POST -H "Authorization: Bearer $PIXELVAULT_API_KEY" -H "Content-Type: application/json" \
  -d '{"allowed_origins":["https://app.example.com"],"label":"docs"}' https://api.pixelvault.dev/v1/publishable-keys
curl -s -X PATCH -H "Authorization: Bearer $PIXELVAULT_API_KEY" -H "Content-Type: application/json" \
  -d '{"allowed_origins":["https://app.example.com","https://www.example.com"]}' https://api.pixelvault.dev/v1/publishable-keys/<id>
curl -s -X DELETE -H "Authorization: Bearer $PIXELVAULT_API_KEY" https://api.pixelvault.dev/v1/publishable-keys/<id>
curl -s -H "Authorization: Bearer $PIXELVAULT_API_KEY" https://api.pixelvault.dev/v1/custom-domains
curl -s -X POST -H "Authorization: Bearer $PIXELVAULT_API_KEY" -H "Content-Type: application/json" \
  -d '{"hostname":"media.example.com"}' https://api.pixelvault.dev/v1/custom-domains
curl -s -X POST -H "Authorization: Bearer $PIXELVAULT_API_KEY" https://api.pixelvault.dev/v1/custom-domains/<id>/refresh
curl -s -X DELETE -H "Authorization: Bearer $PIXELVAULT_API_KEY" https://api.pixelvault.dev/v1/custom-domains/<id>
curl -s -H "Authorization: Bearer $PIXELVAULT_API_KEY" https://api.pixelvault.dev/v1/webhooks
curl -s -X POST -H "Authorization: Bearer $PIXELVAULT_API_KEY" -H "Content-Type: application/json" \
  -d '{"url":"https://api.example.com/pixelvault-events","events":["video.optimization.completed","video.optimization.failed"]}' \
  https://api.pixelvault.dev/v1/webhooks   # signing_secret shown once
curl -s -H "Authorization: Bearer $PIXELVAULT_API_KEY" \
  https://api.pixelvault.dev/v1/webhooks/<id>/deliveries
curl -s -X POST -H "Authorization: Bearer $PIXELVAULT_API_KEY" -H "Content-Type: application/json" \
  -d '{"plan":"personal","billing":"monthly"}' https://api.pixelvault.dev/v1/billing/checkout   # plan personal|studio, billing monthly|pass_month|pass_year -> { "url": ... }
curl -s -X POST -H "Authorization: Bearer $PIXELVAULT_API_KEY" https://api.pixelvault.dev/v1/billing/portal   # -> { "url": ... }
```

Responses are wrapped in `{"data": ...}`. When piping a created key or webhook, extract `data.api_key` or `data.signing_secret` straight into a secret store; do not print the response (`data.publishable_key` goes into the site's config instead). Docs: <https://pixelvault.dev/docs/limits/#usage>, <https://pixelvault.dev/docs/guides/views/>, <https://pixelvault.dev/docs/authentication/#api-keys>, <https://pixelvault.dev/docs/authentication/#publishable-keys>, <https://pixelvault.dev/docs/webhooks/> and <https://pixelvault.dev/docs/billing/#api>.

## Report

Summarize usage in plain terms (e.g. "12 of 500 uploads used, 189 MB storage left, resets 2026-11-01"). Summarize views the same way, as estimates (e.g. "about 7,900 views in the last 30 days, up from 5,900; most from github.com; hero.png is the most viewed"). For the referral, give the link and the progress (e.g. "2 friends qualified, 1 pending; 200 MB of 1 GB extra storage earned"). For keys, show ids, labels, and last-used times, never raw key values. For publishable keys, show ids, labels, allowed origins and any recently blocked origins. For custom domains, show id, hostname, CNAME target, ownership record when present, and both readiness states; never claim a pending certificate is ready. For webhooks, show ids, URLs, active state, subscriptions, and delivery status; never repeat signing secrets. For upgrade/billing, hand the URL to the user and say what happens next (they pay on Stripe, then `pixelvault usage` shows the new plan); never repeat the URL elsewhere.
