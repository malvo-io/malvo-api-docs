# Malvo — Authentication & Connectors

> Generated from `openapi/auth.json` by `scripts/generate_reference.py`. Do not edit by hand.

Malvo API for client-credentials authentication, issuing Connect Widget tokens, and querying Open Finance connectors and consents. Stable public contract, no payment initiation.

- Base URL: `https://api.malvo.io`
- Authentication: exchange `clientId` and `clientSecret` for an `apiKey` in `POST /auth` and send it in the `X-API-KEY` header (2-hour TTL). Do this on the server only.
- Format: JSON (`Content-Type: application/json`).
- Errors: `GlobalErrorResponse` envelope (`code`, `message`, `codeDescription`). See [the overview](../overview.md).

## Operations

- `POST /auth` — Exchanges client credentials for an apiKey
- `POST /connect_token` — Issues a token scoped to the Connect Widget
- `GET /connectors` — Lists the available connectors
- `GET /connectors/{id}` — Retrieves a connector by id
- `GET /consents` — Lists an item's consents
- `GET /consents/{id}` — Gets a consent by id
- `POST /connectors/{id}/validate` — Validates connector parameters

## POST /auth — Exchanges client credentials for an apiKey

Receives `clientId` and `clientSecret` (issued in the Dashboard, server-side use only) and returns an `apiKey` with a 2-hour TTL. The apiKey is sent in the `X-API-KEY` header on all other server-side calls. This operation does NOT require an authentication header.

**Authentication:** none. This route does not use the `X-API-KEY` header.

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `clientId` | `string (uuid)` | yes | Issued in the Dashboard per Application. |
| `clientSecret` | `string` | yes | Opaque secret issued together with the clientId; server-side use only. |

### Request example

```bash
curl -X POST "https://api.malvo.io/auth" \
  -H "Content-Type: application/json" \
  -d '{
  "clientId": "<CLIENT_ID>",
  "clientSecret": "<CLIENT_SECRET>"
}'
```

### Response 200

apiKey issued successfully (2-hour TTL).

