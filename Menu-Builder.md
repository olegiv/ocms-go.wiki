# Menu Builder

oCMS includes a visual menu builder for creating navigation menus.

## Features

- **Drag-and-Drop Ordering** — Reorder menu items with drag-and-drop
- **Hierarchical Menus** — Create nested menu structures with parent-child items
- **Multiple Link Types** — Link to pages, categories, tags, or external URLs
- **Multiple Menu Locations** — Define different menus for different parts of your theme (header, footer, sidebar)
- **Per-Language Menus** — Create separate menus for each language (see [[Multi-Language]])

## Managing Menus

1. Navigate to **Admin > Menus**
2. Click **New Menu** to create a menu
3. Set a name and optional location identifier
4. Add items by selecting a link type (page, category, external URL)
5. Drag and drop to reorder or nest items
6. Click **Save**

## Theme Integration

In theme templates, load menus by location:

```html
{{template "partials/menu.html" .}}
```

Themes define menu locations in `theme.json` under widget areas. See [[Theme System]] for details on theme template integration.

## Menu Translation

For multi-language sites, create a separate menu for each language:

1. Create "Main Menu - EN" with language set to English
2. Create "Main Menu - RU" with language set to Russian
3. Your theme loads the appropriate menu based on the current language

See [[Multi-Language]] for the full multi-language workflow.
