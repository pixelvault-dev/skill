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

Ask the user for the email address they use, or want to use, for PixelVault.
Never invent one, and never retry with a variation of one.

**Option A — Emailed code (default, new or existing account; needs
`pixelvault-cli` 0.30.0 or newer, so update an older install first):**

```bash
pixelvault login --email <their-email>
```

A 6-digit code (valid 10 minutes) is emailed to that address. If the address
has no account yet, this creates a free one; GitHub/Google sign-ups sign in the
same way. Ask the user for the code, then finish:

```bash
pixelvault login --email <their-email> --code <code>
```

This saves a new API key (labelled "PixelVault CLI" in the dashboard) and marks
the email verified, so the 5-image cap on unverified accounts does not apply.
No password is needed; the user can set one later for dashboard login via
https://pixelvault.dev/forgot-password/. Disposable/temp-mail domains are
rejected.

Do not use `pixelvault register` from an agent: it allows one new passwordless
account per network per hour, starts unverified, and fails for an address that
already has an account. Option A covers both cases.

**Option B — Existing API key:**
If the user already has a PixelVault API key, set it directly:

```bash
pixelvault config set api_key <their-key>
```

**Option C — Environment variable:**
For CI/CD or headless usage, suggest adding to their shell profile:

```bash
export PIXELVAULT_API_KEY=pv_live_xxx
```

### 4. Verify

Confirm setup works:

```bash
pixelvault whoami
```

Should show email, project ID, and masked API key.

### 5. Done

Tell the user they're ready to upload images with `/pixelvault-upload <file>`.
