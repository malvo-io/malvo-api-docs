# Malvo — Webhooks Management API

> Generated from `openapi/webhooks.json` by `scripts/generate_reference.py`. Do not edit by hand.

Management (CRUD) endpoints for Malvo webhooks. Register, list, update and remove webhooks that receive notifications for item, transaction and connector events.

- Base URL: `https://api.malvo.io`
- Authentication: exchange `clientId` and `clientSecret` for an `apiKey` in `POST /auth` and send it in the `X-API-KEY` header (2-hour TTL). Do this on the server only.
- Format: JSON (`Content-Type: application/json`).
- Errors: `GlobalErrorResponse` envelope (`code`, `message`, `codeDescription`). See [the overview](../overview.md).

## Operations

- `POST /webhooks` — Create webhook
- `GET /webhooks` — List webhooks
- `GET /webhooks/{id}` — Retrieve webhook
- `PATCH /webhooks/{id}` — Update webhook
- `DELETE /webhooks/{id}` — Remove webhook

## POST /webhooks — Create webhook

Registers a new webhook in your application. The `url` must use `https://` and cannot be `localhost`/a private host. The `event` must be a valid enum value (`all` covers all fired events). The `headers` field is write-only: accepted here, but never returned.

**Tip:** prefer `event: "all"` with a single endpoint and route internally, avoiding the limit of 5 webhooks per event type.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `url` | `string (uri)` | yes | Destination URL. Must be `https://` and cannot be `localhost`/a private host. |
| `event` | `WebhookEvent` | yes | Event type to subscribe to. Accepts any value of the enum. |
| `headers` | `object` | no | Write-only map in the public API. Fully replaced on PATCH; send {} to clear it. Editable in the Dashboard by owners/admins. Not to be confused with the HMAC signing secret. |
| `enabled` | `boolean` | no | Enables or disables deliveries; default true on creation. |

### Request example

```bash
curl -X POST "https://api.malvo.io/webhooks" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "url": "https://api.your-app.com/webhooks/malvo",
  "event": "all",
  "headers": {
    "Authorization": "Bearer <your-shared-secret>",
    "X-CLIENT-ID": "<secret>"
  }
}'
```

### Response 201

Webhook created. The body is the Webhook object (without `headers`).

```json
{
  "id": "39e1d11f-3c12-44a8-a788-75c5747e1a8e",
  "event": "all",
  "url": "https://api.your-app.com/webhooks/malvo",
  "createdAt": "2026-06-10T12:00:00.000Z",
  "updatedAt": "2026-06-10T12:00:00.000Z",
  "disabledAt": null
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid URL (`http://`, `localhost` or private host), unknown `event` value or one not allowed for the application, or malformed body (`VALIDATION_ERROR`). Limit reached (`WEBHOOK_LIMIT_REACHED`): there are already 5 webhooks for this event type. | `VALIDATION_ERROR`, `WEBHOOK_LIMIT_REACHED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `500` | Transient error on the platform side. Try again with backoff; if it persists, check the status page. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /webhooks — List webhooks

Lists all webhooks of your application in Malvo's standard paginated envelope. The `headers` field is omitted from all results (write-only).

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request example

```bash
curl -X GET "https://api.malvo.io/webhooks" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Paginated envelope with the application's webhooks.

```json
{
  "total": 2,
  "totalPages": 1,
  "page": 1,
  "results": [
    {
      "id": "39e1d11f-3c12-44a8-a788-75c5747e1a8e",
      "event": "all",
      "url": "https://api.your-app.com/webhooks/malvo",
      "createdAt": "2026-06-10T12:00:00.000Z",
      "updatedAt": "2026-06-10T12:00:00.000Z",
      "disabledAt": null
    },
    {
      "id": "7d2a02c1-9c1b-43c5-b144-1bb39b0e8f3c",
      "event": "item/error",
      "url": "https://api.your-app.com/webhooks/malvo-errors",
      "createdAt": "2026-06-01T09:30:00.000Z",
      "updatedAt": "2026-06-01T09:30:00.000Z",
      "disabledAt": null
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `500` | Transient error on the platform side. Try again with backoff; if it persists, check the status page. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /webhooks/{id} — Retrieve webhook

Retrieves a single webhook by `id`. The `headers` field is never returned. Returns `404` if the id does not exist or belongs to another application.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Identifier (UUID) of the webhook. |

### Request example

```bash
curl -X GET "https://api.malvo.io/webhooks/39e1d11f-3c12-44a8-a788-75c5747e1a8e" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Webhook object (without `headers`).

```json
{
  "id": "39e1d11f-3c12-44a8-a788-75c5747e1a8e",
  "event": "all",
  "url": "https://api.your-app.com/webhooks/malvo",
  "createdAt": "2026-06-10T12:00:00.000Z",
  "updatedAt": "2026-06-10T12:00:00.000Z",
  "disabledAt": null
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `404` | Webhook not found, or it belongs to another application. |  |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `500` | Transient error on the platform side. Try again with backoff; if it persists, check the status page. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## PATCH /webhooks/{id} — Update webhook

Updates url, event, headers and enabled. To disable, send enabled=false; to re-enable, enabled=true. Headers are write-only in the public API and editable in the Dashboard by owners/admins. The response reports disabledAt.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Identifier (UUID) of the webhook. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `url` | `string (uri)` | no | New destination URL (HTTPS, non-localhost). |
| `event` | `WebhookEvent` | no | New subscribed event type. |
| `headers` | `object` | no | Write-only map in the public API. Fully replaced on PATCH; send {} to clear it. Editable in the Dashboard by owners/admins. Not to be confused with the HMAC signing secret. |
| `enabled` | `boolean` | no | Enables or disables deliveries; default true on creation. |

### Request example

```bash
curl -X PATCH "https://api.malvo.io/webhooks/39e1d11f-3c12-44a8-a788-75c5747e1a8e" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "headers": {
    "Authorization": "Bearer <rotated-secret>"
  }
}'
```

### Response 200

Updated Webhook object (without `headers`).

```json
{
  "id": "39e1d11f-3c12-44a8-a788-75c5747e1a8e",
  "event": "all",
  "url": "https://api.your-app.com/webhooks/malvo",
  "createdAt": "2026-06-10T12:00:00.000Z",
  "updatedAt": "2026-06-12T08:15:00.000Z",
  "disabledAt": null
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid URL (`http://`/`localhost`/private host), unknown `event` value, or malformed body. | `VALIDATION_ERROR` |
| `404` | Webhook not found, or it belongs to another application. |  |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `500` | Transient error on the platform side. Try again with backoff; if it persists, check the status page. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## DELETE /webhooks/{id} — Remove webhook

Permanently removes a webhook. Returns `204` with no body. Returns `404` if the webhook is not found.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Identifier (UUID) of the webhook. |

### Request example

```bash
curl -X DELETE "https://api.malvo.io/webhooks/39e1d11f-3c12-44a8-a788-75c5747e1a8e" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 204

Webhook deleted; no body.

No response body.

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `404` | Webhook not found, or it belongs to another application. |  |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `500` | Transient error on the platform side. Try again with backoff; if it persists, check the status page. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
