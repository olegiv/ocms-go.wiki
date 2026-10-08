# SEO

oCMS provides built-in SEO tools for optimizing your site for search engines.

## Meta Tags

Each page supports custom SEO fields:
- **Title** — Custom page title (defaults to page title if not set)
- **Description** — Meta description for search engine snippets
- **Keywords** — Meta keywords (comma-separated)
- **Canonical URL** — Set canonical URL to avoid duplicate content issues
- **NoIndex** — Prevent search engines from indexing a specific page
- **NoFollow** — Prevent search engines from following links on a page

## Open Graph & Twitter Cards

Full support for social media sharing optimization:
- **og:title** — Social sharing title
- **og:description** — Social sharing description
- **og:image** — Featured image for social sharing (uses `large` variant from [[Media Library]])
- **Twitter Card** — Automatic Twitter Card meta tags

## Sitemap

An XML sitemap is auto-generated at `/sitemap.xml`:
- Includes all published pages
- Automatically updated when content changes
- Cached for performance (see [[Caching]])

## RSS and Atom feeds

Public post subscriptions are available at `/rss.xml` and `/atom.xml`, with
category/tag scopes and active-language prefixes. Themes advertise site and
contextual subscriptions through `<link rel="alternate">` discovery links.
**NoIndex** remains an indexing directive; **Exclude from lists** removes a post
from subscriptions. See [[Feeds]] for endpoint and content rules.

## Robots.txt

Configurable robots.txt at `/robots.txt`:
- Automatically references the sitemap URL
- Configurable via site settings
- Emits a `Content-Signal:` directive declaring AI usage preferences — see [[Agent-Ready]]

## hreflang Tags

For multi-language sites, hreflang tags are automatically generated:

```html
<link rel="alternate" hreflang="en" href="https://example.com/about-us">
<link rel="alternate" hreflang="ru" href="https://example.com/ru/about-us">
<link rel="alternate" hreflang="x-default" href="https://example.com/about-us">
```

See [[Multi-Language]] for setting up languages.

## Security Headers

The application includes security headers by default:
- Content-Security-Policy (CSP)
- Strict-Transport-Security (HSTS)
- X-Frame-Options: SAMEORIGIN
- X-Content-Type-Options: nosniff
- Referrer-Policy: strict-origin-when-cross-origin

See [[Security]] for more details.
