# Malvo — Ownership verification

> Generated from `openapi/account-verifications.json` by `scripts/generate_reference.py`. Do not edit by hand.

Coming soon. Available on request; until it is enabled for your application, POST /account-verifications responds 403 FEATURE_NOT_ENABLED. Single use, 30-minute TTL and minimal result kept for 30 days. It does not represent a payment authorization. Sandbox does not access real institutions; the real catalog requires a Production application with current access. Execution errors are not a mismatch. Webhook only for completed, always signed by the existing mechanism; failures/expirations are queried via GET.

- Base URL: `https://api.malvo.io`
- Authentication: exchange `clientId` and `clientSecret` for an `apiKey` in `POST /auth` and send it in the `X-API-KEY` header (2-hour TTL). Do this on the server only.
- Format: JSON (`Content-Type: application/json`).
- Errors: `GlobalErrorResponse` envelope (`code`, `message`, `codeDescription`). See [the overview](../overview.md).

## Operations

- `POST /account-verifications` — Creates an isolated single-use verification
- `GET /account-verifications/{id}` — Reads the minimal result with the application's API key
- `GET /connect/api/account-verifications/{id}` — Dedicated session, without a bank result
- `POST /connect/api/account-verifications/{id}/consent` — Creates a specific authorization, receiving the document again

## POST /account-verifications — Creates an isolated single-use verification

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `Idempotency-Key` | header | `string` | yes |  |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `document` | `string` | yes | CPF or CNPJ expected; preserves CNPJ letters. |
| `bankCode` | `string` | yes |  |
| `branch` | `string` | yes |  |
| `account` | `string` | yes |  |
| `accountDigit` | `string` | no |  |
| `expectedName` | `string` | no |  |

### Request example

```bash
curl -X POST "https://api.malvo.io/account-verifications" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "document": "12345678900",
  "bankCode": "001",
  "branch": "0001",
  "account": "00000123",
  "accountDigit": "4",
  "expectedName": "Maria Exemplo"
}'
```

### Response 201

New journey, with a dedicated token and Connect link.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "awaiting_consent",
  "expiresAt": "2026-01-15T12:00:00.000Z",
  "revocationStatus": "not_required",
  "errorCode": "consent_creation_unknown",
  "result": {
    "overallResult": "match",
    "checks": {
      "bank": {
        "result": "match",
        "reason": "equal"
      },
      "branch": {
        "result": "match",
        "reason": "equal"
      },
      "account": {
        "result": "match",
        "reason": "equal"
      },
      "document": {
        "result": "match",
        "reason": "equal"
      },
      "name": {
        "result": "match",
        "reason": "normalized_equal"
      }
    },
    "maskedHolderName": "M*** E***"
  },
  "connectUrl": "https://your.app/callback",
  "connectToken": "string"
}
```

### Response 200

Replay within the validity period, without extending expiration.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "awaiting_consent",
  "expiresAt": "2026-01-15T12:00:00.000Z",
  "revocationStatus": "not_required",
  "errorCode": "consent_creation_unknown",
  "result": {
    "overallResult": "match",
    "checks": {
      "bank": {
        "result": "match",
        "reason": "equal"
      },
      "branch": {
        "result": "match",
        "reason": "equal"
      },
      "account": {
        "result": "match",
        "reason": "equal"
      },
      "document": {
        "result": "match",
        "reason": "equal"
      },
      "name": {
        "result": "match",
        "reason": "normalized_equal"
      }
    },
    "maskedHolderName": "M*** E***"
  },
  "connectUrl": "https://your.app/callback",
  "connectToken": "string"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | VALIDATION_ERROR | `string` |
| `403` | FEATURE_NOT_ENABLED or application unavailable. Also: `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one in `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying will not help. `ACCOUNT_CLOSED`: the account has been closed. `PRODUCTION_COMPLIANCE_REQUIRED`: production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `409` | IDEMPOTENCY_KEY_CONFLICT or IDEMPOTENCY_KEY_EXPIRED; does not create a new journey. | `string` |
| `503` | `ACCOUNT_VERIFICATION_BILLING_UNAVAILABLE`: verification is not available for this account's billing. | `ACCOUNT_VERIFICATION_BILLING_UNAVAILABLE` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |

## GET /account-verifications/{id} — Reads the minimal result with the application's API key

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X GET "https://api.malvo.io/account-verifications/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Minimal result; the token and expected data are not returned.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "awaiting_consent",
  "expiresAt": "2026-01-15T12:00:00.000Z",
  "revocationStatus": "not_required",
  "errorCode": "consent_creation_unknown",
  "result": {
    "overallResult": "match",
    "checks": {
      "bank": {
        "result": "match",
        "reason": "equal"
      },
      "branch": {
        "result": "match",
        "reason": "equal"
      },
      "account": {
        "result": "match",
        "reason": "equal"
      },
      "document": {
        "result": "match",
        "reason": "equal"
      },
      "name": {
        "result": "match",
        "reason": "normalized_equal"
      }
    },
    "maskedHolderName": "M*** E***"
  },
  "connectUrl": "https://your.app/callback",
  "connectToken": "string"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `403` | Widget cannot read results; feature or application unavailable. Also: `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not fix it. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | NOT_FOUND, including for another application/team. | `string` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |

## GET /connect/api/account-verifications/{id} — Dedicated session, without a bank result

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X GET "https://api.malvo.io/connect/api/account-verifications/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

id, status, expiresAt, subjectType and allowed catalog; no result.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "awaiting_consent",
  "expiresAt": "2026-01-15T12:00:00.000Z",
  "subjectType": "personal",
  "connectors": [
    {}
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | Token invalid, expired, or bound to another verification. | `string` |
| `403` | Feature or access unavailable. | `string` |

## POST /connect/api/account-verifications/{id}/consent — Creates a specific authorization, receiving the document again

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `connectorId` | `integer` | yes |  |
| `document` | `string` | yes |  |
| `representativeCpf` | `string` | no | Required for legal entities (PJ); the representative's CPF, used only when creating the consent. |

### Request example

```bash
curl -X POST "https://api.malvo.io/connect/api/account-verifications/3fa85f64-5717-4562-b3fc-2c963f66afa6/consent" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectorId": 0,
  "document": "string",
  "representativeCpf": "string"
}'
```

### Response 201

Authorization URL not persisted; open it once. The actual status is confirmed by Malvo after the bank redirects back.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "authorizationUrl": "https://your.app/callback"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid/expired input, institution or subject. | `string` |
| `401` | Invalid or expired token. | `string` |
| `403` | Access unavailable. | `string` |
| `409` | Authorization already reserved/created; it was not repeated. | `string` |
| `502` | Creation unavailable or with an unknown result; do not retry this verification. | `string` |
