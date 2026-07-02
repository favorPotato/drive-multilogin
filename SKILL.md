---
name: drive-multilogin
description: Manage Multilogin browser profiles through the official Cloud API and local Launcher API, using reviewable curl commands for sign-in, lookup, create, update, start, stop, and risk confirmation.
---

# Multilogin API

Use this skill when the user asks to operate browser profiles through the Multilogin API:

- Sign in to the Multilogin API
- Query workspaces, folders, and profiles
- Create, update, move, clone, or restore profiles
- Start, stop, or get profile runtime status
- Manage tags, validate proxies, import or export cookies
- Confirm before deletion, token, password, 2FA, cookie overwrite, or other dangerous operations

Do not use this skill for:

- In-browser page automation, DOM work, screenshots, scraping, or business operations
- Selenium, Playwright, or Puppeteer page control
- Reading local Multilogin App login state or internal caches
- Treating automation tokens as the default authentication path
- Full Script Runner, Object Storage, or Pre-made Cookies workflows
- Account security tutorials or 2FA setup flows
- Building a CLI, SDK, or Node/Python wrapper

## Fixed Entry Points

Cloud API:

```text
https://api.multilogin.com
```

Local Launcher API:

```text
https://launcher.mlx.yt:45001
```

Do not ask the user to configure base URL environment variables. Recipes may use local shell variables, but they must clearly show the real base URL.

## Core Rules

- Default to short-lived sign-in: `POST /user/signin`.
- For `signin`, "The password must be hashed with the md5 algorithm."
- The regular token has 30 minutes of lifetime.
- "Most of the API requests must be authenticated using Bearer Token."
- Keep short-lived tokens in the current flow only; do not persist them.
- For each new Cloud API flow, sign in again or refresh only when the user explicitly asks.
- Use `Content-Type: application/json` for JSON requests.
- Use `Authorization: Bearer <TOKEN>` when authentication is required.
- Check the HTTP status and response body fields `status.http_code`, `status.error_code`, and `status.message` after every response.
- On failure, stop the follow-up chain and report `status.message`.
- Do not depend on Node, Python, Playwright, `jq`, or a custom CLI.
- Conversation summaries must not expose full passwords, tokens, refresh tokens, proxy passwords, or cookies by default. If the user explicitly asks to export or view raw values, prefer writing them to a user-specified file, or show them only after confirmation.

## Default Flow

Open a profile:

1. Call `POST /user/signin` with `MULTILOGIN_EMAIL` and `MULTILOGIN_PASSWORD_MD5`.
2. If multiple workspaces exist, list candidates for the user to choose from. If needed, call `POST /user/refresh_token` to switch workspace.
3. If the user provided a folder name, call `GET /workspace/folders` to find `folder_id`.
4. Call `POST /profile/search` with the profile name to find `profile_id` and `folder_id`.
5. If multiple profiles match, list candidates and ask the user to choose.
6. Call `GET /api/v2/profile/f/:folder_id/p/:profile_id/start`.
7. Return Launcher data only; do not connect an automation framework.

Close a profile:

1. Confirm `profile_id`.
2. Call `GET /api/v1/profile/status/p/:profile_id`.
3. If it is already stopped, report the current status.
4. If it is running, call `GET /api/v1/profile/stop/p/:profile_id`.

Create or update a profile:

1. Confirm the target workspace and folder first.
2. Ask only for missing required fields; do not invent browser, OS, proxy, or fingerprint settings.
3. Use `POST /profile/create` for create.
4. Use `POST /profile/update` for full update.
5. Use `POST /profile/partial_update` for partial update.

## Quick Recipes

Short-lived sign-in:

```bash
curl -sS "https://api.multilogin.com/user/signin" \
  -H "Content-Type: application/json" \
  -d '{"email":"<EMAIL>","password":"<MD5_PASSWORD>"}'
```

List workspaces:

```bash
curl -sS "https://api.multilogin.com/user/workspaces" \
  -H "Authorization: Bearer <TOKEN>"
```

List folders:

```bash
curl -sS "https://api.multilogin.com/workspace/folders" \
  -H "Authorization: Bearer <TOKEN>"
```

Search profile by name:

```bash
curl -sS "https://api.multilogin.com/profile/search" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"is_removed":false,"limit":20,"offset":0,"search_text":"<PROFILE_NAME>","storage_type":"all","order_by":"created_at","sort":"asc"}'
```

Start profile:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v2/profile/f/<FOLDER_ID>/p/<PROFILE_ID>/start"
```

Stop profile:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/profile/stop/p/<PROFILE_ID>"
```

Get all profile statuses:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/profile/statuses"
```

## Reference Navigation

- API contract, authentication header, response checks, shell quoting: `references/api-contract.md`
- Short-lived sign-in, refresh token, workspace, folder: `references/auth-workspace.md`
- Profile search, create, update, move, clone, remove, restore, tags: `references/profile-management.md`
- Local Launcher start, stop, runtime status, quick profile: `references/launcher.md`
- Proxy, cookies, profile data, import/export entry points: `references/proxy-cookies-data.md`
- Dangerous operations such as deletion, token, password, 2FA, and cookie overwrite: `references/dangerous-ops.md`

## Safety Boundary

Dangerous operations must not appear in the quick path. When the user asks to remove, permanently delete, revoke tokens, change password, change 2FA, import or overwrite cookies, stop all, delete objects, delete folders, or delete tags, first read `references/dangerous-ops.md`, list target IDs, count, impact, and risks, then wait for explicit user confirmation before executing.
