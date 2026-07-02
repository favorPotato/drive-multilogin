# API Contract

All Multilogin recipes share these API constraints.

## Base URLs

Cloud API:

```text
https://api.multilogin.com
```

Local Launcher API:

```text
https://launcher.mlx.yt:45001
```

Other service entry points:

```text
https://profile-proxy.multilogin.com
https://cookies.multilogin.com
```

Rules:

- Do not ask the user to configure API base URL environment variables.
- Use the exact request method listed in this skill's reference files.
- Do not assume every endpoint is `POST`.
- Cloud management endpoints usually require a Bearer token.
- Local Launcher endpoints require the local Multilogin Launcher to be reachable.

## Headers

JSON requests:

```bash
-H "Content-Type: application/json"
```

Bearer authentication:

```bash
-H "Authorization: Bearer <TOKEN>"
```

When both JSON and authentication are required:

```bash
-H "Authorization: Bearer <TOKEN>" \
-H "Content-Type: application/json"
```

## Response Checks

Common response shape:

```json
{
  "status": {
    "error_code": "",
    "http_code": 200,
    "message": ""
  },
  "data": {}
}
```

Check order:

1. Check whether `curl` failed to connect.
2. Check the HTTP status.
3. Check response body `status.http_code`.
4. Check `status.error_code` and `status.message`.
5. If the request failed, stop the follow-up chain and report `status.message`.

The official API documentation states that the API follows standard HTTP status codes. Common cases:

- `400`: "The request was invalid or malformed."
- `401`: "Authentication credentials are missing or invalid."
- `403`: "The user does not have permission to access the requested resource."
- `429`: "The error indicates that the user has sent too many requests."
- `500`: "An unexpected error occurred on the server side."

## curl Rules

Every recipe must:

- Use `curl -sS`.
- Be independently copyable.
- Use valid JSON request bodies.
- Avoid `jq`.
- Avoid Node, Python, Playwright, or custom CLIs.
- Avoid real tokens, cookies, accounts, proxy passwords, or profile IDs.
- Use placeholders for sensitive fields.

Local variables are allowed:

```bash
TOKEN="<TOKEN>"
PROFILE_ID="<PROFILE_ID>"
```

Do not require users to persist base URL environment variables.

## Shell Quoting

Prefer single quotes around JSON bodies:

```bash
curl -sS "https://api.multilogin.com/profile/search" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"is_removed":false,"limit":20,"offset":0,"search_text":"<PROFILE_NAME>","storage_type":"all"}'
```

If the body must contain a single quote, use a heredoc or ask the user to confirm the exact value first. Do not concatenate unescaped user input into shell commands.

## Placeholder Names

Use these placeholders consistently:

- `<EMAIL>`
- `<MD5_PASSWORD>`
- `<TOKEN>`
- `<REFRESH_TOKEN>`
- `<WORKSPACE_ID>`
- `<FOLDER_ID>`
- `<FOLDER_NAME>`
- `<PROFILE_ID>`
- `<PROFILE_NAME>`
- `<BROWSER_TYPE>`
- `<OS_TYPE>`
- `<AUTOMATION_TYPE>`
- `<CORE_VERSION>`
- `<CORE_MINOR_VERSION>`
- `<META_ID>`
- `<NOTES>`
- `<TAG_ID>`
- `<TAG_NAME>`
- `<PROXY_HOST>`
- `<PROXY_PORT>`
- `<PROXY_USERNAME>`
- `<PROXY_PASSWORD>`
- `<COOKIES_JSON_STRING>`
- `<OUTPUT_FILE>`
- `<EXPIRATION_PERIOD>`
- `<QUICK_PROFILE_ID>`
- `<OBJECT_ID>`
- `<TYPE>`
- `<VERSION>`

## Sensitive Information

Sensitive data falls into two groups:

- Values needed by the running flow: tokens, refresh tokens, proxy passwords, cookies.
- Values explicitly requested by the user: cookies, proxy data, token lists, backup codes.

Default rules:

- Do not expose full sensitive values in conversation summaries, error reports, or logs.
- Use placeholders in recipes.
- Do not persist short-lived tokens.
- Do not save plaintext passwords.

When the user explicitly asks to view or export raw values:

- Confirm the target object, such as profile, folder, token, proxy, or cookie source.
- Prefer writing the full response to a user-specified file instead of pasting it into chat.
- If the user asks to display it directly, state that sensitive values will be exposed before showing them.
- After showing the value, do not write it to `.env`, shell profiles, README, SKILL, or references.
