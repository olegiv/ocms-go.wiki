# Getting Started

## Prerequisites

Prebuilt release binaries have no external runtime dependencies beyond the operating system. Set `OCMS_SESSION_SECRET` before starting the server; see [[Configuration]].

Building from source requires:

- Go 1.27.2 or later
- [Node.js](https://nodejs.org/) (npm) for frontend dependencies
- [sqlc](https://sqlc.dev/) for SQL code generation
- [templ](https://templ.guide/) for type-safe HTML templates
- [goose](https://github.com/pressly/goose) for database migrations
- [Dart Sass](https://sass-lang.com/dart-sass) for SCSS compilation

## Installation

### Prebuilt binary (recommended)

Download the latest release archive for your OS and architecture:

```bash
curl -L https://github.com/olegiv/ocms-go/releases/latest/download/ocms-linux-amd64.tar.gz | tar -xz
./ocms -version
```

First run — scaffold a site and start it:

```bash
./ocms init my-site
cd my-site
../ocms serve        # or put ocms on your PATH and run: ocms serve
```

`ocms init` creates `my-site/` with a `.env` (including a freshly generated
`OCMS_SESSION_SECRET`) plus `data/`, `uploads/`, and `custom/` directories.
`ocms serve` starts the server, reading `./.env` from the current directory.
Running `ocms` with no command still starts the server, so existing
systemd/Docker setups are unaffected.

The server applies pending database migrations when it starts. To run the
core ones without starting it, use `ocms migrate [-db <path>]
up|down|status|version`, which reads `./.env` (or the file `OCMS_ENV_FILE`
names) like `serve`; module migrations still run when the server starts.
`make migrate-up`, `migrate-down` and `migrate-status` run it (add
`DB_PATH=<path>` for another database). `make migrate-create` still uses the
goose CLI, which does not know the Go migration and cannot roll it back.

Open `http://localhost:8080/admin/` and log in with
`admin@example.com` / `changeme1234`. Change the admin email and password
immediately. Stop the foreground process with `Ctrl+C`, set
`OCMS_DO_SEED=false` in `my-site/.env`, then run `serve` again for normal runs.

Keep `OCMS_SESSION_SECRET` stable; regenerating it invalidates active sessions.
Do not set `OCMS_ENV=production` for this seeded bootstrap run. Production
startup rejects default seeded credentials.

Available release archives:

- `ocms-linux-amd64.tar.gz`
- `ocms-linux-arm64.tar.gz`
- `ocms-darwin-arm64.tar.gz`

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
   go install github.com/a-h/templ/cmd/templ@v0.3.1070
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

## Quick Start

```bash
# Set required environment variable
export OCMS_SESSION_SECRET="your-secret-key-at-least-32-bytes"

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
| `make all` | Build the default local/dev binary |
| `make build` | Fast local/dev build to `bin/ocms` |
| `make build-prod` | Optimized host production build |
| `make build-linux-amd64` | Optimized no-cgo Linux AMD64 production build |
| `make build-linux-arm64` | Optimized no-cgo Linux ARM64 production build |
| `make build-darwin-arm64` | Optimized no-cgo Darwin ARM64 production build |
| `make build-all-platforms` | Build no-cgo Linux AMD64/ARM64 + Darwin ARM64 production binaries |
| `make test` | Run all tests |
| `make test-race` | Run tests with race detector |
| `make coverage` | Run tests with coverage summary |
| `make coverage-html` | Write `coverage.out` and `coverage.html` |
| `make fmt` | Format with gofumpt |
| `make fmt-check` | Fail if gofumpt would reformat files |
| `make vet` | Run go vet |
| `make lint` | Run all linters |
| `make lint-go` | Run golangci-lint |
| `make check` | Run the full local quality gate |
| `make deps` | Download Go module dependencies |
| `make tidy` | Tidy Go modules |
| `make install-tools` | Install pinned developer tools |
| `make help` | Show Makefile targets |
| `make clean` | Remove build artifacts |
| `make clean-db` | Remove database files |
| `make migrate-up` | Apply pending migrations (`ocms migrate up`) |
| `make migrate-down` | Rollback last migration (`ocms migrate down`) |
| `make migrate-status` | Show migration status (`ocms migrate status`) |
| `make migrate-create` | Create new migration file |
| `make assets` | Install npm deps and compile SCSS |
| `make sqlc` | Regenerate sqlc code from SQL queries |
| `make templ` | Regenerate templ Go code from `.templ` files |
| `make deploy-binary` | Deploy binary to remote server |
| `make install-hooks` | Configure git to use repository-managed hooks |

## Testing

Run all tests:
```bash
make test
```

Run race tests and coverage:
```bash
make test-race
make coverage
make coverage-html
```

Run tests for a specific package:
```bash
OCMS_SESSION_SECRET=test-secret-key-32-bytes-long!! go test -v ./internal/store/...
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
│   ├── auth/             # Password hashing utilities
│   ├── cache/            # Caching layer (memory + Redis)
│   ├── config/           # Configuration loading
│   ├── handler/          # HTTP handlers
│   │   └── api/          # REST API handlers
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
