---
name: wolkie
description: Deploy and operate web apps, APIs, always-on workers, private internal tools, single files, managed Postgres, PostgREST, Valkey, S3 storage, custom domains, Workspace Boards, and visual feedback on Wolkie (European PaaS) via the wolkie CLI or Code Mode MCP.
---

# Wolkie

Wolkie (`https://wolkie.app`) is a European Platform-as-a-Service (PaaS) for coding agents and small teams. Workloads, builds, managed PostgreSQL, opt-in PostgREST, managed Valkey, S3 object storage, and logs stay inside European Union jurisdiction. Idle web apps sleep and wake on request. Background workers stay running without a public web port.

## Quick Setup

Early access is free for approved teams. Request approval at https://app.wolkie.app or accept a workspace invitation before deploying. Guest invitations only grant access to the shared app.

Run these steps in order; each step is safe to re-run:

1. Check whether `wolkie` is installed; if missing, install the CLI:
   ```bash
   command -v wolkie >/dev/null || curl -fsSL https://wolkie.app/install.sh | sh
   ```
2. Check sign-in status with `wolkie whoami`. If signed out, run `wolkie login` (or `wolkie login --device` when there is no browser or over SSH) and pause for the user to approve sign-in in the browser. If the user's account is not approved yet, direct them to request early access at `https://app.wolkie.app` or accept a workspace invitation:
   ```bash
   wolkie whoami || wolkie login
   # Headless / SSH without a browser:
   wolkie login --device
   ```
3. Connect installed coding agents to Wolkie's Streamable HTTP Code Mode MCP server (`https://api.wolkie.app/mcp`) and verify status:
   ```bash
   wolkie mcp install
   wolkie mcp status
   ```
4. Inspect the current folder and ask the user to confirm the app name and visibility (default `private` for internal tools) before deploying anything.

## Live Discovery First

Do not guess region slugs, starter templates, CLI flags, OAuth scopes, or MCP method signatures. Query the live platform:

- **Commands and flags:** `wolkie --help` and `wolkie <command> --help`
- **Available EU compute regions and capacity:** `wolkie regions` (or `wolkie.regions.list()` in MCP)
- **Starter templates:** `wolkie new --help`
- **Supported MCP client targets:** `wolkie mcp install --help`
- **OAuth 2.1 metadata and scopes:** `https://api.wolkie.app/.well-known/oauth-authorization-server`
- **Code Mode MCP SDK catalog:** call the `search` tool on `https://api.wolkie.app/mcp`
- **Full single-fetch documentation:** `https://wolkie.app/llms-full.txt`

## Common CLI Workflows

### Deploy apps, APIs, or single files

Wolkie auto-detects common web frameworks (Next.js, Astro, SvelteKit, Nuxt, Vite, static sites) and runs Bun, Node, Python (`uv`), Go, and prebuilt Linux binaries.

```bash
# Scaffold and deploy a starter project (see `wolkie new --help` for templates)
wolkie new <template> my-app --deploy

# Deploy the current project directory
wolkie deploy

# Deploy a single file with optional auto-expiry (--ttl)
wolkie deploy report.md --ttl 7d
wolkie deploy chart.tsx --app q3-chart --visibility private
```

Unnamed single-file drops default to `unlisted` (`noindex`) with an unguessable slug. Pass `--visibility private` whenever content requires authenticated access.

If Wolkie is verifying a rollback, do not repeat it or report an outcome. Follow the new deployment ID with the printed `wolkie deploys` command. In Code Mode, catch HTTP `409` with `error.code === "rollback_verifying"` and check `wolkie.apps.getDeploy(name, error.body.deploy_id)` until `live` or `failed`. Rethrow other errors.

If a timeout or interruption leaves you without a receipt, check pending and recent deployments before any new rollback. Run `wolkie deploys --app <name>` or inspect `pending_deploy_id` and `recent_deploys` from `await wolkie.apps.get(name)` in a new `execute` call. Follow a pending ID with `await wolkie.apps.getDeploy(name, pending_deploy_id)`. The latest deployment can belong to another request.

