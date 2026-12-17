# Malvo Contadores API

> Generated from `openapi/contadores-v1.json` by `scripts/generate_reference.py`. Do not edit by hand.

Read API for the accounting firm. Only accepts an application token from the CONTADORES product (POST /auth with the app's clientId and clientSecret). Each client appears with the rules of the policy they approved: the same transactions, the same masked description and the same balance the firm sees on screen. Hidden transactions, the client's rules and counts of hidden items never go out. Card bills, investments, loans and registration data only go out when the client checks the type in the policy; an unchecked type answers the same empty list as a client that does not have the data. Every read of a client's data is recorded in the client's Activity. Test environment: the token of a CONTADORES application with environment=SANDBOX reads a fictitious portfolio, generated in memory and the same on every call on the same day. It has 4 clients: released period (the previous month), no released period (empty lists), with hidden transactions and masked descriptions (with no sign of them in the output) and paused (status PAUSED; what was already released stays readable, as in production). The revoked client 5a0d0000-0000-4000-8000-000000000404 does not appear in the list and answers 404, as in production. The SANDBOX token never sees real clients and does not generate an event in Activity. Responses have the same keys as production. Writes (only with API writes enabled; when disabled, the routes answer 404): client portfolio, invitations, period requests, exports, templates, account mapping and schedules, with per-application scopes (x-required-scopes), Idempotency-Key on writes and Cache-Control: no-store on write responses.

- Base URL: `https://api.malvo.io`
- Authentication: exchange `clientId` and `clientSecret` for an `apiKey` in `POST /auth` and send it in the `X-API-KEY` header (2-hour TTL). Do this on the server only.
- Format: JSON (`Content-Type: application/json`).
- Errors: `GlobalErrorResponse` envelope (`code`, `message`, `codeDescription`). See [the overview](../overview.md).

## Operations

- `GET /contadores/v1/clients` — Lists the portfolio the application reads, with the status of each access
- `POST /contadores/v1/clients` — Registers a client and, if requested, sends the invitation
- `GET /contadores/v1/clients/{id}/transactions` — Transactions from the released periods, with the client's rules applied
- `GET /contadores/v1/clients/{id}/balances` — Balances calculated from the slice
- `GET /contadores/v1/clients/{id}/fiscal-documents` — Fiscal documents, when the client includes fiscal data in the release
- `GET /contadores/v1/clients/{id}/credit-card-bills` — Card bills in the date range
- `GET /contadores/v1/clients/{id}/investments` — Investments
- `GET /contadores/v1/clients/{id}/loans` — Loans and financing
- `GET /contadores/v1/clients/{id}/identity` — Registration data
- `GET /contadores/v1/exports` — The files generated on the platform
- `POST /contadores/v1/exports` — Generates exports for one or more clients
- `POST /contadores/v1/sandbox/events` — Fires a fictitious contadores.period.released (Test environment only)
- `GET /contadores/v1/clients/{id}` — One client, with the link status and the open invitation
- `PATCH /contadores/v1/clients/{id}` — Edits the client's name, contact, email and phone
- `POST /contadores/v1/clients/{id}/invitations` — Sends or resends the client's invitation
- `DELETE /contadores/v1/clients/{id}/invitations/current` — Cancels the client's open invitation
- `POST /contadores/v1/clients/{id}/period-requests` — Asks the client to release a period
- `GET /contadores/v1/clients/{id}/period-requests` — Client's period requests
- `GET /contadores/v1/period-requests` — Period requests across the application's entire portfolio
- `GET /contadores/v1/clients/{id}/releases` — The client's released periods
- `POST /contadores/v1/clients/{id}/archive` — Archives the client
- `POST /contadores/v1/clients/{id}/restore` — Restores the client
- `GET /contadores/v1/exports/{id}` — Status of an export
- `GET /contadores/v1/exports/{id}/download` — Downloads the file of an export
- `GET /contadores/v1/export-templates` — The firm's export templates
- `POST /contadores/v1/export-templates` — Creates an export template
- `PATCH /contadores/v1/export-templates/{id}` — Edits an export template
- `DELETE /contadores/v1/export-templates/{id}` — Deletes an export template
- `GET /contadores/v1/clients/{id}/account-mapping` — Client's account mapping
- `PUT /contadores/v1/clients/{id}/account-mapping` — Replaces the client's account mapping
- `GET /contadores/v1/clients/{id}/account-mapping/pending` — What is missing in the account mapping
- `GET /contadores/v1/export-schedules` — This application's export schedules
- `POST /contadores/v1/export-schedules` — Creates an export schedule
- `PATCH /contadores/v1/export-schedules/{id}` — Edits an export schedule
- `DELETE /contadores/v1/export-schedules/{id}` — Deletes an export schedule
- `GET /contadores/v1/clients/{id}/fiscal-status` — State of the client's tax document capture
- `GET /contadores/v1/clients/{id}/fiscal-summary` — Client's monthly tax summary
- `GET /contadores/v1/audit-trail` — Accounting firm's audit trail
- `GET /contadores/v1/notifications` — Accounting firm notifications
- `GET /contadores/v1/plan` — Accounting firm's plan

## GET /contadores/v1/clients — Lists the portfolio the application reads, with the status of each access

Only clients with an active V2 link and a policy not under review. This listing does not create an event in the client's Activity.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `include` | query | `string` | no | pending: includes clients that do not have an account yet (invited or not), and each row gains linkStatus. Without the parameter, the response is the usual one, byte for byte. Only exists with API writes enabled; when disabled, the route responds 404. Values: `pending`. |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

The application's clients. With include=pending, the rows follow PendingClientRow.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "legalName": "string",
      "cnpj": "string",
      "accessStatus": "PENDING_SETUP"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid parameter (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired, even with the apiKey still valid (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID): generate another one with POST /auth and retry. Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |

## POST /contadores/v1/clients — Registers a client and, if requested, sends the invitation

Scope contadores.clients.write. sendInvite:true sends the V2 invitation by email and returns the link in invitation.inviteUrl; for that, the application also needs contadores.invites.send. Without that scope, the client is created and invitation comes back null. A CNPJ the accounting firm already has, visible or not, responds 409 CLIENT_CNPJ_UNAVAILABLE without an id. Limit: 500 new clients per firm per day (CLIENT_CREATE_RATE_LIMITED). Invitation limits: 1 per client every 10 min, 5 per client per day and 200 per firm per day (INVITE_RATE_LIMITED). Creates an entry in the client's Activity with applicationId, applicationName and keyId. Only exists with API writes enabled; when disabled, the route responds 404. In the Test environment (SANDBOX) the write is a stateless echo: it requires the same scopes and the Idempotency-Key, returns the production response with fictitious data, does not store the client or the invitation, and does not send email.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `legalName` | `string` | yes |  |
| `cnpj` | `string` | yes | 14 digits, with or without punctuation. |
| `contactName` | `string` | yes |  |
| `contactEmail` | `string (email)` | yes |  |
| `contactPhone` | `string` | no |  |
| `sendInvite` | `boolean` | no | Default: `false`. |

### Request example

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "legalName": "Mercado Novo LTDA",
  "cnpj": "11222333000100",
  "contactName": "Bia",
  "contactEmail": "bia@example.com",
  "sendInvite": true
}'
```

### Response 201

Client created.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legalName": "string",
  "cnpj": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string",
  "linkStatus": "NOT_INVITED",
  "invitation": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "expiresAt": "2026-01-15T12:00:00.000Z",
    "inviteUrl": "https://your.app/callback"
  },
  "createdAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid body or unknown field (VALIDATION_ERROR). Idempotency-Key missing (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `409` | CNPJ already registered at the firm (CLIENT_CNPJ_UNAVAILABLE, no id), trial company limit (ACCOUNTING_TRIAL_COMPANY_LIMIT_REACHED) or a request with the same key in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | The contact's email bounced or received a spam complaint (CONTACT_EMAIL_UNDELIVERABLE), or the Idempotency-Key was already used with a different body (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | New client limit (CLIENT_CREATE_RATE_LIMITED) or invitation limit (INVITE_RATE_LIMITED). | `string` |

## GET /contadores/v1/clients/{id}/transactions — Transactions from the released periods, with the client's rules applied

Period with no release: 200 with an empty list. detail=summary in the policy: description comes back empty. detail=aggregate: results empty, only totals.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Client id (accounting_clients.id). |
| `from` | query | `string (date)` | no | Start (YYYY-MM-DD). Default: 90 days before to. |
| `to` | query | `string (date)` | no | End, inclusive (YYYY-MM-DD). Default: today (UTC). Maximum window: 366 days. |
| `accountId` | query | `string (uuid)` | no | Filters by account. |
| `type` | query | `string` | no | CREDIT or DEBIT. Values: `CREDIT`, `DEBIT`. |
| `page` | query | `integer` | no | Page (1..). Default: `1`. |
| `pageSize` | query | `integer` | no | Items per page. |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/transactions" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Page of transactions.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "date": "2026-01-15",
      "description": "string",
      "amount": 0,
      "type": "CREDIT",
      "currencyCode": "string",
      "category": "string",
      "status": "POSTED"
    }
  ],
  "page": 0,
  "totals": {
    "count": 0,
    "credits": 0,
    "debits": 0,
    "net": 0
  },
  "from": "2026-01-15",
  "to": "2026-01-15"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid parameter (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired, even with the apiKey still valid (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID): generate another one with POST /auth and retry. Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the app's list, archived, revoked, without a V2 link or with a policy under review. All get the same response (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/balances — Balances calculated from the slice

Always derived from the visible transactions (the same value as on the accounting firm's screen), whatever the policy's balance mode.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Client id (accounting_clients.id). |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/balances" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Visible accounts and their balances.

```json
{
  "results": [
    {
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "string",
      "name": "string",
      "number": "string",
      "currencyCode": "string",
      "balance": 0
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid parameter (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired, even with the apiKey still valid (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID): generate another one with POST /auth and retry. Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the app's list, archived, revoked, without a V2 link or with a policy under review. All get the same response (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/fiscal-documents — Fiscal documents, when the client includes fiscal data in the release

Without the fiscal feature in the policy or without active fiscal capture: 200 with an empty list.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Client id (accounting_clients.id). |
| `from` | query | `string (date)` | no | Start (YYYY-MM-DD). Default: 90 days before to. |
| `to` | query | `string (date)` | no | End, inclusive (YYYY-MM-DD). Default: today (UTC). Maximum window: 366 days. |
| `type` | query | `string` | no | Document type. Values: `NFe`, `CTe`, `NFSe`, `MDFe`. |
| `cursor` | query | `string` | no | Cursor for the next page. |
| `limit` | query | `integer` | no | Items per page. |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/fiscal-documents" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Fiscal documents.

```json
{
  "results": [
    {
      "accessKey": "string",
      "documentType": "string",
      "number": "string",
      "series": "string",
      "issuedAt": "2026-01-15T12:00:00.000Z",
      "issuerTaxId": "string",
      "issuerName": "string",
      "totalAmount": 0,
      "situation": "string",
      "cancelled": true
    }
  ],
  "nextCursor": "string"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `503` | Tax data source unavailable (FISCAL_UNAVAILABLE). | `string` |
| `400` | Invalid parameter (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired, even with the apiKey still valid (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID): generate another one with POST /auth and retry. Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the app's list, archived, revoked, without a V2 link or with a policy under review. All get the same response (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/credit-card-bills — Card bills in the date range

Only when the client shares cards. Bills of the cards visible to the accounting firm that are due in the released period (or in the policy period, in continuous mode). Only id, card, due date and currency: no amounts go out.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Client id (accounting_clients.id). |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/credit-card-bills" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Bills with visible purchases.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "dueDate": "2026-01-15T12:00:00.000Z",
      "currencyCode": "string"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid parameter (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired, even with the apiKey still valid (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID): generate another one with POST /auth and retry. Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the app's list, archived, revoked, without a V2 link or with a policy under review. All get the same response (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/investments — Investments

Only when the client shares investments. Positions from the connections with an account visible to the accounting firm. With releases, it is the snapshot taken at the last release; an old release does not change. In continuous mode, it is the current position.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Client id (accounting_clients.id). |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/investments" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Visible investments.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "string",
      "subtype": "string",
      "name": "string",
      "code": "string",
      "isin": "string",
      "balance": 0,
      "amount": 0,
      "quantity": 0,
      "currencyCode": "string",
      "date": "2026-01-15T12:00:00.000Z",
      "lastMonthRate": 0,
      "lastTwelveMonthsRate": 0,
      "annualRate": 0,
      "rate": 0,
      "rateType": "string",
      "fixedAnnualRate": 0,
      "dueDate": "2026-01-15T12:00:00.000Z",
      "issueDate": "2026-01-15T12:00:00.000Z",
      "issuer": "string",
      "issuerCNPJ": "string",
      "status": "string"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid parameter (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired, even with the apiKey still valid (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID): generate another one with POST /auth and retry. Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the app's list, archived, revoked, without a V2 link or with a policy under review. All get the same response (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/loans — Loans and financing

Only when the client shares loans. Contracts of the connections with an account visible to the firm. With releases, it is the snapshot taken at the last release; an old release does not change. In continuous mode, it is the current position.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Client id (accounting_clients.id). |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/loans" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Visible contracts.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "contractNumber": "string",
      "productName": "string",
      "type": "string",
      "kind": "string",
      "contractDate": "2026-01-15T12:00:00.000Z",
      "contractAmount": 0,
      "currencyCode": "string",
      "dueDate": "2026-01-15T12:00:00.000Z",
      "installmentPeriodicity": "string",
      "totalNumberOfInstallments": 0,
      "CET": 0,
      "amortizationScheduled": "string",
      "interestRates": [
        {}
      ],
      "contractedFees": [
        {}
      ],
      "contractedFinanceCharges": [
        {}
      ],
      "outstandingBalance": 0
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid parameter (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired, even with the apiKey still valid (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID): generate another one with POST /auth and retry. Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the app's list, archived, revoked, without a V2 link or with a policy under review. All get the same response (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/identity — Registration data

Only when the client shares registration data. One record per connection with an account visible to the accounting firm. With releases, it is the snapshot taken at the last release; an older release does not change. In continuous mode, it is the current position.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Client id (accounting_clients.id). |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/identity" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Visible registration data.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "fullName": "string",
      "companyName": "string",
      "document": "string",
      "documentType": "string",
      "taxNumber": "string",
      "birthDate": "2026-01-15T12:00:00.000Z",
      "jobTitle": "string",
      "socialName": "string",
      "establishmentCode": "string",
      "establishmentName": "string",
      "addresses": [
        {}
      ],
      "phoneNumbers": [
        {}
      ],
      "emails": [
        {}
      ],
      "relations": [
        {}
      ]
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid parameter (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired, even with the apiKey still valid (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID): generate another one with POST /auth and retry. Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the app's list, archived, revoked, without a V2 link or with a policy under review. All get the same response (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/exports — The files generated on the platform

Metadata only. The file stays on the platform. Each export follows the client's current policy.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `clientId` | query | `string (uuid)` | no | Only this client's exports. |
| `limit` | query | `integer` | no | Maximum per client. |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/exports" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Exports.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "format": "string",
      "periodStart": "2026-01-15",
      "periodEnd": "2026-01-15",
      "status": "string",
      "rowCount": 0,
      "fileName": "string",
      "fileSize": 0,
      "createdAt": "2026-01-15T12:00:00.000Z",
      "finishedAt": "2026-01-15T12:00:00.000Z",
      "expiresAt": "2026-01-15T12:00:00.000Z"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid parameter (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired, even with the apiKey still valid (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID): generate another one with POST /auth and retry. Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the app's list, archived, revoked, without a V2 link or with a policy under review. All get the same response (CLIENT_NOT_FOUND). | `string` |

## POST /contadores/v1/exports — Generates exports for one or more clients

Scope contadores.exports.write. Creates one export per client (up to 50), all or nothing, and answers 202 with them in QUEUED; track them with GET /exports/{id} or via the contadores.export.completed webhook. The file never carries what the client hid or items from another application (only those of the link's application). Limits in Postgres (EXPORT_RATE_LIMITED): 60 exports per hour per application and 500 per firm per day (midnight São Paulo time); a request with N clients counts as N. Requires Idempotency-Key. Only exists with API writes enabled; when disabled, the route answers 404. In the Test environment (SANDBOX), stateless echo: answers fake QUEUED exports for clients in the test portfolio, nothing enters the queue, and the app's own webhooks receive a test contadores.export.completed.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `clientIds` | `array<string (uuid)>` | yes |  |
| `templateId` | `string (uuid)` | no | Accounting firm's template; defines the format. |
| `format` | `string` | no | Default layout of the format. TXT only with a positional template (templateId). Values: `CSV`, `XLSX`, `OFX`. |
| `from` | `string (date)` | yes |  |
| `to` | `string (date)` | yes | At most 24 months after from. |
| `accountIds` | `array<string (uuid)>` | no | Only with a single client. Empty: all accounts the client shares. |

### Request example

```bash
curl -X POST "https://api.malvo.io/contadores/v1/exports" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "clientIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "format": "CSV",
  "from": "2026-01-15",
  "to": "2026-01-15",
  "accountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ]
}'
```

### Response 202

Exports queued.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "format": "string",
      "periodStart": "2026-01-15",
      "periodEnd": "2026-01-15",
      "status": "string",
      "rowCount": 0,
      "fileName": "string",
      "fileSize": 0,
      "createdAt": "2026-01-15T12:00:00.000Z",
      "finishedAt": "2026-01-15T12:00:00.000Z",
      "expiresAt": "2026-01-15T12:00:00.000Z"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid body or one with an unknown field, no clients, repeated client, more than 50, accountIds from more than one client, invalid period or one longer than 24 months, invalid format, TXT without a template, templateId and format together (VALIDATION_ERROR); Idempotency-Key missing (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, archived, revoked, legacy from the V1 portal, without a V2 link, or with a policy under review: the same response for all (CLIENT_NOT_FOUND). A single such client is enough to reject the entire request. Template does not exist (TEMPLATE_NOT_FOUND). Account that does not belong to the client, belongs to another application, or is hidden by the client: the same response (ACCOUNT_NOT_FOUND). | `string` |
| `409` | Period not yet released by the client, or client with no shared account (PERIOD_NOT_RELEASED); request with the same key in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | The same Idempotency-Key with a different request (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Export limit (EXPORT_RATE_LIMITED): 60 per hour per application, 500 per accounting firm per day. | `string` |

## POST /contadores/v1/sandbox/events — Fires a fictitious contadores.period.released (Test environment only)

Only for a CONTADORES application token in the Test environment (SANDBOX). Delivers a contadores.period.released for a fictitious client to the application's own webhooks that subscribe to the event or to all, with the same payload, the same signature and the same retries as Production. releaseId is fictitious and stable. Nothing is stored beyond the delivery history. deliveries can be 0 when no webhook subscribes to the event.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `clientId` | `string (uuid)` | no | Fictitious client with a released period. Default: the fictitious client of the released-period case. |

### Request example

```bash
curl -X POST "https://api.malvo.io/contadores/v1/sandbox/events" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Response 202

Event queued.

```json
{
  "eventId": "8d1c6f0e-3b2a-4c5d-9e8f-7a6b5c4d3e2f",
  "deliveries": 1
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid body (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired, even with the apiKey still valid (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID). App is not from the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Production token (NOT_FOUND: the route does not exist outside Test). Revoked client 5a0d0000-0000-4000-8000-000000000404, unknown or real client (CLIENT_NOT_FOUND). | `string` |
| `409` | Fictitious client without a released period (NO_RELEASED_PERIOD). | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |
| `503` | Webhooks unavailable (SERVICE_UNAVAILABLE). | `string` |

## GET /contadores/v1/clients/{id} — One client, with the link status and the open invitation

Reads a portfolio client, linked or still without an account. Never includes the invitation link. Whatever the listing hides, this route responds 404 for. Only exists with API writes enabled; when disabled, the route responds 404.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Client.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legalName": "string",
  "cnpj": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string",
  "linkStatus": "NOT_INVITED",
  "accessStatus": "PENDING_SETUP",
  "invitation": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "expiresAt": "2026-01-15T12:00:00.000Z"
  },
  "createdAt": "2026-01-15T12:00:00.000Z",
  "archivedAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the application's reach, archived, revoked, legacy from the V1 portal or with a policy under review: the same response for all (CLIENT_NOT_FOUND). Writes hide what reads hide. | `string` |

## PATCH /contadores/v1/clients/{id} — Edits the client's name, contact, email and phone

Scope contadores.clients.write. Only the fields sent change; the CNPJ does not change (an unknown field gives 400). An empty or null contactPhone clears the phone. Changing the contactEmail cancels the open invitation, notifies the old email (without the link and without the new email) and locks the invitation through the API for 24 h (CONTACT_EMAIL_RECENTLY_CHANGED). Requires Idempotency-Key. Only exists with API writes enabled; when disabled, the route responds 404. In the Test environment (SANDBOX), stateless echo: the response carries the change, nothing is stored, and the app's own webhooks receive a test contadores.client.updated.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `legalName` | `string` | no |  |
| `contactName` | `string` | no |  |
| `contactEmail` | `string (email)` | no |  |
| `contactPhone` | `string` | no | Empty or null clears the phone number. |

### Request example

```bash
curl -X PATCH "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "legalName": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string"
}'
```

### Response 200

Client after the edit.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legalName": "string",
  "cnpj": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string",
  "linkStatus": "NOT_INVITED",
  "accessStatus": "PENDING_SETUP",
  "invitation": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "expiresAt": "2026-01-15T12:00:00.000Z"
  },
  "createdAt": "2026-01-15T12:00:00.000Z",
  "archivedAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid or empty body, with an unknown field (such as cnpj) or invalid data (VALIDATION_ERROR); missing Idempotency-Key (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, revoked, legacy from the V1 portal, or with a policy under review: the same response for all (CLIENT_NOT_FOUND). Writes hide what reads hide. An archived client also gives 404: restore it before editing. | `string` |
| `409` | Request with the same key in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `422` | The same Idempotency-Key with a different request (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Portfolio write limit (CLIENT_UPDATE_RATE_LIMITED): 30 per client and 1000 per firm per day (midnight São Paulo time); on PATCH, also 3 contact email changes per client per day. | `string` |

## POST /contadores/v1/clients/{id}/invitations — Sends or resends the client's invitation

Scope contadores.invites.send. Generates a new link, expires the previous ones and sends the email to the registered contact. The invitation does not change the email: the body is empty or {}. Invitation limits: 1 per client every 10 min, 5 per client per day and 200 per firm per day (INVITE_RATE_LIMITED). If the contact's email changed less than 24 h ago, responds 409 CONTACT_EMAIL_RECENTLY_CHANGED with Retry-After. Only exists with API writes enabled; when disabled, the route responds 404. In the Test environment (SANDBOX) the write is a stateless echo: it requires the same scopes and the Idempotency-Key, returns the production response with fictitious data, does not store the client or the invitation, and does not send email.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request body

Schema: `object`. See the request example.

### Request example

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/invitations" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Response 201

Invitation sent.

```json
{
  "invitationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "expiresAt": "2026-01-15T12:00:00.000Z",
  "inviteUrl": "https://your.app/callback"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Body with fields (VALIDATION_ERROR) or Idempotency-Key missing (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the application's reach, archived, revoked, legacy from the V1 portal or with a policy under review: the same response for all (CLIENT_NOT_FOUND). Writes hide what reads hide. | `string` |
| `409` | The client already has an account (CLIENT_ALREADY_LINKED), the contact's email changed less than 24 h ago (CONTACT_EMAIL_RECENTLY_CHANGED) or a request with the same key is in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | The contact's email bounced or received a spam complaint (CONTACT_EMAIL_UNDELIVERABLE), or the Idempotency-Key was already used with a different body (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Invitation limit (INVITE_RATE_LIMITED). | `string` |

## DELETE /contadores/v1/clients/{id}/invitations/current — Cancels the client's open invitation

Scope contadores.invites.send. Closes every open link of the client; the link then responds 410. With no open invitation, also 204. Idempotent by nature: does not ask for Idempotency-Key. Afterwards, linkStatus becomes NOT_INVITED. Only exists with API writes enabled; when disabled, the route responds 404. In the Test environment (SANDBOX), 204 with no effect.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X DELETE "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/invitations/current" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 204

Canceled, or nothing open.

No response body.

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the application's reach, archived, revoked, legacy from the V1 portal or with a policy under review: the same response for all (CLIENT_NOT_FOUND). Writes hide what reads hide. | `string` |

## POST /contadores/v1/clients/{id}/period-requests — Asks the client to release a period

Scope contadores.access_requests.write. The client receives the request in the dashboard and by email; the reason is not included in the email. The period is up to 366 days. The reason is plain text only: up to 500 characters, no links, no email addresses, no markup and no control characters. A period that overlaps a pending request from the client answers 409 PERIOD_REQUEST_PENDING. Limit: 10 requests per client per day (PERIOD_REQUEST_RATE_LIMITED). Creates a record in the client's Activity with applicationId, applicationName and keyId. Only exists with API writes enabled; when disabled, the route answers 404. In the Test environment (SANDBOX) it is a stateless echo: nothing is stored, nothing is sent to the client and a fictitious contadores.period_request.created goes to the application's own webhooks.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `periodStart` | `string (date)` | yes |  |
| `periodEnd` | `string (date)` | yes |  |
| `reason` | `string` | no | Default: `""`. |

### Request example

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/period-requests" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "periodStart": "2026-04-01",
  "periodEnd": "2026-04-30",
  "reason": "Fechamento de abril"
}'
```

### Response 201

Request created, PENDING.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "periodStart": "2026-01-15",
  "periodEnd": "2026-01-15",
  "reason": "string",
  "status": "PENDING",
  "releaseId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "closedAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid date, end before start, period over 366 days, reason containing a link or in the wrong format, or unknown field (VALIDATION_ERROR). Idempotency-Key missing (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, still without an account, archived, revoked, legacy from the V1 portal, or with a policy under review: the same response for all (CLIENT_NOT_FOUND), as in reads. | `string` |
| `409` | The client paused access (ACCESS_PAUSED), has not configured access yet (ACCESS_NOT_CONFIGURED), there is already a pending request for the period (PERIOD_REQUEST_PENDING) or a request with the same key is in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | The Idempotency-Key was already used with a different body (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Client request limit (PERIOD_REQUEST_RATE_LIMITED). | `string` |

## GET /contadores/v1/clients/{id}/period-requests — Client's period requests

The client's last 100 requests, newest to oldest, made through the screen or the API. Only exists with API writes enabled; when disabled, the route responds 404. In the Test environment, empty list.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |
| `status` | query | `string` | no | Filters by status. Any other value: 400 VALIDATION_ERROR. Values: `PENDING`, `APPROVED`, `CLOSED`. |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/period-requests" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Requests.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "periodStart": "2026-01-15",
      "periodEnd": "2026-01-15",
      "reason": "string",
      "status": "PENDING",
      "releaseId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdAt": "2026-01-15T12:00:00.000Z",
      "closedAt": "2026-01-15T12:00:00.000Z"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid status (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | Invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, still without an account, archived, revoked, legacy from the V1 portal, or with a policy under review: the same response for all (CLIENT_NOT_FOUND), as in reads. | `string` |

## GET /contadores/v1/period-requests — Period requests across the application's entire portfolio

The last 100 requests from the clients the application reads (the same portfolio as GET /clients). Only exists with API writes enabled; when disabled, the route answers 404. In the Test environment, an empty list.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `status` | query | `string` | no | Filters by status. Any other value: 400 VALIDATION_ERROR. Values: `PENDING`, `APPROVED`, `CLOSED`. |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/period-requests" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Requests.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "periodStart": "2026-01-15",
      "periodEnd": "2026-01-15",
      "reason": "string",
      "status": "PENDING",
      "releaseId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdAt": "2026-01-15T12:00:00.000Z",
      "closedAt": "2026-01-15T12:00:00.000Z"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid status (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | Invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |

## GET /contadores/v1/clients/{id}/releases — The client's released periods

The periods that reads honor today, with dates and origin. No count and no total. A revoked release leaves the list, just as it leaves the reads. Only exists with API writes enabled; when disabled, the route responds 404. In the Test environment, the fictitious client's released period.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/releases" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Releases.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "periodStart": "2026-01-15",
      "periodEnd": "2026-01-15",
      "createdAt": "2026-01-15T12:00:00.000Z",
      "triggeredBy": "USER"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | Invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, still without an account, archived, revoked, legacy from the V1 portal, or with a policy under review: the same response for all (CLIENT_NOT_FOUND), as in reads. | `string` |

## POST /contadores/v1/clients/{id}/archive — Archives the client

Scope contadores.clients.write. Archiving deletes nothing: the client disappears from reads (404), does not receive invitations or period requests, and every open invitation link is canceled. Restore with POST /restore. Empty body or {}. Requires Idempotency-Key. Only exists with API writes enabled; when disabled, the route answers 404. In the Test environment (SANDBOX), stateless echo; the app's own webhooks receive a test contadores.client.archived.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request example

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/archive" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string"
```

### Response 200

Client after the change; archivedAt is filled in when archived.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legalName": "string",
  "cnpj": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string",
  "linkStatus": "NOT_INVITED",
  "accessStatus": "PENDING_SETUP",
  "invitation": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "expiresAt": "2026-01-15T12:00:00.000Z"
  },
  "createdAt": "2026-01-15T12:00:00.000Z",
  "archivedAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Body with fields (VALIDATION_ERROR) or Idempotency-Key missing (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, revoked, legacy from the V1 portal or with a policy under review: the same response for all (CLIENT_NOT_FOUND). Writes hide what reads hide. | `string` |
| `409` | The client is already archived (CLIENT_ALREADY_ARCHIVED) or a request with the same key is in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `422` | The same Idempotency-Key with a different request (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Portfolio write limit (CLIENT_UPDATE_RATE_LIMITED): 30 per client and 1000 per firm per day (midnight São Paulo time); on PATCH, also 3 contact email changes per client per day. | `string` |

## POST /contadores/v1/clients/{id}/restore — Restores the client

Scope contadores.clients.write. Undoes the archiving: the client comes back to reads. An invitation canceled on archiving does not come back; send a new one. Body empty or {}. Requires Idempotency-Key. Only exists with API writes enabled; when disabled, the route responds 404. In the Test environment (SANDBOX), stateless echo; the app's own webhooks receive a test contadores.client.restored.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request example

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/restore" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string"
```

### Response 200

Client after the change; archivedAt is filled in when archived.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legalName": "string",
  "cnpj": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string",
  "linkStatus": "NOT_INVITED",
  "accessStatus": "PENDING_SETUP",
  "invitation": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "expiresAt": "2026-01-15T12:00:00.000Z"
  },
  "createdAt": "2026-01-15T12:00:00.000Z",
  "archivedAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Body with fields (VALIDATION_ERROR) or Idempotency-Key missing (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, revoked, legacy from the V1 portal or with a policy under review: the same response for all (CLIENT_NOT_FOUND). Writes hide what reads hide. | `string` |
| `409` | The client is not archived (CLIENT_NOT_ARCHIVED) or a request with the same key is in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `422` | The same Idempotency-Key with a different request (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Portfolio write limit (CLIENT_UPDATE_RATE_LIMITED): 30 per client and 1000 per firm per day (midnight São Paulo time); on PATCH, also 3 contact email changes per client per day. | `string` |

## GET /contadores/v1/exports/{id} — Status of an export

QUEUED, RUNNING, DONE or ERROR, with rowCount and size when ready. Metadata only. Only exists with API writes enabled; when disabled, the route responds 404. In the Test environment (SANDBOX), returns the fixed exports of the test portfolio (those from GET /exports).

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Export id. |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/exports/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

The export.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "format": "string",
  "periodStart": "2026-01-15",
  "periodEnd": "2026-01-15",
  "status": "string",
  "rowCount": 0,
  "fileName": "string",
  "fileSize": 0,
  "createdAt": "2026-01-15T12:00:00.000Z",
  "finishedAt": "2026-01-15T12:00:00.000Z",
  "expiresAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | App disabled or deleted, or key revoked or expired, even with the apiKey still valid (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID): generate another one with POST /auth and retry. Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Export that does not exist, belongs to another firm, to a client that reads hide (outside reach, archived, revoked, legacy, under review) or to a policy or period the client has since changed: the same response for all (EXPORT_NOT_FOUND). | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |

## GET /contadores/v1/exports/{id}/download — Downloads the file of an export

Scope contadores.exports.write. The API itself delivers the file (stream), with Content-Disposition attachment and Cache-Control no-store; no signed URL is generated, so none ends up in logs or audit. Each download is recorded in the accounting firm's audit and in the client's activity. Only exports created by the API: those from the screen are downloaded on the screen (EXPORT_NOT_DOWNLOADABLE). Only exists with API writes enabled; when disabled, the route responds 404. In the Test environment (SANDBOX), downloads the fixed CSV of the test portfolio.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Export id. |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/exports/3fa85f64-5717-4562-b3fc-2c963f66afa6/download" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

The file (CSV, XLSX, OFX or TXT).

No response body.

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Export that does not exist, belongs to another firm, to a client that reads hide (outside reach, archived, revoked, legacy, under review) or to a policy or period the client has since changed: the same response for all (EXPORT_NOT_FOUND). | `string` |
| `409` | Still generating (EXPORT_NOT_READY), failed (EXPORT_FAILED: create another one) or created on screen (EXPORT_NOT_DOWNLOADABLE). | `string` |
| `410` | The file expired (EXPORT_EXPIRED): create another export. | `string` |
| `503` | File storage unavailable (EXPORT_STORAGE_UNAVAILABLE): try again later. | `string` |

## GET /contadores/v1/export-templates — The firm's export templates

The firm's templates and the system default ones, the column catalog (fields) and the formats. In the Test environment (SANDBOX), the default templates with fixed ids per application. Only exists with API writes enabled; when disabled, the route answers 404. Read: requires no scope.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/export-templates" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

OK.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string",
      "format": "CSV",
      "fields": [
        {
          "key": "string",
          "label": "string",
          "order": 0,
          "start": 0,
          "length": 0,
          "align": "left",
          "pad": "string",
          "overflow": "string"
        }
      ],
      "options": {},
      "systemKey": "string",
      "createdAt": "2026-01-15T12:00:00.000Z",
      "updatedAt": "2026-01-15T12:00:00.000Z"
    }
  ],
  "fields": [
    {
      "key": "string",
      "label": "string",
      "order": 0,
      "start": 0,
      "length": 0,
      "align": "left",
      "pad": "string",
      "overflow": "string"
    }
  ],
  "formats": [
    "string"
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID). Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |

## POST /contadores/v1/export-templates — Creates an export template

Scope contadores.config.write. A firm template, the same as in the portal (applies to all clients). Limit in Postgres (CONFIG_RATE_LIMITED): 300 template and account mapping writes per firm per day (midnight São Paulo time). In the Test environment (SANDBOX), stateless echo: validates and returns the template without storing anything. Requires Idempotency-Key. Only exists with API writes enabled; when disabled, the route answers 404.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | no |  |
| `format` | `string` | no | Values: `CSV`, `XLSX`, `OFX`, `TXT`. |
| `fields` | `array<ExportField>` | no |  |
| `options` | `ExportOptions` | no | File options: delimiter, encoding, dateFormat, decimalSeparator, omitHeader, bom and, for TXT, txt (widthUnit, startBase, maxLineLength, lineLength, decimalPlaces, precision, negativeMode, stripAccents...). The same as in the portal; the server normalizes and validates them. |

### Request example

```bash
curl -X POST "https://api.malvo.io/contadores/v1/export-templates" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "name": "string",
  "format": "CSV",
  "fields": [
    {
      "key": "string",
      "label": "string",
      "order": 0,
      "start": 0,
      "length": 0,
      "align": "left",
      "pad": "string",
      "overflow": "string"
    }
  ],
  "options": {}
}'
```

### Response 201

Created.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "string",
  "format": "CSV",
  "fields": [
    {
      "key": "string",
      "label": "string",
      "order": 0,
      "start": 0,
      "length": 0,
      "align": "left",
      "pad": "string",
      "overflow": "string"
    }
  ],
  "options": {},
  "systemKey": "string",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Missing name, format or fields, column outside the catalog or invalid options. Invalid body or one with an unknown field (VALIDATION_ERROR); Idempotency-Key missing (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `409` | Request with the same key in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | The same Idempotency-Key with a different request (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Postgres limit (CONFIG_RATE_LIMITED): 300 template and account mapping writes per accounting firm per day (São Paulo midnight). Also the per-application limit of 300 requests per minute (TOO_MANY_REQUESTS). | `string` |

## PATCH /contadores/v1/export-templates/{id} — Edits an export template

Scope contadores.config.write. Changes only what is sent, as in the portal. Limit in Postgres (CONFIG_RATE_LIMITED): 300 template and account mapping writes per accounting firm per day (midnight São Paulo time). In the Test environment (SANDBOX), stateless echo: validates and returns the template without storing anything. Requires Idempotency-Key. Only exists with API writes enabled; when disabled, the route responds 404.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Template id. |
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | no |  |
| `format` | `string` | no | Values: `CSV`, `XLSX`, `OFX`, `TXT`. |
| `fields` | `array<ExportField>` | no |  |
| `options` | `ExportOptions` | no | File options: delimiter, encoding, dateFormat, decimalSeparator, omitHeader, bom and, for TXT, txt (widthUnit, startBase, maxLineLength, lineLength, decimalPlaces, precision, negativeMode, stripAccents...). The same as in the portal; the server normalizes and validates them. |

### Request example

```bash
curl -X PATCH "https://api.malvo.io/contadores/v1/export-templates/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "name": "string",
  "format": "CSV",
  "fields": [
    {
      "key": "string",
      "label": "string",
      "order": 0,
      "start": 0,
      "length": 0,
      "align": "left",
      "pad": "string",
      "overflow": "string"
    }
  ],
  "options": {}
}'
```

### Response 200

OK.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "string",
  "format": "CSV",
  "fields": [
    {
      "key": "string",
      "label": "string",
      "order": 0,
      "start": 0,
      "length": 0,
      "align": "left",
      "pad": "string",
      "overflow": "string"
    }
  ],
  "options": {},
  "systemKey": "string",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Empty body or invalid resulting template. Invalid body or with an unknown field (VALIDATION_ERROR); missing Idempotency-Key (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Template that does not exist, belongs to another accounting firm, or is archived (TEMPLATE_NOT_FOUND). | `string` |
| `409` | Request with the same key in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | The same Idempotency-Key with a different request (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Postgres limit (CONFIG_RATE_LIMITED): 300 template and account mapping writes per accounting firm per day (São Paulo midnight). Also the per-application limit of 300 requests per minute (TOO_MANY_REQUESTS). | `string` |

## DELETE /contadores/v1/export-templates/{id} — Deletes an export template

Scope contadores.config.write. Archives the template, as in the portal; exports already made do not change. Limit in Postgres (CONFIG_RATE_LIMITED): 300 template and account mapping writes per firm per day (midnight São Paulo time). In the Test environment (SANDBOX), stateless echo: answers 204 for any valid id. Requires Idempotency-Key. Only exists with API writes enabled; when disabled, the route answers 404.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Template id. |
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request example

```bash
curl -X DELETE "https://api.malvo.io/contadores/v1/export-templates/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string"
```

### Response 204

Done, no body.

No response body.

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid body or with an unknown field (VALIDATION_ERROR); Idempotency-Key missing (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Template that does not exist, belongs to another accounting firm, or is archived (TEMPLATE_NOT_FOUND). | `string` |
| `409` | Request with the same key in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | The same Idempotency-Key with a different request (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Postgres limit (CONFIG_RATE_LIMITED): 300 template and account mapping writes per accounting firm per day (São Paulo midnight). Also the per-application limit of 300 requests per minute (TOO_MANY_REQUESTS). | `string` |

## GET /contadores/v1/clients/{id}/account-mapping — Client's account mapping

The client's accounts and categories mapped to the codes of the accounting firm's chart of accounts, and the default counterpart. Follows the read rule: what the client hides does not appear, nor do the entries for accounts and categories the client hid after they were mapped (they are kept and come back if the client shows them again). So the GET body can be used as-is in the PUT. In the Test environment (SANDBOX), stateless echo for the test portfolio clients. Only exists with API writes enabled; when disabled, the route responds 404. Read: requires no scope.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/account-mapping" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

OK.

```json
{
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "bankAccounts": [
    {
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "reducedCode": "string"
    }
  ],
  "categories": [
    {
      "categoryId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "counterpartReducedCode": "string"
    }
  ],
  "fallback": {
    "counterpartReducedCode": "string"
  }
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID). Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, archived, revoked, legacy from the V1 portal, without a V2 link or with a policy under review: the same response for all (CLIENT_NOT_FOUND). | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |

## PUT /contadores/v1/clients/{id}/account-mapping — Replaces the client's account mapping

Scope contadores.config.write. Replaces the client's account mapping that the application sees. Entries for accounts and categories the client hides stay as they are: the PUT neither shows nor deletes them. The default counterpart (fallback) belongs to the accounting firm, for all clients, as in the portal: without the fallback key, it stays as it is; with fallback (object or null), only an application with access to all clients can change it. Another application gets 403 MAPPING_FALLBACK_REQUIRES_ALL_CLIENTS; sending the same stored value is accepted. Limit in Postgres (CONFIG_RATE_LIMITED): 300 template and account mapping writes per accounting firm per day and 30 account mapping writes per client per day (midnight São Paulo time). In the Test environment (SANDBOX), stateless echo for the clients of the test portfolio. Requires Idempotency-Key. Only exists with API writes enabled; when disabled, the route responds 404.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `clientId` | `string (uuid)` | no | Optional. If present, it must be the client in the path. |
| `bankAccounts` | `array<object>` | yes |  |
| `categories` | `array<object>` | yes |  |
| `fallback` | `object` | no | The firm's default counterpart, for all clients (as in the portal). Absent: stays as it is. null: none. Only an application with access to all clients can change it (403 MAPPING_FALLBACK_REQUIRES_ALL_CLIENTS). |

### Request example

```bash
curl -X PUT "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/account-mapping" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "clientId": "<CLIENT_ID>",
  "bankAccounts": [
    {
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "reducedCode": "string"
    }
  ],
  "categories": [
    {
      "categoryId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "counterpartReducedCode": "string"
    }
  ],
  "fallback": {
    "counterpartReducedCode": "string"
  }
}'
```

### Response 200

OK.

```json
{
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "bankAccounts": [
    {
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "reducedCode": "string"
    }
  ],
  "categories": [
    {
      "categoryId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "counterpartReducedCode": "string"
    }
  ],
  "fallback": {
    "counterpartReducedCode": "string"
  }
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Missing bankAccounts or categories; clientId different from the path; unknown account or category, hidden by the client, or invalid code: the same response for all. Invalid body or with an unknown field (VALIDATION_ERROR); missing Idempotency-Key (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). The application does not have access to all clients and the body changes the accounting firm's fallback (MAPPING_FALLBACK_REQUIRES_ALL_CLIENTS). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, archived, revoked, legacy from the V1 portal, without a V2 link or with a policy under review: the same response for all (CLIENT_NOT_FOUND). | `string` |
| `409` | Request with the same key in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | The same Idempotency-Key with a different request (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limit in Postgres (CONFIG_RATE_LIMITED): 300 template and account mapping writes per firm per day and 30 account mapping writes per client per day (midnight São Paulo time). Also the per-application limit of 300 requests per minute (TOO_MANY_REQUESTS). | `string` |

## GET /contadores/v1/clients/{id}/account-mapping/pending — What is missing in the account mapping

The client's accounts and categories, visible to reads, still without a code. A row hidden by the client never counts. In the Test environment (SANDBOX), stateless echo for the clients in the test portfolio. Only exists with API writes enabled; when disabled, the route answers 404. Read: requires no scope.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/account-mapping/pending" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

OK.

```json
{
  "bankAccountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "categoryIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID). Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, archived, revoked, legacy from the V1 portal, without a V2 link or with a policy under review: the same response for all (CLIENT_NOT_FOUND). | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |

## GET /contadores/v1/export-schedules — This application's export schedules

Only the schedules created by this application, for clients that reads show, with the time zone of the runs. In the Test environment (SANDBOX), empty list (stateless echo). Only exists with API writes enabled; when disabled, the route responds 404. Read: requires no scope.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/export-schedules" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

OK.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "format": "CSV",
      "accountIds": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ],
      "cadence": "WEEKLY",
      "dayOfWeek": 0,
      "dayOfMonth": 1,
      "active": true,
      "nextRunAt": "2026-01-15T12:00:00.000Z",
      "createdAt": "2026-01-15T12:00:00.000Z",
      "updatedAt": "2026-01-15T12:00:00.000Z",
      "lastError": "string"
    }
  ],
  "timeZone": "America/Sao_Paulo"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID). Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |

