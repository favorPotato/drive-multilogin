# Dangerous Operations

Central rules for high-risk Multilogin API operations and confirmation.

## General Principles

- Do not execute dangerous operations by default.
- If the user uses vague wording such as "clean up", "remove unused ones", or "reset it", do not execute.
- Before execution, list target IDs, count, impact, and risk.
- Wait for the user to explicitly reply "yes", "confirm", or "continue".
- Token, password, 2FA, deletion, cookie overwrite, and permanent deletion operations must be confirmed first.
- After confirmation, execute only the confirmed targets. Do not expand the scope.

## Confirmation Template

```text
Dangerous operation detected
Operation type: <endpoint and action>
Impact scope: <profiles/folders/tags/tokens/cookies/security settings>
Risk assessment: <irreversible or account-state impact>

Please explicitly confirm before execution.
```

## Profile Remove

Dangerous endpoint:

```text
POST https://api.multilogin.com/profile/remove
```

High-risk field:

```json
{
  "permanently": true
}
```

Before confirmation, list:

- Profile ID
- Profile name
- Folder ID
- Number of profiles
- Whether deletion is permanent

## Stop All

Dangerous endpoint:

```text
GET https://launcher.mlx.yt:45001/api/v1/profile/stop_all?type=<TYPE>
```

Risk:

- May stop all running regular or quick profiles.
- May interrupt the user's active business sessions.

Before confirmation, list:

- `<TYPE>`: `all`, `regular`, or `quick`
- Current running count
- Profile IDs that will be stopped

## Browser Core Delete

Dangerous endpoint:

```text
DELETE https://launcher.mlx.yt:45001/api/v1/delete_browser_core?browser_type=<BROWSER_TYPE>&version=<VERSION>
```

Risk:

- Deletes a local browser core.
- May affect future profile startup.

## Token / Password

Dangerous endpoints:

- `POST https://api.multilogin.com/user/revoke_tokens`
- `POST https://api.multilogin.com/user/change_password`

Risk:

- Revoke token can invalidate related sessions or automation tokens.
- Change password changes account login credentials. The API documentation says: "After the password has been changed, the current token will be revoked."

Rules:

- Do not execute in the quick path.
- Do not print full tokens by default; if the user explicitly asks to view them, state the risk first.
- Before password change, confirm account email and impact.

## Workspace / Folder

Dangerous endpoints:

- `POST https://api.multilogin.com/workspace/folders_remove`
- `POST https://api.multilogin.com/workspace/leave`

Risk:

- Removing folders may affect profile organization or access.
- Leaving a workspace may remove access to resources.

Before confirmation, list:

- Workspace ID
- Folder IDs
- Folder names
- Impact count

## Tag Remove

Dangerous endpoint:

```text
POST https://api.multilogin.com/tag/remove
```

Risk:

- Removing tags affects profile labels and filtering.

Before confirmation, list tag ID, name, and count.

## Cookies

Dangerous operations:

- `POST https://launcher.mlx.yt:45001/api/v1/cookie_import`
- Cookie overwrite
- Pre-made cookies metadata update

Risk:

- May change account login state.
- May overwrite existing cookies.
- May trigger site risk controls.

Rules:

- Do not import cookies by default.
- Do not expose cookie contents in replies by default. If the user explicitly asks to view or export them, follow the sensitive information rules.
- Before execution, confirm profile ID, folder ID, cookie source, and overwrite mode.

## Object Storage

Dangerous operations:

- Object delete
- Object restore
- Object enable for profiles
- Object disable for profiles

Related entry points:

- `GET https://api.multilogin.com/api/v1/resources/:id/delete`
- `GET https://api.multilogin.com/api/v1/resources/:id/restore`
- `POST https://api.multilogin.com/api/v1/resources/<object_id>/enable_for_profiles`
- `POST https://api.multilogin.com/api/v1/resources/<object_id>/disable_for_profiles`

Risk:

- May affect extensions, resources, or configuration across multiple profiles.
- Delete and restore change object state.

## Profile Password / Security

Dangerous endpoints:

- `POST https://api.multilogin.com/profile/security/enable`
- `POST https://api.multilogin.com/profile/security/disable`
- `POST https://api.multilogin.com/profile/login`

Risk:

- Changes profile security restrictions.
- May restrict start, export, move, clone, update, or data changes.

Before confirmation, list:

- Profile ID
- Restricted items
- Whether password protection will be enabled or removed

## 2FA

Dangerous endpoints:

- `POST https://api.multilogin.com/user/setup_2fa`
- `POST https://api.multilogin.com/user/enable_2fa`
- `POST https://api.multilogin.com/user/disable_2fa`
- `POST https://api.multilogin.com/user/revoke_2fa_device`
- `POST https://api.multilogin.com/workspace/update_2fa`

Official descriptions:

- `setup_2fa`: "This endpoint is used to retrieve the response for setting up two-factor authentication for a user."
- `revoke_2fa_device`: "This endpoint allows you to revoke a specific device by providing its `device_id`."
- `update_2fa`: "This endpoint enables or disables two-factor authentication (2FA) for the workspace, depending on the specified configuration."
- `disable_2fa`: "This endpoint disables two-factor authentication (2FA) for the user, based on the user identified from the provided token."

Risk:

- Changes account or workspace security policy.
- Mistakes may block login or invalidate devices.

Rules:

- This skill does not provide a 2FA setup flow.
- If the user asks, state that it is an account-security operation and should be handled by a human or a separately expanded flow after explicit confirmation.
