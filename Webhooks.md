# Webhooks

oCMS webhooks allow you to receive real-time notifications when events occur in your CMS, enabling integration with external services and automation workflows.

## Setting Up Webhooks

1. Navigate to **Admin > Config > Webhooks**
2. Click **New Webhook**
3. Configure:
   - **Name**: Descriptive name
   - **URL**: Your endpoint URL (must be HTTPS in production)
   - **Secret**: Auto-generated or custom secret for signature verification
   - **Events**: Select which events to subscribe to
   - **Headers**: Optional custom HTTP headers
   - **Active**: Enable/disable
4. Click **Save**

### Testing

Click **Test** on a webhook row to send a test event. For local testing, use [webhook.site](https://webhook.site) or [ngrok](https://ngrok.com).

## Available Events

| Event | Trigger |
|-------|---------|
| `page.created` | New page created |
| `page.updated` | Page modified |
| `page.deleted` | Page deleted |
| `page.published` | Page published |
| `page.unpublished` | Page unpublished |
| `media.uploaded` | Media uploaded |
| `media.deleted` | Media deleted |
| `form.submitted` | Form submitted |
| `user.created` | New user created |
| `user.deleted` | User deleted |

## Payload Format

```json
{
    "type": "page.published",
    "timestamp": "2024-01-15T10:30:00Z",
    "data": {
        "id": 123,
        "title": "My Page Title",
        "slug": "my-page-title",
        "status": "published",
        "author_id": 1,
        "author_email": "admin@example.com"
    }
}
```

### Page Events

```json
{
    "type": "page.created",
    "timestamp": "2024-01-15T10:30:00Z",
    "data": {
        "id": 123,
        "title": "New Page",
        "slug": "new-page",
        "status": "draft",
        "author_id": 1,
        "author_email": "admin@example.com",
        "language_id": 1
    }
}
```

### Media Events

```json
{
    "type": "media.uploaded",
    "timestamp": "2024-01-15T10:30:00Z",
    "data": {
        "id": 456,
        "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "filename": "photo.jpg",
        "mime_type": "image/jpeg",
        "size": 1048576,
        "uploader_id": 1
    }
}
```

### Form Submission Events

```json
{
    "type": "form.submitted",
    "timestamp": "2024-01-15T10:30:00Z",
    "data": {
        "form_id": 1,
        "form_name": "Contact Form",
        "form_slug": "contact",
        "submission_id": 789,
        "submitted_at": "2024-01-15T10:30:00Z"
    }
}
```

Note: Form submission data is controlled by `OCMS_WEBHOOK_FORM_DATA_MODE` (`redacted`, `none`, or `full`). See [[Configuration]].

## Security

### Signature Verification

Every request includes an HMAC-SHA256 signature in `X-Webhook-Signature`. Verify it to ensure authenticity:

```go
func verifySignature(body []byte, signature, secret string) bool {
    mac := hmac.New(sha256.New, []byte(secret))
    mac.Write(body)
    expected := hex.EncodeToString(mac.Sum(nil))
    return hmac.Equal([]byte(signature), []byte(expected))
}
```

### Request Headers

| Header | Description |
|--------|-------------|
| `Content-Type` | `application/json` |
| `User-Agent` | `oCMS/1.0` |
| `X-Webhook-Signature` | HMAC-SHA256 signature |
| `X-Webhook-Event` | Event type (e.g., `page.published`) |
| `X-Webhook-Delivery-ID` | Unique delivery identifier |

Plus any custom headers you configure.

### Destination Host Allowlisting

In production, configure `OCMS_WEBHOOK_ALLOWED_HOSTS` to restrict webhook targets:

```bash
OCMS_WEBHOOK_ALLOWED_HOSTS=hooks.example.com,events.example.com
```

## Delivery and Retry

### Retry Schedule

| Attempt | Delay |
|---------|-------|
| 1 | Immediate |
| 2 | 1 minute |
| 3 | 2 minutes |
| 4 | 4 minutes |
| 5 | 8 minutes |

After 5 failed attempts, deliveries are marked as "dead" and retained for 30 days.

### Retry Behavior

- **5xx errors**: Retried with exponential backoff
- **Timeout / 429**: Retried with exponential backoff
- **4xx errors** (except 408, 429): NOT retried

### Dead Letter Queue

Dead deliveries can be viewed in the webhook deliveries page and manually retried (resets attempt count).

## Event Debouncing

To prevent webhook floods from rapid updates:
- Events within a 1-second window are coalesced
- Only the latest event data is sent
- Maximum 5-second wait before dispatch

## Monitoring

### Delivery History

1. Go to **Admin > Config > Webhooks**
2. Click on a webhook name
3. View the **Deliveries** tab

Each delivery shows status, response code, attempt count, and timestamps.

### Webhook Health

The webhook list shows last 24h deliveries, success rate, and a health indicator.

## Best Practices

1. **Always verify signatures** — Protect against spoofed requests
2. **Respond quickly** — Return 2xx immediately, process asynchronously
3. **Handle duplicates** — Webhooks may occasionally be sent twice
4. **Use idempotent operations** — Design handlers to be safely re-run
5. **Monitor failures** — Set up alerts for repeated failures
6. **Keep secrets secure** — Never expose webhook secrets

## Example: Go Webhook Handler

```go
func handleWebhook(w http.ResponseWriter, r *http.Request) {
    body, _ := io.ReadAll(r.Body)

    // Verify signature
    signature := r.Header.Get("X-Webhook-Signature")
    if !verifySignature(body, signature, webhookSecret) {
        http.Error(w, "Invalid signature", http.StatusUnauthorized)
        return
    }

    // Parse and handle
    var payload struct {
        Type string          `json:"type"`
        Data json.RawMessage `json:"data"`
    }
    json.Unmarshal(body, &payload)

    switch payload.Type {
    case "page.published":
        go triggerDeployment()
    }

    w.WriteHeader(http.StatusOK)
}
```

## Related

- [[Configuration]] — Webhook environment variables
- [[Security]] — Webhook security overview