## POST /contadores/v1/export-schedules — Creates an export schedule

Scope contadores.schedules.write. Recurring export (WEEKLY or MONTHLY) of one client. The schedule belongs to this application: it runs while the application is active, has contadores.schedules.write and reaches the client. If the application is revoked or disabled, loses the scope or no longer reaches the client, the schedule stops (active false) with the reason in lastError. The ready notice is the contadores.export.completed (export.completed) webhook, never email. The API only sees and changes this application's schedules; those created by people stay in the portal. Limit in Postgres (SCHEDULE_RATE_LIMITED): 200 schedule writes per accounting firm per day (midnight São Paulo time). In the Test environment (SANDBOX), stateless echo: validates against the test portfolio and returns the schedule without storing anything. Requires Idempotency-Key. Only exists with API writes enabled; when disabled, the route responds 404.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `clientId` | `string (uuid)` | no |  |
| `templateId` | `string (uuid)` | no |  |
| `format` | `string` | no | Values: `CSV`, `XLSX`, `OFX`. |
| `accountIds` | `array<string (uuid)>` | no |  |
| `cadence` | `string` | no | Values: `WEEKLY`, `MONTHLY`. |
| `dayOfWeek` | `integer` | no |  |
| `dayOfMonth` | `integer` | no |  |
| `active` | `boolean` | no |  |

