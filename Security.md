# Security

oCMS implements defense-in-depth security measures across authentication, authorization, request handling, and data protection.

## Supported Versions

| Version | Supported |
|---------|-----------|
| 0.14.x  | Yes |
| 0.12.x  | Yes |
| < 0.12  | No |

## Reporting Vulnerabilities

If you discover a security issue, please report it responsibly:

### Preferred: GitHub Security Advisories

1. Go to the repository's **Security** tab
2. Click **Report a vulnerability**
3. Provide a detailed description

### What to Include

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

### Response Timeline

- **Acknowledgment**: Within 48-72 hours
- **Initial Assessment**: Within 1 week
- **Fix Timeline**: Depends on severity (critical issues prioritized)

## Authentication & Authorization

- **Password Hashing**: Argon2id with secure parameters
- **Session Management**: SCS with SQLite persistence, 24-hour lifetime
- **Session Invalidation on Password Change**: Every password change (admin reset, self-service edit, demo rotation) bumps a per-user `session_version`; the auth middleware compares the value snapshot at login against the live row on every protected request and destroys any session whose snapshot is older. The actor's own change re-snapshots the new value into their session so they stay logged in; sibling devices for the same account drop on their next request.
- **Role-Based Access Control**: Admin and Editor roles enter administration; Public users have no administration access and can view their own [[Account Dashboard]] at `/account`. Login destinations are documented in [[Login Security]].
- **Account Privacy**: The account overview is read-only, requires a valid session and recognized role, and returns private/no-store and noindex/nofollow responses. Sharing the admin layout does not grant administrative permissions.
- **API Key Authentication**: Bearer token with Argon2id hashing and granular permissions

## Login Protection

Three layers of login protection:

| Layer | Protection |
|-------|------------|
| [[hCaptcha]] | Blocks bots before login attempt |
| IP Rate Limiting | Limits requests per IP (0.5 req/s, burst of 5) |
| Account Lockout | Locks account after 5 failed attempts |

See [[Login Security]] for full details.

## Request Security

- **[[CSRF Protection]]**: Fetch Metadata headers with Origin/Referer fallback
- **SQL Injection Prevention**: 100% SQLC-generated parameterized queries
- **XSS Prevention**: Go html/template auto-escaping + bluemonday sanitization
- **CSP Nonce Support**: Per-request nonces across the render pipeline
- **Frame Ancestors**: CSP `frame-ancestors` directive to prevent clickjacking
- **Open Redirect Protection**: Validates redirect targets to prevent open redirects
- **HTML Sanitization**: Configurable page HTML sanitization (`OCMS_SANITIZE_PAGE_HTML`)
- **Suspicious Markup Blocking**: Detect and reject potentially malicious page content (`OCMS_BLOCK_SUSPICIOUS_PAGE_HTML`)

## HTTP Security Headers

The following headers are set on all responses:

- `Content-Security-Policy` (CSP), first-party for scripts, styles,
  connections and frames apart from Google Fonts and YouTube frames; a module
  adds the third-party hosts it loads only while it is active
- `Strict-Transport-Security` (HSTS)
- `X-Frame-Options: SAMEORIGIN`
- `X-Content-Type-Options: nosniff`
- `X-XSS-Protection: 0` (legacy XSS auditor off; CSP is the protection)
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Cross-Origin-Opener-Policy: same-origin`
- `Cross-Origin-Resource-Policy: same-origin`, and `cross-origin` for
  `/uploads/`, `/static/` and `/themes/` so feed readers and other sites can
  show media
- CSP `report-uri /csp-report`: browsers send violation reports there, and
  they are logged with bounded fields and a per-IP rate limit

The headers are set before any middleware that can answer on its own, so bans,
timeouts and redirects carry them too.

## File Upload Security

- **Size limits**: 20MB maximum upload size (2MB in demo mode)
- **MIME type validation**: Server-side content type checking
- **Magic number checking**: Validates actual file contents match declared type
- **UUID-based storage**: Files stored with UUID paths to prevent path traversal

## API Security

- **Per-key CIDR restrictions**: Restrict API keys to specific IP ranges
- **Key expiration**: Enforce expiration timestamps on API keys
- **Rate limiting**: Per-key token bucket rate limiting
- **API key maximum lifetime**: Configurable expiry enforcement (default 90 days in production)
- **Source IP anomaly detection**: Auto-revoke keys on unexpected source IP changes
- **Global API CIDR policy**: Restrict all API access to trusted networks
- **Fail-closed forwarding**: Reject requests with malformed X-Forwarded-For chains

See [[Configuration]] for API security environment variables.

## Webhook Security

- **HMAC-SHA256 signatures**: Verify webhook payload integrity
- **Destination host allowlisting**: Restrict webhook targets
- **HTTPS enforcement**: Require HTTPS for outbound URLs in production
- **Form data minimization**: Control what form data is included in webhook payloads

See [[Webhooks]] for webhook security configuration.

## Embed Proxy Security

- **Origin allowlisting**: Restrict which browser origins can use the embed proxy
- **Upstream host allowlisting**: Restrict which API hosts the proxy can reach
- **Signed tokens**: Short-lived tokens for embed proxy requests

## Trusted Proxy Hardening

- **Trusted proxy configuration**: `OCMS_TRUSTED_PROXIES` for correct client IP detection
- **Fail-closed forwarding**: Reject malformed forwarding headers from untrusted sources
- **Production requirement**: Configurable startup failure without trusted proxy configuration

See [[Reverse Proxy]] for configuration examples.

## Content Security

- **Page HTML sanitization**: Sanitize page content before rendering to visitors
- **Suspicious markup blocking**: Reject page writes with dangerous patterns (script injection, event handlers)
- **Form captcha requirement**: Require [[hCaptcha]] on public form submissions in production (`OCMS_REQUIRE_FORM_CAPTCHA`)

## Dependency Security

Regularly scan dependencies for vulnerabilities:

```bash
# Go dependencies
govulncheck ./...

# JavaScript dependencies
npm audit
```

## Security Updates

Security patches are announced via:
- **GitHub Releases**: Tagged releases with security notes; archives published after v0.28.0 carry signed build provenance (`gh attestation verify <archive> --repo olegiv/ocms-go`)
- **CHANGELOG.md**: Detailed change history

Subscribe to repository releases to receive security update notifications.

## Production Security Checklist

- [ ] Set strong `OCMS_SESSION_SECRET` (32+ bytes from `openssl rand -base64 32`; placeholders and the test-suite secret are refused)
- [ ] Set `OCMS_ENV=production`
- [ ] Configure `OCMS_TRUSTED_PROXIES`
- [ ] Enable SSL/TLS with valid certificate
- [ ] Configure `OCMS_EMBED_PROXY_TOKEN` (if embed proxy is used)
- [ ] Set `OCMS_WEBHOOK_ALLOWED_HOSTS` (if webhooks are used)
- [ ] Set `OCMS_API_ALLOWED_CIDRS` (if API is used)
- [ ] Enable hCaptcha on login form
- [ ] Change default admin password
- [ ] Configure firewall (only ports 80/443 open)
