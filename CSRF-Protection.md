# CSRF Protection

oCMS implements Cross-Site Request Forgery (CSRF) protection using Fetch metadata headers, providing modern and reliable protection against cross-site attacks.

## Overview

CSRF attacks exploit authenticated users by tricking them into submitting malicious requests. oCMS protects against this by validating Fetch metadata headers on all state-changing requests (POST, PUT, DELETE, PATCH).

## How It Works

The CSRF protection uses **Fetch metadata headers** (specifically `Sec-Fetch-Site`) provided by modern browsers:

1. **Fetch Metadata**: Browsers automatically include `Sec-Fetch-Site` header indicating whether the request is same-origin, same-site, cross-site, or none
2. **Validation**: On form submission, the server validates that the request comes from the same origin or a trusted origin
3. **Fallback**: For legacy browsers, Origin/Referer headers are used as fallback

This approach is more reliable than cookie-based CSRF protection because:
- It doesn't depend on cookie settings (SameSite, Secure, etc.)
- It's immune to cookie-related attacks and browser quirks
- It's the recommended method by browsers for CSRF protection

## TrustedOrigins Format

**IMPORTANT**: Trusted origins must be in `host:port` format, NOT full URLs.

```
# CORRECT
localhost:8080
127.0.0.1:8080

# WRONG — full URLs cause "origin invalid" errors
http://localhost:8080
```

### Development vs Production

- **Development** (`OCMS_ENV=development`): `localhost:8080` and `127.0.0.1:8080` are trusted
- **Production** (`OCMS_ENV=production`): No default trusted origins (same-origin requests only)

## AJAX Requests

AJAX requests from the same origin work automatically without needing to include any CSRF tokens. The browser's Fetch metadata headers provide the necessary protection.

```javascript
// No CSRF token needed
fetch('/api/endpoint', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data)
});
```

## API Routes

[[REST API]] endpoints use token-based authentication instead of CSRF and are excluded from CSRF validation.

## Troubleshooting

### "Forbidden - CSRF validation failed"

Check the server logs for the specific reason:

| Error Reason | Cause | Solution |
|--------------|-------|----------|
| `Sec-Fetch-Site cross-site` | Request from different site | Ensure request is from same origin |
| `origin invalid` | Origin header doesn't match | Check TrustedOrigins uses host:port format |
| `referer not supplied` | No Referer header | Use a modern browser |

### Common Mistakes

1. **Using full URLs in TrustedOrigins**: Use `localhost:8080`, not `http://localhost:8080`
2. **Cross-origin requests without TrustedOrigins**: Add the origin if legitimate
3. **HTTPS mismatch**: In production, ensure both site and requests use HTTPS

## Testing

```bash
# Test that CSRF is enforced (should return 403 for cross-site requests)
curl -X POST http://localhost:8080/login \
  -d "email=test@test.com&password=test"

# Test with proper headers (simulating same-origin request)
curl -X POST http://localhost:8080/login \
  -H "Origin: http://localhost:8080" \
  -H "Referer: http://localhost:8080/login" \
  -d "email=admin@example.com&password=changeme"
```

Note: Real browsers automatically include `Sec-Fetch-Site` headers. curl doesn't include these, so the library falls back to Origin/Referer validation.

## Related

- [[Login Security]] — Rate limiting and account lockout
- [[hCaptcha]] — Bot protection on login
- [[Security]] — Full security overview
