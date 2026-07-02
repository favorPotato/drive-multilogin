# Proxy, Cookies And Data

Covers practical entry points for proxy, cookies, profile data, and import/export workflows.

## Core Rules

- Proxy passwords, cookies, and tokens are sensitive information; do not expose full values in conversation summaries by default.
- Cookie import or overwrite can affect account state and must not run by default.
- Long-tail flows are listed as entry points only; do not expand full state machines here.
- Confirm impact before cookie overwrite, object deletion, or profile import/export.

## Local Proxy Validation

Endpoint:

```text
POST https://launcher.mlx.yt:45001/api/v1/proxy/validate
```

Official description: "Check your proxy connection."

Recipe:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/proxy/validate" \
  -H "Content-Type: application/json" \
  -d '{"type":"http","host":"<PROXY_HOST>","port":8080,"username":"<PROXY_USERNAME>","password":"<PROXY_PASSWORD>"}'
```

Rules:

- `type`, `host`, and `port` must come from user input or an existing profile configuration.
- Do not expose proxy passwords in conversation summaries. If the user explicitly asks to view raw proxy configuration, follow the sensitive information rules.

## Profile Proxy

Generate proxy connection URL:

```text
POST https://profile-proxy.multilogin.com/v1/proxy/connection_url
```

Fetch proxy data:

```text
GET https://profile-proxy.multilogin.com/v1/user
```

Official description for fetch proxy data: "Fetch proxy-related data. The return value is in bytes."

Notes:

- This skill lists entry points only.
- Authentication and payload must be completed from the Multilogin profile-proxy documentation.
- Do not put the profile-proxy flow in the default start path.

## Cookie Import

Endpoint:

```text
POST https://launcher.mlx.yt:45001/api/v1/cookie_import
```

Official description: "Import cookies or pre-made cookies into your profiles."

Recipe, only after user confirmation:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/cookie_import" \
  -H "Content-Type: application/json" \
  -d '{"profile_id":"<PROFILE_ID>","folder_id":"<FOLDER_ID>","import_advanced_cookies":false,"cookies":"<COOKIES_JSON_STRING>"}'
```

Rules:

- The `cookies` field is a JSON string.
- Before execution, confirm target profile, folder, cookie source, and overwrite risk.
- Do not expose cookie contents in logs or replies.

## Cookie Export

Endpoint:

```text
POST https://launcher.mlx.yt:45001/api/v1/cookie_export
```

Official description: "Export cookies from your browser profiles."

Recipe:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/cookie_export" \
  -H "Content-Type: application/json" \
  -d '{"profile_id":"<PROFILE_ID>","folder_id":"<FOLDER_ID>"}'
```

Save to file:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/cookie_export" \
  -H "Content-Type: application/json" \
  -d '{"profile_id":"<PROFILE_ID>","folder_id":"<FOLDER_ID>"}' \
  -o "<OUTPUT_FILE>"
```

Rules:

- Cookie export usually means the user intentionally requested raw cookies.
- Prefer writing the response to a user-specified file.
- If the user asks to display cookie content directly, state that account state information will be exposed before showing it.
- Do not write cookie content to skill docs, config files, or persistent logs.

## Pre-made Cookies

Entry points:

- `GET https://cookies.multilogin.com/api/v1/cookies/metadata/websites`
- `POST https://cookies.multilogin.com/api/v1/cookies/metadata`
- `GET https://cookies.multilogin.com/api/v1/cookies/<PROFILE_ID>`
- `PUT https://cookies.multilogin.com/api/v1/cookies/metadata`

Official descriptions:

- Target website list: "Get a list of the target websites available as well as the keyword for the `target_website`."
- Cookies list: "Fetch cookies for a given profile, based on the target website in the cookies metatada created by `POST https://cookies.multilogin.com/api/v1/cookies/metadata`."

Notes:

- This skill lists entry points only.
- Confirm the target profile and impact before updating metadata.

## Bookmarks

Entry points:

- `GET https://launcher.mlx.yt:45001/api/v1/profile/:profile_id/bookmarks/export`
- `POST https://launcher.mlx.yt:45001/api/v1/profile/:profile/bookmarks/import`
- `POST https://launcher.mlx.yt:45001/api/v1/profile/:profile_id/bookmarks/copy/:source_profile_id`

Official descriptions:

