# Malvo — Items

> Generated from `openapi/items.json` by `scripts/generate_reference.py`. Do not edit by hand.

Malvo Items API. An Item represents a connection between a user and a Connector, keeps the link to the consents and is the entry point for all product data (accounts, cards, transactions, investments, identity). Stable public contract, no payment initiation. Authentication via the `X-API-KEY` header.

- Base URL: `https://api.malvo.io`
- Authentication: exchange `clientId` and `clientSecret` for an `apiKey` in `POST /auth` and send it in the `X-API-KEY` header (2-hour TTL). Do this on the server only.
- Format: JSON (`Content-Type: application/json`).
- Errors: `GlobalErrorResponse` envelope (`code`, `message`, `codeDescription`). See [the overview](../overview.md).

## Operations

- `GET /auto-sync/defaults` — Get the application's sync default
- `PATCH /auto-sync/defaults` — Configure the application's default sync
- `GET /items/{id}/auto-sync` — Get the item's automatic sync
- `PATCH /items/{id}/auto-sync` — Configure the item's automatic sync
- `POST /items` — Create item
- `GET /items/{id}` — Get item
- `PATCH /items/{id}` — Update item / renew authorization
- `DELETE /items/{id}` — Delete item / revoke consent
- `PATCH /items/{id}/disable-auto-sync` — Disable the item's auto-sync
- `POST /items/{id}/refresh` — Simple item refresh
- `POST /items/{id}/mfa` — Send MFA token
- `POST /items/{id}/sandbox/close-bill` — Advances the bill closing in the local sandbox

## GET /auto-sync/defaults — Get the application's sync default

Requires the application's API key. Connect Widget tokens are not accepted. See the automatic sync configuration guide.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request example

