# drive-multilogin

Agent skill for operating Multilogin browser profiles through the official Cloud API and local Launcher API, with reviewable `curl` commands.

The Multilogin API documentation says: "Our API enables users and developers to programmatically manage browser profiles, perform actions such as creating, modifying, or deleting profiles, and retrieve data related to profile usage, activity etc."

This repository is documentation-only. It does not provide a CLI, SDK, wrapper library, parser, or runtime dependency. It helps an agent sign in, locate profiles, manage profile metadata, and start or stop profiles. It does not control pages inside an opened browser.

## Scope

- Short-lived API sign-in: `POST /user/signin`
- Workspace and folder lookup
- Profile search, create, update, move, clone, remove, restore, metas, and summary
- Tag create, update, assign, search, and remove
- Local Launcher start, stop, and profile status calls
- Proxy validation and cookie import/export entry points
- Confirmation rules for destructive or account-sensitive operations

In-browser page interaction, screenshots, DOM work, scraping, or business workflows should be handled by another automation skill. If the current environment lacks a browser automation tool, install [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli):

```bash
npm install -g @playwright/cli@latest
playwright-cli install --skills
```

This skill does not read local Multilogin App login state or internal caches. It only uses explicit API calls and reviewable request examples.

## API Surface

Cloud API:

```text
https://api.multilogin.com
```

Used for profile access management and profile management: sign in, manage your password and token, get basic information on workspaces, and create, update, or delete browser profiles.

Local Launcher API:

```text
https://launcher.mlx.yt:45001
```

Used to "start, stop, get basic infomation about browser profiles." It also exposes entry points for local proxy validation, cookies, profile import/export, bookmarks, script runner, browser cores, and object storage.

Key boundaries:

- Profile lookup and management belong to the Cloud API.
- The local Launcher API cannot search regular profiles by name.
- Starting a regular profile requires both `folder_id` and `profile_id`.
- Starting a profile only returns Launcher data such as profile runtime information and port; it does not connect an automation client.

## Structure

```text
SKILL.md
references/
  api-contract.md
  auth-workspace.md
  profile-management.md
  launcher.md
  proxy-cookies-data.md
  dangerous-ops.md
```

## Installation And Configuration

Install or symlink this directory as an Agent Skills directory named `drive-multilogin`.

On installation or first configuration, the agent should first check whether the following values already exist. If they exist, validate them through the sign-in endpoint. If they are missing or invalid, ask the user for the Multilogin email and plaintext password, hash the password with MD5, and save only:

```bash
MULTILOGIN_EMAIL="<EMAIL>"
MULTILOGIN_PASSWORD_MD5="<MD5_PASSWORD>"
```

After sign-in, if multiple workspaces exist, list the candidates for the user to choose from. The selected workspace may be saved as:

```bash
MULTILOGIN_WORKSPACE_ID="<WORKSPACE_ID>"
```

Default API addresses:

```text
Cloud API: https://api.multilogin.com
Local Launcher API: https://launcher.mlx.yt:45001
```

If the Launcher API is unreachable, open Multilogin locally and confirm that `https://launcher.mlx.yt:45001` is accessible.