- Export bookmarks: "Export bookmarks from a given profile."
- Import bookmarks: "Import bookmarks into a profile."
- Copy bookmarks: "Copy bookmarks from one profile to another."

When importing or copying bookmarks:

- `operation` may be `override` or `append`.
- `override` has overwrite risk and requires confirmation.

## Profile Import / Export

Entry points:

- `POST https://launcher.mlx.yt:45001/api/v1/profile/:profile_id/export`
- `GET https://launcher.mlx.yt:45001/api/v1/profile/exports/:export_id/status`
- `GET https://launcher.mlx.yt:45001/api/v1/profile/exports/statuses`
- `POST https://launcher.mlx.yt:45001/api/v1/profile/import`
- `GET https://launcher.mlx.yt:45001/api/v1/profile/imports/:import_id/status`
- `GET https://launcher.mlx.yt:45001/api/v1/profile/imports/statuses`

Official descriptions:

- Profile export: "Export a profile."
- Export status by profile: "Get status of profile export by export ID."
- Export status all: "Get status of all export profile operations."
- Profile import: "Import a profile. Specify `is_local` to indicate a profile type (local or cloud)."
- Import status by profile: "Get status of profile import by export ID."
- Import status all: "Get status of profile import operations."

Notes:

- This skill does not expand the full state machine.
- Before import, confirm local path, target workspace/folder, and overwrite risk.

## Unlock Locked Profiles

Endpoint:

```text
GET https://api.multilogin.com/bpds/profile/unlock_profiles
```

Recipe:

```bash
curl -sS "https://api.multilogin.com/bpds/profile/unlock_profiles" \
  -H "Authorization: Bearer <TOKEN>"
```

Notes:

- Official description: "Unlocks all the locked. To unlock specific profiles, pass the IDs in the request body. Sending a request without any request body unlocks all the profiles."
- Confirm the current workspace and impact before execution.

## Object Storage

Entry points:

- `POST https://launcher.mlx.yt:45001/api/v1/object_storage/upload`
- `POST https://launcher.mlx.yt:45001/api/v1/object_storage/create_and_upload`
- `GET https://api.multilogin.com/api/v1/resources/object_profile_usages?object_id=<OBJECT_ID>`
- `GET https://api.multilogin.com/api/v1/resources/types`
- `GET https://api.multilogin.com/api/v1/resources/statistics`
- `GET https://api.multilogin.com/api/v1/resources/metas`
- `GET https://api.multilogin.com/api/v1/resources/:id/meta`
- `GET https://api.multilogin.com/api/v1/resources/:id/delete`
- `GET https://api.multilogin.com/api/v1/resources/:id/restore`
- `POST https://launcher.mlx.yt:45001/api/v1/object_storage/local_to_cloud`
- `GET https://launcher.mlx.yt:45001/api/v1/object_storage/<id_upload>/download`
- `POST https://api.multilogin.com/api/v1/resources/<object_id>/enable_for_profiles`
- `POST https://api.multilogin.com/api/v1/resources/<object_id>/disable_for_profiles`
- `POST https://api.multilogin.com/api/v1/resources/profile_object_usages`

Official descriptions:

- Upload object: "This endpoint allows you to upload an object to the storage."
- Create and upload: "This endpoint allows you to upload an object to the storage."
- Object profile usages: "This endpoint retrieves the usage details of a specific object profile based on the provided `object_id`."
- Get list of object types: "This endpoint makes an HTTP GET request to retrieve the resource types available."
- Get statistics for objects: "This endpoint allows you to retrieve statistics for the available resources."
- Get objects meta: "This endpoint makes an HTTP GET request to retrieve metas from the specified resource."
- Get object meta by ID: "This endpoint retrieves the meta data for a specific resource identified by its unique ID."
- Delete object: "This endpoint sends an HTTP GET request to delete a specific resource identified by the resource ID."
- Restore object: "This endpoint makes an HTTP GET request to retrieve a specific resource by its ID and restore it."
- Enable extension: "This endpoint enables the specified object for the associated profiles."
- Disable extension: "This endpoint makes an HTTP POST request to disable a resource for specific profiles."
- List of objects per profile: "This endpoint allows you to retrieve the usage statistics for a specific profile object."

Notes:

- Object delete, restore, enable, and disable are high-risk or state-changing operations.
- This skill lists entry points only.
