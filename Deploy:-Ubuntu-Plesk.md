# Deploy: Ubuntu Plesk

Multi-instance oCMS deployment on Ubuntu with Plesk, one instance per domain/vhost.

## Architecture

Core themes are embedded in the binary. Each site runs on its own port behind Nginx reverse proxy.

```
/opt/ocms/bin/ocms              # Shared binary (includes themes)
/opt/ocms/bin/ocmsctl           # CLI management tool
/etc/ocms/sites.conf            # Site registry
/etc/systemd/system/ocms@.service  # Systemd template

Per site:
/var/www/vhosts/example.com/ocms/
├── data/ocms.db                # SQLite database
├── uploads/                    # Media files
├── custom/                     # Custom themes/modules (optional)
├── backups/                    # Automated backups
├── .env                        # Environment config
└── ocms.pid                    # PID file
```

## Quick Start

### 1. Install Binary and Tools

```bash
# Local machine:
mkdir -p bin
curl -L https://github.com/olegiv/ocms-go/releases/latest/download/ocms-linux-amd64.tar.gz | tar -xz ocms
mv ocms bin/ocms-linux-amd64
scp bin/ocms-linux-amd64 user@server:/tmp/ocms
scp scripts/deploy/* user@server:/tmp/ocms-setup/

# On the server:
sudo mkdir -p /opt/ocms/bin /etc/ocms
sudo cp /tmp/ocms /opt/ocms/bin/ocms
sudo chmod 755 /opt/ocms/bin/ocms
sudo cp /tmp/ocms-setup/ocmsctl /opt/ocms/bin/
sudo chmod 755 /opt/ocms/bin/ocmsctl
sudo cp /tmp/ocms-setup/ocms@.service /etc/systemd/system/
for script in setup-site.sh deploy-multi.sh backup-multi.sh healthcheck-multi.sh helper.sh; do
    sudo cp /tmp/ocms-setup/$script /opt/ocms/
    sudo chmod 755 /opt/ocms/$script
done
sudo systemctl daemon-reload
```

For development builds, replace the release download with `make build-linux-amd64`.

### 2. Provision a Site

```bash
sudo /opt/ocms/setup-site.sh example.com example_com
```

Arguments: `domain`, `system-user`, `port` (auto-assigned from 8081), `group` (default: `psaserv`).

The script creates directories, generates a session secret, creates the systemd drop-in, and prints the Nginx snippet for Plesk.

### 3. Configure SSL in Plesk

1. **Websites & Domains** → your domain → **SSL/TLS Certificates**
2. Click **Install** under "Let's Encrypt"
3. Enable **Permanent SEO-safe 301 redirect from HTTP to HTTPS**

### 4. Configure Nginx in Plesk

Paste the snippet from `setup-site.sh` into **Websites & Domains → example.com → Apache & nginx Settings → Additional nginx directives**.

### 5. Bootstrap the Admin Account

Fresh binary/server installs need a one-time seeded bootstrap before the
production service is enabled. Keep the generated `.env` production default
`OCMS_DO_SEED=false`; override it only for this foreground bootstrap run:

```bash
cd /var/www/vhosts/example.com/ocms
sudo -u example_com env OCMS_ENV=development OCMS_DO_SEED=true /opt/ocms/bin/ocms
```

While the process is running, open `https://example.com/admin/` and log in with
`admin@example.com` / `changeme1234`. Change the admin email and password, then
stop the foreground process with `Ctrl+C`.

### 6. Start the Site

```bash
# For production (systemd)
sudo systemctl enable --now ocms@example_com

# Check status
sudo journalctl -u ocms@example_com -f
```

## ocmsctl Reference

```
ocmsctl <command> <site-id> [options]

Commands:
  start   <site-id> [--foreground]  Start instance
  stop    <site-id>                 Stop instance
  restart <site-id>                 Restart instance
  status  <site-id>                 Show status and health
  logs    <site-id> [--follow|-f]   View logs
  list                              List all sites with status
  health  <site-id>                 Check health endpoint
```

## Deploying Updates

### Binary Only (Multiple Instances)

```bash
./scripts/deploy/deploy-binary.sh server.example.com site_a site_b site_c
```

Options: `-u USER` (SSH user), `--skip-build`, `--dry-run`.

### With Custom Content

```bash
./scripts/deploy/deploy.sh server.example.com my_site \
  -v /var/www/vhosts/example.com/ocms -o hosting
```

Options: `-v VHOST` (vhost path), `-o OWNER`, `--skip-binary`, `--dry-run`.

### Multi-Instance (On Server)

```bash
sudo /opt/ocms/deploy-multi.sh /tmp/ocms
```

## Syncing Production to Development

```bash
./scripts/deploy/sync-prod-to-dev.sh server.example.com my_site \
  -v /var/www/vhosts/example.com/ocms
```

Options: `--no-db`, `--no-uploads`, `--no-logs`, `--sync-custom`, `--dry-run`.

## Backups

```bash
# Backup all sites
sudo /opt/ocms/backup-multi.sh

# Backup one site
sudo /opt/ocms/backup-multi.sh example_com
```

Backups include database, uploads, and custom content (if present). Stored in each site's `backups/` directory with 30-day retention.

## Health Checks

```bash
sudo /opt/ocms/healthcheck-multi.sh
```

Auto-restarts failed systemd instances (max 3 attempts, 5-min cooldown). Supports optional Slack and email alerting.

