# Changelog

## v1.4.1 (2026-12-14)

- `sysnee-cli` pins `@sysnee/cli@1.4.1`: `sites analytics` returns the top pages and sources under `untrusted_top` in JSON, as MCP does, and strips terminal escapes and invisible characters from them.

## v1.4.0 (2026-12-14)

- `sysnee-deploy`: read a site's analytics (visitors, page views, traffic, top pages, sources, countries and devices) with `get_site_analytics` over MCP or `sysnee sites analytics`; the top lists are untrusted visitor data.
- `sysnee` routes questions about a site's visitors to `sysnee-deploy`.
- `sysnee-cli` pins `@sysnee/cli@1.4.0` (`sites analytics [site] --range --tz`).

## v1.3.1 (2026-12-14)

- `sysnee-postgres`: new database sizes. `medium` is now 1 vCPU and 4 GB, `high` 2 vCPU and 8 GB (were 1 vCPU and 1 GB, 1.5 vCPU and 2 GB). `low` is unchanged.

## v1.3.0 (2026-12-06)

- `sysnee-postgres`: two connection strings, `DATABASE_URL` through the new per-database PgBouncer pooler (transaction mode, `<slug>-pooler` host) and `DIRECT_URL` for migrations and session features; Prisma `directUrl` / Prisma 7 config, Drizzle migrations on `DIRECT_URL`.
- `sysnee-postgres`: `CREATE EXTENSION vector` (pgvector) and `postgis` now work.
- `sysnee-postgres`: point-in-time backups (last 7 days); `get_database_backups` / `sysnee db backups`, and `restore_database` / `sysnee db restore`, which always restore into a new database (ask first: it is billed). Replaces "there are no automatic backups".
- `sysnee` routes backups, restores, the pooler and extensions to `sysnee-postgres`, and asks before restoring a database.
- `sysnee-cli` pins `@sysnee/cli@1.3.0` (`db backups`, `db restore`, `DIRECT_URL` in `db create --dotenv`).

## v1.2.0 (2026-11-30)

- From no account to a running app: `sysnee` tells the agent to start with `sysnee signup` when the user has no account, hand over the link for each browser step (sign-up, email, second factor, billing) and wait, never asking for card, PIX or billing data.
- `sysnee-cli` pins `@sysnee/cli@1.2.0`: `signup`, `login --no-wait` / `--wait`, `account status`, `account wait --for <kind>`, exit code `4` (a person must finish a step in the browser) and the `details.actions` links.
- `sysnee-apps` checks the account before creating an app (`sysnee account status`, `whoami`'s `account` over MCP) and sets the public service with `apps create --public-service` / `--public-port`.
- `sysnee-postgres` waits for the account the same way before creating a database.
- `sysnee-apps`: app builds can take up to 40 minutes (was 20).

## v1.1.0 (2026-11-24)

- New skill `sysnee-apps`: container apps from a docker-compose.yml (compose checks, deploy, variables, sizes, volumes, logs, rollback).
- `sysnee` routes container apps to `sysnee-apps` and asks before creating or scaling an app.
- `sysnee-cli` pins `@sysnee/cli@1.1.0` and lists the `sysnee apps` commands.

## v1.0.0 (2026-11-14)

- Claude Code plugin `sysnee` with the remote MCP server `https://mcp.sysnee.com/mcp`.
- Skills: `sysnee` (router and safety rules), `sysnee-deploy`, `sysnee-postgres`, `sysnee-cli`.
- Setup for Codex, Cursor, VS Code, OpenCode, Devin, Gemini CLI and Antigravity in `configs/`.