### Private internal tools and guests

```bash
wolkie deploy --visibility private
wolkie app visibility my-app private
wolkie guests invite my-app reviewer@example.eu
```

Private apps authenticate workspace members and invited guests at the edge before the sandbox wakes and forward verified `X-Wolkie-User`, `X-Wolkie-User-Id`, and `X-Wolkie-User-Role` headers upstream.

### Databases, PostgREST, Valkey, S3 storage, secrets, and domains

```bash
# Attach pooled EU PostgreSQL (injects DATABASE_URL, DATABASE_APP_URL, DATABASE_RLS_ROLE)
wolkie db attach --app my-app
wolkie db backups --app my-app

# Optional PostgREST API at /rest/v1 with fail-closed RLS
wolkie rest enable --better-auth --app my-app

# Attach ephemeral managed Valkey (injects REDIS_URL in production)
wolkie kv attach --app my-app

# Attach EU S3-compatible object storage (injects S3_ENDPOINT, S3_BUCKET, S3_ACCESS_KEY, S3_SECRET_KEY, S3_REGION)
wolkie storage attach --app my-app

# Encrypted environment secrets
wolkie env set API_KEY=sk_live_example --app my-app

# Custom domain with guided DNS, primary selection, and automatic HTTPS
wolkie domains add app.example.eu --app my-app
wolkie domains verify app.example.eu --app my-app
wolkie domains primary app.example.eu --app my-app
wolkie domains ls --app my-app
wolkie domains redirect my-app.wolkie.dev app.example.eu --app my-app
wolkie domains serve my-app.wolkie.dev --app my-app

# Logs, status, and zero-downtime region migration
wolkie logs --app my-app --follow
wolkie status --app my-app
wolkie migrate --app my-app --region <slug>
```

Always read `DATABASE_URL`, `DATABASE_APP_URL`, and `S3_*` from environment variables rather than hardcoding internal addresses. For strict Postgres Row-Level Security under transaction pooling, run migrations with `DATABASE_URL` (for example via `release` in `wolkie.toml`), serve traffic with `DATABASE_APP_URL`, and run `SET LOCAL ROLE` to `DATABASE_RLS_ROLE` per transaction.

### Workspace Boards and visual feedback

```bash
wolkie board list
wolkie feedback list --app my-app --status open
```

## Using Code Mode MCP (`https://api.wolkie.app/mcp`)

Wolkie's MCP server exposes two tools over Streamable HTTP with OAuth 2.1 + PKCE:

1. `search`: read the in-process catalog of typed TypeScript `wolkie.*` SDK signatures, routes, and examples.
2. `execute`: run multi-step TypeScript/JavaScript workflows against the pre-injected `wolkie` SDK with top-level `await` and `return`.

Review permissions and tool results before using production data.

- `execute` runs in a `--network=none` gVisor sandbox. The host holds the caller's bearer token and checks permissions on each SDK call.
- With write permissions, workflows can deploy to production, update settings and swap databases. MCP blocks direct app and domain deletion. App secret values are write-only. Use `wolkie.env.list` to check keys and scopes.
- The connected client receives results, including any logs and feedback screenshots you return. Its AI provider may process them outside the EU.
- Authenticate with OAuth 2.1 or an API bearer token. Wolkie rejects browser session cookies on `/mcp`.

## Configuration (`wolkie.toml`)

Every field in `wolkie.toml` is optional. Common settings include `kind` (`"web"` or `"worker"`), `runtime`, `visibility`, `root_dir`, `install_command`, `build`, `release`, `start`, `output_dir`, `spa`, `healthcheck`, `memory_mb`, `tmp_mb`, `cpus`, `[[cron]]`, and `[[headers]]`. See `https://wolkie.app/docs/wolkie-toml` for full behavior and static/SPA routing rules.