## Cron Jobs

```bash
# /etc/cron.d/ocms-multi
0 3 * * * root /opt/ocms/backup-multi.sh >> /var/log/ocms-backup.log 2>&1
*/5 * * * * root /opt/ocms/healthcheck-multi.sh 2>&1 | grep -v "^$"
```

## Log Rotation

```bash
sudo cp /opt/ocms/ocms-logrotate.conf /etc/logrotate.d/ocms
```

Rotates daily, keeps 30 days, compresses with gzip.

## File Permissions

| Path | Owner | Mode |
|------|-------|------|
| `/opt/ocms/bin/ocms` | `root:root` | `755` |
| `{vhost}/ocms/` | `{user}:psaserv` | `750` |
| `{vhost}/ocms/.env` | `{user}:psaserv` | `600` |
| `{vhost}/ocms/data/` | `{user}:psaserv` | `755` |
| `{vhost}/ocms/uploads/` | `{user}:psaserv` | `755` |

## Site Registry

Sites are tracked in `/etc/ocms/sites.conf`:

```
# SITE_ID VHOST_PATH SYSTEM_USER PORT
example_com /var/www/vhosts/example.com example_com 8081
blog_example_com /var/www/vhosts/blog.example.com bloguser 8082
```

Comment out a line to disable a site without removing data.

## Removing a Site

```bash
sudo systemctl disable --now ocms@example_com
sudo rm -rf /etc/systemd/system/ocms@example_com.service.d
sudo systemctl daemon-reload
sudo rm -rf /var/www/vhosts/example.com/ocms
# Edit /etc/ocms/sites.conf to remove the line
```

## Security Checklist

- [ ] Changed default admin password
- [ ] Strong `OCMS_SESSION_SECRET` (32+ bytes)
- [ ] `OCMS_ENV=production`
- [ ] SSL/TLS enabled
- [ ] HTTP redirects to HTTPS
- [ ] `.env` permissions set to 600
- [ ] Firewall configured (only 80/443 open)
- [ ] Backups scheduled
- [ ] Health monitoring enabled

## Troubleshooting

### Service Won't Start
```bash
sudo systemctl status ocms@example_com
sudo journalctl -u ocms@example_com -n 50
```
Common: missing `OCMS_SESSION_SECRET`, permission denied on data/, port in use, missing systemd drop-in (see next).

### Systemd Drop-In Missing
If the journal says `OCMS_SESSION_SECRET is not set` but `.env` exists and contains it, the per-instance drop-in is gone. Confirm:
```bash
sudo systemctl cat ocms@example_com                              # no User=/EnvironmentFile= lines?
sudo ls /etc/systemd/system/ocms@example_com.service.d/ 2>&1     # "No such file or directory"?
```
Recreate it (copy from a working site; values come from `/etc/ocms/sites.conf`):
```bash
sudo mkdir -p /etc/systemd/system/ocms@example_com.service.d
sudo tee /etc/systemd/system/ocms@example_com.service.d/instance.conf > /dev/null <<'EOF'
[Service]
User=<system_user>
Group=psaserv
WorkingDirectory=/var/www/vhosts/example.com/ocms
EnvironmentFile=/var/www/vhosts/example.com/ocms/.env
ReadWritePaths=/var/www/vhosts/example.com/ocms
SyslogIdentifier=ocms-example_com
EOF
sudo systemctl daemon-reload
sudo systemctl start ocms@example_com
```

### Sites Down After Reboot
Every domain 502s after a server restart; `ocmsctl list` shows all sites `stopped`. Cause: units were never `systemctl enable`-d, so they don't auto-start at boot.
```bash
sudo /opt/ocms/bin/ocmsctl list                          # all "stopped"?
sudo systemctl is-enabled 'ocms@*'                       # any "disabled"?
sudo awk '!/^#/ && NF>0 {print $1}' /etc/ocms/sites.conf \
  | xargs -I{} sudo systemctl enable --now ocms@{}
```
`healthcheck-multi.sh` does **not** revive this — it only restarts active-but-unhealthy units, not inactive/failed ones. `systemctl enable` is the only reboot-safe fix.

### 502 Bad Gateway
```bash
curl http://127.0.0.1:8081/health
sudo nginx -t
```

### Duplicate Location "/" Error
Plesk generates its own `location /` block. Use regex pattern, with no URI after
the port:
```nginx
location ~ ^/(.*)$ {
    proxy_pass http://127.0.0.1:8081;
}
```

### Images or URLs With Spaces Return 400
A `proxy_pass` with a URI, such as `proxy_pass http://127.0.0.1:8081/$1$is_args$args;`,
makes nginx rebuild the upstream request from the **decoded** path. A request for
`/uploads/large/x/My%20Photo.jpg` then reaches the app with a literal space in the
request line, which is malformed, so the app answers 400. Dropping the URI makes
nginx forward the original request URI unchanged.

Tell the two cases apart without reading config:
```bash
curl -s -o /dev/null -w '%{http_code}\n' "https://example.com/uploads/large/x/a%20b.jpg"
# 404 = encoding handled correctly; 400 = proxy_pass still has a URI
```

This stays hidden until content has filenames with spaces or other
percent-encoded characters, so a site can run a long time before hitting it.

### Database Corruption
```bash
sqlite3 {vhost}/ocms/data/ocms.db "PRAGMA integrity_check;"
# Restore from backup if needed
```
