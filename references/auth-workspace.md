# Auth And Workspace

Covers short-lived authentication, token refresh, workspace lookup, and folder lookup.

## Key Rules

- Default authentication is `POST /user/signin`.
- For sign-in, "The password must be hashed with the md5 algorithm."
- "The token has 30 minutes of lifetime."
- Do not read local Multilogin App login state or internal caches.
- Automation tokens require extra access and are not the default path.
- Tokens are only used in the current flow and must not be persisted.

## Sign In

Endpoint:

```text
POST https://api.multilogin.com/user/signin
```

Official purpose: "Log in to your account."

Recipe:

```bash
curl -sS "https://api.multilogin.com/user/signin" \
  -H "Content-Type: application/json" \
  -d '{"email":"<EMAIL>","password":"<MD5_PASSWORD>"}'
```

Handling:

- On success, read token and refresh token from `data`.
- Do not print the full token by default; if the user explicitly asks to view it, state the risk first.
- If the API reports an invalid password, ask the user for the plaintext password again, hash it with MD5, and replace `MULTILOGIN_PASSWORD_MD5`.
- Do not write short-lived tokens to `.env`, shell profiles, or any persistent file.

## Refresh Token / Switch Workspace

Endpoint:

```text
POST https://api.multilogin.com/user/refresh_token
```

Official description: "Refresh the JWT token. The endpoint allows retrieving a new token if the current one has expired or switching to another workspace."

Recipe:

```bash
curl -sS "https://api.multilogin.com/user/refresh_token" \
  -H "Content-Type: application/json" \
  -d '{"email":"<EMAIL>","refresh_token":"<REFRESH_TOKEN>","workspace_id":"<WORKSPACE_ID>"}'
```

The endpoint is also used to switch to a given workspace. To get the workspace ID to switch to, refer to `GET /user/workspaces`.

Rules:

- Use it only when the current flow already has a refresh token.
- If no refresh token is available, call `signin` again.
- If the workspace is invalid, query workspaces again and ask the user to choose.

## List Workspaces

Endpoint:

```text
GET https://api.multilogin.com/user/workspaces
```

Official description: "Get a list of workspaces. There may be multiple workspaces if you have been invited to join other users' workspaces."

Recipe:

```bash
curl -sS "https://api.multilogin.com/user/workspaces" \
  -H "Authorization: Bearer <TOKEN>"
```

Handling:

- If there is only one workspace, use it.
- If there are multiple workspaces, list candidate names and IDs for the user to choose from.
- The selected `MULTILOGIN_WORKSPACE_ID` may be saved; tokens must not be saved.

## List Folders

Endpoint:

```text
GET https://api.multilogin.com/workspace/folders
```

Official description: "Get a list of available folders by workspace. Workspace_id will be taken from the token passed in the headers."

Recipe:

```bash
curl -sS "https://api.multilogin.com/workspace/folders" \
  -H "Authorization: Bearer <TOKEN>"
```

Handling:

- Match the folder name to `folder_id`.
- If multiple folders match, list candidates and ask the user to choose.
- If no folder matches, ask for another keyword or confirm the workspace first.

## List Folders For User

Endpoint:

```text
GET https://api.multilogin.com/workspace/folders_for_user?email=<EMAIL>
```

Recipe:

```bash
curl -sS "https://api.multilogin.com/workspace/folders_for_user?email=<EMAIL>" \
  -H "Authorization: Bearer <TOKEN>"
```

Official description: "Get a list of available folders by workspace ID and user email."

Report permission errors directly; do not guess account access.

## Workspace Restrictions

Endpoint:

```text
GET https://api.multilogin.com/workspace/restrictions
```

Recipe:

```bash
curl -sS "https://api.multilogin.com/workspace/restrictions" \
  -H "Authorization: Bearer <TOKEN>"
```

Official description: "Fetch the workspace details, which is currently in use. Workspace restrictions provide information on automation feature availability, allowed browser types, the number of available team members, the profile count and other valuable workspace data."

Use this especially when create, update, or start calls are rejected.

## Workspace Statistics

Endpoint:

```text
GET https://api.multilogin.com/workspace/statistics
```

Recipe:

```bash
curl -sS "https://api.multilogin.com/workspace/statistics" \
  -H "Authorization: Bearer <TOKEN>"
```

Official description: "Get statistics for the selected workspace."

Do not use it as a profile search endpoint.

## Automation Token

Endpoint:

```text
GET https://api.multilogin.com/workspace/automation_token?expiration_period=<EXPIRATION_PERIOD>
```

Official description: "Get automation token. Available for users who have a subscription plan with automation enabled. The token has a longer expiration period and higher rate limits."

Rules:

- Common expiration values include `1h`, `24h`, `1w`, and `no_exp`.
- The endpoint is available only for users with automation enabled.
- Do not put automation tokens in the quick path.
- If the user explicitly requests one and has access, handle the full value under the sensitive information rules.
