---
name: sysnee-postgres
description: Use when creating or connecting to a managed PostgreSQL database on Sysnee - getting DATABASE_URL and DIRECT_URL into .env without exposing the password, SSL, the PgBouncer pooler, pgvector and PostGIS, Prisma or Drizzle setup, migrations, point-in-time backups and restoring into a new database, stopping or starting a database.
---

# Managed PostgreSQL on Sysnee

## The password rule

You never see a Sysnee database password, and you must keep it that way:

- **Never** print it, echo it, log it, put it in a commit, a chat message, a test fixture or a file other than the user's local `.env`.
- Make sure `.env` is listed in `.gitignore` **before** writing to it.
- If a password appears anyway (the user pastes it, a tool prints it), don't repeat it; suggest they treat it as exposed.

## Creating a database

Databases cost money per hour while they exist: **ask the user first**, stating size and storage. Creating needs the organization owner with account level 3 (verified email, second factor, verified billing); if a step is missing, give the user the link from `actions` (MCP error or `sysnee db create` exit `4`) and wait with `sysnee account wait --for database`. Never ask for card or billing data.

Sizes: `low` (0.5 vCPU, 256 MB), `medium` (1 vCPU, 4 GB), `high` (2 vCPU, 8 GB). Storage from 2 GB. Versions 16, 17, 18. Names: up to 56 lowercase letters, digits and hyphens, starting with a letter.

**Preferred: the CLI writes the password straight into `.env`:**

```bash
sysnee db create my-db --dotenv .env
```

The CLI generates the password locally and writes `DATABASE_URL` (pooled, for the app) and `DIRECT_URL` (direct, for migrations) without printing it. Use `--env-key` / `--direct-env-key` for other variable names.

**With the MCP server:** `create_database` returns a `reveal_url` instead of the password. Give the user the link; it opens once, for 15 minutes, signed in to the console. Ask them to paste the password into `.env` themselves. Use `connection_string` (pooled, `DATABASE_URL`) and `direct_connection_string` (`DIRECT_URL`) from the result (they have `<PASSWORD>` as a placeholder) to show them the shape.

Then wait until `get_database` reports it running before connecting.

## Connecting

- Over MCP, `connection_snippet` (kinds `env`, `prisma`, `prisma7`, `drizzle`, `node-pg`, `psql`) returns the files below already filled in for the database, with `<PASSWORD>` as the placeholder.
- Two hosts, same user, password and port 5432: the **pooler** `<name>-<suffix>-pooler.pgs.br-sp-1.sysnee.com` (PgBouncer, transaction mode) for the app's `DATABASE_URL`, and the **direct** host `<name>-<suffix>.pgs.br-sp-1.sysnee.com` for `DIRECT_URL`. Both come from `get_database` / `sysnee db info`.
- Use `DIRECT_URL` for migrations, `pg_dump`, `LISTEN`/`NOTIFY`, session-level `SET`, advisory locks or temp tables held across transactions. Everything else goes through the pooler. Prepared statements work through it; no `pgbouncer=true` flag.
- **TLS is required.** Keep `?sslmode=require` in the URL. Routing uses SNI, so the client must send TLS with the hostname (use the hostname, never an IP).
- Direct connections are limited (PostgreSQL's default of about 100); the pooler takes up to 500 clients. Keep app pools reasonable (10 to 20 per process).
- If the database was created with an IP allowlist, connections from elsewhere are refused: check this before debugging credentials.

### Extensions

`app_owner` can run `CREATE EXTENSION vector;` (pgvector: embeddings, HNSW/IVFFlat indexes), `CREATE EXTENSION postgis;` (and `postgis_topology`) and the trusted contrib extensions (`pgcrypto`, `pg_trgm`, `citext`...). Not available: `pg_stat_statements`, `dblink`, `postgres_fdw` and other untrusted ones.

### Prisma

Prisma 6 or earlier:

```prisma
datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")
  directUrl = env("DIRECT_URL")
}
```

Prisma 7: `datasource.url` in `prisma.config.ts` is `env('DIRECT_URL')` (the CLI, for migrations); the client uses `@prisma/adapter-pg` with `process.env.DATABASE_URL`.

`npx prisma migrate deploy` for existing migrations; `prisma migrate dev` works too (the user can create the shadow database).

### Drizzle (node-postgres)

```ts
import { drizzle } from 'drizzle-orm/node-postgres';
export const db = drizzle(process.env.DATABASE_URL!);
```

Run migrations (`drizzle.config.ts` `dbCredentials.url`) with `DIRECT_URL`, from the developer's machine or CI.

## Lifecycle

- `stop_database` stops compute billing (storage is still billed); `start_database` brings it back. Ask first: the app loses its database while stopped.
- **Backups:** every database can be restored to any moment of the last 7 days (data loss at most about a minute), included in the price. `get_database_backups` / `sysnee db backups <db>` shows the window.
- **Restoring never overwrites:** `restore_database` / `sysnee db restore <db> <new-name> --time <ISO UTC> --dotenv .env.restore` creates a NEW database (billed like any other, with its own password: same password rules as creating). **Ask the user first.** The source keeps running; after checking the data, the user points the app at the new database.
- Before a risky migration, note the current time in UTC and tell the user: if it goes wrong, that is the moment to restore to.
- Deleting: `request_deletion` returns a `confirm_url`; the user confirms in the console with their second factor. Never try another route. Deleting also deletes the backups: a deleted database cannot be restored.

Details: https://docs.sysnee.com/postgres.md
