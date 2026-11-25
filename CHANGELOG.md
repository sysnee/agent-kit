# Changelog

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
