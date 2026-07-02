# Launcher

Covers local Multilogin Launcher profile lifecycle endpoints.

## Core Rules

- Base URL: `https://launcher.mlx.yt:45001`
- The Launcher API is suitable to start, stop, and get basic information about browser profiles.
- The Launcher API is not suitable for searching or managing regular profiles.
- Starting a regular profile requires `folder_id` and `profile_id`.
- `automation_type` values: `selenium`, `puppeteer`, `playwright`.
- Use `headless_mode` only when the user explicitly asks for it.
- After start, return only port and profile runtime information; do not connect an automation framework.

## Get Launcher Version

Endpoint:

```text
GET https://launcher.mlx.yt:45001/api/v1/version
```

Recipe:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/version"
```

Official description: "Fetch the launcher version."

Failure handling:

- If connection fails, ask the user to open Multilogin.
- Confirm that `https://launcher.mlx.yt:45001` is reachable locally.

## Start Regular Profile

Endpoint:

```text
GET https://launcher.mlx.yt:45001/api/v2/profile/f/:folder_id/p/:profile_id/start
```

Official description: "Start a browser profile."

Recipe:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v2/profile/f/<FOLDER_ID>/p/<PROFILE_ID>/start"
```

With automation type:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v2/profile/f/<FOLDER_ID>/p/<PROFILE_ID>/start?automation_type=playwright"
```

With headless mode:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v2/profile/f/<FOLDER_ID>/p/<PROFILE_ID>/start?automation_type=playwright&headless_mode=true"
```

Rules:

- If automation is not requested, do not add `automation_type`.
- If headless mode is not requested, do not add `headless_mode`.
- If `automation_type` is passed, "The endpoint will return a port for automation in the response message."
- Do not use this endpoint to search by profile name.

## Stop Regular Profile

Endpoint:

```text
GET https://launcher.mlx.yt:45001/api/v1/profile/stop/p/:profile_id
```

Official purpose: "Stop a browser profile."

Recipe:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/profile/stop/p/<PROFILE_ID>"
```

Rules:

- Query status first when useful.
- If the profile is not running, report that it is already stopped; do not treat that as a workflow failure.

## Get Single Profile Status

Endpoint:

```text
GET https://launcher.mlx.yt:45001/api/v1/profile/status/p/:profile_id
```

Official description: "Get the status of a single profile launched during the last session with Agent. If Agent is restarted, there will be no data to fetch."

Recipe:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/profile/status/p/<PROFILE_ID>"
```

Known status values include `download_browser_profile_metadata`, `validate_proxy`, `start_browser`, `browser_running`, and `stopped`.

## Get All Profile Statuses

Endpoint:

```text
GET https://launcher.mlx.yt:45001/api/v1/profile/statuses
```

Recipe:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/profile/statuses"
```

Official description: "Get the status of all the profiles launched during the last session with Agent. If Agent is restarted, there will be no data to fetch."

## Get Quick Profile Statuses

Endpoint:

```text
GET https://launcher.mlx.yt:45001/api/v1/profile/quick/statuses
```

Recipe:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/profile/quick/statuses"
```

Official description: "Get the status of all the quick profiles launched during the last session with Agent. If Agent is restarted, there will be no data to fetch."

## Start Quick Profile v2 Entry Point

Endpoint:

```text
POST https://launcher.mlx.yt:45001/api/v2/profile/quick
```

Minimal shape:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v2/profile/quick" \
  -H "Content-Type: application/json" \
  -d '{"browser_type":"<BROWSER_TYPE>","os_type":"<OS_TYPE>","automation":"<AUTOMATION_TYPE>","core_version":123,"is_headless":false}'
```

Official description: "**To be deprecated. Use Start Quick Profile v3 for starting quick browser profiles.** Create a one-time quick browser profile, that opens up after the call is successfully made."

Notes:

- A quick profile is not a search entry point for regular profiles.
- Create regular profiles with Cloud API `POST /profile/create`.
- Replace `123` with the target numeric core version if the user explicitly requires one.

## Start Quick Profile v3 Entry Point

Endpoint:

```text
POST https://launcher.mlx.yt:45001/api/v3/profile/quick
```

Official description: "Create a one-time quick browser profile, that opens up after the call is successfully made."

Minimal shape:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v3/profile/quick" \
  -H "Content-Type: application/json" \
  -d '{"browser_type":"<BROWSER_TYPE>","os_type":"<OS_TYPE>","automation":"<AUTOMATION_TYPE>","core_version":123,"core_minor_version":1,"is_headless":false}'
```

Official note: "Browsing activity and its related data is not saved after the profle has been stopped."

Replace `123` and `1` with the target numeric core version and minor version if the user explicitly requires them.

## Convert Quick Profile To Profile

Endpoint:

```text
POST https://launcher.mlx.yt:45001/api/v1/profile/quick/save
```

Recipe:

```bash
curl -sS "https://launcher.mlx.yt:45001/api/v1/profile/quick/save" \
  -H "Content-Type: application/json" \
  -d '{"data":[{"profile_id":"<QUICK_PROFILE_ID>"}]}'
```

Official description: "In order to use the Convert from QBP to normal profile, you must have the QBP up and running."

## Stop All Profiles

Endpoint:

```text
GET https://launcher.mlx.yt:45001/api/v1/profile/stop_all?type=<TYPE>
```

Rules:

- This is a dangerous operation.
- `<TYPE>` may be `all`, `regular`, or `quick`.
- Before execution, list the impact and wait for explicit user confirmation.

Official description: "Stop all the launched profiles."

## Browser Core

Entry points:

- `GET https://launcher.mlx.yt:45001/api/v1/loaded_browser_cores`
- `GET https://api.multilogin.com/bcs/core/list`
- `GET https://launcher.mlx.yt:45001/api/v1/load_browser_core?browser_type=<BROWSER_TYPE>&version=<VERSION>`
- `DELETE https://launcher.mlx.yt:45001/api/v1/delete_browser_core?browser_type=<BROWSER_TYPE>&version=<VERSION>`

Rules:

- Deleting a browser core is a dangerous operation.
- This skill only lists entry points and does not expand the full browser core management flow.
- `loaded_browser_cores`: "Fetch a list of cores saved on your machine."