```bash
curl -X GET "https://api.malvo.io/auto-sync/defaults" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Automatic sync configuration.

```json
{
  "autoSyncEnabled": true,
  "autoSyncFrequency": 1
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Application or item not found in the API key's scope. |  |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## PATCH /auto-sync/defaults — Configure the application's default sync

Requires the application's API key. Connect Widget tokens are not accepted. See the automatic sync configuration guide. Sets the default for upcoming items, created through the API or the Connect Widget. By default, it also applies to existing items, in a single transaction. Does not change other applications.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `autoSyncEnabled` | `boolean` | no |  |
| `autoSyncFrequency` | `integer` | no | Values: `1`, `2`, `3`. |
| `applyToExistingItems` | `boolean` | no | Updates all existing items of the application along with the default. Send false to affect only future items. Default: `true`. |

### Request example

```bash
curl -X PATCH "https://api.malvo.io/auto-sync/defaults" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "autoSyncEnabled": true,
  "autoSyncFrequency": 3
}'
```

### Response 200

Automatic sync configuration.

```json
{
  "autoSyncEnabled": true,
  "autoSyncFrequency": 1,
  "applied": 0
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Application or item not found in the API key's scope. |  |
| `400` | Invalid body, unknown fields, missing configuration fields, or frequency other than 1, 2 or 3. |  |
| `409` | CLIENT_HAS_ITEM_UPDATES_DISABLED: updates blocked for the application. |  |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /items/{id}/auto-sync — Get the item's automatic sync

Requires the application's API key. Connect Widget tokens are not accepted. See the automatic sync configuration guide.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X GET "https://api.malvo.io/items/3fa85f64-5717-4562-b3fc-2c963f66afa6/auto-sync" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Automatic sync configuration.

```json
{
  "autoSyncEnabled": true,
  "autoSyncFrequency": 1,
  "nextAutoSyncAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Application or item not found in the API key's scope. |  |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## PATCH /items/{id}/auto-sync — Configure the item's automatic sync

Requires the application's API key. Connect Widget tokens are not accepted. See the automatic sync configuration guide. Only changes the schedule; does not trigger an immediate refresh. Omitted fields keep their current value. Items without a valid consent wait for authorization before getting the next time slot.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `autoSyncEnabled` | `boolean` | no |  |
| `autoSyncFrequency` | `integer` | no | Values: `1`, `2`, `3`. |

### Request example

```bash
curl -X PATCH "https://api.malvo.io/items/3fa85f64-5717-4562-b3fc-2c963f66afa6/auto-sync" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "autoSyncEnabled": true,
  "autoSyncFrequency": 3
}'
```

### Response 200

Automatic sync configuration.

```json
{
  "autoSyncEnabled": true,
  "autoSyncFrequency": 1,
  "nextAutoSyncAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Application or item not found in the API key's scope. |  |
| `400` | Invalid body, unknown fields, missing configuration fields, or frequency other than 1, 2 or 3. |  |
| `409` | CLIENT_HAS_ITEM_UPDATES_DISABLED: updates blocked for the application. |  |
| `429` | `TOO_MANY_REQUESTS`: this route is in the `PATCH /items/...` family, with a limit of 20 per minute per IP. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## POST /items — Create item

Creates an Item for a Connector. Send `connectorId` and only the fields declared in `connector.credentials`: sandbox connectors may ask for user/password, while Open Finance Connectors use the identifiers or journey selections advertised by the catalog. Malvo exposes exclusively Open Finance Connectors on the operational routes; direct Connectors are not exposed. To return to your own application, provide `oauthRedirectUri`; without it, the flow uses the hosted completion page. The response carries the ephemeral URL in `connector.oauthUrl` when there is OAuth; during authorization, the Item has `status=LOGIN_IN_PROGRESS` and `executionStatus=USER_AUTHORIZATION_PENDING`.

In Brazil, the initial load fetches up to 365 days; in international Open Banking it fetches the longest history allowed by the ASPSP. Use a stable `clientUserId` and `avoidDuplicates: true` to reuse the connection without duplicating the Item.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `connectorId` | `integer` | yes | Connector id (from `GET /connectors`). |
| `parameters` | `object` | yes | Pairs required by `connector.credentials`. In Brazil, normally use CPF/CNPJ; in journeys without prior input, use `{}` unless the Connector announces a method selection. The operational routes accept only Open Finance Connectors, never credentials for direct Connectors. Names starting with `_` are reserved. |
| `clientUserId` | `string` | no | Stable identifier of the user in the integrator's system. Recommended on the compatibility and international routes for correlation and avoidDuplicates. |
| `webhookUrl` | `string (uri)` | no | Notified on this item's events (`item/created`, `item/updated`, `item/error`, `item/waiting_user_input`, `item/waiting_user_action`, `item/login_succeeded`, `transactions/*`). |
| `oauthRedirectUri` | `string (uri)` | no | Final destination after the Malvo callback. Use absolute HTTPS or a deep link with a secure scheme; Malvo appends itemId/status/message and, when the redirect came from a Connect Token, the reserved malvoFlowId. |
| `products` | `array<string>` | no | Subset announced by connector.products. Connectors may offer ACCOUNTS, TRANSACTIONS, CREDIT_CARDS, INVESTMENTS, INVESTMENTS_TRANSACTIONS, IDENTITY and LOANS; when TRANSACTIONS is requested, Malvo also internally enables PAYMENT_DATA if the Connector offers that enrichment. International Open Banking offers ACCOUNTS and TRANSACTIONS. |
| `avoidDuplicates` | `boolean` | no | If `true`, reuses an existing connection for the same institution/document; in the compatibility and international routes, uses clientUserId when there is no CPF/CNPJ yet. |

### Request example

**Direct/sandbox connector (user/password)**

```bash
curl -X POST "https://api.malvo.io/items" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectorId": 0,
  "parameters": {
    "user": "user-ok",
    "password": "password-ok"
  },
  "clientUserId": "my-user-42",
  "webhookUrl": "https://your.app/webhooks/malvo",
  "products": [
    "ACCOUNTS",
    "TRANSACTIONS"
  ]
}'
```

**Open Finance Brasil (cpf + oauthRedirectUri)**

```bash
curl -X POST "https://api.malvo.io/items" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectorId": 612,
  "parameters": {
    "cpf": "12345678901"
  },
  "oauthRedirectUri": "https://your.app/oauth/callback",
  "clientUserId": "my-user-42"
}'
```

**International Open Banking (no bank credentials)**

```bash
curl -X POST "https://api.malvo.io/items" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectorId": 742,
  "parameters": {},
  "oauthRedirectUri": "https://your.app/oauth/callback",
  "clientUserId": "my-user-42",
  "avoidDuplicates": true,
  "products": [
    "ACCOUNTS",
    "TRANSACTIONS"
  ]
}'
```

### Response 201

Item created. The body is the full Item object (schema `Item`). For regulated connectors awaiting OAuth, `status=LOGIN_IN_PROGRESS` and `executionStatus=USER_AUTHORIZATION_PENDING` until the user completes the consent.

```json
{
  "id": "a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a",
  "connector": {
    "id": 612,
    "name": "Nubank",
    "type": "PERSONAL_BANK",
    "imageUrl": "https://malvo.io/connectors/nubank.svg",
    "primaryColor": "820AD1",
    "isOpenFinance": true,
    "isSandbox": false,
    "oauth": true,
    "oauthUrl": "https://auth.example/authorize"
  },
  "status": "LOGIN_IN_PROGRESS",
  "executionStatus": "USER_AUTHORIZATION_PENDING",
  "createdAt": "2025-01-01T12:00:00.000Z",
  "updatedAt": "2025-01-01T12:00:00.000Z",
  "lastUpdatedAt": null,
  "nextAutoSyncAt": null,
  "clientUserId": "my-user-42",
  "webhookUrl": "https://your.app/webhooks/malvo",
  "products": [
    "ACCOUNTS",
    "TRANSACTIONS"
  ],
  "consentExpiresAt": null,
  "consecutiveFailedLoginAttempts": 0,
  "statusDetail": null,
  "error": null,
  "parameter": null,
  "userAction": null,
  "oauthRedirectUri": "https://your.app/oauth/callback"
}
```

### Response 200

Existing item reused when avoidDuplicates finds a match.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "connector": {
    "id": 612,
    "name": "Nubank",
    "type": "PERSONAL_BANK",
    "imageUrl": "https://malvo.io/connectors/nubank.svg",
    "primaryColor": "820AD1",
    "isOpenFinance": true,
    "isSandbox": false
  },
  "status": "CREATING",
  "executionStatus": "CREATED",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z",
  "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
  "nextAutoSyncAt": "2026-01-15T12:00:00.000Z",
  "clientUserId": "string",
  "webhookUrl": "https://your.app/callback",
  "products": [
    "string"
  ],
  "consentExpiresAt": "2026-01-15T12:00:00.000Z",
  "consecutiveFailedLoginAttempts": 0,
  "statusDetail": {
    "accounts": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "creditCards": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "transactions": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "investments": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "identity": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "paymentData": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "loans": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "investmentsTransactions": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    }
  },
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "The provided credentials are incorrect",
    "providerMessage": "Senha inválida. Você tem mais 2 tentativas.",
    "attributes": {
      "remainingAttempts": "2"
    }
  },
  "parameter": {},
  "userAction": {
    "instructions": "string",
    "attributes": {},
    "expiresAt": "2026-01-15T12:00:00.000Z"
  },
  "oauthRedirectUri": "string"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `402` | Only in Production applications; Sandbox is not charged. This route opens a new connection (or reconnects an item without a live consent), so it can answer any of the four codes. `PLAN_CONSENT_LIMIT_REACHED`: the Personal plan has reached 10 active consents; `data` carries `plan`, `limit` and `active`. Nothing was created or charged; do not reopen Connect in a loop: switch to Business or disconnect an item. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan (first only new connections stop; 15 days later, the entire production API). `BILLING_ACCESS_SUSPENDED`: open invoice; pay at `invoiceUrl` and do not retry before `Retry-After` (3600 s). `CREDITS_EXHAUSTED`: the prepaid credits have run out; top up in the dashboard, and reads keep working. Handle by `codeDescription`, not by the text. | `PLAN_CONSENT_LIMIT_REACHED`, `PLAN_ACCEPTANCE_REQUIRED`, `BILLING_ACCESS_SUSPENDED`, `CREDITS_EXHAUSTED` |
| `400` | VALIDATION_ERROR with the detail in message; no errors[]. Structured parameters can be validated beforehand with POST /connectors/{id}/validate. | `VALIDATION_ERROR` |
| `409` | Conflict. `ITEM_IS_ALREADY_UPDATING`: another request is already creating the Open Finance authorization for this item; repeat the same request after `Retry-After` (the body carries the item's current status in `data`). `ITEM_CREATION_LIMIT_EXCEEDED`: the application reached the item limit; reuse an existing item or delete unused items. | `ITEM_IS_ALREADY_UPDATING`, `ITEM_CREATION_LIMIT_EXCEEDED` |
| `500` | Internal server error — retry with backoff. | `INTERNAL_SERVER_ERROR` |
| `501` | Connector not supported (`CONNECTOR_NOT_SUPPORTED`). Only sandbox and Open Finance connectors are supported for item creation. | `CONNECTOR_NOT_SUPPORTED` |
| `503` | Open Finance unavailable (`OPEN_FINANCE_NOT_AVAILABLE`). Open Finance connectivity is temporarily unavailable for this application/environment. | `OPEN_FINANCE_NOT_AVAILABLE` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |

## GET /items/{id} — Get item

Returns the full Item object. After creating or updating, poll this endpoint (or, preferably, consume webhooks) until `status` leaves `UPDATING`/`LOGIN_IN_PROGRESS` — `LOGIN_IN_PROGRESS` can take up to 5 minutes. Deleted or unknown Items return `404` (`ITEM_NOT_FOUND`).

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Identifier (UUID) of the item. |

### Request example

```bash
curl -X GET "https://api.malvo.io/items/a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Full Item object (schema `Item`).

```json
{
  "id": "a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a",
  "connector": {
    "id": 612,
    "name": "Nubank",
    "type": "PERSONAL_BANK",
    "imageUrl": "https://malvo.io/connectors/nubank.svg",
    "primaryColor": "820AD1",
    "isOpenFinance": true,
    "isSandbox": false
  },
  "status": "UPDATED",
  "executionStatus": "SUCCESS",
  "createdAt": "2025-01-01T12:00:00.000Z",
  "updatedAt": "2025-01-02T08:00:00.000Z",
  "lastUpdatedAt": "2025-01-02T08:00:00.000Z",
  "nextAutoSyncAt": "2025-01-03T08:00:00.000Z",
  "clientUserId": "my-user-42",
  "webhookUrl": "https://your.app/webhooks/malvo",
  "products": [
    "ACCOUNTS",
    "CREDIT_CARDS",
    "TRANSACTIONS"
  ],
  "consentExpiresAt": null,
  "consecutiveFailedLoginAttempts": 0,
  "statusDetail": {
    "accounts": {
      "isUpdated": true,
      "lastUpdatedAt": "2025-01-02T08:00:00.000Z",
      "warnings": []
    },
    "creditCards": {
      "isUpdated": true,
      "lastUpdatedAt": "2025-01-02T08:00:00.000Z",
      "warnings": []
    },
    "transactions": {
      "isUpdated": false,
      "lastUpdatedAt": "2025-01-01T08:00:00.000Z",
      "warnings": [
        {
          "code": "423",
          "message": "Open Finance monthly rate limit reached for transactions",
          "providerMessage": null
        }
      ]
    },
    "investments": null,
    "identity": null,
    "paymentData": null
  },
  "error": null,
  "parameter": null,
  "userAction": null,
  "oauthRedirectUri": null
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `404` | Item unknown or deleted. | `ITEM_NOT_FOUND` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. Call with the Connect Widget `accessToken` on an unavailable account: `SERVICE_UNAVAILABLE` with the neutral message `Serviço indisponível.`; show the end user that the service is unavailable. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED`, `SERVICE_UNAVAILABLE` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## PATCH /items/{id} — Update item / renew authorization

Triggers an update of the item. All fields are optional; a `{}` body triggers a simple re-sync. Use `parameters` to send the identifiers or selections announced in `connector.credentials` and/or MFA values, `products` to adjust the set of products collected from now on, `webhookUrl` to change the webhook destination and `clientUserId` to update the link. When the update starts a new consent, the response includes the ephemeral URL in `connector.oauthUrl`.

A healthy Open Finance item reuses the current consent: the update becomes a simple re-sync and the response does **not** include `connector.oauthUrl`. For a user-triggered "reconnect" button, send `reconsent: true` — this way a new consent is issued even when the item still looks active here, which covers a consent revoked at the bank that has not been observed yet.

**Rate limit: 20 requests/min per IP — the lowest limit in the API.** This endpoint is only for **user-triggered** updates; mass/batch update flows are not allowed and are throttled (`ITEM_CREATION_LIMIT_EXCEEDED`). Periodic updates must use auto-sync. If the bank requires new authentication or MFA, the item transitions to `WAITING_USER_INPUT` until the user responds.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Identifier (UUID) of the item. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `parameters` | `object` | no | Identifiers or selections announced in `connector.credentials` and/or MFA values. On the first adoption of an imported snapshot, an omitted CPF/CNPJ can be recovered from the accounts when there is a single compatible document; ambiguous cases still require the explicit field. |
| `webhookUrl` | `string (uri)` | no | Updates the item's webhook destination. |
| `oauthRedirectUri` | `string (uri)` | no | Updates the final OAuth destination. HTTPS or a secure deep link. |
| `connectorId` | `integer` | no | Open Finance connector for adopting/reconnecting an imported snapshot; do not use it to replace a native bank connection. |
| `reconsent` | `boolean` | no | Forces a new Open Finance consent even if the item still looks healthy, returning a new `connector.oauthUrl`. Use it when the end user asks to reconnect: a consent dropped at the bank may keep reading as active here until the re-read at the data holder confirms otherwise, and without this flag the PATCH degrades to a simple re-sync and responds without an authorization URL. Ignored on sandbox/direct connectors, which do not issue consents. |
| `clientUserId` | `string` | no |  |
| `products` | `array<string>` | no | Expanding Open Finance products requires a new user authorization. |

### Request example

```bash
curl -X PATCH "https://api.malvo.io/items/a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "parameters": {
    "cpf": "12345678901"
  },
  "products": [
    "ACCOUNTS",
    "TRANSACTIONS"
  ]
}'
```

### Response 200

Item now in `UPDATING` or, when a new consent was started, in `LOGIN_IN_PROGRESS` with the ephemeral URL in `connector.oauthUrl`. The body is the full Item object (schema `Item`).

```json
{
  "id": "a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a",
  "connector": {
    "id": 612,
    "name": "Nubank",
    "type": "PERSONAL_BANK",
    "imageUrl": "https://malvo.io/connectors/nubank.svg",
    "primaryColor": "820AD1",
    "isOpenFinance": true,
    "isSandbox": false
  },
  "status": "UPDATING",
  "executionStatus": "CREATED",
  "createdAt": "2025-01-01T12:00:00.000Z",
  "updatedAt": "2025-01-02T09:00:00.000Z",
  "lastUpdatedAt": "2025-01-02T08:00:00.000Z",
  "nextAutoSyncAt": "2025-01-03T08:00:00.000Z",
  "clientUserId": "my-user-42",
  "webhookUrl": "https://your.app/webhooks/malvo",
  "products": [
    "ACCOUNTS",
    "TRANSACTIONS"
  ],
  "consentExpiresAt": null,
  "consecutiveFailedLoginAttempts": 0,
  "statusDetail": null,
  "error": null,
  "parameter": null,
  "userAction": null,
  "oauthRedirectUri": null
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | VALIDATION_ERROR with the detail in message; no errors[]. Structured parameters can be validated beforehand with POST /connectors/{id}/validate. | `VALIDATION_ERROR` |
| `404` | Item unknown or deleted. | `ITEM_NOT_FOUND` |
| `409` | Conflict. `ITEM_IS_ALREADY_UPDATING`: another request is already updating this item's Open Finance connection; repeat the same request after `Retry-After`, without creating a new item or asking for reconnection. The body carries `data.status`, `data.executionStatus`, `data.lastUpdatedAt` and `data.retryAfterSeconds`; the `item/updated` and `item/error` webhooks notify when the update finishes. `CLIENT_HAS_ITEM_UPDATES_DISABLED`: updates blocked for the application; retrying does not fix it, contact support. | `ITEM_IS_ALREADY_UPDATING`, `CLIENT_HAS_ITEM_UPDATES_DISABLED` |
| `429` | `TOO_MANY_REQUESTS`: this route is in the `PATCH /items/...` family, with a limit of 20 per minute per IP. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Only in Production applications; Sandbox is not charged. This route opens a new connection (or reconnects an item without a live consent), so it can answer any of the four codes. `PLAN_CONSENT_LIMIT_REACHED`: the Personal plan has reached 10 active consents; `data` carries `plan`, `limit` and `active`. Nothing was created or charged; do not reopen Connect in a loop: switch to Business or disconnect an item. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan (first only new connections stop; 15 days later, the entire production API). `BILLING_ACCESS_SUSPENDED`: open invoice; pay at `invoiceUrl` and do not retry before `Retry-After` (3600 s). `CREDITS_EXHAUSTED`: the prepaid credits have run out; top up in the dashboard, and reads keep working. Handle by `codeDescription`, not by the text. | `PLAN_CONSENT_LIMIT_REACHED`, `PLAN_ACCEPTANCE_REQUIRED`, `BILLING_ACCESS_SUSPENDED`, `CREDITS_EXHAUSTED` |

## DELETE /items/{id} — Delete item / revoke consent

Removes the item and revokes the corresponding Open Finance consent. After deletion, `GET /items/{id}` returns `404` and **all linked data (accounts, transactions, etc.) becomes permanently inaccessible through the API**.

**LGPD / Open Finance (mandatory):** integrators must always expose a "Disconnect bank / Revoke consent" action that calls this endpoint, always available to the user, for compliance with Open Banking regulation. The user can still revoke the consent record separately on the bank's side.

**Asynchronous revocation:** if the provider refuses the revocation at that moment, the deletion completes anyway (`204`, with the `item/deleted` webhook) and the revocation stays pending, with automatic retries until the provider confirms. In that interval the consent shows status `REVOCATION_PENDING` in `GET /consents/{id}`; when the provider confirms, `REVOKED`.

**Retries exhausted:** the retries follow the interval of 1 min, 5 min, 15 min, 1 h, 6 h, 12 h and 24 h (about 43 hours in total). If the provider still refuses after the last one, automatic retries stop and the revocation is handed over to the Malvo team. The item stays deleted and the consent stays `REVOCATION_PENDING`, without collecting data, until the revocation is confirmed; it does not go back to `AUTHORISED`.

**`503 ITEM_DELETION_TEMPORARILY_UNAVAILABLE`:** Malvo could not record the deletion. Nothing was removed; repeat the same `DELETE` after the interval in the `Retry-After` header (seconds). This route stays accepted even when the account is overdue or has not accepted the plan, so the user can always revoke.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Identifier (UUID) of the item. |

### Request example

```bash
curl -X DELETE "https://api.malvo.io/items/a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 204

Item deleted successfully. No content.

No response body.

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `404` | Item unknown or already deleted. | `ITEM_NOT_FOUND` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `500` | Failed to disconnect/purge. Do not consider it deleted before the 204. |  |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `503` | `ITEM_DELETION_TEMPORARILY_UNAVAILABLE`: Malvo could not record the deletion. Nothing was removed; repeat the same `DELETE` after `Retry-After` seconds. | `ITEM_DELETION_TEMPORARILY_UNAVAILABLE` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |

## PATCH /items/{id}/disable-auto-sync — Disable the item's auto-sync

Disables automatic updates for this Item. The Item and the data already persisted remain available; `nextAutoSyncAt` becomes `null`. Manual updates remain available.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Identifier (UUID) of the item. |

### Request example

```bash
curl -X PATCH "https://api.malvo.io/items/a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a/disable-auto-sync" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Auto-sync disabled. Returns the updated Item with `nextAutoSyncAt=null`.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "connector": {
    "id": 612,
    "name": "Nubank",
    "type": "PERSONAL_BANK",
    "imageUrl": "https://malvo.io/connectors/nubank.svg",
    "primaryColor": "820AD1",
    "isOpenFinance": true,
    "isSandbox": false
  },
  "status": "CREATING",
  "executionStatus": "CREATED",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z",
  "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
  "nextAutoSyncAt": "2026-01-15T12:00:00.000Z",
  "clientUserId": "string",
  "webhookUrl": "https://your.app/callback",
  "products": [
    "string"
  ],
  "consentExpiresAt": "2026-01-15T12:00:00.000Z",
  "consecutiveFailedLoginAttempts": 0,
  "statusDetail": {
    "accounts": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "creditCards": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "transactions": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "investments": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "identity": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "paymentData": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "loans": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "investmentsTransactions": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    }
  },
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "The provided credentials are incorrect",
    "providerMessage": "Senha inválida. Você tem mais 2 tentativas.",
    "attributes": {
      "remainingAttempts": "2"
    }
  },
  "parameter": {},
  "userAction": {
    "instructions": "string",
    "attributes": {},
    "expiresAt": "2026-01-15T12:00:00.000Z"
  },
  "oauthRedirectUri": "string"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `404` | Item unknown or deleted. | `ITEM_NOT_FOUND` |
| `502` | Open Finance did not confirm the deactivation; try again with backoff. | `ITEM_NOT_FOUND` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: this route is in the `PATCH /items/...` family, with a limit of 20 per minute per IP. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## POST /items/{id}/refresh — Simple item refresh

Triggers a re-sync without changing credentials. Empty body. In Brazilian Open Finance, the run always evaluates the current transaction window (approximately the last 7 days) and queries the provider immediately as long as there is capacity in the daily bucket for that route and resource. There is no interval between allowed calls: with a capacity of 10 calls/day, calls 1 to 10 can be consecutive and only the 11th is blocked until the Brazilian day rolls over. The counter is independent of the auto-sync configuration, although auto-sync and manual refresh share the capacity actually consumed in Open Finance. The absolute monthly quota and the institution's cooldown still apply; when the daily bucket is exhausted, it keeps the last collected value. Does not answer `409` for a sync in progress: repeated calls are merged into a single run; the `409` here is only `ITEM_NEEDS_RECONSENT` or `CLIENT_HAS_ITEM_UPDATES_DISABLED`. Prefer this endpoint (or `PATCH`) over creating a new item — new items consume Open Finance network quota.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Identifier (UUID) of the item. |

### Request body

Schema: `object`. See the request example.

### Request example

```bash
curl -X POST "https://api.malvo.io/items/a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a/refresh" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Response 200

Item now in `UPDATING`. The body is the full Item object (schema `Item`).

```json
{
  "id": "a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a",
  "connector": {
    "id": 612,
    "name": "Nubank",
    "type": "PERSONAL_BANK",
    "imageUrl": "https://malvo.io/connectors/nubank.svg",
    "primaryColor": "820AD1",
    "isOpenFinance": true,
    "isSandbox": false
  },
  "status": "UPDATING",
  "executionStatus": "CREATED",
  "createdAt": "2025-01-01T12:00:00.000Z",
  "updatedAt": "2025-01-02T09:30:00.000Z",
  "lastUpdatedAt": "2025-01-02T08:00:00.000Z",
  "nextAutoSyncAt": "2025-01-03T08:00:00.000Z",
  "clientUserId": "my-user-42",
  "webhookUrl": "https://your.app/webhooks/malvo",
  "products": [
    "ACCOUNTS",
    "CREDIT_CARDS",
    "TRANSACTIONS"
  ],
  "consentExpiresAt": null,
  "consecutiveFailedLoginAttempts": 0,
  "statusDetail": null,
  "error": null,
  "parameter": null,
  "userAction": null,
  "oauthRedirectUri": null
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `409` | Conflict. Refresh never responds 409 because of a sync in progress: repeated calls are merged into a single run. `ITEM_NEEDS_RECONSENT`: the consent is not authorized; reconnect with `PATCH /items/{id}` and `{"reconsent": true}`. `CLIENT_HAS_ITEM_UPDATES_DISABLED`: updates blocked for the application; contact support. | `ITEM_NEEDS_RECONSENT`, `CLIENT_HAS_ITEM_UPDATES_DISABLED` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## POST /items/{id}/mfa — Send MFA token

Sends a two-factor MFA token. Used when `status = WAITING_USER_INPUT` / `executionStatus = WAITING_USER_INPUT`; the item's `parameter` field describes the expected input. On success, the execution resumes (`LOGIN_MFA_IN_PROGRESS`). A wrong/expired token leads to the final `executionStatus` `INVALID_CREDENTIALS_MFA`.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Identifier (UUID) of the item. |

### Request body

Schema: `ItemMfa`. See the request example.

### Request example

```bash
curl -X POST "https://api.malvo.io/items/a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a/mfa" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "parameters": {
    "token": "123456"
  }
}'
```

### Response 200

Execution resumed (`LOGIN_MFA_IN_PROGRESS`). The body is the full Item object (schema `Item`).

```json
{
  "id": "a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a",
  "connector": {
    "id": 612,
    "name": "Nubank",
    "type": "PERSONAL_BANK",
    "imageUrl": "https://malvo.io/connectors/nubank.svg",
    "primaryColor": "820AD1",
    "isOpenFinance": true,
    "isSandbox": false
  },
  "status": "UPDATING",
  "executionStatus": "LOGIN_MFA_IN_PROGRESS",
  "createdAt": "2025-01-01T12:00:00.000Z",
  "updatedAt": "2025-01-01T12:01:30.000Z",
  "lastUpdatedAt": null,
  "nextAutoSyncAt": null,
  "clientUserId": "my-user-42",
  "webhookUrl": "https://your.app/webhooks/malvo",
  "products": [
    "ACCOUNTS",
    "TRANSACTIONS"
  ],
  "consentExpiresAt": null,
  "consecutiveFailedLoginAttempts": 0,
  "statusDetail": null,
  "error": null,
  "parameter": null,
  "userAction": null,
  "oauthRedirectUri": null
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | The item is not waiting for user input. |  |
| `404` | Item unknown. | `ITEM_NOT_FOUND` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## POST /items/{id}/sandbox/close-bill — Advances the bill closing in the local sandbox

SANDBOX application and local connector 0–99 only. Schedules a sync; wait for item/updated. Does not close bills of real banks.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X POST "https://api.malvo.io/items/3fa85f64-5717-4562-b3fc-2c963f66afa6/sandbox/close-bill" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Advance completed and sync queued.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "connector": {
    "id": 612,
    "name": "Nubank",
    "type": "PERSONAL_BANK",
    "imageUrl": "https://malvo.io/connectors/nubank.svg",
    "primaryColor": "820AD1",
    "isOpenFinance": true,
    "isSandbox": false
  },
  "status": "CREATING",
  "executionStatus": "CREATED",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z",
  "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
  "nextAutoSyncAt": "2026-01-15T12:00:00.000Z",
  "clientUserId": "string",
  "webhookUrl": "https://your.app/callback",
  "products": [
    "string"
  ],
  "consentExpiresAt": "2026-01-15T12:00:00.000Z",
  "consecutiveFailedLoginAttempts": 0,
  "statusDetail": {
    "accounts": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "creditCards": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "transactions": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "investments": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "identity": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "paymentData": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "loans": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    },
    "investmentsTransactions": {
      "isUpdated": true,
      "lastUpdatedAt": "2026-01-15T12:00:00.000Z",
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "providerMessage": "string"
        }
      ]
    }
  },
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "The provided credentials are incorrect",
    "providerMessage": "Senha inválida. Você tem mais 2 tentativas.",
    "attributes": {
      "remainingAttempts": "2"
    }
  },
  "parameter": {},
  "userAction": {
    "instructions": "string",
    "attributes": {},
    "expiresAt": "2026-01-15T12:00:00.000Z"
  },
  "oauthRedirectUri": "string"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | ITEM_NOT_SANDBOX. |  |
| `403` | SANDBOX_ONLY or invalid authentication. Also: `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not fix it. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Item does not exist. |  |
| `409` | CLIENT_HAS_ITEM_UPDATES_DISABLED or SANDBOX_CLOSE_BILL_CONFLICT; in the latter, Retry-After: 1. |  |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
