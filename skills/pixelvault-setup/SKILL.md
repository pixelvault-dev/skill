---
name: pixelvault-setup
description: Set up PixelVault CLI — install the CLI and configure API key authentication. Use when the user wants to configure PixelVault, "set up image hosting", "connect PixelVault", get an API key for image uploads, or when pixelvault-upload fails due to missing auth.
disable-model-invocation: true
---

# PixelVault Setup

Install and configure the PixelVault CLI for image hosting.

## Steps

### 1. Check if CLI is installed

```bash
which pixelvault
```

If not found, install it:

```bash
npm install -g pixelvault-cli
```

### 2. Check if already configured

```bash
pixelvault whoami --json
```

If this succeeds, the user is already set up. Show them their current config and ask if they want to reconfigure.

### 3. Configure authentication

Ask the user which option they prefer. First ask whether they already have a
PixelVault account (including one created with "Sign in with GitHub/Google").
If they do, use Option B; never register a second account for them.

**Option A — Existing API key:**
If the user already has a PixelVault API key, set it directly:

```bash
pixelvault config set api_key <their-key>
```

**Option B — Existing account, no key at hand:**
Ask the user for the email address of their account, then send a sign-in code.
This works for GitHub/Google sign-ups, which have no password:

```bash
pixelvault login --email <their-email>
```

A 6-digit code (valid 10 minutes) is emailed to that address. Ask the user for
it, then finish:

```bash
pixelvault login --email <their-email> --code <code>
```

This saves a new API key (labelled "PixelVault CLI" in the dashboard) and marks
the email verified.

**Option C — Environment variable:**
For CI/CD or headless usage, suggest adding to their shell profile:

```bash
export PIXELVAULT_API_KEY=pv_live_xxx
```

**Option D — Create new account:**
Only if the user has no account. Ask the user for their email address, then
create a **passwordless** account — do NOT invent or prompt for a password:

```bash
pixelvault register --email <their-email> --passwordless
```

This creates the account, saves the API key automatically, and needs no
password. The user can set a password later to enable dashboard login via the
web "Forgot password" flow (https://pixelvault.dev/forgot-password/) — an API key
is all that's needed for uploads.

Note: uploads are limited until the user verifies their email, so use the
user's real address. Never make up an email address, and never retry with a
variation of one: if `register` says the email already exists, switch to
Option B with that same address. Disposable/temp-mail domains are rejected.

### 4. Verify

Confirm setup works:

```bash
pixelvault whoami
```

Should show email, project ID, and masked API key.

### 5. Done

Tell the user they're ready to upload images with `/pixelvault-upload <file>`.
