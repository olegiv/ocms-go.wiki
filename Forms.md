# Forms

oCMS includes a form builder for creating contact forms, surveys, and data collection forms.

## Features

- **Form Builder** — Create forms with multiple field types via the admin interface
- **Submissions Management** — View, track, and manage form submissions
- **Read/Unread Tracking** — Track which submissions have been reviewed
- **Email Notifications** — Notify administrators when new submissions arrive
- **hCaptcha Integration** — Bot protection on public forms (see [[hCaptcha]])

## Field Types

| Type | Description |
|------|-------------|
| Text | Single-line text input |
| Email | Email address input with validation |
| Textarea | Multi-line text input |
| Select | Dropdown selection |
| Checkbox | Checkbox input |
| Radio | Radio button group |

## Managing Forms

1. Navigate to **Admin > Forms**
2. Click **New Form** to create a form
3. Add fields and configure their properties (label, required, placeholder, etc.)
4. Set the form slug for the public URL
5. Click **Save**

## Public Access

Published forms are accessible at `/forms/{slug}` on the frontend. The theme renders the form using its template system.

## Viewing Submissions

1. Navigate to **Admin > Forms**
2. Click on a form to view its submissions
3. Submissions show read/unread status
4. Click a submission to view its full details

## Bot Protection

In production, forms can require hCaptcha verification. Set `OCMS_REQUIRE_FORM_CAPTCHA=true` (enabled by default in production) and configure hCaptcha keys. See [[hCaptcha]] for setup.

## Admin Features

Form submission lists support:
- **Bulk Actions** — Multi-select and bulk delete (see [[Admin Interface]])
- **Sorting** — Sort by date or other columns
- **Pagination** — Configurable items per page
