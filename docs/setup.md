# Set up Cloudflare Mail Relay

Run commands from the checkout root. Use the [pinned pnpm version](../package.json). Keep tokens out of chat and Git.

## Requirements

- A Workers Paid account with [Email Sending](https://developers.cloudflare.com/email-service/get-started/send-emails/)
  enabled.
- Cloudflare Zero Trust enabled for the admin UI.
- Each sending domain on Cloudflare DNS and onboarded to Email Sending.
- A custom admin hostname on a Cloudflare-managed zone, such as
  `mail.example.com`. Platform hostnames require the explicit
  `--allow-platform-hostnames` setup flag.
- Node.js `>=22.24.0`, pnpm, and Docker.
- A Docker host reachable from SMTP clients on TCP `587`.

The relay host can be public or private. Gmail needs public access to it.
Internal applications can use a private relay.

## Install

```sh
pnpm install --frozen-lockfile
```

Create a [Cloudflare API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)
for setup and export it as `CLOUDFLARE_API_TOKEN`. Grant the following permissions.

- Account: Account Settings Read, Billing Read, D1 Edit, Email Sending Edit,
  Workers KV Storage Edit, Workers Scripts Edit, Workers Routes Read and Edit,
  Access Organizations Read, Access Apps Edit, and Access Policies Edit.
- User: User Details Read.
- Zone: Zone Read, DNS Edit, and Zone DNS Settings Edit for the admin and
  sending zones.

Verify the token.

```sh
pnpm --dir worker exec wrangler whoami
```

### Preflight

Preflight checks the account, zones, Email Sending, and existing resources. It
does not mutate Cloudflare. Without a token, it prints a plan only.

```sh
pnpm run setup \
  --account-id <cloudflare-account-id> \
  --admin-url https://mail.example.com \
  --allow-email admin@example.com \
  --domain example.com
```

Repeat `--allow-email` and `--domain` as needed. Use `pnpm run setup --help`
for all options. Always use `pnpm run setup`. pnpm reserves `pnpm setup`.

### Apply

The tracked `worker/wrangler.toml` targets the maintainer’s production instance.
For a new installation, add `--force` to the first apply to replace it with
your account, hostname, and resource IDs. Review that diff before committing.

```sh
pnpm run setup --apply \
  --account-id <cloudflare-account-id> \
  --admin-url https://mail.example.com \
  --allow-email admin@example.com \
  --domain example.com \
  --smtp-host smtp.example.com
```

Apply creates or reuses D1, KV and the Access app. It writes the Worker config,
applies migrations and sets generated secrets. It deploys the Worker, sets up
the first admin, registers sending domains and writes the ignored `RUNBOOK.md`.

The broad setup token is not used as the Worker's runtime token by default. On
a new install, setup intentionally stops before the final deploy until
`CF_API_TOKEN` exists. Create a second token with only **Account -> Email
Sending -> Edit** and **Zone -> Zone -> Read** for the sending zones, then set
it while the setup token remains exported for Wrangler authentication.

```sh
pnpm --dir worker exec wrangler secret put CF_API_TOKEN
```

Paste the runtime token at the prompt, then rerun the same `setup --apply`
command. `--push-cf-api-token` skips this separation and should only be used for
a one-shot install followed by immediate token replacement.

Setup writes generated secrets to
`.cf-mail-relay-setup-recovery.json` before the first remote mutation. The file
is gitignored, mode `0600`, and removed after `RUNBOOK.md` is written. Keep it
while recovering an interrupted install. Setup refuses to replace an incomplete
remote secret set without the matching journal. The destructive
`--rotate-all-worker-secrets` flag is for disaster recovery, not normal retries.

Validate the Access gate after deployment.

```sh
pnpm access:verify --admin-url https://mail.example.com
```

The Access app must protect only `/admin/api/*` and `/self/api/*`. The setup
wizard configures this boundary.

## DNS and relay host

Use the DNS records created by [Email Sending domain onboarding](https://developers.cloudflare.com/email-service/configuration/domains/).
You can leave inbound MX records in place.

Create a DNS-only `A` or `AAAA` record for the relay.

```text
smtp.example.com. A <relay-host-ip>
```

Leave this record unproxied.

Install the pinned, nonroot Compose service by following
[infra/docker/README.md](../infra/docker/README.md). It covers certificate setup,
health checks, upgrades, and rollback.

## SMTP clients

Create a sender grant and SMTP credential in the UI, then configure the client.

| Setting | Value |
|---|---|
| Host | Your relay hostname |
| Port | `587` |
| Security | STARTTLS |
| Username | Generated SMTP username |
| Password | Generated SMTP password |

For Gmail, follow Google's [Send mail as](https://support.google.com/mail/answer/22370)
flow and use those values. For a common, syntactically safe `Message-ID` whose
resulting `References` value fits Cloudflare's
[per-header limit](https://developers.cloudflare.com/email-service/reference/headers/),
the Worker adds the client's ID before delivery. This lets a reply reconnect to
Gmail's local Sent conversation after Cloudflare assigns a new ID.

## HTTP API

`POST /send` accepts raw MIME as base64 or base64url.

```sh
curl -fsS https://mail.example.com/send \
  -H "Authorization: Bearer <api-key>" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: <stable-key>" \
  --data '{"from":"alex@example.com","recipients":["to@example.net"],"raw":"<base64url-mime>"}'
```

The API key user must be allowed to use `from`. The MIME `From:` header must
match it. The Worker strips `Bcc:` and rejects duplicate `From:`, `Sender:`, or
`Message-ID:` headers. See [examples/README.md](../examples/README.md) for curl,
Node.js, and Python clients.

## Verify and operate

```sh
pnpm doctor:local -- --domain example.com --worker-url https://mail.example.com
pnpm doctor:delivery -- --domain example.com
```

`doctor:local` checks DNS, Worker health, SMTP STARTTLS, and optional SMTP AUTH.
`doctor:delivery` checks received DKIM and DMARC results.

See [docs/operations.md](operations.md) for rotation, migrations,
idempotency, recovery, and dashboard actions. D1 is authoritative. KV is only a cache. This project does not persist message bodies. Cloudflare's separate
[Email Preview](https://developers.cloudflare.com/email-service/configuration/domains/#email-preview)
is enabled automatically for new sending domains and retains sent content for
about seven days. Disable it per domain to opt out.
