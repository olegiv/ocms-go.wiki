# Module System

oCMS provides an extensible module system for adding custom functionality without modifying core code.

## Overview

Modules can:
- Register public and admin HTTP routes
- Run database migrations
- Provide template functions for themes
- Hook into application events
- Include embedded i18n translations
- Be toggled active/inactive from the admin UI

## Built-in Modules

| Module | Description |
|--------|-------------|
| [[Module: Developer]] | Test data generation for development |
| [[Module: DB Manager]] | Direct SQL query execution |
| [[Module: Informer]] | Dismissible notification bar |
| [[Module: Demo Mode]] | Security restrictions for public demos |
| analytics_ext | External analytics integration |
| analytics_int | Internal analytics tracking |
| embed | Content embed/iframe proxy |
| hcaptcha | [[hCaptcha]] bot protection |
| privacy | Privacy/GDPR compliance |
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

Add a blank import to `custom/modules/imports.go`:

```go
import (
    _ "github.com/olegiv/ocms-go/custom/modules/mymodule"
)
```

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

## Module Context

The `module.Context` provides access to application services:

| Field | Type | Description |
|-------|------|-------------|
| `DB` | `*sql.DB` | Database connection |
| `Store` | `*store.Queries` | SQLC-generated query methods |
| `Logger` | `*slog.Logger` | Structured logger |
| `Config` | `*config.Config` | Application configuration |
| `Events` | `*service.EventService` | Event logging service |
| `Hooks` | `*HookRegistry` | Hook registration and execution |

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

Admin routes are prefixed with `/admin/` automatically.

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

## Template Functions

Provide functions accessible in all theme templates:

```go
func (m *Module) TemplateFuncs() template.FuncMap {
    return template.FuncMap{
        "myItemCount": func() int {
            count, _ := m.countItems()
            return count
        },
    }
}
```

Usage in themes: `<p>Total items: {{ myItemCount }}</p>`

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

## Reference Implementation

See `custom/modules/bookmarks/` for a complete working example with CRUD, API, admin UI, template functions, hooks, i18n, and tests.
