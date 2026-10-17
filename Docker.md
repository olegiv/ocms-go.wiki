# Docker

## Quick Start

```bash
# Clone the repository
git clone https://github.com/olegiv/ocms-go.git
cd ocms-go

# Start with Docker Compose (generates session secret automatically)
OCMS_SESSION_SECRET=$(openssl rand -base64 32) OCMS_DO_SEED=true docker compose up -d

# View logs
docker compose logs -f ocms
```

Access the admin panel at http://localhost:8080/admin with:
- **Email**: admin@example.com
- **Password**: changeme1234

The port is published on `127.0.0.1` only. Set `OCMS_PUBLISH_ADDRESS=0.0.0.0`
when a reverse proxy on another host, or a container that uses the host's
address, has to reach it. The container runs with `no-new-privileges` and only
the `CHOWN`, `DAC_READ_SEARCH`, `SETUID` and `SETGID` capabilities its
entrypoint needs to fix volume ownership and drop to the `ocms` user; the
switch to `ocms` clears them. The image filesystem is read-only: the app
writes only to its volumes, temporary files go to `TMPDIR=/app/data/tmp` on
the data volume, and `/tmp` is a small tmpfs.

## Docker Commands

| Command | Description |
|---------|-------------|
| `docker compose up -d` | Start oCMS |
| `docker compose --profile redis up -d` | Start with Redis caching |
| `docker compose down` | Stop services |
| `docker compose logs -f ocms` | View logs |
| `docker compose build --pull ocms && docker compose up -d` | Rebuild local image and restart |

## Volume Mounts

| Volume | Container Path | Purpose |
|--------|----------------|---------|
| `ocms_data` | `/app/data` | SQLite database |
| `ocms_uploads` | `/app/uploads` | Media uploads |
| `./custom` | `/app/custom` | Custom themes and modules |

## Building the Docker Image

Docker builds use the repository source and generate `web/static/dist` inside the
builder stage. GitHub release archives are for binary installs and are not used
by Docker Compose.

```bash
# Build with version info
docker build \
  --build-arg VERSION=$(git describe --tags --always) \
  --build-arg GIT_COMMIT=$(git rev-parse --short HEAD) \
  --build-arg BUILD_TIME=$(date -u +%Y-%m-%dT%H:%M:%SZ) \
  -t ocms:latest .
```

## Production Configuration

Create a `.env` file for production (see [[Configuration]] for all variables):

```bash
OCMS_SESSION_SECRET=your-secure-secret-key-at-least-32-bytes
OCMS_ENV=production
OCMS_DO_SEED=false
OCMS_ACTIVE_THEME=default
OCMS_TRUSTED_PROXIES=127.0.0.1/32,10.0.0.0/8
OCMS_API_ALLOWED_CIDRS=203.0.113.0/24

# Embed proxy hardening (when embed module is enabled)
OCMS_EMBED_ALLOWED_ORIGINS=https://example.com,https://www.example.com
OCMS_EMBED_ALLOWED_UPSTREAM_HOSTS=api.dify.ai
OCMS_EMBED_PROXY_TOKEN=replace-with-embed-proxy-token
OCMS_WEBHOOK_ALLOWED_HOSTS=hooks.example.com,events.example.com

# Required when OCMS_REQUIRE_FORM_CAPTCHA is enabled
OCMS_HCAPTCHA_SITE_KEY=your-site-key
OCMS_HCAPTCHA_SECRET_KEY=your-secret-key

# Optional: Redis caching
OCMS_REDIS_URL=redis://redis:6379/0
```

Then start with:
```bash
docker compose --profile redis up -d
```

## Health Checks

The container exposes health check endpoints:

```bash
# Overall health
curl http://localhost:8080/health

# Liveness probe
curl http://localhost:8080/health/live

# Readiness probe (checks database)
curl http://localhost:8080/health/ready
```

See [[Deployment]] for other deployment options.
