# Configuration

oCMS is configured through environment variables. You can set them directly or use a `.env` file.

## Required Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `OCMS_SESSION_SECRET` | Server secret that keys CSRF protection; sessions are stored server-side (min 32 bytes; placeholder values from example files are refused, and the public test-suite secret is refused in production) | — |
| `OCMS_MFA_KEY` | Seals the authenticator secrets of two-factor authentication (min 32 bytes, distinct from `OCMS_SESSION_SECRET`). Required in production unless `OCMS_REQUIRE_MFA=false`; back it up with the database | — |

## Two-Factor Authentication

| Variable | Description | Default |
|----------|-------------|---------|
| `OCMS_REQUIRE_MFA` | Every account must pass a second factor at login; accounts without one set it up at their next sign-in. Needs `OCMS_MFA_KEY`; ignored in demo mode | `true` in production |

See [[Login Security]] for the sign-in flow, recovery codes and resets.

## Core Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `OCMS_DB_PATH` | Path to SQLite database file | `./data/ocms.db` |
| `OCMS_ENV_FILE` | Env file to read instead of `./.env` (site instance mode; `site.mk` sets it to the site's `.env`). The server and `ocms migrate` refuse to start if it is missing, unreadable or does not parse; a `./.env` that does not parse is refused too, a missing one ignored. Variables already in the environment win over the file | `./.env` |
| `OCMS_SERVER_HOST` | Server host address | `localhost` |
| `OCMS_SERVER_PORT` | Server port number | `8080` |
| `OCMS_ENV` | Environment mode: `development`, `staging` or `production`; any other value fails startup. An unset or empty value selects production. Staging and production apply the secure defaults, startup refusals and secret checks below. The example and generated local `.env` files set `development` explicitly | `production` |
| `OCMS_LOG_LEVEL` | Log level (`debug`/`info`/`warn`/`error`) | `info` |
| `OCMS_ERROR_LOG_PATH` | Path for a separate error log file (5xx/ERROR+ also go to stdout) | — |
| `OCMS_EVENT_CLEANUP_ENABLED` | Register automatic and manual Event Log cleanup | `true` |
| `OCMS_EVENT_DIAGNOSTIC_RETENTION_DAYS` | Retain recognized diagnostics for 0–36500 days (0 keeps them indefinitely) | `90` |
| `OCMS_EVENT_AUDIT_RETENTION_DAYS` | Retain classified security and audit records for 0–36500 days (0 keeps them indefinitely) | `0` |
| `OCMS_CUSTOM_DIR` | Directory for custom themes (custom modules are compiled into the binary and do not use it) | `./custom` |
| `OCMS_ACTIVE_THEME` | Active theme (overrides DB/admin setting) | `default` |
| `OCMS_SITE_URL` | Full site URL written into site config on startup (overrides DB/admin setting). RSS/Atom feeds, the sitemap and agent-discovery documents answer 503 until it is set. Scheme and host only, e.g. `https://example.com` — a path, query, fragment, credentials or an out-of-range port fails startup, because routes are served from the root | - |
| `OCMS_OAUTH_ENABLED` | Enable the MCP OAuth server; requires canonical OCMS_SITE_URL (HTTPS outside development loopback) | `false` |
| `OCMS_OAUTH_CIMD_ALLOWED_HOSTS` | Exact HTTPS client metadata host allowlist: bare lowercase hostnames, comma or space separated; unset uses the default, set empty allows no live discovery (pre-registered clients and DCR only) | `claude.ai,chatgpt.com` |
| `OCMS_OAUTH_ALLOW_DCR` | Allow bounded public-client dynamic registration | `false` |
| `OCMS_OAUTH_DCR_INITIAL_ACCESS_TOKEN` | Require a separate bearer token for new dynamic client registrations. Generate it with `openssl rand -hex 32`. An invalid value fails startup even with OAuth off. See [protected dynamic registration](MCP-OAuth#protected-dynamic-registration). | Empty |
| `OCMS_OAUTH_ACCESS_TTL` | OAuth access lifetime in seconds (60–86400) | `3600` |
| `OCMS_OAUTH_REFRESH_TTL_DAYS` | Absolute rotating refresh-family lifetime (1–90 days) | `30` |
| `OCMS_AI_DISABLED` | Disable draft authoring while retaining normal reads | `false` |
| `OCMS_PREVIEW_LINK_TTL_HOURS` | Explicit preview-share lifetime in hours. Values outside 1–24 fail startup. Issuer credential expiry can shorten the lifetime. | `24` |
| `OCMS_UPLOADS_DIR` | Directory for uploaded media files | `./uploads` |
| `OCMS_DO_SEED` | Seed database with default admin and config | `false` |
| `OCMS_SEED_ADMIN_PASSWORD` | Password for the admin `OCMS_DO_SEED` creates instead of the documented default (min 12 characters) | - |
| `OCMS_REQUIRE_SEED_ADMIN_PASSWORD` | Refuse to seed without `OCMS_SEED_ADMIN_PASSWORD` (the Fly staging bootstrap sets it) | `false` |
| `OCMS_DEMO_MODE` | Enable demo content seeding (users, pages, media) | `false` |

### Upgrading an existing site

Check `OCMS_ENV` before restarting after an upgrade. Unset or empty selects
production. Values other than `development`, `staging` and `production`
fail startup. Staging uses the same hardening as production. Check HTTPS,
the MFA key, trusted proxies, API-key allowlists, CAPTCHA and stored page
HTML before restarting in either mode. Users sign in again after the upgrade
because session tokens are now hashed in storage.

Earlier releases kept the Event Log indefinitely. Review
[Event Log retention](Scheduler#event-log-retention) before restarting.
Existing expired diagnostics can be deleted on the first run.

## Caching

| Variable | Description | Default |
|----------|-------------|---------|
| `OCMS_CACHE_TTL` | Default cache TTL in seconds | `3600` |
| `OCMS_REDIS_URL` | Redis URL; the connection shows in the cache admin, but the caches stay in memory per process (see [[Caching]]) | — |
| `OCMS_CACHE_PREFIX` | Redis key prefix | `ocms:` |
| `OCMS_CACHE_MAX_SIZE` | Max entries for in-memory cache | `10000` |

See [[Caching]] for details on the caching system.

## Security

| Variable | Description | Default |
|----------|-------------|---------|
| `OCMS_HCAPTCHA_SITE_KEY` | hCaptcha site key for login protection | — |
| `OCMS_HCAPTCHA_SECRET_KEY` | hCaptcha secret key for login protection | — |
| `OCMS_HCAPTCHA_DISABLED` | Force-disable hCaptcha regardless of database settings | `false` |
| `OCMS_TRUSTED_PROXIES` | Trusted reverse-proxy CIDRs/IPs | — |
| `OCMS_REQUIRE_TRUSTED_PROXIES` | Fail startup in production without trusted proxies | `true` in production |
| `OCMS_SANITIZE_PAGE_HTML` | Sanitize page HTML on save and before rendering; keeps the editor's value-checked inline formatting | `true` in production |
| `OCMS_REQUIRE_SANITIZE_PAGE_HTML` | Fail startup in production if sanitization disabled | `true` in production |
| `OCMS_BLOCK_SUSPICIOUS_PAGE_HTML` | Reject page writes with suspicious HTML | `true` in production |
| `OCMS_REQUIRE_BLOCK_SUSPICIOUS_PAGE_HTML` | Fail startup if suspicious markup blocking is disabled or existing pages contain suspicious markers | `true` in production |
| `OCMS_REQUIRE_FORM_CAPTCHA` | Require captcha on all public form submissions | `true` in production |
| `OCMS_HSTS_PRELOAD` | Append `; preload` to the HSTS header in production; enable only after submitting to the HSTS preload list (see [[Reverse Proxy]]) | `false` |

See [[Security]], [[hCaptcha]], and [[Login Security]] for more details.

## API Security

| Variable | Description | Default |
|----------|-------------|---------|
| `OCMS_API_ALLOWED_CIDRS` | Global source CIDRs/IPs allowed to use API keys. MCP OAuth bearer requests use separate token checks and rate limits. | — |
| `OCMS_REQUIRE_API_ALLOWED_CIDRS` | Fail startup in production without global source CIDRs; elsewhere, refuse API key auth without them | `true` in production |
| `OCMS_REQUIRE_API_KEY_EXPIRY` | Require API keys to have expiration timestamps | `true` in production |
| `OCMS_REQUIRE_API_KEY_SOURCE_CIDRS` | Require per-key source CIDR restrictions | `true` in production |
| `OCMS_REVOKE_API_KEY_ON_SOURCE_IP_CHANGE` | Deactivate API keys on source IP change | `true` in production |
| `OCMS_API_KEY_MAX_TTL_DAYS` | Maximum API key lifetime in days (0 disables, max 365) | `90` in production |

API rate limits are fixed in code and have no setting; see [[REST API]] for them and for API documentation.

## Embed Proxy

| Variable | Description | Default |
|----------|-------------|---------|
| `OCMS_EMBED_ALLOWED_ORIGINS` | Allowed browser origins for embed proxy routes | — |
| `OCMS_EMBED_ALLOWED_UPSTREAM_HOSTS` | Allowed upstream hosts for embed API endpoints | — |
| `OCMS_REQUIRE_EMBED_ALLOWED_ORIGINS` | Fail startup if the embed proxy is active without an origin allowlist | `true` in production |
| `OCMS_REQUIRE_EMBED_ALLOWED_UPSTREAM_HOSTS` | Fail startup if the embed proxy is active without an upstream host allowlist | `true` in production |
| `OCMS_EMBED_PROXY_TOKEN` | Secret for signed embed proxy tokens | — |
| `OCMS_REQUIRE_EMBED_PROXY_TOKEN` | Enforce proxy token in non-production | `false` |

## Webhooks

| Variable | Description | Default |
|----------|-------------|---------|
| `OCMS_WEBHOOK_ALLOWED_HOSTS` | Allowed destination hosts for webhook deliveries | — |
| `OCMS_REQUIRE_WEBHOOK_ALLOWED_HOSTS` | Fail startup if active webhooks exist without a destination host allowlist | `true` in production |
| `OCMS_MIGRATOR_ALLOWED_DB_HOSTS` | Allowed source-database hosts for the Migrator module (bare hostnames/IPs, no port) | — |
| `OCMS_REQUIRE_MIGRATOR_ALLOWED_DB_HOSTS` | Fail startup when the Migrator module is active without a source-database host allowlist | `true` in production |
| `OCMS_MIGRATOR_ALLOWED_FILE_ROOTS` | Comma-separated absolute roots from which the Migrator may read local media; `DRUPAL_FILES`, `ELEFANT_FILES` and `PHPNUKE_FILES` are also trusted roots, and media import fails closed when none are configured | — |
| `OCMS_WEBHOOK_FORM_DATA_MODE` | Form webhook payload mode (`redacted`/`none`/`full`) | `redacted` |
| `OCMS_REQUIRE_WEBHOOK_FORM_DATA_MINIMIZATION` | Fail startup when form payload mode is `full` | `true` in production |
| `OCMS_REQUIRE_HTTPS_OUTBOUND` | Require HTTPS for outbound integration URLs | `true` in production |

See [[Webhooks]] for webhook configuration details.

## GeoIP

| Variable | Description | Default |
|----------|-------------|---------|
| `OCMS_GEOIP_DB_PATH` | Path to GeoLite2-Country.mmdb for country detection | — |

See [[GeoIP]] for setup instructions.

## Production Configuration Example

Create a production `.env` file. Run `openssl rand -base64 32` separately
for each key and replace both placeholders.

```dotenv
OCMS_SESSION_SECRET=replace-with-generated-session-secret
OCMS_MFA_KEY=replace-with-generated-mfa-key
OCMS_ENV=production
OCMS_DO_SEED=false
OCMS_ACTIVE_THEME=default
OCMS_TRUSTED_PROXIES=127.0.0.1/32,10.0.0.0/8
OCMS_API_ALLOWED_CIDRS=203.0.113.0/24

# Embed proxy hardening (when embed module is enabled)
OCMS_EMBED_ALLOWED_ORIGINS=https://example.com,https://www.example.com
OCMS_EMBED_ALLOWED_UPSTREAM_HOSTS=api.dify.ai
OCMS_REQUIRE_EMBED_ALLOWED_ORIGINS=true
OCMS_REQUIRE_EMBED_ALLOWED_UPSTREAM_HOSTS=true
OCMS_EMBED_PROXY_TOKEN=replace-with-embed-proxy-token
OCMS_WEBHOOK_ALLOWED_HOSTS=hooks.example.com,events.example.com

# Required when OCMS_REQUIRE_FORM_CAPTCHA is enabled
OCMS_HCAPTCHA_SITE_KEY=your-site-key
OCMS_HCAPTCHA_SECRET_KEY=your-secret-key

# Optional: Redis caching
OCMS_REDIS_URL=redis://redis:6379/0
```

## MCP maintenance

The R1.7 OAuth retention job has a fixed bounded policy, not additional
environment variables. Configure its schedule in the scheduler interface;
see [Connected apps](Connected-Apps). The temporary R1.1 scratch tools and
`OCMS_MCP_SPIKE_TOOLS` flag were removed in R1.5. Current staging and release
limits are in [R1.7 acceptance](R1.7-Release-Acceptance).
