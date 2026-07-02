# Profile Management

Covers Cloud API profile lookup and common management calls.

## Core Rules

- The standard way to get `profile_id` is Cloud API `POST /profile/search`.
- The local Launcher cannot search regular profiles by name.
- Cloud operations such as create, update, move, clone, and restore require a Bearer token.
- Remove, permanent delete, password protection, and security restrictions are dangerous operations.
- Do not reproduce the full fingerprint field encyclopedia here. Provide minimal recipes and route to the official profile create/update documentation when needed.

## Search Profile By Name

Endpoint:

```text
POST https://api.multilogin.com/profile/search
```

Official purpose: "Search profiles."

Recipe:

```bash
curl -sS "https://api.multilogin.com/profile/search" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"is_removed":false,"limit":20,"offset":0,"search_text":"<PROFILE_NAME>","storage_type":"all","order_by":"created_at","sort":"asc"}'
```

Handling:

- If exactly one profile matches, use the returned `profile_id` and `folder_id`.
- If multiple profiles match, list candidates; do not guess.
- If no profile matches, ask for another keyword or narrow by folder.

## Search Profile By Folder

Recipe:

```bash
curl -sS "https://api.multilogin.com/profile/search" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"is_removed":false,"limit":20,"offset":0,"folder_id":"<FOLDER_ID>","search_text":"<PROFILE_NAME>","storage_type":"all","order_by":"created_at","sort":"asc"}'
```

## Paginated Search

Recipe:

```bash
curl -sS "https://api.multilogin.com/profile/search" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"is_removed":false,"limit":100,"offset":0,"storage_type":"all","order_by":"created_at","sort":"asc"}'
```

Rules:

- Use `limit` and `offset`.
- For large result sets, request batches sequentially; do not flood the API.
- Recipes must not depend on `jq`.

## Create Profile

Endpoint:

```text
POST https://api.multilogin.com/profile/create
```

Official description: "Create a new regular profile. Fingerprint parameters need providing only if flags set to `Custom`."

Basic request shape:

```bash
curl -sS "https://api.multilogin.com/profile/create" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"name":"<PROFILE_NAME>","browser_type":"<BROWSER_TYPE>","folder_id":"<FOLDER_ID>","os_type":"<OS_TYPE>","parameters":{"storage":{"is_local":false,"save_service_worker":true}}}'
```

Rules:

- If required fields are missing, ask the user. Do not invent browser, OS, proxy, or fingerprint values.
- Proxy fields are sensitive; do not expose proxy passwords in summaries.
- Fingerprint parameters need providing only if flags are set to `Custom`; this skill does not expand the full fingerprint schema.

## Full Update Profile

Endpoint:

```text
POST https://api.multilogin.com/profile/update
```

Official description: "Update a profile. Fingerprint parameters need providing only if flags set to `Custom`."

Recipe:

```bash
curl -sS "https://api.multilogin.com/profile/update" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"profile_id":"<PROFILE_ID>","name":"<PROFILE_NAME>","notes":"<NOTES>"}'
```

Notes:

- A full update may overwrite fields that are not included in the payload. Confirm the payload before use.
- Prefer `partial_update` when only a few fields need changes.

## Partial Update Profile

Endpoint:

```text
POST https://api.multilogin.com/profile/partial_update
```

Official description: "Update a profile partially according to your requirements. Fingerprint parameters need providing only if flags set to `Custom`."

Recipe:

```bash
curl -sS "https://api.multilogin.com/profile/partial_update" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"profile_id":"<PROFILE_ID>","name":"<PROFILE_NAME>","notes":"<NOTES>"}'
```

Proxy update example:

```bash
curl -sS "https://api.multilogin.com/profile/partial_update" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"profile_id":"<PROFILE_ID>","proxy":{"type":"http","host":"<PROXY_HOST>","port":8080,"username":"<PROXY_USERNAME>","password":"<PROXY_PASSWORD>","save_traffic":false}}'
```

