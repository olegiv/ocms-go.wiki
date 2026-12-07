# Deploy: Fly.io

This guide covers deploying oCMS to Fly.io, including demo mode for public demos.

## Prerequisites

1. [Fly.io CLI](https://fly.io/docs/hands-on/install-flyctl/) installed
2. Fly.io account (free tier is sufficient)
3. Git checkout and Docker with support for Linux AMD64 builds
4. `dig` and `curl`, which the deployment script uses to check the app's public addresses and homepage

## Quick Start

```bash
# Login to Fly.io
fly auth login

# Launch the app (first time only)
fly launch --no-deploy --copy-config

# Create persistent volume for database
fly volumes create ocms_data --size 1 --region fra

# Set required secrets
fly secrets set OCMS_SESSION_SECRET="$(openssl rand -base64 32)" --app ocms-demo

# Deploy
./.fly/scripts/deploy.sh
```

The script builds from committed `HEAD` and uses the Fly configuration from
that same commit. Commit the intended source and `fly.toml` before running
it. The project Dockerfile generates `web/static/dist` from the committed
source. Ignored site modules in the working checkout stay out of the image.

## Configuration

The `fly.toml` configures:
- **Region**: `fra` (Frankfurt, customizable)
- **Stop timeout**: `kill_timeout = 60`, so the app can drain requests (up to 30 seconds) and shut down before Fly stops it
- **VM**: shared-cpu-1x, 256MB RAM
- **Volume**: 1GB persistent storage at `/app/data`
- **Health checks**: Liveness (`/health/live`) and readiness (`/health/ready`)
- **Auto-scaling**: Stops when idle, auto-starts on HTTP requests

Environment variables in `fly.toml` (excerpt):

```toml
[env]
  OCMS_ENV = 'production'
  OCMS_DO_SEED = 'true'
  OCMS_DEMO_MODE = 'true'
  OCMS_DB_PATH = '/app/data/ocms.db'
  OCMS_UPLOADS_DIR = '/app/data/uploads'
```

The file also sets `OCMS_ACTIVE_THEME` (`developer`), `OCMS_SITE_URL`, and switches off the production `OCMS_REQUIRE_*` checks that need configuration the demo does not have (API CIDRs, form captcha and so on). It sets `OCMS_MIGRATOR_ALLOWED_DB_HOSTS` to the unresolvable `db.invalid` to satisfy the Migrator startup audit.

`OCMS_TRUSTED_PROXIES` lists Fly's proxy peer for the current demo machine and the app's own public addresses, so each visitor resolves to their own IP and the production trusted-proxy check stays on. Without it every visitor shares the proxy's address: on 6 December 2026 a single Sentinel auto-ban on that address locked the whole demo out.

- If the machine is replaced, its proxy peer changes. Find the new one with the first probe of section 7 in [MCP Staging on Fly](MCP-Staging-Fly), run against `ocms-demo`, and update `fly.toml`. Until then the demo stays up, because Sentinel never auto-bans private addresses, but every visitor shares one address: rate limits and login lockout count them together, auto-bans stop, and oCMS logs a warning naming the untrusted proxy (masked in demo mode). The `deploy.sh` attribution check fails in that state.
- If the app's public addresses change (`fly ips`), the visitors arriving on an unlisted one could be locked out again, because it is public. `deploy.sh` therefore refuses to deploy while `ocms-demo.fly.dev` resolves to an address the list lacks.

Secrets (set via `fly secrets set`):

| Variable | Required | Description |
|----------|----------|-------------|
| `OCMS_SESSION_SECRET` | Yes | Min 32 bytes; keys CSRF protection (sessions are stored server-side) |

## Demo Mode

When `OCMS_DEMO_MODE=true` with `OCMS_DO_SEED=true`, oCMS seeds sample content, makes content read-only and blocks sensitive actions. See [[Module: Demo Mode]] for details.

### Demo Content

| Content | Count |
|---------|-------|
| Users | 2 (admin + editor) |
| Categories | 4 |
| Tags | 7 |
| Pages | 10 |
| Media | 10 placeholder images |
| Menu items | 7 |

### Demo Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | `demo@example.com` | Random, regenerated on every startup; shown in the informer bar at the top of the site |
| Editor | `editor@example.com` | `demo1234demo` |

The seeded default admin (`admin@example.com`) is also rotated to a random password at startup in demo mode.

### Demo Reset

In demo mode the application resets itself: the `demo_reset` scheduler job runs daily at 01:00 UTC, deleting the database and uploads and sending SIGTERM so the machine restarts and re-seeds. A startup check runs the same reset when more than 24 hours have passed since the last one. To reset by hand:

```bash
# Option 1: Run reset script
fly ssh console -C "/app/scripts/reset-demo.sh"
fly machines restart -a ocms-demo

# Option 2: Delete database and restart
fly ssh console -C "rm /app/data/ocms.db*" -a ocms-demo
fly machines restart -a ocms-demo
```

## Deployment Scripts

```bash
# Standard deployment
./.fly/scripts/deploy.sh

# Deploy with database reset
./.fly/scripts/deploy.sh --reset
```

Before building, the script looks up the A and AAAA records of `ocms-demo.fly.dev` separately and checks that each address is listed in `OCMS_TRUSTED_PROXIES` exactly as `dig` prints it; a failed lookup or a missing family stops the deploy. After deploying, it requests the public homepage up to 12 times, five seconds apart (one to three minutes), and fails unless a request completes with 200. It then sends one tagged request, waits up to 30 seconds for the client address the app resolved for it to appear in the Fly logs, and fails unless that is a public address outside `OCMS_TRUSTED_PROXIES`: a private one means the proxy peer in the list is stale. A missing record or unreadable logs fail the check too. On failure it prints recent logs; the new release stays live. Fly's own health checks reach the machine from another address, so they do not notice a ban that blocks visitors.

## Monitoring

```bash
# View live logs
fly logs

# Check health
curl https://ocms-demo.fly.dev/health

# SSH into the container
fly ssh console
```

## Cost (Free Tier)

| Resource | Usage | Free Tier Limit |
|----------|-------|-----------------|
| VM | shared-cpu-1x, 256MB | 3 VMs |
| Volume | 1GB | 3GB total |
| Bandwidth | ~10-50GB/month | 160GB/month |

## Docker Alternative

Build and run locally without Fly.io:

```bash
git archive HEAD | docker build -t ocms-demo -
# --stop-timeout 60 lets the app drain requests (up to 30 seconds) and shut down on docker stop
# The image defaults to OCMS_ENV=production, which refuses to start without
# OCMS_TRUSTED_PROXIES and OCMS_API_ALLOWED_CIDRS; use development for a local try-out
docker run -p 8080:8080 --stop-timeout 60 \
  -e OCMS_SESSION_SECRET="$(openssl rand -base64 32)" \
  -e OCMS_ENV=development \
  -e OCMS_DO_SEED=true \
  -e OCMS_DEMO_MODE=true \
  -v ocms_data:/app/data \
  ocms-demo
```

See [[Docker]] for more Docker configuration options.
