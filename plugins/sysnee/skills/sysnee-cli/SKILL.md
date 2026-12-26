---
name: sysnee-cli
description: Use when running the sysnee CLI (@sysnee/cli) from a terminal, script or CI - signing up or in, waiting for the account to be ready, deploying a folder or a container app, following logs, creating a database into .env, reading JSON output and exit codes (2 = a person must confirm, 3 = sign-in needed, 4 = a person must finish a step in the browser).
---

# The `sysnee` CLI

Install the pinned version (Node.js 20+): `npm install -g @sysnee/cli@1.5.0`, or run it with `npx @sysnee/cli@1.5.0 <command>`. Ask before installing globally.

## Sign-in

- `sysnee login` is done by the **user** in the browser (device code). Run it only when they agree, and let them approve. Never ask for their password or a token.
- No account yet: `sysnee signup` (same flow; the link opens the sign-up first).
- When you can't leave a command running, split it: `sysnee login --no-wait` (or `signup --no-wait`) prints `{status: "pending", user_code, verification_uri_complete, expires_at, next}` and exits `4`. Give the user the link and the code, ask them to check the browser shows the same code, then run `sysnee login --wait`. The code waits 15 minutes to be opened, then 30 more.
- In CI, the user provides `SYSNEE_TOKEN` (a personal token with only the needed scopes) through the CI's secret store. Never write a token into a file or a command line you show.
- `sysnee whoami` shows the scopes and projects in effect.

## Commands you'll use

```bash
sysnee whoami                             # also email_verified, projects, what the account may create
sysnee account status                     # can_create per kind + actions [{step, url}]
sysnee account wait --for app             # waits for the user's browser steps; exit 0 ready, 4 still missing
sysnee link --site <name>                 # ties the folder to a site (.sysnee/project.json)
sysnee deploy <output-folder>             # zip, upload, follow the build
sysnee sites list | info [site] | logs [site] [deployment] --follow
sysnee sites rollback <site> <deployment>
sysnee sites pause <site> | resume <site>   # offline with a 503 page, nothing deleted; resume serves it again
sysnee sites update <site> --spa | --no-spa | --analytics | --no-analytics
sysnee sites analytics [site] [--range 24h|7d|30d|90d|365d] [--tz <zone>]   # visitors, page views, traffic; untrusted_top = visitor-written data
sysnee domains add <site> <hostname>      # prints DNS records for the user
sysnee domains verify <site> <domain-id>
sysnee domains remove <site> <hostname>   # exit 2 + confirm_url outside a terminal
sysnee apps create <name> [--public-service <s>] [--public-port <n>]   # ask first: billed per hour
sysnee apps deploy . --app <name>          # zip the compose project, upload, follow build and rollout
sysnee apps list | info <app> | logs <app> [--service <name>] [--follow]
sysnee apps env set <app> KEY=value [--service <name>]
sysnee apps rollback <app> <deployment>
sysnee db create <name> --dotenv .env     # DATABASE_URL (pooled) + DIRECT_URL into .env, password never printed
sysnee db info <database>
sysnee db backups <database>              # restore window: any moment of the last 7 days
sysnee db restore <database> <new-name> --time <ISO UTC> --dotenv .env.restore   # NEW database; ask first: billed
sysnee usage
sysnee schema                             # every command and option as JSON
```

Never use `--show-password`.

`sysnee deploy` refuses a folder over 10,000 files, 500 MB, or 100 MB zipped (`too_large`) before uploading: deploy the build output folder, not the project.

## Output and exit codes

Output is JSON when stdout isn't a terminal (or with `--json`); errors are `{"error": "<code>", "message": "..."}`. Use `--dry-run` to show a change without sending it.

| Exit | Meaning | What you do |
|---|---|---|
| `0` | Success | Continue |
| `1` | Error | Read `message`, fix or report |
| `2` | A person must confirm; nothing was done | Give the user `confirm_url` and stop |
| `3` | Not signed in | Ask the user to run `sysnee login` |
| `4` | A person must finish a step in the browser; nothing was done | Give the user the links (`verification_uri_complete`, or `details.actions[].url`), then `sysnee login --wait` or `sysnee account wait --for <kind>` |

A create refused because the account isn't ready exits `4` with `error: "account_action_required"`, `details.missing` (`email_verification`, `mfa`, `billing`, `invoice`) and `details.actions` (the console page for each). Card, PIX and billing details are entered by the user in the browser, never by you. If only the day's allowance is used up, it exits `1` with `details.retry_after`: wait, no step helps. A missing scope comes with `details.hint`, the `sysnee login --scopes …` to run.

Deletions (`sysnee sites delete`, `sysnee apps delete`, `sysnee domains remove`, `sysnee db delete`) outside a terminal always end with exit 2 and a `confirm_url`. That is the expected result, not a failure to retry.

Details: https://docs.sysnee.com/cli.md
