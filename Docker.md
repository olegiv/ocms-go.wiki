# Docker

## Quick Start

```bash
# Clone the repository
git clone https://github.com/olegiv/ocms-go.git
cd ocms-go

# Start with Docker Compose (generates session secret automatically)
OCMS_ENV=development OCMS_SESSION_SECRET=$(openssl rand -base64 32) OCMS_DO_SEED=true docker compose up -d

# View logs
docker compose logs -f ocms
```

Access the admin panel at http://localhost:8080/admin with:
- **Email**: admin@example.com
- **Password**: changeme1234

The image defaults to `OCMS_ENV=production`, which refuses `OCMS_DO_SEED=true`
and fails to start without `OCMS_TRUSTED_PROXIES` and `OCMS_API_ALLOWED_CIDRS`,
so this first, seeded run sets `OCMS_ENV=development`. Change the admin
credentials before starting in production: production startup refuses to run
while the default seeded credentials are active. A production container also
needs, in a `.env` file beside `docker-compose.yml`: `OCMS_TRUSTED_PROXIES`,
`OCMS_API_ALLOWED_CIDRS`, `OCMS_EMBED_PROXY_TOKEN` while the Embed module is
active (it is on a fresh install), and the hCaptcha keys or
`OCMS_REQUIRE_FORM_CAPTCHA=false`. Compose passes the container every variable
the app reads except the listen address, the port and the `/app` paths, which
it fixes.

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
| `docker compose --profile redis up -d` | Start with a Redis container |
| `docker compose down` | Stop services |
| `docker compose logs -f ocms` | View logs |
| `docker compose build --pull ocms && docker compose up -d` | Rebuild local image and restart |

## Volume Mounts

| Volume | Container Path | Purpose |
|--------|----------------|---------|
| `ocms_data` | `/app/data` | SQLite database |
| `ocms_uploads` | `/app/uploads` | Media uploads |
| `./custom` | `/app/custom` | Custom themes (mounted read-only, except `./custom/themes`, which stays writable for theme import); custom modules are compiled into the image |

## Building the Docker Image

Docker builds use the repository source and generate `web/static/dist` inside the
builder stage. GitHub release archives are for binary installs and are not used
by Docker Compose.

Rebuild and redeploy the image after Go security updates to include the
standard-library fixes in the application binary.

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
# Seals two-factor secrets; production requires a second factor for every account
OCMS_MFA_KEY=your-secure-mfa-key-at-least-32-bytes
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

# Optional: Redis connection (the caches stay in memory per process)
OCMS_REDIS_URL=redis://redis:6379/0
```

`docker-compose.yml` passes every variable the app reads into the container,
except the listen address, the port and the `/app` paths, which it fixes.
Most are listed without a value: each takes its value from the shell or the
`.env` file beside `docker-compose.yml` and stays unset when neither has it, so
production's secure defaults still apply. Production startup fails without
`OCMS_TRUSTED_PROXIES` and `OCMS_API_ALLOWED_CIDRS` unless
`OCMS_REQUIRE_TRUSTED_PROXIES` and `OCMS_REQUIRE_API_ALLOWED_CIDRS` are set to
`false`, so set the two allowlists in that `.env`.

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
