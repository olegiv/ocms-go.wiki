# REST API

oCMS provides a RESTful API for programmatic access to content.

## Authentication

API requests require a Bearer token in the Authorization header:

```bash
curl -H "Authorization: Bearer your-api-key" http://localhost:8080/api/v1/pages
```

Create API keys in the admin panel under **Admin > API Keys**.

### API Key Features

- **Fine-grained permissions** — Read/write per resource type
- **Per-key rate limiting** — Token bucket algorithm
- **CIDR restrictions** — Restrict keys to specific IP ranges
- **Expiration** — Set expiry dates on keys
- **Revocation** — Deactivate keys without deleting

See [[Configuration]] for API security environment variables.

## Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/pages` | List published pages | Optional |
| GET | `/api/v1/pages/{id}` | Get page by ID | Optional |
| GET | `/api/v1/pages/slug/{slug}` | Get page by slug | Optional |
| POST | `/api/v1/pages` | Create page | Required |
| PUT | `/api/v1/pages/{id}` | Update page | Required |
| DELETE | `/api/v1/pages/{id}` | Delete page | Required |
| GET | `/api/v1/media` | List media | Optional |
| POST | `/api/v1/media` | Upload media | Required |
| GET | `/api/v1/tags` | List tags | Public |
| GET | `/api/v1/categories` | List categories (tree) | Public |
| GET | `/api/v1/docs` | API documentation | Public |

## Page Fields

Page responses and create/update requests include the following video fields:

| Field | Type | Description |
|-------|------|-------------|
| `video_url` | string | Embeddable video URL (YouTube, Vimeo, Dailymotion) |
| `video_title` | string | Optional title displayed above the embedded video |

Example page response (partial):
```json
{
  "id": 1,
  "title": "My Page",
  "video_url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
  "video_title": "Featured Video"
}
```

## Response Format

### Success Response

```json
{
  "data": { ... },
  "meta": {
    "total": 100,
    "page": 1,
    "per_page": 20
  }
}
```

### Error Response

```json
{
  "error": {
    "code": "validation_error",
    "message": "Validation failed",
    "details": { "title": "Title is required" }
  }
}
```

## Pagination

List endpoints support pagination via query parameters:

| Parameter | Description | Default |
|-----------|-------------|---------|
| `page` | Page number | `1` |
| `per_page` | Items per page | `20` |

Example:
```bash
curl "http://localhost:8080/api/v1/pages?page=2&per_page=10"
```

## Filtering

### Language Filtering

Filter content by language:
```bash
curl "http://localhost:8080/api/v1/pages?language=ru"
```

See [[Multi-Language]] for language support details.

## Rate Limiting

API requests are rate-limited per key using a token bucket algorithm:

- Default: 100 requests per minute per key (configurable via `OCMS_API_RATE_LIMIT`)
- When rate limited, the API returns HTTP 429 (Too Many Requests)

## Health Check Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /health` | Overall health status |
| `GET /health/live` | Liveness probe (always returns `{"status":"alive"}`) |
| `GET /health/ready` | Readiness probe (checks database) |

**Public (unauthenticated):** Returns only `{"status":"healthy"}` or `{"status":"degraded"}`.

**Authenticated (admin session or API key):** Returns full details including uptime, version, database latency, disk space. Add `?verbose=true` for Go runtime info.

```bash
# Public
curl http://localhost:8080/health

# Authenticated with full details
curl -H "Authorization: Bearer YOUR_API_KEY" http://localhost:8080/health

# Authenticated with system info
curl -H "Authorization: Bearer YOUR_API_KEY" "http://localhost:8080/health?verbose=true"
```

## Built-in API Documentation

Interactive API documentation is available at `/api/v1/docs` and at `/admin/docs` in the admin panel.

## Security

- API routes are excluded from [[CSRF Protection]] (they use token-based auth)
- All queries use parameterized SQL (no injection risk)
- See [[Security]] for the full security overview
