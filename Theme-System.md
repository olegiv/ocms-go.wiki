# Theme System

oCMS supports multiple themes with settings, template overrides, static assets, widget areas, and translation overrides.

## Overview

- **Core themes** (`default`, `developer`) are embedded in the binary
- **Custom themes** live in `custom/themes/`; they load at startup or immediately after an admin import
- Custom themes with the same name as core themes take priority
- No Go code needed for custom themes — just templates, JSON, CSS, and JS

## Import a Theme

Administrators can upload a `.tar.gz` at **Admin > Themes** without SSH or a
server restart. An import installs the theme **inactive**; click **Activate** to
use it. `OCMS_ACTIVE_THEME`, when set, takes precedence over the admin selection
at startup.

An imported theme runs with the site's full privileges (template functions such
as `safeHTML`, same-origin scripts), so a malicious archive is equivalent to an
administrator account. The form says so, and every import must be confirmed with
the administrator's current password. Install only archives you trust and have
reviewed.

The repository includes a ready-to-upload
[Tiny Sample archive](https://github.com/olegiv/ocms-go/blob/master/examples/themes/tiny-sample.tar.gz)
at `examples/themes/tiny-sample.tar.gz`. The import card links to it, and the
[examples README](https://github.com/olegiv/ocms-go/blob/master/examples/README.md)
describes it. It has the eight required page templates, responsive CSS, and an
SVG preview, with no JavaScript or external asset dependencies. Its identifier is `tiny-sample`, distinct from the existing
`starter` theme. The archive is kept outside `custom/themes/`, so it is not
already installed. Its labels are English; widgets, custom menus, and theme
settings are omitted.

### Archive Format

Package exactly one named theme directory:

```text
mytheme/
  theme.json
  templates/
    layouts/base.html
    pages/{home,page,list,404,category,tag,search,form}.html
    partials/                 (optional)
  static/                     (optional)
  locales/                    (optional)
```

The directory name is the identifier: 1–64 characters matching
`[a-z0-9][a-z0-9_-]{0,63}`. `theme.json` needs nonempty `name` and `version`
values; `engine` must be `html` or omitted. Each required page must define a
`{{define "content"}}` block; the base layout includes
`{{template "content" .}}`. Templates are parsed with the site's registered
functions before installation. Parsing checks syntax and structure; rendering
still depends on the supplied page data.

From the directory containing the theme, run:

```bash
COPYFILE_DISABLE=1 tar -czf mytheme.tar.gz mytheme
```

`COPYFILE_DISABLE=1` excludes macOS metadata files; any `._*` entries that are
present are ignored during import but still count toward the limits. Imports are limited to
**20 MiB compressed**, **100 MiB decompressed** (including tar headers and
padding), and **2,000 entries**. Only regular files and directories are
accepted. Links, special and sparse files, duplicate paths, multiple roots,
absolute paths, and traversal paths are rejected. File/directory modes become
0644/0755; archive ownership is ignored. Existing theme directories and embedded
theme names cannot be replaced through an upload.

The process needs write access to `OCMS_CUSTOM_DIR/themes`; the first import
creates `OCMS_CUSTOM_DIR` and its `themes` directory when they do not exist
yet, so it also needs write access to their parent in that case. Import
validates in a private staging directory,
then installs by atomic rename. The theme is immediately available and survives
restart. These controls assume a single running instance; administrators are
trusted to install HTML and JavaScript.

## Delete a Theme

Click **Delete** on an **inactive custom theme** and confirm the dialog. Active
themes, core themes, and custom overrides of core themes are protected. Activate
another theme before deleting the current custom theme. Saved theme settings
and widgets remain in the database for reinstallation.

Deletion hides and unregisters the theme before removing its files. Cleanup
failures are logged; the theme remains unavailable. Archive and theme-name
problems are reported in the admin; other failures show a generic message and
are written to the server log. Hidden `.theme-import-*`
and `.theme-delete-*` directories left after a crash are ignored at startup and
may be removed while the server is stopped.

Import and deletion are disabled in [[demo mode|Module: Demo Mode]]. These
features do not include browser file editing, replacement, creation, or export.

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
    <div class="widget widget-{{.Type}}">
        {{if .Title}}<h3>{{.Title}}</h3>{{end}}
        {{.Content}}
    </div>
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

    <!-- Optional support for administrator-managed scripts -->
    {{.EnableSnippets}}

    <!-- Integration hooks (required) -->
    {{privacyHead .CSPNonce}}
    {{analyticsExtHead .CSPNonce}}
    {{embedHead .CSPNonce .PageOrigin}}
</head>
<body>
    {{informerBar .CSPNonce}}
    {{analyticsExtBody .CSPNonce}}
    {{template "header.html" .}}
    <main>{{template "content" .}}</main>
    {{template "footer.html" .}}

    {{embedBody .CSPNonce .PageOrigin}}
    <script src="/themes/mytheme/static/js/theme.js"></script>
</body>
</html>
```

### Integration Hooks

| Hook | Location | Purpose |
|------|----------|---------|
| `{{privacyHead .CSPNonce}}` | `<head>` | Privacy consent scripts |
| `{{analyticsExtHead .CSPNonce}}` | `<head>` | External analytics head scripts |
| `{{analyticsExtBody .CSPNonce}}` | After `<body>` | External analytics noscript fallbacks |
| `{{embedHead .CSPNonce .PageOrigin}}` | `<head>` | Embedded head content |
| `{{embedBody .CSPNonce .PageOrigin}}` | Before `</body>` | Embedded body content |
| `{{informerBar .CSPNonce}}` | After `<body>` | [[Informer bar|Module: Informer]] widget |

### Header and Footer Scripts

To support [[administrator-managed snippets|Module: Header and Footer Scripts]], add
`{{.EnableSnippets}}` once in the top-level context of `templates/layouts/base.html`.
Keep explicit `</head>` and `</body>` tags. The call returns an empty string.
After the layout renders, oCMS inserts site code followed by detail-page code
immediately before each closing tag, after theme and module assets. Each
request receives fresh nonces. Snippet text is never parsed as a Go template.

Layouts that omit the call continue to work unchanged and receive no snippets.
Default, Developer and Starter already opt in. Keep using `{{.CSPNonce}}` for
scripts authored directly in the theme.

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
| `.Navigation` | array | Header navigation items |
| `.FooterNav` | array | Footer navigation items |
| `.StatusPageURL` | string | Public status page URL from the **Status Page URL** site setting; empty when unset. Bundled themes link it as "Status" (`{{TTheme .LangCode "frontend.status_page"}}`) in the footer, with `target="_blank" rel="nofollow noopener noreferrer"` |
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

### Checkbox Fields in Forms

A checkbox field's checked options reach `pages/form.html` in `.Values` joined with
`, `. Use `checkedOption` to mark a box checked when a form is shown again after a
validation error; it matches whole options, so `Post` is not checked by `Postcard`:

```html
<input type="checkbox" name="{{$fieldName}}" value="{{$opt}}"
       {{if checkedOption (index $.Values $fieldName) $opt}}checked{{end}}>
```

`contains` matches substrings of the joined value and checks such boxes wrongly.
When oCMS loads a custom HTML theme, it logs the theme and template location
if a form template or one of its partials emits a `checked` attribute from a
`contains` condition. Replace that condition with `checkedOption`.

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

### Alpine CSP build

The bundled `/static/dist/js/alpine.min.js` uses the Alpine CSP build in
every environment. If your layout pins the asset's integrity hash, copy the
current script tag from the starter theme's `templates/layouts/base.html`.
Register components with `Alpine.data()` on `alpine:init` in a theme script.
Call those component methods from Alpine attributes and put inline function
bodies, arrow functions and browser-global access inside the methods.
[Alpine CSP documentation](https://alpinejs.dev/advanced/csp)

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
