# Module: Demo Mode

Demo mode provides security restrictions for public demo deployments, preventing abuse while allowing visitors to explore oCMS functionality.

## Overview

When `OCMS_DEMO_MODE=true`, destructive and sensitive operations are blocked:

| Feature | Normal Mode | Demo Mode |
|---------|-------------|-----------|
| Create/Edit pages | Allowed | Allowed |
| Delete pages | Allowed | **Blocked** |
| Create/Edit media | Allowed | Allowed |
| Delete media | Allowed | **Blocked** |
| User management | Full access | **Blocked** |
| Site configuration | Full access | **Blocked** |
| Language management | Full access | **Blocked** |
| API key management | Full access | **Blocked** |
| Webhook management | Full access | **Blocked** |
| Module management | Full access | **Blocked** |
| Theme import/deletion | Admin access | **Blocked** |
| Cache clearing | Full access | **Blocked** |
| Data export/import | Full access | **Blocked** |
| Delete tags/categories | Allowed | **Blocked** |
| Delete menus/items | Allowed | **Blocked** |
| Delete forms/widgets | Allowed | **Blocked** |

Theme import and delete controls are hidden in demo mode, and requests to their
endpoints are blocked. Themes remain available for browsing. See [[Theme System]].

## Enabling Demo Mode

```bash
export OCMS_DEMO_MODE=true
```

Requires `OCMS_DO_SEED=true` for demo content seeding.

## Allowed Actions

Demo mode still allows users to:
- Browse all admin pages
- Create and edit pages, tags, categories, menus, forms
- Upload media (with 2MB size limit)
- View all settings and configurations
- Use the REST API for read operations

## Upload Size Limit

File uploads are limited to **2MB** in demo mode to prevent storage abuse.

## User Experience

When a blocked action is attempted:
- **Web UI**: Redirected back with a flash message explaining the restriction
- **API**: Returns HTTP 403 Forbidden with explanation

## Demo Credentials

With `OCMS_DEMO_MODE=true` and `OCMS_DO_SEED=true`:

- **Admin**: demo@example.com / demo1234demo
- **Editor**: editor@example.com / demo1234demo

## Security

Demo mode prevents:
- Data deletion
- Configuration tampering
- User privilege escalation
- External service abuse (webhooks)
- Data exfiltration (export)
- Storage exhaustion (upload limits)

It does **not** prevent creating content (use scheduled resets for public demos).

## Fly.io Deployment

See [[Deploy: Fly.io]] for complete demo deployment instructions.

## Scheduler Restrictions

When demo mode is active, [[Scheduler]] modifications are disabled — users can view jobs but cannot edit schedules, reset, or trigger jobs manually.
