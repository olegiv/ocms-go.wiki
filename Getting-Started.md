# Getting Started

## Prerequisites

Prebuilt release binaries have no external runtime dependencies beyond the operating system. Set `OCMS_SESSION_SECRET` before starting the server; see [[Configuration]].

Building from source requires:

- Go 1.27.5 or later
- [Node.js 24](https://nodejs.org/) with npm for frontend dependencies
- [sqlc](https://sqlc.dev/) for SQL code generation
- [templ](https://templ.guide/) for type-safe HTML templates
- [goose](https://github.com/pressly/goose) for creating database migrations (`make migrate-create`)

`make assets` installs the frontend dependencies from `package-lock.json`,
including TinyMCE and Dart Sass, before compiling the assets.

After Go security updates, rebuild and redeploy existing binaries to include
the standard-library fixes.

## Installation

### Prebuilt binary (recommended)

Download the latest release archive for your OS and architecture, verify it
with the [GitHub CLI](https://cli.github.com/) (`gh`), then extract it; each
step runs only when the one before it worked:

```bash
v=$(gh release view --repo olegiv/ocms-go --json tagName --jq .tagName) &&
  curl -fLO "https://github.com/olegiv/ocms-go/releases/download/$v/ocms-linux-amd64.tar.gz" &&
  gh attestation verify ocms-linux-amd64.tar.gz --repo olegiv/ocms-go \
    --source-ref "refs/tags/$v" --signer-workflow olegiv/ocms-go/.github/workflows/release.yml &&
  tar -xzf ocms-linux-amd64.tar.gz &&
  ./ocms -version
```

First run — scaffold a site and start it:

```bash
./ocms init my-site
cd my-site
../ocms serve        # or put ocms on your PATH and run: ocms serve
```

`ocms init` creates `my-site/` with a `.env` (including a freshly generated
`OCMS_SESSION_SECRET` and `OCMS_MFA_KEY`) plus `data/`, `uploads/`, and
`custom/` directories. The generated `.env` explicitly sets
`OCMS_ENV=development` for local bootstrap.

From v0.37.0, `../ocms serve` prints the website and admin URLs once the
server is listening. The startup banner and `--open` work only in
development on a loopback address such as `localhost`. Both URLs show the
actual port. To change it, set `OCMS_SERVER_PORT=8081` in `my-site/.env`
before starting the server.

To ask your default browser to open both pages, replace the last command
above with `../ocms serve --open`. If the server is already running, press
`Ctrl+C` first. The browser decides whether to use tabs or windows. If it
cannot open the pages, the server keeps running. You can open the printed
URLs manually.

`ocms serve` starts the server, reading `./.env` from the current directory.
Running `ocms` with no command is equivalent to `ocms serve`. An unset or
empty `OCMS_ENV` selects production, including in systemd and Docker setups.
Set it explicitly before upgrading.

The server applies pending database migrations when it starts. To run the
core ones without starting it, use `ocms migrate [-db <path>]
up|down|status|version`, which reads `./.env` (or the file `OCMS_ENV_FILE`
names) like `serve`; module migrations still run when the server starts.
It refuses while a server uses the database: stop the site or dev server first.
`make migrate-up`, `migrate-down` and `migrate-status` run it (add
`DB_PATH=<path>` for another database). `make migrate-create` still uses the
goose CLI, which does not know the Go migration and cannot roll it back.

Open the Admin URL printed in the terminal (by default,
`http://localhost:8080/admin/`) and log in with
`admin@example.com` / `changeme1234`. Change the admin email and password
immediately, then stop the foreground process with `Ctrl+C`. Set
`OCMS_DO_SEED=false` in `my-site/.env`. Before serving public traffic, set
`OCMS_ENV=production` and complete the
[production checks](#upgrading-sites-with-no-ocms_env) before restarting.

Keep `OCMS_SESSION_SECRET` stable; regenerating it invalidates active sessions.
Keep `OCMS_MFA_KEY` stable too, and back it up with the database: it seals the
authenticator-app secrets of two-factor authentication, and without it enrolled
users can sign in only with recovery codes. Someone who lost both their
authenticator and recovery codes is reset by an administrator on the user page,
or with `ocms mfa-reset [-db <path>] <email>`, which reads `./.env` like
`ocms migrate` and likewise needs the server stopped.
Keep the generated development setting for this local seeded bootstrap.
For an older local scaffold, set `OCMS_ENV=development` explicitly before
bootstrapping. Without an explicit environment, the binary defaults to
production and rejects default seeded credentials.

Available release archives:

- `ocms-linux-amd64.tar.gz`
- `ocms-linux-arm64.tar.gz`
- `ocms-darwin-arm64.tar.gz`

Every archive published after v0.28.0 carries a signed build-provenance
attestation that ties it to the release workflow run, commit and tag, which
`gh attestation verify` checks: here against the latest release's tag, so an
older genuine archive does not pass. Each release also ships
`checksums.txt`, attested the same way from v0.34.0.

From v0.34.0 every archive also contains `ocmsctl`, the deployment tool for
Ubuntu servers with Plesk that run sites under systemd. It runs on your
workstation, installs itself on the server and deploys the server's `ocms`,
so a setup takes the archive for your workstation and the one for the
server, from the same release (one archive, on a Linux workstation with the
server's architecture):
[From a release download](Deploy%3A-Ubuntu-Plesk#from-a-release-download)
shows how to verify them and set up a server.

`go install` is not supported for the CMS binary because Go does not run the frontend asset pipeline before evaluating `//go:embed`.

### Build from source

1. Clone the repository:
   ```bash
   git clone https://github.com/olegiv/ocms-go.git
   cd ocms-go
   ```

2. Install dependencies:
   ```bash
   go mod download
   ```

3. Install required tools:
   ```bash
   go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
   go install github.com/a-h/templ/cmd/templ@v0.3.1118
   go install github.com/pressly/goose/v3/cmd/goose@latest
   ```

4. Generate code:
   ```bash
   sqlc generate
   templ generate
   ```

5. Build assets (installs npm dependencies and compiles SCSS):
   ```bash
   make assets
   ```

6. Build the production binary:
   ```bash
   make build-prod
   ```

## Upgrading sites with no `OCMS_ENV`

Set `OCMS_ENV` explicitly before upgrading. An unset or empty value selects
production. The accepted values are `development`, `staging` and `production`.
Any other value fails startup. Keep `development` for local-only sites.
The checks below apply to staging and production. Verify the database
and configuration on an isolated copy before switching a public site.

- **Page HTML.** The startup audit rejects suspicious markup in stored pages,
  including drafts. Remove or replace flagged markup such as legacy iframes
  or inline SVG before switching modes. The frontend sanitizes legacy bodies
  at render time. An editor save can persist the sanitized body even when the
  title is the only field you changed. Back up the database and review the
  saved result.
- **Public forms.** By default, production startup requires an active CAPTCHA
  verifier even with zero public forms. Each active public form needs a CAPTCHA
  field. With the production requirement enabled, missing verification or
  fields cause startup to refuse.
- **API keys.** Replace keys with no expiry or a lifetime above the default
  production limit of 90 days, measured from creation to expiry. Those keys
  fail authentication. Every key needs at least one per-key source CIDR.
  Check all active keys and the global API allowlist.
- **Sign-in and MFA.** Existing sessions end on upgrade because session
  tokens are now hashed in storage. Staging and production use a Secure
  `__Host-session` cookie and HSTS. Set up HTTPS before switching. By default,
  accounts must pass MFA at sign-in and enroll if needed.
- **Outbound integrations.** Startup refuses non-HTTPS URLs for active
  webhooks, scheduled HTTP tasks and embed providers. Set
  `OCMS_WEBHOOK_FORM_DATA_MODE` to `redacted` or `none`. Production
  refuses `full` at startup.
- **Production prerequisites.** Supply a strong session secret and MFA key.
  Configure `OCMS_TRUSTED_PROXIES`, `OCMS_API_ALLOWED_CIDRS` and the allowlists
  required by enabled integrations such as webhooks, embeds and migration.
  Disable seeding and rotate default admin credentials.
- **Custom themes.** Staging and production CSP omit `'unsafe-eval'`. Use
  CSP-compatible Alpine expressions and update any pinned integrity hash.
  See [Alpine CSP build](Theme-System#alpine-csp-build).

## Upgrading Event Log retention

Earlier releases kept Event Log records indefinitely. Existing recognized
diagnostics older than 90 days become eligible for deletion on the first
cleanup run. Security and audit records and unclassified events are kept by
default. Back up the database before upgrading if you need the old diagnostics.
Set `OCMS_EVENT_CLEANUP_ENABLED=false` before restarting to disable cleanup,
or set either retention window to `0` to keep that class. Recovering deleted
records requires a backup. SQLite reuses freed pages in
the existing file. See [Event Log retention](Scheduler#event-log-retention)
for settings and how to reclaim disk space.

## Quick Start

```bash
# Opt into development for local runs
export OCMS_ENV=development
export OCMS_SESSION_SECRET="$(openssl rand -base64 32)"

# Install repository-managed git hooks (run once per clone)
make install-hooks

# Run with asset compilation
make dev

# Or run without rebuilding assets
make run
```

The application will start at `http://localhost:8080`.

## Default Admin Credentials

On first run with `OCMS_DO_SEED=true`, the application seeds a default admin user:
- **Email**: admin@example.com
- **Password**: changeme1234

Set `OCMS_SEED_ADMIN_PASSWORD` to seed that account with your own password
instead, for example on a first boot reachable from other hosts.

Change these credentials immediately after first login.

## Demo Mode

With `OCMS_DEMO_MODE=true` (requires `OCMS_DO_SEED=true`), additional demo content is seeded including sample pages, categories, tags, media, and menu items. Two demo users are created:

- **Admin**: demo@example.com / demo1234demo
- **Editor**: editor@example.com / demo1234demo

See [[Deploy: Fly.io]] for demo deployment details.

## Available Make Commands

| Command | Description |
|---------|-------------|
| `make dev` | Build assets and run development server |
| `make run` | Run development server (no asset build) |
| `make stop` | Stop development server on port 8080 |
| `make restart` | Stop and restart development server |
| `make build` | Fast local/dev build to `bin/ocms` |
| `make build-prod` | Optimized host production build |
| `make build-linux-amd64` | Optimized no-cgo Linux AMD64 production build |
| `make build-linux-arm64` | Optimized no-cgo Linux ARM64 production build |
| `make build-darwin-arm64` | Optimized no-cgo Darwin ARM64 production build |
| `make build-all-platforms` | Build no-cgo Linux AMD64/ARM64 + Darwin ARM64 production binaries |
| `make test` | Run all tests |
| `make coverage` | Run tests with coverage summary |
| `make coverage-html` | Write `coverage.out` and `coverage.html` |
| `make clean` | Remove build artifacts |
| `make clean-db` | Remove database files |
| `make migrate-up` | Apply pending migrations (`ocms migrate up`) |
| `make migrate-down` | Rollback last migration (`ocms migrate down`) |
| `make migrate-status` | Show migration status (`ocms migrate status`) |
| `make migrate-create` | Create new migration file |
| `make assets` | Install npm deps and compile SCSS |
| `make sqlc` | Regenerate sqlc code from SQL queries |
| `make templ` | Regenerate templ Go code from `.templ` files |
| `make build-ctl` | Build `ocmsctl`, the deployment tool, for this machine and the server |
| `make server-setup HOST=...` | Install or update `ocmsctl` on a server and prepare it |
| `make deploy HOST=... SITES="..." RELEASE=vX.Y.Z\|local` | Build, upload, install and restart sites behind a health check; `RELEASE=local` deploys the working tree as it is ([[Deploy: Ubuntu Plesk]]) |
| `make server-migrate HOST=... [LAYOUT=...]` | Move a shell-script server onto `ocmsctl`, optionally into a layout |
| `make server-layout HOST=... LAYOUT=separate\|shared` | Give every site its own track, or put sites on one shared file ([layouts](Deploy%3A-Ubuntu-Plesk#layouts)) |
| `make pull HOST=... SITE=...` | Copy a scrubbed production snapshot into this checkout |
| `make install-hooks` | Configure git to use repository-managed hooks |

## Testing

Run all tests:
```bash
make test
```

Run race tests and coverage:
```bash
go test -race ./...
make coverage
make coverage-html
```

Run tests for a specific package:
```bash
OCMS_SESSION_SECRET=test-secret-key-32-bytes-long!!! go test -v ./internal/store/...
```

Check for vulnerabilities:
```bash
govulncheck ./...
```

## Project Structure

```
ocms-go/
├── cmd/ocms/             # Application entry point
├── docs/                 # Documentation
├── internal/
│   ├── api/v2/           # REST API v2 (huma; pages, media, taxonomy)
│   ├── auth/             # Password hashing utilities
│   ├── cache/            # Caching layer (memory + Redis)
│   ├── config/           # Configuration loading
│   ├── handler/          # HTTP handlers
│   ├── i18n/             # Internationalization (admin UI)
│   ├── imaging/          # Image processing (thumbnails, variants)
│   ├── middleware/       # HTTP middleware (auth, API, rate limiting)
│   ├── model/            # Domain models
│   ├── module/           # Module system (registry, hooks)
│   ├── render/           # Template rendering
│   ├── scheduler/        # Cron-based task scheduler
│   ├── seo/              # SEO utilities (sitemap, robots.txt, meta)
│   ├── service/          # Business logic (media, menus, forms)
│   ├── session/          # Session management
│   ├── store/            # Database layer (sqlc generated)
│   │   ├── migrations/   # Goose SQL migrations
│   │   └── queries/      # sqlc query definitions
│   ├── theme/            # Theme loading and management
│   ├── themes/           # Embedded core themes (default, developer)
│   ├── transfer/         # Import/export functionality
│   └── webhook/          # Webhook system
├── modules/              # Built-in modules
├── custom/               # User content directory
│   ├── themes/           # Custom themes
│   └── modules/          # Custom modules
├── web/
│   ├── static/           # Static assets (CSS, JS)
│   │   └── scss/         # SCSS source files
│   └── templates/        # HTML templates
├── uploads/              # Media uploads directory
├── scripts/              # Build and deployment scripts
├── Makefile              # Development commands
├── package.json          # npm dependencies (htmx, alpine.js)
└── sqlc.yaml             # sqlc configuration
```

## Next Steps

- [[Configuration]] — Environment variables reference
- [[Docker]] — Running with Docker
- [[REST API]] — API endpoints and authentication
- [[Theme System]] — Creating custom themes
- [[Module System]] — Building custom modules
