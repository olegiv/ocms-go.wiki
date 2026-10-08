# Theme System

oCMS supports multiple themes with settings, template overrides, static assets, widget areas, and translation overrides.

## Overview

- **Core themes** (`default`, `developer`) are embedded in the binary
- **Custom themes** live in `custom/themes/` and are loaded at startup
- Custom themes with the same name as core themes take priority
- No Go code needed for custom themes — just templates, JSON, CSS, and JS

## Quick Start

### 1. Create the theme directory

```
custom/themes/mytheme/
├── theme.json              # Theme configuration (required)
├── templates/
│   ├── layouts/
│   │   └── base.html       # Base HTML layout
│   ├── pages/
│   │   ├── home.html       # Homepage
│   │   ├── page.html       # Single page/post
│   │   ├── list.html       # Post listing/archive
│   │   ├── 404.html        # Error page
│   │   ├── category.html   # Category archive
│   │   ├── tag.html        # Tag archive
│   │   ├── search.html     # Search results
│   │   └── form.html       # Public form
│   └── partials/
│       ├── header.html
│       ├── footer.html
│       ├── sidebar.html
│       ├── pagination.html
│       └── post-card.html
├── static/
│   ├── css/theme.css
│   └── js/theme.js
└── locales/                # Optional translation overrides
    ├── en/messages.json
    └── ru/messages.json
```

### 2. Configure the theme

Create `theme.json`:

```json
{
    "name": "My Theme",
    "version": "1.0.0",
    "author": "Your Name",
    "description": "A brief description of the theme",
    "screenshot": "screenshot.svg",
    "templates": {
        "home": "pages/home.html",
        "page": "pages/page.html",
        "list": "pages/list.html",
        "404": "pages/404.html",
        "category": "pages/category.html",
        "tag": "pages/tag.html",
        "search": "pages/search.html"
    },
    "settings": [],
    "widget_areas": []
}
```

### 3. Activate the theme

Set `OCMS_ACTIVE_THEME=mytheme` or activate from **Admin > Themes**.

## Theme Settings

Theme settings appear in **Admin > Themes > Settings**. Supported types: `color`, `select`, `image`, `text`.

```json
{
    "settings": [
        {
            "key": "accent_color",
            "label": "Accent Color",
            "type": "color",
            "default": "#3b82f6"
        },
        {
            "key": "show_sidebar",
            "label": "Show Sidebar",
            "type": "select",
            "default": "yes",
            "options": ["yes", "no"]
        },
        {
            "key": "hero_image",
            "label": "Hero Image",
            "type": "image",
            "default": ""
        }
    ]
}
```

Access in templates via `.ThemeSettings`:

```html
{{if eq (index .ThemeSettings "show_sidebar") "yes"}}
    {{template "sidebar.html" .}}
{{end}}
```

## Widget Areas

Define areas where admins can place widgets:

```json
{
    "widget_areas": [
        {
            "id": "sidebar",
            "name": "Sidebar",
            "description": "Widgets displayed in the sidebar"
        },
        {
            "id": "footer-1",
            "name": "Footer Column 1",
            "description": "First footer widget area"
        }
    ]
}
```

Render in templates:

```html
{{range (index .Widgets "sidebar")}}
    {{renderWidget . $.ThemeSettings $.LangCode}}
{{end}}
```

## Templates

### Template Types

- **Layouts** (`templates/layouts/`) — Named by relative path (e.g., `layouts/base.html`). The base layout wraps all page content.
- **Partials** (`templates/partials/`) — Named by filename (e.g., `header.html`). Reusable components.
- **Pages** (`templates/pages/`) — Each defines a `{{define "content"}}` block injected into the base layout.

### Base Layout

The base layout must include integration hooks for oCMS features:

```html
<!DOCTYPE html>
<html lang="{{.LangCode}}">
<head>
    <meta name="description" content="{{.MetaDescription}}">
    <link rel="canonical" href="{{.Canonical}}">
    {{range .FeedLinks}}
    <link rel="alternate" type="{{.MIMEType}}" title="{{.Title}}" href="{{.URL}}">
    {{end}}
    <meta property="og:title" content="{{.Title}}">
    <link rel="stylesheet" href="/themes/mytheme/static/css/theme.css">

    <!-- Integration hooks (required) -->
    {{privacyHead}}
    {{analyticsExtHead}}
    {{embedHead .CSPNonce .PageOrigin}}
</head>
<body>
    {{informerBar}}
    {{template "header.html" .}}
    <main>{{template "content" .}}</main>
    {{template "footer.html" .}}

    {{analyticsExtBody}}
    {{embedBody .CSPNonce .PageOrigin}}
    <script src="/themes/mytheme/static/js/theme.js"></script>
</body>
</html>
```

### Integration Hooks