## Move Profile

Endpoint:

```text
POST https://api.multilogin.com/profile/move
```

Official description: "Move profiles to a specified folder."

Recipe:

```bash
curl -sS "https://api.multilogin.com/profile/move" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"dest_folder_id":"<FOLDER_ID>","ids":["<PROFILE_ID>"]}'
```

## Clone Profile

Endpoint:

```text
POST https://api.multilogin.com/profile/clone
```

Official endpoint name: `Profile Clone`.

Recipe:

```bash
curl -sS "https://api.multilogin.com/profile/clone" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"profile_id":"<PROFILE_ID>","times":1}'
```

## Remove Profile

Endpoint:

```text
POST https://api.multilogin.com/profile/remove
```

Official description: "Remove profiles. Setting the value of permanently allows managing profile deletion. Deleting with False allows recovering deleted profiles when needed."

Recipe, only after user confirmation:

```bash
curl -sS "https://api.multilogin.com/profile/remove" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"ids":["<PROFILE_ID>"],"permanently":false}'
```

Rules:

- Read `dangerous-ops.md` before execution.
- `permanently:true` is high-risk permanent deletion.
- Do not execute when the user only says vague phrases such as "clean up" or "remove unused ones".

## Restore Profile

Endpoint:

```text
POST https://api.multilogin.com/profile/restore
```

Official description: "Restore profiles deleted with the `permanently` value set to `False`."

Recipe:

```bash
curl -sS "https://api.multilogin.com/profile/restore" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"ids":["<PROFILE_ID>"]}'
```

## Profile Metas

Endpoint:

```text
POST https://api.multilogin.com/profile/metas
```

Official description: "Fetch metas of profiles. The number of parameters depends on the data specified when profiles have been created."

Recipe:

```bash
curl -sS "https://api.multilogin.com/profile/metas" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"ids":["<PROFILE_ID>"]}'
```

## Profile Summary

Endpoint:

```text
GET https://api.multilogin.com/profile/summary?meta_id=<META_ID>
```

Official description: "Fetch profile fingerprints."

Recipe:

```bash
curl -sS "https://api.multilogin.com/profile/summary?meta_id=<META_ID>" \
  -H "Authorization: Bearer <TOKEN>"
```

## Tags

Create tag:

Official description: "Create a tag. Default tag color is `gray`."

```bash
curl -sS "https://api.multilogin.com/tag/create" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"tags":[{"name":"<TAG_NAME>","color":"#3366ff"}]}'
```

Update tag:

Official description: "Update an existing tag."

```bash
curl -sS "https://api.multilogin.com/tag/update" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"tag_id":"<TAG_ID>","name":"<TAG_NAME>","color":"#3366ff"}'
```

Assign tag:

Official description: "Use tags in a specific profile."

```bash
curl -sS "https://api.multilogin.com/tag/assign" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"profile_id":"<PROFILE_ID>","tags":["<TAG_ID>"]}'
```

Search tag:

Official description: "Search tags."

```bash
curl -sS "https://api.multilogin.com/tag/search" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"search_text":"<TAG_NAME>","limit":20,"offset":0,"order_by":"created_at","sort":"asc"}'
```

Remove tag only after confirmation:

Official description: "Remove a tag."

```bash
curl -sS "https://api.multilogin.com/tag/remove" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"ids":["<TAG_ID>"]}'
```

## Profile Password / Security

Related endpoints:

- `POST https://api.multilogin.com/profile/security/enable`
- `POST https://api.multilogin.com/profile/security/disable`
- `POST https://api.multilogin.com/profile/login`

Rules:

- These are dangerous or sensitive operations.
- Do not place them in the quick path.
- Before execution, confirm profile ID, impact, and restrictions.
- `profile/security/enable`: "Set password to a specific profile."
- `profile/login`: "Log into a profile."
