# Module System

oCMS provides an extensible module system for adding custom functionality without modifying core code.

## Overview

Modules can:
- Register public and admin HTTP routes
- Run database migrations
- Provide template functions for themes (built-in modules only)
- Hook into application events
- Include embedded i18n translations
- Be toggled active/inactive from the admin UI

## Built-in Modules

| Module | Description |
|--------|-------------|
| [[Module: Developer]] | Test data generation for development |
| [[Module: DB Manager]] | Direct SQL query execution |
| [[Module: Migrator]] | Content import from Elefant, Drupal and PHP-Nuke |
| [[Module: Informer]] | Dismissible notification bar |
| [[Module: Demo Mode]] | Security restrictions for public demos |
| [[Module: External Analytics]] | GA4, GTM and Matomo injection |
| [[Module: Internal Analytics]] | First-party page views and reads |
| [[Module: Embed]] | Dify AI chat widget and its proxy |
| hcaptcha | [[hCaptcha]] bot protection |
| [[Module: Header and Footer Scripts]] | Trusted site and per-translation HTML with a preview for saved content |
| [[Module: MCP Server]] | MCP content reads and opt-in draft authoring and share issuance |
| [[Module: Privacy]] | Klaro consent banner, Google Consent Mode v2 |
| [[Module: Sentinel]] | IP banning, auto-ban paths, honeypot auto-ban, whitelist |

## Creating a Custom Module

### 1. Create the module package

```
custom/modules/mymodule/
├── module.go      # Module definition, lifecycle, hooks, migrations
├── handlers.go    # HTTP handlers and database operations
├── register.go    # init() self-registration
├── templates/     # Embedded HTML templates
│   └── admin.html
└── locales/       # Embedded i18n translations
    ├── en/messages.json
    └── ru/messages.json
```

### 2. Define the module

```go
package mymodule

import (
    "database/sql"
    "embed"

    "github.com/olegiv/ocms-go/internal/module"
    "github.com/go-chi/chi/v5"
)

//go:embed locales
var localesFS embed.FS

type Module struct {
    module.BaseModule
    ctx *module.Context
}

func New() *Module {
    return &Module{
        BaseModule: module.NewBaseModule("mymodule", "1.0.0", "My custom module"),
    }
}

func (m *Module) Init(ctx *module.Context) error {
    m.ctx = ctx
    return nil
}

func (m *Module) TranslationsFS() embed.FS {
    return localesFS
}
```

### 3. Add self-registration

Create `register.go`:

```go
package mymodule

import "github.com/olegiv/ocms-go/internal/module"

func init() {
    module.RegisterCustomModule(New())
}
```

### 4. Enable the module

Add a registration file — one per module, never a shared list:

```go
// custom/modules/imports_mymodule.go
package modules

import _ "github.com/olegiv/ocms-go/custom/modules/mymodule"
```

`custom/modules/*` is gitignored apart from what ships with oCMS, so a tracked
shared file listing your module would commit a reference to a package missing
from a fresh clone and break its build. Your own file is ignored instead.

