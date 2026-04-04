# Module: Developer

The Developer module is a development tool for generating random test data. It creates tags, categories, media (placeholder images), pages, and menu items with full translations for all active languages.

## Overview

This module is intended for **development and testing purposes only**. It helps developers quickly populate the CMS with realistic content to test themes, APIs, and frontend rendering.

### Features

- Generate 5-20 random tags with translations
- Generate 5-20 random categories (nested hierarchy) with translations
- Generate 5-20 placeholder images (colored rectangles)
- Generate 5-20 published pages with tags, categories, and featured images
- Generate 5-10 menu items in Main Menu (nested, linked to pages)
- Automatic translations for all active languages
- Track all generated items for bulk deletion
- Clean up generated content with one click

## Admin Interface

Access at **Admin > Modules > Developer Tools** or `/admin/developer`.

### Dashboard

Displays counts of generated items: tags, categories, images, pages, and menu items.

### Generate Test Data

Click **Generate Test Data** to create random content:

1. **Tags (5-20)**: Random words from predefined lists
2. **Categories (5-20)**: Nested structure (~40% root, ~40% children, ~20% grandchildren)
3. **Images (5-20)**: Colored placeholder JPEGs (800x600) with variants
4. **Pages (5-20)**: Published pages with Lorem Ipsum content, tags, categories, and featured images
5. **Menu Items (5-10)**: Items in Main Menu, ~40% nested, linked to generated pages

Each item includes translations for all active languages.

### Delete All Generated Data

Click **Delete All Generated Data** to remove all module-generated content. Only items tracked by this module are deleted — manually created items are preserved.

## Image Generation

Placeholder images are generated programmatically:
- **Size**: 800x600 pixels (original)
- **Format**: JPEG at 85% quality
- **Colors**: 10 predefined colors
- **Variants**: thumbnail (150x150), medium (800x600), large (1920x1080)

## Routes

| Method | Path | Description |
|--------|------|-------------|
| GET | `/admin/developer` | Dashboard with statistics |
| POST | `/admin/developer/generate` | Generate all test data |
| POST | `/admin/developer/delete` | Delete all generated data |

## Best Practices

1. **Use in development only** — Never enable in production
2. **Clear before regenerating** — Delete existing data before creating new
3. **Check language setup** — Ensure languages are configured before generating
4. **Toggle off when not needed** — Disable from **Admin > Modules**

## Troubleshooting

### "No active languages found"
Ensure at least one language is active in **Admin > Languages**.

### Slug conflicts
If you see "UNIQUE constraint failed" errors, clear the tracking table and manually delete conflicting items.

### Files not deleted
Check file permissions on the `./uploads` directory.