| Hook | Location | Purpose |
|------|----------|---------|
| `{{privacyHead}}` | `<head>` | Privacy consent scripts |
| `{{analyticsExtHead}}` | `<head>` | External analytics head scripts |
| `{{analyticsExtBody}}` | Before `</body>` | External analytics body scripts |
| `{{embedHead .CSPNonce .PageOrigin}}` | `<head>` | Embedded head content |
| `{{embedBody .CSPNonce .PageOrigin}}` | Before `</body>` | Embedded body content |
| `{{informerBar}}` | After `<body>` | [[Module: Informer|Informer bar]] widget |

### Template Data

Common data available in all templates:

| Field | Type | Description |
|-------|------|-------------|
| `.Title` | string | Page title |
| `.SiteName` | string | Site name |
| `.LangCode` | string | Current language code |
| `.LangPrefix` | string | URL prefix for current language |
| `.MetaDescription` | string | Page meta description |
| `.Canonical` | string | Canonical URL |
| `.JSONLD` | template.JS | Serialized schema object or array; render in one nonce-bearing script |
| `.Breadcrumbs` | array of FrontendBreadcrumb | Visible trail steps: Label, URL and Active |
| `.BreadcrumbLabel` | string | Localized accessible navigation label |
| `.FeedLinks` | array of `FeedLink` | Current-language site subscriptions, plus contextual category/tag subscriptions; each link has `Title`, `MIMEType` and absolute `URL` |
| `.Page` | object | Current page data |
| `.Pages` | array | List of pages (list/archive views) |
| `.Categories` | array | Available categories |
| `.Tags` | array | Available tags |
| `.HeaderMenuItems` | array | Header navigation items |
| `.FooterMenuItems` | array | Footer navigation items |
| `.ThemeSettings` | map | Theme setting values |
| `.Widgets` | map | Widgets by area |
| `.Pagination` | object | Pagination state |
| `.SearchQuery` | string | Current search term |
| `.Year` | int | Current year |

### Feed Discovery

The base layout example renders `.FeedLinks` in `<head>`. Core themes, the
starter and fallback layout already include feed discovery. The list is empty
when the configured site origin is missing or invalid. Existing custom themes
can add the same loop to advertise subscriptions. See [[Feeds]] for endpoints,
visibility and HTTP behavior.

## Translations

Theme translations override global translations for specific keys. Use `TTheme` in templates for theme-aware translations with global fallback:

```html
<a href="{{.Page.Slug}}">{{TTheme .LangCode "frontend.read_more"}}</a>
```

Place translations in `locales/{lang}/messages.json`. See [[Internationalization]] for the full i18n system.

### Common Override Keys

| Key | Default Text |
|-----|-------------|
| `frontend.read_more` | Read more |
| `frontend.all_posts` | All Posts |
| `frontend.recent_posts` | Recent Posts |
| `frontend.page_not_found` | Page Not Found |
| `search.title` | Search |
| `search.placeholder` | Search... |
| `sidebar.categories` | Categories |
| `sidebar.tags` | Tags |

## Structured data and breadcrumb trails

`.JSONLD` is serialized HTML-safe JSON, either one object or an array. Render
it directly in the existing `application/ld+json` script with `.CSPNonce`; do
not marshal it again or assume it always contains Article. See [[SEO]].

`.Breadcrumbs` contains `{Label, URL, Active}` steps and `.BreadcrumbLabel`
provides the localized navigation landmark label. Copy the starter theme's
`partials/breadcrumbs.html` and include `{{template "breadcrumbs.html" .}}`
inside the main content container. Link preceding items, render the active item
as text with `aria-current="page"`, and hide separators from assistive technology.

Home and Blog labels come from the content language. The current label is the
content or taxonomy name. `breadcrumb.aria_label` is translated as Breadcrumb
in English and Навигация in Russian; `frontend.home` and `frontend.blog` supply
the preceding labels. Invalid site origins suppress the new schemas while
visible navigation remains available.

## Static Assets

Static files live in `static/` and are served at `/themes/{name}/static/`:

```html
<link rel="stylesheet" href="/themes/mytheme/static/css/theme.css">
<script src="/themes/mytheme/static/js/theme.js"></script>
<img src="/themes/mytheme/static/img/logo.svg">
```

Note: Alpine.js and htmx are already loaded by oCMS — no need to include them.

### Cache busting

Theme assets are cached for 30 days, and `/static/dist/` assets for one year.
A changed stylesheet needs a changed URL to reach returning visitors.
The shipped HTML themes append `?v={{with .Site.Theme}}{{.Version}}{{end}}`
to their theme stylesheet URLs. Bump `theme.json` whenever those assets change
and restart the process so the loaded version changes. Custom overrides should
retain the version suffix. The templ and fallback layouts use the existing
startup cache-busting helper for `/static/dist/main.css`; restarting the process
changes its `?v=` token.

## Overriding Core Themes

To customize a core theme, create a theme with the same name:

```
custom/themes/default/    # Overrides the embedded 'default' theme
```

Copy the core theme's templates from `internal/themes/default/` as a starting point.

## Reference Implementation

See the starter theme at `custom/themes/starter/` for a complete working example with full template coverage, settings, widget areas, multi-language support, and responsive design.

Activate it with: `OCMS_ACTIVE_THEME=starter`
