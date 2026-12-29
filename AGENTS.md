# cf-mail-relay

## Set up and run

On `dev`, use Node 22.24+ and [pinned pnpm](package.json). Run `pnpm install --frozen-lockfile`, `pnpm demo:build`, then `pnpm --filter @cf-mail-relay/demo preview`. Open the printed URL in a fresh browser profile. Check the [Demo](demo/README.md) badge and confirm `mktg.acme.example` is pending under Domains. Stop a foreground preview with Ctrl-C. If Astro reports a background server, run `pnpm --filter @cf-mail-relay/demo preview stop` from the same checkout. Skip provisioning and sending.

Keep production bindings out of the demo and demo bindings, routes and behavior out of production.

## Development

Read the [product requirements](docs/PRD.md) and [design](docs/DESIGN.md) before changing behavior.

Read the [architecture](docs/architecture.md) and [contribution rules](CONTRIBUTING.md) first. Use `.worktrees/<feature>` for substantive changes, Conventional Commits and `dev` for development. Preserve unrelated changes. Release-please targets protected `main`. Update existing docs when possible.

**Get explicit approval before GitHub pushes, Cloudflare changes, image publication or deployment.** Keep secrets in Worker secrets or ignored local files.

- Send raw MIME only. Require a scope decision for inbound mail, composition, templates, scheduling, lists, multi-tenancy or body storage. One Cloudflare account per deployment, multiple domains allowed.
- Serve UI and API from one Worker origin. Apply Access only to `/admin/api/*` and `/self/api/*`. Validate Access JWTs and browser Origin there. Authenticate relay requests with HMAC and `/send` with API keys.
- Treat D1 as authoritative and KV as cache. Use separate secret peppers for credential and audit hashes.
- Limit runtime tokens to Email Sending Edit and Zone Read. Never push a broader setup token unless the user explicitly accepts immediate replacement.

## Checks

Run focused checks for narrow changes. For broad changes run the [Node and Go checks](CONTRIBUTING.md#checks). CI also validates OpenTofu, Docker packaging, migrations and Wrangler dry runs.
