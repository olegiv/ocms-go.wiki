# Login Security

oCMS includes built-in protection against brute force attacks and DDoS on the login form.

## Login Destinations

Successful login and visits to `/login` with an existing session use the same
role-based destinations:

| Role | Destination | Access |
|------|-------------|--------|
| Administrator (`admin`) | `/admin` | Full administration |
| Editor (`editor`) | `/admin` | Content management; administrator-only routes remain forbidden |
| Public (`public`) | `/account` | Own account overview; no administration access |
| Unrecognized role | `/` | No account dashboard or administration access |

Destinations are fixed internal paths. Login query parameters and form fields
cannot override them. The [[Account Dashboard]] shares the admin layout with
account-only navigation, English/Russian language selection and POST logout.

Account access reloads the user and role from the database. Demoting an editor
to public removes administration access immediately and changes the login
destination to `/account`. Deleted users and sessions invalidated by password
changes must sign in again. See [[Security]] for session invalidation details.

## Overview

The login protection system provides two layers of defense:

1. **IP-based Rate Limiting** — Limits the number of login attempts per IP address
2. **Account Lockout** — Temporarily locks accounts after multiple failed login attempts

## IP-based Rate Limiting

Rate limiting prevents rapid-fire login attempts from a single IP address.

### Configuration

| Setting | Value | Description |
|---------|-------|-------------|
| Rate | 0.5 req/s | One request per 2 seconds (sustained) |
| Burst | 5 | Initial burst allowance before rate limiting kicks in |

### How It Works

1. Each IP address has a token bucket with 5 tokens
2. Tokens regenerate at 0.5 per second
3. Each login attempt consumes 1 token
4. When tokens are exhausted, requests receive HTTP 429 (Too Many Requests)

### Response When Rate Limited

```
HTTP/1.1 429 Too Many Requests
Content-Type: text/plain

Too many requests. Please try again later.
```

## Account Lockout

Account lockout prevents password guessing attacks by temporarily blocking login attempts after multiple failures.

### Configuration

| Setting | Value | Description |
|---------|-------|-------------|
| Max Failed Attempts | 5 | Failures from one address before that email + address pair is locked |
| Account-wide Threshold | 25 | Failures across all addresses before the account is locked for everyone |
| Attempt Window | 15 minutes | Time window for counting failures |
| Base Lockout Duration | 15 minutes | Initial lockout period |
| Max Lockout Duration | 24 hours | Maximum lockout after repeated lockouts |

### How It Works

1. Failed login attempts are tracked per email address **and** client address, and separately per email address alone
2. After 5 failed attempts within 15 minutes from one address, that email + address pair is locked; the account owner can still sign in from another address. For IPv6 clients the "address" is the /64 block. After 25 failed attempts within the window across all addresses, the account is locked for everyone, which stops a distributed guessing campaign; an attacker with many addresses therefore gets at most five times the single-address budget before the account lock, and that lock doubles with each repetition. Knowing a victim's email is not enough to lock them out from their own connection.
3. Lockout duration doubles with each subsequent lockout (exponential backoff):
   - 1st lockout: 15 minutes
   - 2nd lockout: 30 minutes
   - 3rd lockout: 1 hour
   - 4th lockout: 2 hours
   - ...up to 24 hours maximum

### User Experience

| Attempt | Message |
|---------|---------|
| 1 | "Invalid email or password" |
| 2-4 | "Invalid email or password. N attempts remaining." |
| 5 | "Too many failed attempts. Account locked for 15 minutes." |
| During lockout | "Account is temporarily locked. Try again in N minutes." |

### Security Features

- **Non-existent email protection**: Failed attempts are tracked even for non-existent email addresses to prevent user enumeration attacks
- **Successful login reset**: A successful login clears the failed attempt counters in both scopes
- **Automatic cleanup**: Stale tracking entries are automatically removed

## Session Lifetime

Sessions are stored server-side; the session row holds the data and the cookie only carries its token. A session ends after **24 hours** regardless of activity, and after **2 hours** without any request; each request renews the idle window. This applies to every session, admin and public alike.

## Event Logging

All login-related events are logged to the events system:

| Event | Level | Description |
|-------|-------|-------------|
| Login failed: user not found | Warning | Attempt with non-existent email |
| Login failed: invalid password | Warning | Wrong password for existing user |
| Login attempt on locked account | Warning | Attempt during lockout period |
| Account locked due to failed attempts | Warning | Account just got locked |
| User logged in | Info | Successful login |

View these events at **Admin > Events**.

## Behind a Reverse Proxy

When running behind a reverse proxy, ensure the proxy passes the real client IP. See [[Reverse Proxy]] for configuration.

The login protection middleware uses the client IP resolved by oCMS. Forwarding headers are honored only when the direct peer is listed in `OCMS_TRUSTED_PROXIES` (see the checklist below); any other peer is identified by its connection address. For a trusted peer the order is:
1. `X-Forwarded-For` (the first address from the right that is not a trusted proxy)
2. `X-Real-IP`, only when `X-Forwarded-For` is absent
3. `RemoteAddr` (direct connection, or no usable header)

## Best Practices

1. **Use strong passwords**: Enforce minimum password requirements
2. **Monitor events**: Regularly check the events log for suspicious activity
3. **Use HTTPS**: Always run behind HTTPS in production
4. **Enable [[hCaptcha]]**: Add bot protection on the login form
5. **Configure trusted proxies**: Set `OCMS_TRUSTED_PROXIES` for correct IP detection

## Production Deployment Checklist

Before exposing oCMS to the public internet, work through this list:

1. **Rotate the seed admin password.** `OCMS_DO_SEED=true` provisions `admin@example.com` with the public password `changeme1234`. Log in and change both the email and password on `/admin/users` before anything else. Production startup blocks seeding unless demo mode is explicitly enabled, so the exposure window is limited to initial-setup runs — but the first admin session still has to rotate. Once any administrator account exists, seeding no longer recreates `admin@example.com`, so renaming or replacing it is permanent even if the flag stays on.
2. Set `OCMS_SESSION_SECRET` to a freshly generated 32-byte value (`openssl rand -base64 32`).
3. Set `OCMS_ENV=production` so all security defaults apply.
4. Configure `OCMS_TRUSTED_PROXIES` if running behind a reverse proxy — otherwise client IPs used by rate limiting collapse to a single bucket. In production, startup fails while it is unset unless `OCMS_REQUIRE_TRUSTED_PROXIES=false`. See [[Reverse-Proxy]].
5. Consider enabling HSTS preload (`OCMS_HSTS_PRELOAD=true`) once every subdomain has a valid TLS certificate; see the HSTS Preload section in [[Reverse-Proxy]].

## Troubleshooting

### Legitimate User Locked Out

1. Wait for the lockout period to expire, OR
2. Delete the account's rows from the `login_protection` table. Lockout state is stored in SQLite, so restarting the application does not clear it:
   ```bash
   sqlite3 ./data/ocms.db "DELETE FROM login_protection WHERE email IN ('user@example.com', 'account' || char(31) || 'user@example.com') OR email GLOB 'pair' || char(31) || 'user@example.com' || char(31) || '*'"
   ```

### Rate Limiting Too Aggressive

1. Increase burst allowance for more initial requests
2. Check if users are behind a shared NAT (many users with same IP)

### False Positives in Logs

High volumes of "user not found" warnings may indicate:
1. Legitimate users mistyping email addresses
2. Automated scanning/attacks (expected and blocked)
3. Misconfigured client applications