```json
{
  "apiKey": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | `CLIENT_KEYS_UNAUTHORIZED`: incorrect `clientId` or `clientSecret`. `CLIENT_DISABLED`: the application is disabled in the dashboard. | `CLIENT_KEYS_UNAUTHORIZED`, `CLIENT_DISABLED` |
| `500` | Internal server error — retry with backoff. | `INTERNAL_SERVER_ERROR` |
| `400` | Invalid body (`VALIDATION_ERROR`). | `VALIDATION_ERROR` |
| `402` | Only in Production applications. `BILLING_ACCESS_SUSPENDED`: the account's production is suspended due to an open invoice; pay at `invoiceUrl` and do not retry before `Retry-After` (3600 s). | `BILLING_ACCESS_SUSPENDED` |
| `403` | `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying will not help. `PRODUCTION_COMPLIANCE_REQUIRED`: production access is suspended until the account completes its registration in the dashboard. | `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |

## POST /connect_token — Issues a token scoped to the Connect Widget

Generates a 30-minute `accessToken` to drive the Connect Widget. All fields are optional — a `{}` body returns a token to create a new item. Pass `itemId` only to put the widget in update mode for an existing item. A missing or expired key responds `403 API_KEY_MISSING_OR_INVALID`, as on every route: generate another one with `POST /auth` and retry once.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `itemId` | `string \| null (uuid)` | no | Provide only to put the widget in update mode for an existing item (re-auth / MFA / consent renewal). Omit to create a new item. |
| `options` | `ConnectTokenOptions` | no | Connection options per token, all optional. |

### Request example

```bash
curl -X POST "https://api.malvo.io/connect_token" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "itemId": "a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a",
  "options": {
    "clientUserId": "my-user-42",
    "webhookUrl": "https://your.app/webhooks/malvo",
    "oauthRedirectUri": "https://your.app/oauth/callback",
    "avoidDuplicates": true,
    "products": [
      "ACCOUNTS",
      "TRANSACTIONS"
    ]
  }
}'
```

### Response 201

Widget token issued successfully (30-minute TTL).

```json
{
  "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOi..."
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `402` | Only in Production applications; Sandbox is not charged. This route opens a new connection (or reconnects an item without a live consent), so it can answer any of the four codes. `PLAN_CONSENT_LIMIT_REACHED`: the Personal plan has reached 10 active consents; `data` carries `plan`, `limit` and `active`. Nothing was created or charged; do not reopen Connect in a loop: switch to Business or disconnect an item. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan (first only new connections stop; 15 days later, the entire production API). `BILLING_ACCESS_SUSPENDED`: open invoice; pay at `invoiceUrl` and do not retry before `Retry-After` (3600 s). `CREDITS_EXHAUSTED`: the prepaid credits have run out; top up in the dashboard, and reads keep working. Handle by `codeDescription`, not by the text. | `PLAN_CONSENT_LIMIT_REACHED`, `PLAN_ACCEPTANCE_REQUIRED`, `BILLING_ACCESS_SUSPENDED`, `CREDITS_EXHAUSTED` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | The `itemId` given for update does not exist or was removed. | `ITEM_NOT_FOUND` |
| `500` | Internal server error — retry with backoff. | `INTERNAL_SERVER_ERROR` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |

## GET /connectors — Lists the available connectors

Returns the paginated envelope of connectors accessible to the authenticated Application. The real catalog is dynamic: Open Finance Brasil and international AIS institutions in the enabled jurisdictions. Treat ids as opaque and use `isOpenFinance=true`, `countries`, `types` and `products` to filter.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | query | `string` | no | Partial, case-insensitive search on the connector's `name`. |
| `countries` | query | `string` | no | Filters by ISO-3166-1 alpha-2 country. Accepts a comma-separated list, e.g. `BR` or `FI,SE,GB`. |
| `types` | query | `string` | no | Filters by connector `type`. Accepts a comma-separated list from the type enum. |
| `sandbox` | query | `boolean` | no | In a production application, `true` includes sandbox connectors. SANDBOX applications only see connectors with `isSandbox: true`. Default: `false`. |
| `isOpenFinance` | query | `boolean` | no | `true` returns regulated Open Finance/Open Banking connectors; do not infer this value from the id range. |
| `products` | query | `string` | no | Returns only connectors that support ALL the listed products. Comma-separated list from the product enum. |
| `supportsPaymentInitiation` | query | `boolean` | no | Accepted for wire compatibility. At Malvo, `true` always results in an empty set (no payment initiation). |
| `ids` | query | `string` | no | Comma-separated IDs. |
| `includeSandbox` | query | `boolean` | no | Includes sandbox; SANDBOX applications remain restricted to the sandbox catalog. |

### Request example

```bash
curl -X GET "https://api.malvo.io/connectors" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Paginated envelope of connectors.

```json
{
  "total": 1,
  "totalPages": 1,
  "page": 1,
  "results": [
    {
      "id": 612,
      "name": "Nubank",
      "institutionUrl": "https://nubank.com.br",
      "imageUrl": "https://malvo.io/connectors/nubank.svg",
      "primaryColor": "820AD1",
      "country": "BR",
      "type": "PERSONAL_BANK",
      "credentials": [
        {
          "label": "CPF",
          "name": "cpf",
          "type": "number",
          "placeholder": "999.999.999-99",
          "validation": "^\\d{3}\\.?\\d{3}\\.?\\d{3}-?\\d{2}$",
          "validationMessage": "CPF deve ter 11 dígitos",
          "optional": false
        }
      ],
      "products": [
        "ACCOUNTS",
        "CREDIT_CARDS",
        "TRANSACTIONS",
        "INVESTMENTS",
        "IDENTITY"
      ],
      "isOpenFinance": true,
      "isSandbox": false,
      "oauth": true,
      "oauthUrl": null,
      "hasMFA": false,
      "supportsPaymentInitiation": false,
      "health": {
        "status": "ONLINE",
        "stage": null
      },
      "createdAt": "2024-06-01T00:00:00.000Z",
      "updatedAt": "2025-01-01T00:00:00.000Z"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `500` | Internal server error — retry with backoff. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /connectors/{id} — Retrieves a connector by id

Returns a single connector by its integer id. Sandbox connectors are not visible without the sandbox opt-in.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `integer` | yes | Integer id of the connector. |

### Request example

```bash
curl -X GET "https://api.malvo.io/connectors/612" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Connector found.

```json
{
  "id": 612,
  "name": "Nubank",
  "institutionUrl": "https://nubank.com.br",
  "imageUrl": "https://malvo.io/connectors/nubank.svg",
  "primaryColor": "820AD1",
  "country": "BR",
  "type": "PERSONAL_BANK",
  "credentials": [
    {
      "label": "CPF",
      "name": "cpf",
      "type": "number",
      "placeholder": "999.999.999-99",
      "validation": "^\\d{3}\\.?\\d{3}\\.?\\d{3}-?\\d{2}$",
      "validationMessage": "CPF deve ter 11 dígitos",
      "optional": false
    }
  ],
  "products": [
    "ACCOUNTS",
    "CREDIT_CARDS",
    "TRANSACTIONS",
    "INVESTMENTS",
    "IDENTITY"
  ],
  "isOpenFinance": true,
  "isSandbox": false,
  "oauth": true,
  "oauthUrl": null,
  "hasMFA": false,
  "supportsPaymentInitiation": false,
  "health": {
    "status": "ONLINE",
    "stage": null
  },
  "createdAt": "2024-06-01T00:00:00.000Z",
  "updatedAt": "2025-01-01T00:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `404` | Connector unknown or visible only in sandbox. |  |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /consents — Lists an item's consents

Returns the paginated envelope of consents linked to the given `itemId`.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `itemId` | query | `string (uuid)` | yes | Id (UUID) of the item that owns the consents. Required. |

### Request example

```bash
curl -X GET "https://api.malvo.io/consents?itemId=a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Paginated envelope of consents.

```json
{
  "total": 1,
  "totalPages": 1,
  "page": 1,
  "results": [
    {
      "id": "c1d2e3f4-0000-4abc-9def-111213141516",
      "itemId": "a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a",
      "status": "AUTHORISED",
      "products": [
        "ACCOUNTS",
        "TRANSACTIONS"
      ],
      "openFinancePermissionsGranted": [
        "ACCOUNTS",
        "BALANCES",
        "TRANSACTIONS"
      ],
      "createdAt": "2025-01-01T00:00:00.000Z",
      "updatedAt": "2025-01-01T00:05:00.000Z",
      "expiresAt": "2025-06-30T00:00:00.000Z",
      "revokedAt": null
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `500` | Internal server error — retry with backoff. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `400` | itemId is required. |  |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /consents/{id} — Gets a consent by id

Returns a single consent by its id (UUID).

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Id (UUID) of the consent. |

### Request example

```bash
curl -X GET "https://api.malvo.io/consents/c1d2e3f4-0000-4abc-9def-111213141516" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Consent found.

```json
{
  "id": "c1d2e3f4-0000-4abc-9def-111213141516",
  "itemId": "a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a",
  "status": "AUTHORISED",
  "products": [
    "ACCOUNTS",
    "TRANSACTIONS",
    "INVESTMENTS"
  ],
  "openFinancePermissionsGranted": [
    "ACCOUNTS_READ",
    "ACCOUNTS_BALANCES_READ",
    "RESOURCES_READ"
  ],
  "createdAt": "2025-01-01T00:00:00.000Z",
  "updatedAt": "2025-01-01T00:05:00.000Z",
  "expiresAt": null,
  "revokedAt": null
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `404` | Unknown consent. |  |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## POST /connectors/{id}/validate — Validates connector parameters

Receives a flat map of strings and returns parameters and errors. Parameter errors are reported in the body with HTTP 200; does not create an Item or query the institution.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `integer` | yes |  |

### Request body

Schema: `object`. See the request example.

### Request example

```bash
curl -X POST "https://api.malvo.io/connectors/0/validate" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "user": "user-ok",
  "password": "password-ok"
}'
```

### Response 200

Local validation result.

```json
{
  "parameters": {
    "key": "string"
  },
  "errors": [
    {
      "code": "string",
      "message": "string",
      "parameter": "string"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Connector not found. |  |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