Do not implement `TemplateFuncs()`: `AllTemplateFuncs` skips inactive modules
and `html/template` resolves names at parse time, so a theme calling one is
silently dropped on the next restart after the module is deactivated. Avoiding
that needs a placeholder in `internal/render` — a core edit. Expose data over a
route instead; see [Template Functions](#template-functions--built-in-modules-only).

Build and run — the module appears at **Admin > Modules**.

## Module Interface

Every module implements `module.Module`:

```go
type Module interface {
    Name() string
    Version() string
    Description() string
    Dependencies() []string

    Init(ctx *Context) error
    Shutdown() error

    RegisterRoutes(r chi.Router)
    RegisterAdminRoutes(r chi.Router)

    TemplateFuncs() template.FuncMap
    Migrations() []Migration

    AdminURL() string
    SidebarLabel() string
    TranslationsFS() embed.FS
}
```

Embed `module.BaseModule` for default no-op implementations, then override only what you need.

`Registry.ShutdownAll` calls `Shutdown` in reverse order of registration and gives
all modules one shared budget, `module.ShutdownTimeout` (7 seconds); each module
is waited for only what is left of it, but at least 100 ms. A `Shutdown` still
running when its wait ends, or one that panics, is reported as an error and left
behind, and the next module goes ahead. The server then closes the database, so
keep `Shutdown` short. To wait for goroutines, use `module.WaitWithin(&wg, d)`
instead of `wg.Wait()`, so a stuck goroutine cannot hold the shutdown.

## Module Context

The `module.Context` provides access to application services:

| Field | Type | Description |
|-------|------|-------------|
| `DB` | `*sql.DB` | Database connection |
| `Store` | `*store.Queries` | SQLC-generated query methods |
| `Logger` | `*slog.Logger` | Structured logger |
| `Config` | `*config.Config` | Application configuration |
| `Render` | `*render.Renderer` | Template renderer (built-in modules) |
| `Events` | `*service.EventService` | Event logging service |
| `Hooks` | `*HookRegistry` | Hook registration and execution |
| `SchedulerRegistry` | `*scheduler.Registry` | Register cron jobs (may be nil in tests) |
| `Cache` | `*cache.Manager` | Invalidate cached content (may be nil) |
| `RedirectCacheInvalidator` | `RedirectCacheInvalidator` | Make redirect writes visible immediately (may be nil) |
| `PublicRouteChecker` | `PublicRouteChecker` | Avoid shadowing core/module routes |

## Routes

### Public Routes

```go
func (m *Module) RegisterRoutes(r chi.Router) {
    r.Get("/mymodule", m.handlePublicList)
}
```

### Admin Routes

```go
func (m *Module) RegisterAdminRoutes(r chi.Router) {
    r.Get("/mymodule", m.handleAdminList)
    r.Post("/mymodule", m.handleCreate)
    r.Delete("/mymodule/{id}", m.handleDelete)
}
```

Admin routes are prefixed with `/admin/` automatically. The registry mounts
them **admin-only**: editors receive `403 Forbidden` unless the module opts in
by implementing `module.EditorAccessible`:

```go
// EditorAdminRoutes lets editors use this module's admin routes.
func (m *Module) EditorAdminRoutes() bool { return true }
```

A drift test in `cmd/ocms` keeps an explicit list of the modules that opt in, so widening
access to editors is always a reviewed change.

## Database Migrations

```go
func (m *Module) Migrations() []module.Migration {
    return []module.Migration{
        {
            Version:     1,
            Description: "Create my_items table",
            Up: func(db *sql.DB) error {
                _, err := db.Exec(`CREATE TABLE IF NOT EXISTS my_items (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    name TEXT NOT NULL,
                    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
                )`)
                return err
            },
            Down: func(db *sql.DB) error {
                _, err := db.Exec(`DROP TABLE IF EXISTS my_items`)
                return err
            },
        },
    }
}
```

Migrations run once and are tracked in the `module_migrations` table.

## Hooks

Register hooks to respond to application events:

```go
func (m *Module) registerHooks() {
    m.ctx.Hooks.Register(module.HookPageAfterSave, module.HookHandler{
        Name:     "mymodule_page_saved",
        Module:   m.Name(),
        Priority: 20,
        Fn: func(ctx context.Context, data any) (any, error) {
            m.ctx.Logger.Info("page was saved")
            return data, nil
        },
    })
}
```

Available hooks:
- `module.HookPageAfterSave` — triggered after a page is saved
- `module.HookPageBeforeRender` — triggered before a page is rendered
- `module.HookSecurityHoneypotTriggered` — triggered when a form honeypot field is filled (see [[Module: Sentinel]])

## Template Functions — built-in modules only

`module.Module` declares `TemplateFuncs()` and the built-in modules under
`modules/` use it. **A custom module must not.**

`Registry.AllTemplateFuncs()` returns functions from *active* modules only, while
`html/template` resolves names at *parse* time, and themes are parsed once at
boot. So a theme calling your module function fails to parse on the next restart
after the module is deactivated — and an unparseable theme is not an error page:
it is dropped with one warning and the site falls back to whichever theme sorts
first.

Avoiding that needs a no-op placeholder in `internal/render/render.go` — a core
edit, enforced by `TestEveryModuleTemplateFuncHasRendererPlaceholder`. Built-ins
can do it because they ship *with* core, so the placeholder is part of the same
change. A custom module cannot.

The same applies to layout injection: `ModuleHeadHTML`, `ModuleBodyTopHTML` and
`ModuleBodyEndHTML` are filled from a hardcoded list of function names in
`internal/handler/frontend.go`, so joining it means editing core too.

**Expose data over a route instead.** `RegisterRoutes` gives you a public
endpoint, `RegisterAdminRoutes` an authenticated one, and a theme can call either
with htmx, Alpine or `fetch()`. `custom/modules/bookmarks/` shows the shape — it
used to ship `bookmarkCount`/`bookmarkFavorites` and now serves the same data
from `GET /bookmarks` — `?favorites=1` for the favourites, and the `total` field
of the unfiltered response for the count.

## Multi-site deployments

Several sites can share one checkout of oCMS. On the server they either share
one binary or each follow their own release track (see
[layouts](Deploy%3A-Ubuntu-Plesk#layouts)). Three consequences:

**Keep module source in the site repository.** `custom/modules/*` is gitignored
apart from what ships with oCMS, so a module dropped straight into the core tree
is version-controlled nowhere and one `git clean -fdx` destroys it.

**Use `site.mk`.** It carries the whole site build, so a site Makefile is
normally one line — `include core/site.mk` — giving `dev`, `run`, `build*`,
`test`, `migrate-*`, `sync-modules` and `clean-modules`. `sync-modules` copies
the site's modules into the core tree so the compiler can see them;
`clean-modules` removes those copies again. Override variables *before* the
include (`.DEFAULT_GOAL` is the exception — override it after). Run `make help`
for the target list.

`sync-modules` **adds** to the working tree; it does not mirror. A shared binary
must carry the modules of every site that runs it — evicting another site's
would ship that site a binary without its own code. A module deleted from a
site repo is removed on that site's next sync, tracked via
`custom/modules/.owners`, which also makes two sites claiming the same module
name an error rather than a silent overwrite. `.templ` files are generated in the
site repo before copying, so `make dev` and `make build` cannot disagree about
the generated output. Every target that touches the shared tree — including
`assets`, whose output is embedded — holds a lock (`.site-build.lock`) for its
whole duration, so two sites cannot build into it at once.

**The union lives only in this working tree.** A build sees its own site plus
whatever earlier syncs left behind, and nothing else. After a fresh clone or a
`git clean -fdx` in the core checkout, run `make sync-modules` from *each* site
on the shared file that owns modules before building a shared binary. For an
exact tag, build it from core with those sites' committed modules instead:
`make deploy HOST=… SITES=--shared-sites RELEASE=vX.Y.Z MODULES_FROM=../site`.
The server refuses a shared release that lacks a module a site on the shared
file requires, as its policy records it (`--require-module`): the plans of
`migrate` and `layout` name the modules no policy requires, apart from core's
own, which every build carries. A site's own tagged build (`make deploy
RELEASE=TAG` in its repository) uses an isolated checkout with its committed
modules and goes to its own track.

Both targets require the core checkout to be a **git working tree** — git is how
they tell oCMS's own modules from a site's copies. If it is not one, they abort
rather than guess, because an incomplete list would make every core module look
stale and delete it. They also refuse outright to overwrite a module that ships
with oCMS, so a site module named `bookmarks` is an error rather than a silent
clobber.

Set `OCMS_DB_PATH` in each site's `.env`. It, `OCMS_CUSTOM_DIR` and
`OCMS_UPLOADS_DIR` are resolved against the site directory, because `dev`/`run`
execute from inside the core checkout — without that, a relative path would have
the migrate targets and the server open different databases, and every site
would share one uploads directory. The targets that run, stop or migrate the
server (`dev`, `run`, `stop`, `restart`, `migrate-*`) stop when the site `.env`
is missing, instead of falling back to `data/ocms.db` and port 8080.

**The module ships to every instance.** `Registry.InitAll` runs migrations for
*all* registered modules before it reads active status, so a module's tables are
created in every instance's database whether or not that instance uses it. Use
`EnvironmentChecker`/`AllowedEnvs` with a per-instance environment variable to
keep it inactive elsewhere.

See [docs/custom-modules.md](https://github.com/olegiv/ocms-go/blob/master/docs/custom-modules.md)
for the full guide.

## Internationalization

See [[Internationalization]] for the full i18n system. Modules embed translations in `locales/` and expose them via `TranslationsFS()`.

## Module Active Status

Modules can be toggled from **Admin > Modules**:
- **Active**: Routes accessible, appears in sidebar, hooks execute
- **Inactive**: Public routes return 404, admin routes redirect, hooks skipped

## Environment Restrictions

Restrict module activation to specific environments:

```go
func (m *Module) AllowedEnvs() []string {
    return []string{"development"}
}
```

## Password-Confirmed Activation

A module that, once active, can do what no admin form lets a stolen session do
(DB Manager's raw SQL or Header and Footer Scripts' public code injection) implements `PasswordGatedActivation`
(`ActivationNeedsPassword() bool { return true }`). Switching it on in
**Admin > Modules** then asks for the administrator's current password.
Such a module is registered inactive, `Registry.SetActive` refuses to activate
it, and only `Registry.ActivateConfirmed`, behind the password check, does.
Switching it off needs no password.

## Third-Party Hosts (Content-Security-Policy)

The base Content-Security-Policy allows scripts, styles, connections and frames
only from the site itself, plus Google Fonts for themes and YouTube frames for
page content; images may come from any `https:` host. A module that loads a
script, stylesheet, frame or API call from another host implements
`module.CSPSourcer`; whatever it returns is added to the policy only while the
module is active, so a module may return a host only once it is configured.
Only host sources (`http://` or `https://` with a host, a `*.` subdomain
wildcard and an optional port allowed) for `script-src`, `style-src`,
`img-src`, `font-src`, `connect-src` and `frame-src` are accepted; anything
else is dropped and logged once with the module's name. `CSPSources` runs on
every response, outside the registry lock, so it must be cheap and must not
block:

```go
func (m *Module) CSPSources() map[string][]string {
    hosts := []string{"https://widget.example.com"}
    return map[string][]string{
        "script-src":  hosts,
        "connect-src": hosts,
    }
}
```

The policy is assembled for every response, so toggling the module in
**Admin > Modules** takes effect without a restart. For built-in modules,
`TestModuleThirdPartyHostsAreInCSPSources` fails when module source loads a
host its `CSPSources` does not allow, and `TestBaseCSPHostsAreFirstPartyOrContent`
fails when a module host is added to the base policy instead.

## Reference Implementation

See `custom/modules/bookmarks/` for a complete working example with CRUD, a public JSON API (including the `?favorites=1` filter that replaced its former template functions), admin UI, hooks, i18n, and tests.
