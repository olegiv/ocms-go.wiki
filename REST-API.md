# REST API

oCMS exposes its REST surface at `/api/v2`. The spec is OpenAPI 3.1, generated live from Go types via [huma v2](https://huma.rocks/); Swagger UI is self-hosted at `/api/v2/docs`.

> The legacy `/api/v1` surface has been removed. All clients must use `/api/v2`.

## Authentication

API requests require a Bearer token in the Authorization header:

```bash
curl -H "Authorization: Bearer your-api-key" http://localhost:8080/api/v2/pages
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
| GET | `/api/v2/status` | API status | Public |
| GET | `/api/v2/auth` | Inspect the calling API key | Required |
| GET | `/api/v2/pages` | List pages | Optional |
| GET | `/api/v2/pages/{id}` | Get page by ID | Optional |
| GET | `/api/v2/pages/slug/{slug}` | Get page by slug | Optional |
| POST | `/api/v2/pages` | Create page | Required (`pages:write`) |
| PUT | `/api/v2/pages/{id}` | Update page | Required (`pages:write`) |
| DELETE | `/api/v2/pages/{id}` | Delete page | Required (`pages:write`) |
| GET | `/api/v2/media` | List media | Optional |
| GET | `/api/v2/media/{id}` | Get media by ID | Optional |
| POST | `/api/v2/media` | Upload a single file | Required (`media:write`) |
| POST | `/api/v2/media/batch` | Upload multiple files | Required (`media:write`) |
| PUT | `/api/v2/media/{id}` | Update media metadata | Required (`media:write`) |
| DELETE | `/api/v2/media/{id}` | Delete media | Required (`media:write`) |
| GET | `/api/v2/tags` | List tags | Public |
| GET | `/api/v2/tags/{id}` | Get tag by ID | Public |
| POST | `/api/v2/tags` | Create tag | Required (`taxonomy:write`) |
| PUT | `/api/v2/tags/{id}` | Update tag | Required (`taxonomy:write`) |
| DELETE | `/api/v2/tags/{id}` | Delete tag | Required (`taxonomy:write`) |
| GET | `/api/v2/categories` | List categories (tree or `?flat=true`) | Public |
| GET | `/api/v2/categories/{id}` | Get category by ID | Public |
| POST | `/api/v2/categories` | Create category | Required (`taxonomy:write`) |
| PUT | `/api/v2/categories/{id}` | Update category | Required (`taxonomy:write`) |
| DELETE | `/api/v2/categories/{id}` | Delete category | Required (`taxonomy:write`) |
| GET | `/api/v2/docs` | Swagger UI | Public |
| GET | `/api/v2/openapi.json` | OpenAPI 3.1 spec (JSON) | Public |
| GET | `/api/v2/openapi.yaml` | OpenAPI 3.1 spec (YAML) | Public |

## Public content feeds

RSS/Atom subscriptions are public frontend routes and require no API key:

| Method | Endpoint | Format |
|--------|----------|--------|
| GET / HEAD | `/rss.xml` | RSS 2.0 |
| GET / HEAD | `/atom.xml` | Atom 1.0 |
| GET / HEAD | `/category/{slug}/rss.xml` | RSS 2.0 |
| GET / HEAD | `/category/{slug}/atom.xml` | Atom 1.0 |
| GET / HEAD | `/tag/{slug}/rss.xml` | RSS 2.0 |
| GET / HEAD | `/tag/{slug}/atom.xml` | Atom 1.0 |

Other active languages use their URL prefix, such as `/ru/rss.xml`. Unprefixed
feeds always use the default language. See [[Feeds]] for summaries, visibility,
configured-origin URLs, validators and failure responses.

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
    "per_page": 20,
    "pages": 5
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

`code` is one of: `validation_error` (422), `not_found` (404), `forbidden` (403),
`conflict` (409), `unauthorized` (401), `internal_error` (500).

## Pagination

List endpoints support pagination via query parameters:

| Parameter | Description | Default |
|-----------|-------------|---------|
| `page` | Page number | `1` |
| `per_page` | Items per page | `20` (pages), `50` (tags), `100` max |

Example:
```bash
curl "http://localhost:8080/api/v2/pages?page=2&per_page=10"
```

## Filtering

### Language Filtering

Filter content by language:
```bash
curl "http://localhost:8080/api/v2/pages?language=ru"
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

Interactive API documentation is available at `/api/v2/docs` (Swagger UI, self-hosted — no CDN) and at `/admin/docs` in the admin panel.

For programmatic use, the raw spec is served at two public endpoints:

- `GET /api/v2/openapi.json` — JSON, ready to import into Postman / Insomnia / IDE tooling.
- `GET /api/v2/openapi.yaml` — YAML, human-readable.

```bash
# Save the spec locally and import into any OpenAPI tool
curl http://localhost:8080/api/v2/openapi.json > openapi.json
```

The spec is rebuilt on every request directly from the Go types in
`internal/api/v2/{pages,media,taxonomy}`, so it cannot drift from the code.

## Security

- API routes are excluded from [[CSRF Protection]] (they use token-based auth)
- All queries use parameterized SQL (no injection risk)
- See [[Security]] for the full security overview
