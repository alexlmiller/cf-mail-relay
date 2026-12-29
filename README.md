# Cloudflare Mail Relay

Send mail through Cloudflare from Gmail’s **Send mail as**, an SMTP client or
a script. Give each user their own credentials, sender addresses and quotas.

![Admin dashboard showing sample sending activity](docs/images/01-dashboard.png)

[Try the public demo](https://relay-demo.alexmiller.net). Open **Domains** to see
which domains are verified. The demo uses sample data in your browser. It can’t
send mail or change Cloudflare resources.

## Try it with an agent

```text
Read AGENTS.md in https://github.com/alexlmiller/cf-mail-relay on the dev branch.
Start the local demo and show me which sample domain is still pending.
Skip Cloudflare setup and sending. Tell me how to stop the preview.
```

## Why use this relay?

Use [Cloudflare’s native SMTP](https://developers.cloudflare.com/email-service/api/send-emails/smtp/)
if an account-wide API token and implicit TLS on port 465 work for you.
This relay supports [STARTTLS on port 587](docs/setup.md#smtp-clients) and
[raw MIME over HTTP](docs/setup.md#http-api) with scoped API keys.

## Install

[Check requirements and set up Cloudflare](docs/setup.md). You’ll need Workers Paid,
Email Sending, Zero Trust and a Docker host reachable by your SMTP clients.
The checked-in Worker config targets the maintainer’s production account.

### Apply

[Review the deployment and separate runtime token](docs/setup.md#apply) before applying.
Keep the recovery journal until setup finishes. The relay is send-only and stores
metadata. Cloudflare Email Preview can retain message bodies for about seven days.
[Check retention and verify delivery](docs/setup.md#verify-and-operate).

[Operations](docs/operations.md) · [Architecture](docs/architecture.md) · [Contributing](CONTRIBUTING.md) · [Apache-2.0](LICENSE)
