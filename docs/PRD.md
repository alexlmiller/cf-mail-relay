# Outbound mail relay

Let people send raw email from an SMTP client or script through one Cloudflare account with multiple domains. Give each sender separate credentials, allowed addresses and quotas.

- Reject an unauthorized sender or an exhausted quota before delivery.
- Let a sender check their own access and manage their own SMTP credentials without granting domain administration. Keep message bodies out of persistent storage.
- Keep the demo isolated. Exploring it must never send mail or change production settings.

Exclude inbound mail, composition, templates, scheduled campaigns, mailing lists and multi-tenant hosting.
