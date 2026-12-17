# Malvo — Account alerts

> Generated from `openapi/account-alerts.json` by `scripts/generate_reference.py`. Do not edit by hand.

Simple webhook alert rules evaluated during sync: available balance below a threshold, and a posted credit or debit above a threshold. Independent of Financial Intelligence. Feature available on request; when not enabled, the routes respond 404. The application and the team come from the API key (or the dashboard session) and never from the body. See the guide at /guides/account-alerts.

- Base URL: `https://api.malvo.io`
- Authentication: exchange `clientId` and `clientSecret` for an `apiKey` in `POST /auth` and send it in the `X-API-KEY` header (2-hour TTL). Do this on the server only.
- Format: JSON (`Content-Type: application/json`).
- Errors: `GlobalErrorResponse` envelope (`code`, `message`, `codeDescription`). See [the overview](../overview.md).

## Operations

- `GET /account-alert-rules` — Lists the application's rules
- `POST /account-alert-rules` — Creates a rule
- `GET /account-alert-rules/{id}` — Reads a rule
- `PATCH /account-alert-rules/{id}` — Changes threshold and/or state
- `DELETE /account-alert-rules/{id}` — Deletes a rule

## GET /account-alert-rules — Lists the application's rules

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `itemId` | query | `string (uuid)` | no |  |
| `accountId` | query | `string (uuid)` | no |  |
| `type` | query | `AccountAlertRuleType` | no | Values: `balance_below`, `credit_above`, `debit_above`. |
| `enabled` | query | `string` | no | Values: `true`, `false`. |
| `page` | query | `integer` | no | Default: `1`. |
| `pageSize` | query | `integer` | no | Default: `20`. |

### Request example

```bash
curl -X GET "https://api.malvo.io/account-alert-rules" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Page of rules, newest first.

```json
{
  "total": 2,
  "totalPages": 1,
  "page": 1,
  "results": [
    {
      "id": "5b7c1f0e-3a52-4c1d-9a2e-8b4f6d1e2a90",
      "type": "balance_below",
      "scope": "account",
      "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
      "accountId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "thresholdCents": 10000,
      "enabled": true,
      "createdAt": "2026-10-18T12:00:00Z",
      "updatedAt": "2026-10-18T12:00:00Z"
    },
    {
      "id": "9d1f0c2b-6e8a-4f3d-8b7c-2a1e0d9c8b77",
      "type": "debit_above",
      "scope": "item",
      "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
      "accountId": null,
      "thresholdCents": 500000,
      "enabled": true,
      "createdAt": "2026-10-18T12:00:00Z",
      "updatedAt": "2026-10-18T12:00:00Z"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid body, filter or limit. | `VALIDATION_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |

## POST /account-alert-rules — Creates a rule

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | `AccountAlertRuleType` | yes | balance_below: available balance strictly lower than the threshold. credit_above / debit_above: posted credit or debit strictly greater than the threshold. Values: `balance_below`, `credit_above`, `debit_above`. |
| `scope` | `AccountAlertScope` | yes | account: one BRL bank account. item: each BRL bank account of the item, evaluated separately (accounts are not summed). Values: `account`, `item`. |
| `itemId` | `string (uuid)` | no | Required in the item scope; forbidden in the account scope. |
| `accountId` | `string (uuid)` | no | Required in the account scope; forbidden in the item scope. |
| `thresholdCents` | `integer (int64)` | yes | Threshold in BRL cents. Integer from 0 to 99999999999999 (safe ceiling for JavaScript). Text, fractions or exponents are rejected. |
| `enabled` | `boolean` | no | Default: `true`. |

### Request example

**account**

```bash
curl -X POST "https://api.malvo.io/account-alert-rules" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "type": "balance_below",
  "scope": "account",
  "accountId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "thresholdCents": 10000
}'
```

**item**

```bash
curl -X POST "https://api.malvo.io/account-alert-rules" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "type": "debit_above",
  "scope": "item",
  "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
  "thresholdCents": 500000,
  "enabled": true
}'
```

### Response 201

Rule created.

```json
{
  "id": "5b7c1f0e-3a52-4c1d-9a2e-8b4f6d1e2a90",
  "type": "balance_below",
  "scope": "account",
  "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
  "accountId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "thresholdCents": 10000,
  "enabled": true,
  "createdAt": "2026-10-18T12:00:00Z",
  "updatedAt": "2026-10-18T12:00:00Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid body, filter or limit. | `VALIDATION_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Item or account does not exist or belongs to another application. | `ACCOUNT_ALERT_TARGET_NOT_FOUND` |
| `422` | Account that is not a BRL bank account (`ACCOUNT_ALERT_TARGET_UNSUPPORTED`) or ineligible source (`ACCOUNT_ALERT_SOURCE_UNAUTHORIZED`): consent missing, not authorized, expired, from another application, or without the balance permission (`balance_below`) or transactions permission (`credit_above`, `debit_above`). | `ACCOUNT_ALERT_TARGET_UNSUPPORTED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |

## GET /account-alert-rules/{id} — Reads a rule

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X GET "https://api.malvo.io/account-alert-rules/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Rule.

```json
{
  "id": "5b7c1f0e-3a52-4c1d-9a2e-8b4f6d1e2a90",
  "type": "balance_below",
  "scope": "account",
  "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
  "accountId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "thresholdCents": 10000,
  "enabled": true,
  "createdAt": "2026-10-18T12:00:00Z",
  "updatedAt": "2026-10-18T12:00:00Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Rule does not exist or belongs to another application. | `NOT_FOUND` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |

## PATCH /account-alert-rules/{id} — Changes threshold and/or state

Only `thresholdCents` and `enabled` change. To change the type, scope or target, delete the rule and create another one. Disabling cancels pending deliveries. Re-enabling does not resend or re-evaluate the past: the same transaction or the same balance position never generates a second event for the rule.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `thresholdCents` | `integer (int64)` | no | Threshold in BRL cents. Integer from 0 to 99999999999999 (safe ceiling for JavaScript). Text, fractions or exponents are rejected. |
| `enabled` | `boolean` | no |  |

### Request example

```bash
curl -X PATCH "https://api.malvo.io/account-alert-rules/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "thresholdCents": 20000,
  "enabled": false
}'
```

### Response 200

Rule updated.

```json
{
  "id": "5b7c1f0e-3a52-4c1d-9a2e-8b4f6d1e2a90",
  "type": "balance_below",
  "scope": "account",
  "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
  "accountId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "thresholdCents": 20000,
  "enabled": false,
  "createdAt": "2026-10-18T12:00:00Z",
  "updatedAt": "2026-10-18T13:00:00Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid body, filter or limit. | `VALIDATION_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Rule does not exist or belongs to another application. | `NOT_FOUND` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |

## DELETE /account-alert-rules/{id} — Deletes a rule

Cancels the rule's pending deliveries. In the dashboard, deletion requires the security confirmation (`X-Action-Token`).

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X DELETE "https://api.malvo.io/account-alert-rules/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 204

Rule deleted.

No response body.

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Rule does not exist or belongs to another application. | `NOT_FOUND` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