### Request example

```bash
curl -X POST "https://api.malvo.io/contadores/v1/export-schedules" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "clientId": "<CLIENT_ID>",
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "format": "CSV",
  "accountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "cadence": "WEEKLY",
  "dayOfWeek": 0,
  "dayOfMonth": 1,
  "active": true
}'
```

### Response 201

Created.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "format": "CSV",
  "accountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "cadence": "WEEKLY",
  "dayOfWeek": 0,
  "dayOfMonth": 1,
  "active": true,
  "nextRunAt": "2026-01-15T12:00:00.000Z",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z",
  "lastError": "string"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Missing clientId or cadence, templateId and format together, TXT without a template, day outside the cadence. Invalid body or with an unknown field (VALIDATION_ERROR); Idempotency-Key missing (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another firm, is outside the application's reach, archived, revoked, legacy from the V1 portal, without a V2 link or with a policy under review: the same response for all (CLIENT_NOT_FOUND). Template does not exist (TEMPLATE_NOT_FOUND). Account that does not belong to the client or is hidden: the same response (ACCOUNT_NOT_FOUND). | `string` |
| `409` | Request with the same key in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | The same Idempotency-Key with a different request (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Postgres limit (SCHEDULE_RATE_LIMITED): 200 schedule writes per accounting firm per day (São Paulo midnight). Also the per-application limit of 300 requests per minute (TOO_MANY_REQUESTS). | `string` |

## PATCH /contadores/v1/export-schedules/{id} — Edits an export schedule

Scope contadores.schedules.write. Changes only what is sent; clientId does not change. The accounts (accountIds) are only checked when they are in the body: an account the client hid afterwards does not prevent pausing (active false) or changing another field; when sending accountIds, a hidden account answers as unknown (404 ACCOUNT_NOT_FOUND). When running, an account in accountIds that is no longer available to the app (removed or outside the app's reach) makes the run fail with no file, with the same lastError in every case. Every write clears lastError; re-enable with active true. The schedule belongs to this application: it runs while the application is active, has contadores.schedules.write and reaches the client. If the application is revoked or disabled, loses the scope or stops reaching the client, the schedule stops (active false) with the reason in lastError. The ready notice is the contadores.export.completed (export.completed) webhook, never email. The API only sees and changes this application's schedules; those created by people stay in the portal. Limit in Postgres (SCHEDULE_RATE_LIMITED): 200 schedule writes per firm per day (midnight São Paulo time). In the Test environment (SANDBOX), stateless echo: validates against the test portfolio and returns the schedule without storing anything. Requires Idempotency-Key. Only exists with API writes enabled; when disabled, the route answers 404.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Schedule id. |
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `clientId` | `string (uuid)` | no |  |
| `templateId` | `string (uuid)` | no |  |
| `format` | `string` | no | Values: `CSV`, `XLSX`, `OFX`. |
| `accountIds` | `array<string (uuid)>` | no |  |
| `cadence` | `string` | no | Values: `WEEKLY`, `MONTHLY`. |
| `dayOfWeek` | `integer` | no |  |
| `dayOfMonth` | `integer` | no |  |
| `active` | `boolean` | no |  |

### Request example

```bash
curl -X PATCH "https://api.malvo.io/contadores/v1/export-schedules/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "clientId": "<CLIENT_ID>",
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "format": "CSV",
  "accountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "cadence": "WEEKLY",
  "dayOfWeek": 0,
  "dayOfMonth": 1,
  "active": true
}'
```

### Response 200

OK.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "format": "CSV",
  "accountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "cadence": "WEEKLY",
  "dayOfWeek": 0,
  "dayOfMonth": 1,
  "active": true,
  "nextRunAt": "2026-01-15T12:00:00.000Z",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z",
  "lastError": "string"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Empty body, clientId, templateId and format together, TXT without a template, day outside the cadence. Invalid body or with an unknown field (VALIDATION_ERROR); Idempotency-Key missing (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Schedule that does not exist, belongs to another accounting firm, was created by a person in the portal or by another application, or belongs to a client that reads hide: the same response for all (SCHEDULE_NOT_FOUND). Template does not exist (TEMPLATE_NOT_FOUND). Account that does not belong to the client or is hidden (ACCOUNT_NOT_FOUND). | `string` |
| `409` | Request with the same key in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | The same Idempotency-Key with a different request (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Postgres limit (SCHEDULE_RATE_LIMITED): 200 schedule writes per accounting firm per day (São Paulo midnight). Also the per-application limit of 300 requests per minute (TOO_MANY_REQUESTS). | `string` |

## DELETE /contadores/v1/export-schedules/{id} — Deletes an export schedule

Scope contadores.schedules.write. Deletes the schedule; exports already made are kept. Limit in Postgres (SCHEDULE_RATE_LIMITED): 200 schedule writes per accounting firm per day (midnight São Paulo time). In the Test environment (SANDBOX), stateless echo: responds 204 for any valid id. Requires Idempotency-Key. Only exists with API writes enabled; when disabled, the route responds 404.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Schedule id. |
| `Idempotency-Key` | header | `string` | yes | Required on every write that asks for it: POST, PATCH, PUT and DELETE that list this parameter (without it, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current and POST /sandbox/events do not ask for it. 1 to 255 characters. The same key with the same body returns the same response for 24 h (Idempotent-Replayed: true), without redoing the write or resending the email. The same key with a different body responds 422 IDEMPOTENCY_KEY_REUSED; while the first request is running, 409 IDEMPOTENCY_KEY_IN_PROGRESS. A write that fails releases the key. |

### Request example

```bash
curl -X DELETE "https://api.malvo.io/contadores/v1/export-schedules/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string"
```

### Response 204

Done, no body.

No response body.

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid body or with an unknown field (VALIDATION_ERROR); Idempotency-Key missing (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. Contadores plan in read-only mode (ACCOUNTING_BILLING_READ_ONLY): reads keep working; changes resume after the payment is settled. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | The application lacks the route's scope (PERMISSION_REQUIRED). Also: invalid apiKey (API_KEY_MISSING_OR_INVALID), app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Schedule that does not exist, belongs to another accounting firm, was created by a person in the portal or by another application, or belongs to a client that reads hide: the same response for all (SCHEDULE_NOT_FOUND). | `string` |
| `409` | Request with the same key in progress (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | The same Idempotency-Key with a different request (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Postgres limit (SCHEDULE_RATE_LIMITED): 200 schedule writes per accounting firm per day (São Paulo midnight). Also the per-application limit of 300 requests per minute (TOO_MANY_REQUESTS). | `string` |

## GET /contadores/v1/clients/{id}/fiscal-status — State of the client's tax document capture

Certificate and capture channels, live from Radar; with Radar down, the last stored check. Follows the read rule and that of GET .../fiscal-documents: without active capture, without fiscal sharing, or with Radar turned off, only enabled false. Recorded in the client's Activity. In the Test environment (SANDBOX), stateless echo: the test portfolio client that shares fiscal data responds with a fixed VALID certificate; the others, enabled false. Only exists with API writes enabled; when disabled, the route responds 404. Read: requires no scope.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/fiscal-status" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

OK.

```json
{
  "enabled": true,
  "certificate": {
    "status": "string",
    "notAfter": "2026-01-15T12:00:00.000Z",
    "daysToExpiry": 0
  },
  "channels": [
    {
      "channel": "string",
      "enabled": true,
      "lastRunAt": "2026-01-15T12:00:00.000Z",
      "nextAllowedRunAt": "2026-01-15T12:00:00.000Z",
      "lastOutcome": "string"
    }
  ],
  "coverage": {
    "key": "string"
  },
  "checkedAt": "2026-01-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID). Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, archived, revoked, legacy from the V1 portal, without a V2 link or with a policy under review: the same response for all (CLIENT_NOT_FOUND). | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |
| `503` | Radar unavailable and no stored check (FISCAL_UNAVAILABLE). | `string` |

## GET /contadores/v1/clients/{id}/fiscal-summary — Client's monthly tax summary

NF-e, NFS-e and CT-e of the month by type and direction, up to 5000 documents. Same rule as GET .../fiscal-status. Limit in Postgres (FISCAL_RATE_LIMITED): 1000 summaries per accounting firm per day (midnight São Paulo time), because each one goes through the Radar. Recorded in the client's Activity. In the Test environment (SANDBOX), counts the month's test documents. Only exists with API writes enabled; when disabled, the route responds 404. Read: requires no scope.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes |  |
| `month` | query | `string` | yes | YYYY-MM. |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/fiscal-summary?month=string" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

OK.

```json
{
  "enabled": true,
  "month": "string",
  "total": 0,
  "byType": {
    "NFe": 0,
    "NFSe": 0,
    "CTe": 0
  },
  "byDirection": {
    "IN": 0,
    "OUT": 0
  },
  "truncated": true
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | month missing or not in YYYY-MM (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID). Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `404` | Client that does not exist, belongs to another accounting firm, is outside the application's reach, archived, revoked, legacy from the V1 portal, without a V2 link or with a policy under review: the same response for all (CLIENT_NOT_FOUND). | `string` |
| `429` | Summary limit (FISCAL_RATE_LIMITED): 1000 per accounting firm per day. Also the per-application limit of 300 requests per minute (TOO_MANY_REQUESTS). | `string` |
| `503` | Radar unavailable (FISCAL_UNAVAILABLE). | `string` |

## GET /contadores/v1/audit-trail — Accounting firm's audit trail

Only the actions of the firm's current members and of its CONTADORES applications, newest to oldest. Actions from the client portal, from anyone outside the firm or from another firm's application never enter, nor do rows about clients the application does not read. Ids only: never name, email, phone, URL or metadata. Cursor pagination. In the Test environment (SANDBOX), stateless echo: empty trail. Only exists with API writes enabled; when disabled, the route answers 404. Read: requires no scope.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | `integer` | no | 1 to 100; default 50. |
| `cursor` | query | `string` | no | The nextCursor from the previous page. |
| `action` | query | `string` | no | Only this action (e.g., CONTADORES_API_EXPORT_TEMPLATE_CREATED). |
| `actorType` | query | `string` | no | MEMBER or APPLICATION. Values: `MEMBER`, `APPLICATION`. |
| `userId` | query | `string (uuid)` | no | Only this member. |
| `applicationId` | query | `string (uuid)` | no | Only this application. |
| `from` | query | `string (date)` | no | Start day (YYYY-MM-DD, São Paulo), inclusive. |
| `to` | query | `string (date)` | no | End day (YYYY-MM-DD, São Paulo), inclusive. |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/audit-trail" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

OK.

```json
{
  "results": [
    {
      "id": "string",
      "action": "string",
      "actorType": "MEMBER",
      "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "applicationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "keyId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdAt": "2026-01-15T12:00:00.000Z"
    }
  ],
  "nextCursor": "string"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid filter, limit or cursor, or from after to (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID). Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |

## GET /contadores/v1/notifications — Accounting firm notifications

List only: no route marks them as read. Without the content (payload). Only the groups bank, certificate, invites, exports and access; credit and billing notices stay in the portal. A client notice only appears if the application reads the client; the accounting firm's own notices (clientId null) always do. Newest to oldest. In the Test environment (SANDBOX), stateless echo: empty list. Only exists with API writes enabled; when disabled, the route responds 404. Read: requires no scope.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `severity` | query | `string` | no | CRITICAL, WARNING or INFO. Values: `CRITICAL`, `WARNING`, `INFO`. |
| `group` | query | `string` | no | bank, certificate, invites, exports or access. Values: `bank`, `certificate`, `invites`, `exports`, `access`. |
| `unread` | query | `boolean` | no | true: unread only. |
| `limit` | query | `integer` | no | 1 to 200; default 50. Notices about clients outside the reach are removed after the limit is applied, so the page may come back smaller. |

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/notifications" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

OK.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "kind": "string",
      "severity": "CRITICAL",
      "readAt": "2026-01-15T12:00:00.000Z",
      "createdAt": "2026-01-15T12:00:00.000Z"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid severity, group, unread or limit (VALIDATION_ERROR). | `string` |
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID). Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |

## GET /contadores/v1/plan — Accounting firm's plan

Status, usage and limit of the Contadores plan. Read-only and nothing about payment (Q6): no price, billing link, due date or purchase. In the Test environment (SANDBOX), a fixed active monthly plan sized to the test portfolio. Only exists with API writes enabled; when disabled, the route answers 404. Read: requires no scope.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request example

```bash
curl -X GET "https://api.malvo.io/contadores/v1/plan" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

OK.

```json
{
  "status": "string",
  "plan": "string",
  "accessState": "full",
  "limit": 0,
  "used": 0,
  "usageWarning": true
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `401` | App disabled or deleted, or key revoked or expired (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Contadores plan blocked for non-payment (ACCOUNTING_BILLING_BLOCKED): settle the billing in the Malvo dashboard. New plan not yet accepted (PLAN_ACCEPTANCE_REQUIRED): an owner or administrator accepts it in the Malvo dashboard and access is restored immediately. Production only. | `string` |
| `403` | apiKey missing, invalid or expired (API_KEY_MISSING_OR_INVALID). Also: app is not of the CONTADORES product (APPLICATION_PRODUCT_FORBIDDEN), Contadores not enabled (CONTADORES_NOT_ENABLED) or account closed (ACCOUNT_CLOSED). Production application awaiting Malvo's approval (CONTADORES_APPLICATION_PENDING_APPROVAL). Account unavailable (TEAM_SUSPENDED): contact Malvo support and do not retry the call. | `string` |
| `429` | Per-application limit: 300 requests per minute (TOO_MANY_REQUESTS). Headers RateLimit-Limit, RateLimit-Reset and Retry-After. | `string` |
| `503` | Plan unavailable at the moment (PLAN_UNAVAILABLE). | `string` |
