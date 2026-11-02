# Installation

> Install it first on a **dedicated development site**. The project is an internal test candidate and has not been
> verified end to end on a production Confluence yet ([[Security and Status]]).

## What you need

- A Confluence Cloud site where you are a **site administrator** (to install the app).
- An Atlassian account that is a member of a **Forge Developer Space** (the first `forge register` asks you to
  create one and to accept the Developer Terms and billing for usage above the free allowance).
- An Atlassian **API token** (https://id.atlassian.com/manage-profile/security/api-tokens). Keep it in environment
  variables, never in a file or in the repository.
- Node.js 22.12 or newer for the tooling (Node 24 is recommended, see `.nvmrc`), and npm 10 or newer.

## Permissions the app requests

You approve these when you install it. The reason for each one:

| Scope | Why |
| --- | --- |
| `storage:app` | Store the protected sections in the app's own storage |
| `read:confluence-content.permission` | Check what the *current user* may do on the page |
| `read:content-details:confluence` | Read page details needed for that check |
| `read:confluence-user` | Search people when granting access |
| `read:confluence-groups` | Search groups and resolve group membership |
| `report:personal-data` | Atlassian's mandatory personal-data reporting |

The app has no external egress.

## Steps

```bash
git clone https://github.com/ianido/ConfluenceSecZone.git
cd ConfluenceSecZone

npm ci
npm run verify            # lint, typecheck, tests, build, manifest checks

# Log in to Forge with environment variables (not stored in files)
export FORGE_EMAIL="you@example.com"
export FORGE_API_TOKEN="<your API token>"
npx forge whoami          # should show your account

npx forge register "Secure Sections Dev"   # choose or create your Developer Space
npx forge lint
npx forge deploy -e development
npx forge install -e development -p Confluence -s <your-site>.atlassian.net
```

Notes:

- `forge register` is interactive: run it in a real terminal. It replaces `app.id` in `manifest.yml` with the id of
  **your** app. Do not send that change in a pull request.
- Forge warns that you are installing a *development* app on a site; that is expected for testing.
- If you only changed the UI or backend later, run `npm run build` and `npx forge deploy -e development` again.
  `forge install --upgrade` is only needed when the scopes change.

## Check that it works

1. Open or create a **test page** in a test space.
2. Edit the page and type `/Secure Section`.
3. Choose **Set up secure section** and follow the [[User Guide]].

## Uninstall

```bash
npx forge uninstall -e development -p Confluence -s <your-site>.atlassian.net
```

You can also do it in Confluence: **Settings, Apps, Manage apps**, open the app and uninstall it. To remove the
registered app as well (only after uninstalling) use `npx forge delete`.

## Costs

Forge bills only usage above a monthly free allowance per app (function compute, storage reads and writes, logs),
charged to your Developer Space. This app uses functions and the entity store plus a small daily maintenance job.
Check usage in the Developer Console under **Usage and charges**. Current prices:
https://developer.atlassian.com/platform/forge/forge-platform-pricing/
