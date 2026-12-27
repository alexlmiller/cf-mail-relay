# Changelog

## [1.1.10](https://github.com/alexlmiller/cf-mail-relay/compare/v1.1.9...v1.1.10) (2026-12-27)


### Bug Fixes

* **deps:** promote the tested Worker and UI dependency patches ([#154](https://github.com/alexlmiller/cf-mail-relay/issues/154)) ([bdb414c](https://github.com/alexlmiller/cf-mail-relay/commit/bdb414cf8967bc53d7ae11f6afd45ee782143c86))

## [1.1.9](https://github.com/alexlmiller/cf-mail-relay/compare/v1.1.8...v1.1.9) (2026-12-10)


### Bug Fixes

* **deps:** promote validated December 10 mail updates ([#137](https://github.com/alexlmiller/cf-mail-relay/issues/137)) ([4a7079c](https://github.com/alexlmiller/cf-mail-relay/commit/4a7079c8251d2980e68b583966367200ccc546a1))

## [1.1.8](https://github.com/alexlmiller/cf-mail-relay/compare/v1.1.7...v1.1.8) (2026-12-06)


### Bug Fixes

* **ci:** invoke Worker deploy script explicitly ([d3d064a](https://github.com/alexlmiller/cf-mail-relay/commit/d3d064a637f20a23f1258495b84a5f2378de19c8))
* **ci:** make production Worker deployable from checkout ([4841fbe](https://github.com/alexlmiller/cf-mail-relay/commit/4841fbe2dc39c4d21fbdb1276432c74bdfb67b8b))

## [1.1.7](https://github.com/alexlmiller/cf-mail-relay/compare/v1.1.6...v1.1.7) (2026-12-05)


### Bug Fixes

* **deps:** promote validated November 28 mail updates ([#112](https://github.com/alexlmiller/cf-mail-relay/issues/112)) ([6dadd36](https://github.com/alexlmiller/cf-mail-relay/commit/6dadd36225e17894aaeadfb1db6ad3f63e815a17))

## [1.1.6](https://github.com/alexlmiller/cf-mail-relay/compare/v1.1.5...v1.1.6) (2026-11-21)


### Bug Fixes

* **deps:** promote validated November 21 mail updates ([#107](https://github.com/alexlmiller/cf-mail-relay/issues/107)) ([51feb03](https://github.com/alexlmiller/cf-mail-relay/commit/51feb03fba629c758f713f5cca5e8502adbf926a))

## [1.1.5](https://github.com/alexlmiller/cf-mail-relay/compare/v1.1.4...v1.1.5) (2026-11-14)


### Bug Fixes

* **deps:** promote validated November mail updates ([#96](https://github.com/alexlmiller/cf-mail-relay/issues/96)) ([3287d7d](https://github.com/alexlmiller/cf-mail-relay/commit/3287d7d0a17da3c48abb8544a242d99fd49f5e6d))
* **relay:** align builder and CI on patched Go 1.27.4 ([#99](https://github.com/alexlmiller/cf-mail-relay/issues/99)) ([#101](https://github.com/alexlmiller/cf-mail-relay/issues/101)) ([60d2526](https://github.com/alexlmiller/cf-mail-relay/commit/60d25268683c68484bb1dc653a624f584f14d811))

## [1.1.4](https://github.com/alexlmiller/cf-mail-relay/compare/v1.1.3...v1.1.4) (2026-10-24)


### Bug Fixes

* **deps:** promote validated dependency cleanup to main ([#81](https://github.com/alexlmiller/cf-mail-relay/issues/81)) ([d0c7570](https://github.com/alexlmiller/cf-mail-relay/commit/d0c7570596b8b48c3ebc053ef5d32629395edd3e))

## [1.1.3](https://github.com/alexlmiller/cf-mail-relay/compare/v1.1.2...v1.1.3) (2026-10-24)


### Bug Fixes

* **deps:** promote verified dependency security fixes ([#77](https://github.com/alexlmiller/cf-mail-relay/issues/77)) ([f127e47](https://github.com/alexlmiller/cf-mail-relay/commit/f127e4713f4b8f2bfaeb49ddf0150c2e85edc43e))

## [1.1.2](https://github.com/alexlmiller/cf-mail-relay/compare/v1.1.1...v1.1.2) (2026-10-04)

Relay-only bug fix. No Worker, configuration, credential, or D1 schema
changes.

### Bug fixes

- Accepts the `BODY=8BITMIME` declaration on `MAIL FROM`. go-smtp always
  advertises 8BITMIME, so Go's `net/smtp` (used by Grafana and many other Go
  applications) declares it on every message, even pure ASCII, and the relay
  rejected all of them with `554 5.6.0`. Messages that actually contain 8-bit
  bytes are still rejected; `BODY=BINARYMIME` is still refused.

### Upgrading from 1.1.1

- Upgrade the relay to the immutable `v1.1.2` image. The Worker does not need
  a redeploy.

## [1.1.1](https://github.com/alexlmiller/cf-mail-relay/compare/v1.1.0...v1.1.1) (2026-09-30)

Security maintenance release. No configuration, credential, or D1 schema
changes.

### Security fixes

- Builds the relay with Go 1.27.1, fixing reachable standard library
  vulnerabilities in TLS, the HTTP client, URL parsing, and certificate
  loading (GO-2026-6090, GO-2026-5026, GO-2026-6218, GO-2026-5972).
- Restores the SMTP line-length limit after a reset `BDAT` transaction
  (go-smtp 0.25.0).
- Bundles Hono 4.13.9 in the Worker, fixing unbounded `parseBody()` nesting
  and URL-fragment query parsing.
- Updates build and development dependencies with published advisories,
  including Astro, Vitest, fast-uri, svgo, js-yaml, sharp, devalue, and undici.

### Upgrading from 1.1.0

- Upgrade the relay to the immutable `v1.1.1` image and redeploy the Worker.
  No migrations are required; the schema stays at version 6.
- Node.js `22.23.3` or newer is required for setup and development tools.

## [1.1.0](https://github.com/alexlmiller/cf-mail-relay/compare/v1.0.0...v1.1.0) (2026-08-10)

This release improves Gmail threading, retry safety, setup, and relay
certificate handling.

### What's new

- Keeps replies in the correct Gmail conversation when Cloudflare replaces an
  outgoing `Message-ID`.
- Reduces duplicate delivery by retaining SMTP delivery fences for seven days
  and handling uncertain provider results safely.
- Returns retryable SMTP errors for temporary authentication and upstream
  failures.
- Makes setup resumable, uses a least-privilege runtime token by default, and
  reliably targets the selected Cloudflare account.
- Adds atomic certificate updates and a STARTTLS health check that verifies the
  certificate actually being served.

### Upgrading from 1.0.0

- Apply D1 migration `0006` before deploying the Worker, and set
  `REQUIRED_D1_SCHEMA_VERSION = "6"` in `worker/wrangler.toml`.
- Upgrade the relay to the immutable `v1.1.0` image. Existing SMTP credentials,
  API keys, HMAC secrets, and client settings remain valid.
- The supported Docker deployment now uses host-managed certificate renewal.
  Follow the updated Docker guide if adopting the new Compose template.
- Node.js `22.23.2` or newer is required for setup and development tools.
- HTTP `Idempotency-Key` values are now limited to 255 printable ASCII
  characters without spaces.
- `--regenerate-secrets` has been replaced by
  `--rotate-all-worker-secrets`. The new option is only for disaster recovery
  and invalidates existing credentials and API keys; do not use it for a
  normal upgrade.

## 1.0.0 (2026-05-21)


### Features

* add MS0 send_raw spike harness ([a9341ac](https://github.com/alexlmiller/cf-mail-relay/commit/a9341acda21da6b3dabee96385f9e6a098d05ecb))
* **brand:** replace CR monogram with envelope-as-arrow glyph ([b0fd201](https://github.com/alexlmiller/cf-mail-relay/commit/b0fd201ed1d3e6d8b6cfcec87cfd0510f8f40a94))
* complete MS6 distribution polish ([4d22580](https://github.com/alexlmiller/cf-mail-relay/commit/4d2258019fa9a5aa14147da6dcbbf6f6b28e1761))
* complete MS6 distribution polish ([bd9eeb8](https://github.com/alexlmiller/cf-mail-relay/commit/bd9eeb88c70244aeb89445fa5b6363639257ca16))
* **demo:** split public demo deployment ([c7481aa](https://github.com/alexlmiller/cf-mail-relay/commit/c7481aaee1e8b2fb165ffa30176f7218d6d4f3e5))
* **domains:** sync Cloudflare zone metadata ([224b0e0](https://github.com/alexlmiller/cf-mail-relay/commit/224b0e0864a836bf3606bddd0931da9086c756be))
* **events:** homepage-style compact card list, ~2x info density ([45b12cb](https://github.com/alexlmiller/cf-mail-relay/commit/45b12cb62a936ff6fb6f2b191674bb10d1eed562))
* implement MS1 relay data path ([e988e40](https://github.com/alexlmiller/cf-mail-relay/commit/e988e40febe9cba1aa15091b71e7f105ca38288a))
* implement MS2 D1 relay state ([3da4cfe](https://github.com/alexlmiller/cf-mail-relay/commit/3da4cfebd65198bc885caf3d81105c2d544b2b83))
* implement MS3 admin UI ([9db76d1](https://github.com/alexlmiller/cf-mail-relay/commit/9db76d152bb593a0e5e153734243cb18ee7d9049))
* implement MS4 HTTP send API ([926760b](https://github.com/alexlmiller/cf-mail-relay/commit/926760ba6b933426c305f94b734cf7618d77c38a))
* implement MS5 hardening ([dfdb3ab](https://github.com/alexlmiller/cf-mail-relay/commit/dfdb3ab538ba05957121d71e63f5686664458bfa))
* multi-probe dashboard health card ([fc3bc6a](https://github.com/alexlmiller/cf-mail-relay/commit/fc3bc6a215301ddb86943240f39c5844bc4dbb10))
* ops actions on the dashboard (bump-policy + flush-KV) ([c885a3b](https://github.com/alexlmiller/cf-mail-relay/commit/c885a3b41d412ccd7a432bea561edbd058f89637))
* PATCH/DELETE endpoints + UI edit/disable/delete ([f80d66a](https://github.com/alexlmiller/cf-mail-relay/commit/f80d66a524ec6312b6b4aa2a0c2c61177537dd2f))
* roll credentials and API keys without revoking ([74090dd](https://github.com/alexlmiller/cf-mail-relay/commit/74090dd39ce1cf80d05f4d2d30e56f30d2c044ad))
* **screenshots:** typed mock-data harness + 12-shot catalogue ([59917c7](https://github.com/alexlmiller/cf-mail-relay/commit/59917c7b9acdcc73b6c83e9c4e46bfb15d234661))
* **self-service:** /me page for sender role users ([10b2a96](https://github.com/alexlmiller/cf-mail-relay/commit/10b2a96c00954b745d38f8adf1287a8d1b9dec63))
* **settings:** SMTP host config, domains under settings, unified Credentials ([b7b9bd2](https://github.com/alexlmiller/cf-mail-relay/commit/b7b9bd2d60a91ae76e13471bf7ea0db7b4d7ef62))
* **setup:** improve first-run setup ux ([f657039](https://github.com/alexlmiller/cf-mail-relay/commit/f65703929a560d09a4305f517ea77faeb6bd5be4))
* **setup:** pnpm setup --apply creates the relay end-to-end ([413facc](https://github.com/alexlmiller/cf-mail-relay/commit/413faccac9698c70c2d7d0a8bbae08828605b0b6))
* single-origin admin (Worker serves the UI bundle) ([b247846](https://github.com/alexlmiller/cf-mail-relay/commit/b2478468489fb44c993b77c8e637ec0bd96522e9))
* surface bootstrap auth failures and audit error codes ([e7627c9](https://github.com/alexlmiller/cf-mail-relay/commit/e7627c9fbbc69295fcd55146f7a9194008798575))
* **table:** primary + hideOnCard column attrs, applied to Domains ([66743f4](https://github.com/alexlmiller/cf-mail-relay/commit/66743f4c2c64508079cfc03fe7490955a513c1ca))
* **ui:** add public demo mode ([a4feee1](https://github.com/alexlmiller/cf-mail-relay/commit/a4feee194f1a19ebf322f665e9d7b1eed9b7dd72))
* **ui:** clarify nav labels and drop redundant route indicator ([318cdce](https://github.com/alexlmiller/cf-mail-relay/commit/318cdce93337ef14663f06431a9529416b65c929))
* **ui:** redesign admin UI with command palette and guided sender setup ([a6e9f66](https://github.com/alexlmiller/cf-mail-relay/commit/a6e9f662e29958443616248aadf06413cc2c6e14))
* **ui:** reduced cards + drawer detail for credentials / api-keys / senders / users ([1707c9b](https://github.com/alexlmiller/cf-mail-relay/commit/1707c9b819e64c4ffb05912c8a96580dc5a75c70))
* **ui:** responsive admin UI + SVG favicon ([3ccc1b5](https://github.com/alexlmiller/cf-mail-relay/commit/3ccc1b5bbf10c388d5bdca3b15ab64df58facdc6))


### Bug Fixes

* accept Access-protected Pages verifier state ([def5127](https://github.com/alexlmiller/cf-mail-relay/commit/def512768dc66051355fdef08de64a03509eaeb0))
* **access:** add login bounce for path-scoped ui ([0f7e3e8](https://github.com/alexlmiller/cf-mail-relay/commit/0f7e3e8a7c6ce6945a923de1d2e809de3229909c))
* allow MS0 token file auth ([58a309f](https://github.com/alexlmiller/cf-mail-relay/commit/58a309f7b382ca82cae1b011f7c2c11ea01728fc))
* **audit:** path-scope Access, separate runtime CF token, strict PATCH validation, doc accuracy ([1129f78](https://github.com/alexlmiller/cf-mail-relay/commit/1129f78731bc7ee46a2fe0ae9bb72ea8dd1c3435))
* check Cloudflare API health in admin UI ([e4e0dd0](https://github.com/alexlmiller/cf-mail-relay/commit/e4e0dd009c41b6e91bd54a9941c3089b38fc4e3a))
* **deps:** update astro devalue resolution ([373b655](https://github.com/alexlmiller/cf-mail-relay/commit/373b655466f9b1d9fa211928584890428ce8a1fb))
* **deps:** update npm non-major dependencies ([#15](https://github.com/alexlmiller/cf-mail-relay/issues/15)) ([c25ca6c](https://github.com/alexlmiller/cf-mail-relay/commit/c25ca6cb3a2dcd3a45ebaad65bf26e4043217767))
* **deps:** update npm non-major dependencies ([#17](https://github.com/alexlmiller/cf-mail-relay/issues/17)) ([b1835d5](https://github.com/alexlmiller/cf-mail-relay/commit/b1835d5a76627c5a44ef2678ce5831991f7c8302))
* harden relay privacy and retry handling ([ab5e2f5](https://github.com/alexlmiller/cf-mail-relay/commit/ab5e2f57a7a9d45f5447fbe96a794ce651c5cc51))
* harden relay security boundaries ([63f80ed](https://github.com/alexlmiller/cf-mail-relay/commit/63f80ed2320300b73f927231855e5a4ae2457745))
* inherit any-user sender grants ([d05f4c4](https://github.com/alexlmiller/cf-mail-relay/commit/d05f4c4b43948166f14235c65c52ccc364e682cb))
* **layout:** pin .main width:100% so grid-stretched ancestors don't shrink to content ([8aaeb21](https://github.com/alexlmiller/cf-mail-relay/commit/8aaeb213f30b83d524ca4757a2bcc6a0e43a6a01))
* polish MS5 doctor scripts ([56c7a20](https://github.com/alexlmiller/cf-mail-relay/commit/56c7a20536e59543fef545c6f2bd5c17687501b4))
* recheck relay sender allowlist in worker ([116e982](https://github.com/alexlmiller/cf-mail-relay/commit/116e982b01fe649b8afb9e91b6be68c0dc80923c))
* **relay:** remove static allowed sender config ([9f67016](https://github.com/alexlmiller/cf-mail-relay/commit/9f670167f5da5931425d9e4b564ccb52b47c9c31))
* remove duplicate pnpm version in CI ([8720317](https://github.com/alexlmiller/cf-mail-relay/commit/87203171f8c7d9ef4dea2d75bd4b94748c8f03fa))
* retry MS0 evidence fetches ([20fc658](https://github.com/alexlmiller/cf-mail-relay/commit/20fc6583e8f57f1f00c23c771f0e4ba0e59e7b45))
* run TypeScript CI on Node 22 ([506c49c](https://github.com/alexlmiller/cf-mail-relay/commit/506c49cfa0e3f69f188ded918b2e4ff6ba7f12ae))
* **setup:** align access gating with live deploy ([a61025b](https://github.com/alexlmiller/cf-mail-relay/commit/a61025b3a567872e9a7b22f3b7042f4202e6b2b9))
* **setup:** support CLI script-name rendering ([ed29569](https://github.com/alexlmiller/cf-mail-relay/commit/ed29569702e4521f8d8fde0dec796bea56644b1e))
* support cross-origin admin UI API ([00655f3](https://github.com/alexlmiller/cf-mail-relay/commit/00655f376a8034c99e6b709b7f7f3f2b666dff54))
* target release-please at main ([9718537](https://github.com/alexlmiller/cf-mail-relay/commit/97185376b12da5464537ef22d4b6ed9a5013c653))
* **ui:** avoid CORS preflight on POSTs to the Access-protected Worker ([a4b3dfc](https://github.com/alexlmiller/cf-mail-relay/commit/a4b3dfc1ffb2b8d1125252a3e526ceabfa6d9e62))
* **ui:** page-head collision when description wraps multiple lines ([505767b](https://github.com/alexlmiller/cf-mail-relay/commit/505767b375a520584466968bd078398523a74e4f))
* **ui:** surface real error messages instead of generic fallback ([9c52a0a](https://github.com/alexlmiller/cf-mail-relay/commit/9c52a0a5febb27b4f5731946bfe3a24837f9d338))
* use Access cookie for MS3 admin checks ([883f5e5](https://github.com/alexlmiller/cf-mail-relay/commit/883f5e5a9d8131f04069a9099f6106f785aa978c))
* **worker:** keep example routes top-level ([b0a36c3](https://github.com/alexlmiller/cf-mail-relay/commit/b0a36c3a511ab81608242205a5a9590b44d784d7))
