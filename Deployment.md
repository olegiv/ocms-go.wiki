# Deployment

oCMS can be deployed in several ways depending on your infrastructure and requirements.

## Deployment Options

| Method | Best For |
|--------|----------|
| [[Docker]] | Quick setup, containerized environments |
| [[Deploy: Fly.io]] | Public demos, small projects, free tier |
| [[Deploy: Ubuntu Plesk]] | Multi-instance production deployments |
| Binary deployment | Simple single-server setups |

## Binary Deployment

Download a prebuilt release binary for the target OS and architecture:

```bash
curl -L https://github.com/olegiv/ocms-go/releases/latest/download/ocms-linux-amd64.tar.gz | tar -xz
./ocms -version
```

Available release archives:

- `ocms-linux-amd64.tar.gz`
- `ocms-linux-arm64.tar.gz`
- `ocms-darwin-arm64.tar.gz`

Each release also ships `checksums.txt`, and from the next release on every
archive carries a signed build-provenance attestation that ties it to the
release workflow run, commit and tag. Verify a download before running it:

```bash
curl -LO https://github.com/olegiv/ocms-go/releases/latest/download/ocms-linux-amd64.tar.gz
gh attestation verify ocms-linux-amd64.tar.gz --repo olegiv/ocms-go
```

The binary includes embedded core themes (`default`, `developer`) and all static assets — no additional files needed unless you use custom themes.

For source builds and development-only deploys, you can still build locally:

```bash
make build-linux-amd64
make build-linux-arm64
make build-darwin-arm64
make build-all-platforms
```

`go install` is not supported for the CMS binary because Go does not run the frontend asset pipeline before evaluating `//go:embed`.

## Reverse Proxy

For production deployments, always run oCMS behind a reverse proxy for SSL termination, caching, and security. See [[Reverse Proxy]] for Nginx, Apache, and Nginx Proxy Manager configurations.

## Health Checks

All deployment methods should monitor the health endpoints:

```bash
# Overall health
curl http://localhost:8080/health

# Liveness probe (for container orchestrators)
curl http://localhost:8080/health/live

# Readiness probe (checks database)
curl http://localhost:8080/health/ready
```

## Environment Variables

See [[Configuration]] for the complete environment variables reference.

### Production Essentials

```bash
OCMS_SESSION_SECRET=your-secure-secret-key-at-least-32-bytes
OCMS_ENV=production
OCMS_TRUSTED_PROXIES=127.0.0.1/32
```

## Database

oCMS uses SQLite by default. The database file is created automatically at the path specified by `OCMS_DB_PATH` (default: `./data/ocms.db`).

### Backup

Always include both the database and uploads directory in your backup strategy:

```bash
# Backup database
sqlite3 ./data/ocms.db ".backup '/path/to/backup/ocms.db'"

# Backup uploads
tar -czf uploads-backup.tar.gz uploads/
```

See [[Import-Export]] for the built-in export/import functionality.

## Custom Themes and Modules

If using custom themes or modules, deploy the `custom/` directory alongside the binary:

```
/path/to/deployment/
├── ocms              # Binary
├── data/             # Database
├── uploads/          # Media files
└── custom/           # Custom themes and modules
    ├── themes/
    └── modules/
```

Set `OCMS_CUSTOM_DIR=./custom` (default).

## Security Checklist

See [[Security]] for the full production security checklist.
