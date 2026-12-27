# Malvo — Transactions & Categories

> Generated from `openapi/transactions.json` by `scripts/generate_reference.py`. Do not edit by hand.

Endpoints for reading transactions, transaction categories, customer category rules and merchant lookup by CNPJ in the Malvo API. The wire contract keeps paths, fields and formats stable. All endpoints require the `X-API-KEY` header. Transactions cover up to 12 months of history and reflect what the item's last execution collected — these endpoints do not trigger a sync. Prose in English; field and enum names in English, as on the wire.

- Base URL: `https://api.malvo.io`
- Authentication: exchange `clientId` and `clientSecret` for an `apiKey` in `POST /auth` and send it in the `X-API-KEY` header (2-hour TTL). Do this on the server only.
- Format: JSON (`Content-Type: application/json`).
- Errors: `GlobalErrorResponse` envelope (`code`, `message`, `codeDescription`). See [the overview](../overview.md).

## Operations

- `GET /v2/transactions` — List transactions (cursor-based, current)
- `GET /transactions` — List transactions (page-based, deprecated)
- `GET /transactions/{id}` — Retrieve transaction
- `PATCH /transactions/{id}` — Update transaction category
- `GET /categories` — List categories
- `GET /categories/{id}` — Retrieve category
- `GET /categories/rules` — List category rules
- `POST /categories/rules` — Create category rule
- `GET /merchants` — Look up merchants by CNPJ

## GET /v2/transactions — List transactions (cursor-based, current)

**Current endpoint.** Lists the transactions of an account using cursor pagination. There is no `pageSize` parameter: the server controls the page size (500 per page). Keep requesting with the query string returned in `next` (or extract `after`) until `next` is `null`. The cursor encodes `date|id` of the last row (base64) — treat it as opaque.

Filters by `accountId` (required) — there is no filter by `itemId`. `dateFrom` **cannot** be combined with `createdAtFrom`. Covers up to 12 months of history. next contains only accountId and after. Reapply ids/dateFrom/dateTo/createdAtFrom on every page; do not drop the filters of the initial query.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `accountId` | query | `string (uuid)` | yes | Primary identifier of the account. |
| `ids` | query | `string` | no | Comma-separated list of transaction ids. Maximum of 500 ids per request. |
| `dateFrom` | query | `string (date)` | no | Transactions with `date >= dateFrom` (inclusive). Format `yyyy-mm-dd`. **Cannot be combined with `createdAtFrom`.** |
| `dateTo` | query | `string (date)` | no | Transactions with `date <= dateTo` (inclusive). Format `yyyy-mm-dd`. |
| `createdAtFrom` | query | `string (date-time)` | no | Filters by ingestion time (`createdAt`) — use it for incremental sync. Format `yyyy-mm-ddThh:mm:ss.000Z`. |
| `after` | query | `string` | no | Opaque cursor obtained from the `next` field of the previous response. |

### Request example

```bash
curl -X GET "https://api.malvo.io/v2/transactions?accountId=3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Page of transactions with a cursor for the next page.

```json
{
  "results": [
    {
      "id": "a8534c85-53ce-4f21-94d7-50e9d2ee4957",
      "description": "* PROV * COMPRA TESOURO DIRETO CLIENTES",
      "descriptionRaw": "* PROV * COMPRA TESOURO DIRETO CLIENTES",
      "currencyCode": "BRL",
      "amount": -212.45,
      "date": "2020-10-15T00:00:00.000Z",
      "balance": 4439.4,
      "category": "Fixed Income Investment",
      "accountId": "562b795d-1653-429f-be86-74ead9502813",
      "providerCode": null,
      "status": "POSTED",
      "paymentData": null,
      "type": "DEBIT",
      "providerId": null,
      "createdAt": "2026-10-15T12:00:00.000Z",
      "updatedAt": "2026-10-15T12:00:00.000Z"
    }
  ],
  "next": "?accountId=562b795d-1653-429f-be86-74ead9502813&after=MjAyMC0xMC0xNVQwMDowMDowMC4wMDBafGE4NTM0Yzg1LTUzY2UtNGYyMS05NGQ3LTUwZTlkMmVlNDk1Nw=="
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid parameters: `accountId` missing/invalid, invalid cursor or too many ids. | `IDS_PARAMETER_EXCEEDS_MAX_LENGTH` |
| `500` | Internal server error. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `409` | ITEM_CONSENT_TERMINATED: read scoped to an Item/account whose authorization has ended. Reconnect the same Item. Listings without itemId omit sources without authorization. | `ITEM_CONSENT_TERMINATED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /transactions — List transactions (page-based, deprecated)

> **Deprecated.**

**Deprecated.** Lists an account's transactions using page-based pagination (envelope `{ total, totalPages, page, results }`). Kept for compatibility. Prefer `GET /v2/transactions` (cursor-based).

Filters by `accountId` (required) — there is no filter by `itemId`. If `ids` is given, `from`/`to` are discarded. Covers up to 12 months of history.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `accountId` | query | `string (uuid)` | yes | Primary identifier of the account. |
| `ids` | query | `string` | no | Up to 500 comma-separated IDs. |
| `from` | query | `string (date)` | no | Filters `date >= from`. Format `yyyy-mm-dd`. |
| `to` | query | `string (date)` | no | Filters `date <= to`. Format `yyyy-mm-dd`. |
| `billId` | query | `string` | no | Filters the credit card transactions of one bill (`creditCardMetadata.billId`). `total` and the pages count only that bill. A bill that does not exist or belongs to another account returns empty `results` and `total` 0. |
| `pageSize` | query | `integer` | no | Page size (1–500). Default 500. Default: `20`. |
| `page` | query | `integer` | no | Page (1-based). Default 1. Default: `1`. |
| `createdAtFrom` | query | `string (date-time)` | no | Filters by ingestion time. Format `yyyy-mm-ddThh:mm:ss.000Z`. |

### Request example

```bash
curl -X GET "https://api.malvo.io/transactions?accountId=3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Page of transactions (paginated envelope).

```json
{
  "total": 8,
  "totalPages": 1,
  "page": 1,
  "results": [
    {
      "id": "a8534c85-53ce-4f21-94d7-50e9d2ee4957",
      "description": "* PROV * COMPRA TESOURO DIRETO CLIENTES",
      "descriptionRaw": "* PROV * COMPRA TESOURO DIRETO CLIENTES",
      "currencyCode": "BRL",
      "amount": -212.45,
      "date": "2020-10-15T00:00:00.000Z",
      "balance": 4439.4,
      "category": "Fixed Income Investment",
      "accountId": "562b795d-1653-429f-be86-74ead9502813",
      "providerCode": null,
      "status": "POSTED",
      "paymentData": null,
      "type": "DEBIT",
      "providerId": null,
      "createdAt": "2026-10-15T12:00:00.000Z",
      "updatedAt": "2026-10-15T12:00:00.000Z"
    },
    {
      "id": "05c693bf-c196-47ea-a28c-8251d6bb8a06",
      "description": "PAGO NETFLIX SERV",
      "descriptionRaw": "PAGO NETFLIX SERV",
      "currencyCode": "USD",
      "amount": -58,
      "amountInAccountCurrency": -298.19,
      "date": "2020-10-15T00:00:00.000Z",
      "balance": 4651.85,
      "category": "Video streaming",
      "accountId": "562b795d-1653-429f-be86-74ead9502813",
      "providerCode": null,
      "status": "POSTED",
      "paymentData": null,
      "type": "DEBIT",
      "providerId": null,
      "merchant": {
        "name": "Netflix",
        "businessName": "NETFLIX ENTRETENIMENTO BRASIL LTDA.",
        "cnpj": "00000000000000",
        "category": "Video streaming",
        "cnae": "5911100"
      },
      "createdAt": "2026-10-15T12:00:00.000Z",
      "updatedAt": "2026-10-15T12:00:00.000Z"
    },
    {
      "id": "ff9ed929-edc4-408c-a959-d51f79ab1814",
      "description": "MERCADOLIVRE*2PRODUTOS",
      "currencyCode": "BRL",
      "amount": 159.2,
      "date": "2020-10-14T00:00:00.000Z",
      "balance": 2468.84,
      "category": "Investment",
      "accountId": "562b795d-1653-429f-be86-74ead9502813",
      "providerCode": null,
      "status": "POSTED",
      "paymentData": null,
      "type": "CREDIT",
      "creditCardMetadata": {
        "totalAmount": 320,
        "totalInstallments": 2,
        "installmentNumber": 2,
        "purchaseDate": "2020-09-14T00:00:00.000Z",
        "payeeMCC": 1234,
        "cardNumber": "0597",
        "billId": "abced929-edc4-408c-a959-d51f79ab1123"
      },
      "providerId": null,
      "createdAt": "2026-10-15T12:00:00.000Z",
      "updatedAt": "2026-10-15T12:00:00.000Z"
    },
    {
      "id": "6ec156fe-e8ac-4d9a-a4b3-7770529ab01c",
      "description": "TED Example",
      "descriptionRaw": null,
      "currencyCode": "BRL",
      "amount": 1500,
      "date": "2020-10-14T00:00:00.000Z",
      "balance": 3500,
      "category": "Transfer",
      "accountId": "03cc0eff-4ec5-495c-adb3-1ef9611624fc",
      "providerCode": "123456",
      "type": "CREDIT",
      "status": "POSTED",
      "operationType": "TED",
      "paymentData": {
        "payer": {
          "name": "Tiago Rodrigues Santos",
          "branchNumber": "090",
          "accountNumber": "1234-5",
          "routingNumber": "001",
          "documentNumber": {
            "type": "CPF",
            "value": "882.937.076-24"
          }
        },
        "reason": "Taxa de serviço",
        "receiver": {
          "name": "Loja Exemplo Ltda",
          "branchNumber": "999",
          "accountNumber": "9876-1",
          "routingNumber": "002",
          "documentNumber": {
            "type": "CNPJ",
            "value": "11.222.333/0001-82"
          }
        },
        "paymentMethod": "TED",
        "referenceNumber": "123456789"
      },
      "providerId": null,
      "createdAt": "2026-10-15T12:00:00.000Z",
      "updatedAt": "2026-10-15T12:00:00.000Z"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid parameters (e.g.: `accountId` missing or not a UUID). |  |
| `500` | Internal server error. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `409` | ITEM_CONSENT_TERMINATED: read scoped to an Item/account whose authorization has ended. Reconnect the same Item. Listings without itemId omit sources without authorization. | `ITEM_CONSENT_TERMINATED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /transactions/{id} — Retrieve transaction

Retrieves a transaction by its primary identifier.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Primary identifier of the transaction. |

### Request example

```bash
curl -X GET "https://api.malvo.io/transactions/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Transaction object.

```json
{
  "id": "a8534c85-53ce-4f21-94d7-50e9d2ee4957",
  "description": "* PROV * COMPRA TESOURO DIRETO CLIENTES",
  "descriptionRaw": "* PROV * COMPRA TESOURO DIRETO CLIENTES",
  "currencyCode": "BRL",
  "amount": -212.45,
  "date": "2020-10-15T00:00:00.000Z",
  "balance": 4439.4,
  "category": "Fixed Income Investment",
  "accountId": "562b795d-1653-429f-be86-74ead9502813",
  "providerCode": null,
  "status": "POSTED",
  "paymentData": null,
  "type": "DEBIT",
  "providerId": null,
  "createdAt": "2026-10-15T12:00:00.000Z",
  "updatedAt": "2026-10-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `404` | Transaction not found. | `TRANSACTION_NOT_FOUND` |
| `500` | Internal server error. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## PATCH /transactions/{id} — Update transaction category

Recategorizes a transaction. The correction is persisted (subsequent reads return the corrected category), feeds the classifier and automatically creates a **Category Rule** for the client (see `POST /categories/rules`).

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Primary identifier of the transaction. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `categoryId` | `string` | yes | Id of the category to assign (8 numeric digits). |

### Request example

```bash
curl -X PATCH "https://api.malvo.io/transactions/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "categoryId": "07010000"
}'
```

### Response 200

The updated transaction (full object, with the new `category` + `categoryId`).

```json
{
  "id": "a8534c85-53ce-4f21-94d7-50e9d2ee4957",
  "description": "* PROV * COMPRA TESOURO DIRETO CLIENTES",
  "descriptionRaw": "* PROV * COMPRA TESOURO DIRETO CLIENTES",
  "currencyCode": "BRL",
  "amount": -212.45,
  "date": "2020-10-15T00:00:00.000Z",
  "balance": 4439.4,
  "category": "Telecommunications",
  "categoryId": "07010000",
  "accountId": "562b795d-1653-429f-be86-74ead9502813",
  "providerCode": null,
  "status": "POSTED",
  "paymentData": null,
  "type": "DEBIT",
  "providerId": null,
  "createdAt": "2026-10-15T12:00:00.000Z",
  "updatedAt": "2026-10-15T12:00:00.000Z"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid transaction id or malformed body. |  |
| `404` | Transaction not found. |  |
| `500` | Internal server error. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /categories — List categories

Lists the transaction category catalog. Provide `parentId` to return only the children of a category. Single-page paginated envelope (`totalPages` is always 1).

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `parentId` | query | `string` | no | Returns only the children of this category. |

### Request example

```bash
curl -X GET "https://api.malvo.io/categories" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Page of categories.

```json
{
  "page": 1,
  "total": 2,
  "totalPages": 1,
  "results": [
    {
      "id": "01000000",
      "description": "Income",
      "descriptionTranslated": "Renda"
    },
    {
      "id": "01010000",
      "description": "Salary/pro-labore",
      "descriptionTranslated": "Salário",
      "parentId": "01000000",
      "parentDescription": "Income"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `500` | Internal server error. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /categories/{id} — Retrieve category

Retrieves a category by its id (8 numeric digits).

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | yes | Category id (8 numeric digits). |

### Request example

```bash
curl -X GET "https://api.malvo.io/categories/01010000" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Category object.

```json
{
  "id": "01010000",
  "description": "Salary/pro-labore",
  "descriptionTranslated": "Salário",
  "parentId": "01000000",
  "parentDescription": "Income"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `404` | Category not found. | `CATEGORY_NOT_FOUND` |
| `500` | Internal server error. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /categories/rules — List category rules

Lists the client's category rules (page shape). Rules are **client-wide** (scoped to the API `clientId`), not per item or per user.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request example

```bash
curl -X GET "https://api.malvo.io/categories/rules" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Page of category rules.

```json
{
  "page": 1,
  "total": 1,
  "totalPages": 1,
  "results": [
    {
      "description": "uber payment",
      "category": "Salary/pro-labore",
      "categoryId": "05000000",
      "clientId": "03cc0eff-4ec5-495c-adb3-1ef9611624fc",
      "transactionType": "DEBIT",
      "accountType": "CHECKING_ACCOUNT"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `500` | Internal server error. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## POST /categories/rules — Create category rule

Creates a customer category rule. The text in `description` is matched against transaction descriptions (case-insensitive). Rules are applied BEFORE the classifier. `category` in the response is the resolved description of `categoryId`.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `description` | `string` | yes | Text matched against transaction descriptions (case-insensitive). |
| `categoryId` | `string` | yes | Category to assign. |
| `transactionType` | `string` | no | Restricts the rule to `DEBIT` or `CREDIT` transactions. Values: `DEBIT`, `CREDIT`. |
| `accountType` | `string` | no | Restricts the rule to `CHECKING_ACCOUNT` or `CREDIT_CARD` accounts. Values: `CHECKING_ACCOUNT`, `CREDIT_CARD`. |
| `matchType` | `string` | no | Matching mode. Default `exact`. Values: `exact`, `contains`, `startsWith`, `endsWith`. |

### Request example

```bash
curl -X POST "https://api.malvo.io/categories/rules" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "description": "uber payment",
  "categoryId": "05000000",
  "transactionType": "DEBIT",
  "accountType": "CHECKING_ACCOUNT"
}'
```

### Response 200

The created rule.

```json
{
  "description": "uber payment",
  "category": "Salary/pro-labore",
  "categoryId": "05000000",
  "clientId": "03cc0eff-4ec5-495c-adb3-1ef9611624fc",
  "transactionType": "DEBIT",
  "accountType": "CHECKING_ACCOUNT"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid body (e.g., `description` missing/not a string). |  |
| `404` | `categoryId` does not match any category. | `CATEGORY_NOT_FOUND` |
| `500` | Internal server error. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /merchants — Look up merchants by CNPJ

Resolves a list of CNPJs into establishment records. Each submitted CNPJ falls into exactly one of three buckets: `foundMerchants`, `notFoundMerchants` (valid CNPJs absent from the database) or `invalidCnpjs` (malformed entries).

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `cnpjs` | query | `string` | yes | Comma-separated list of CNPJs, **digits only** (e.g. `11222333000182,11444777000162`). |

### Request example

```bash
curl -X GET "https://api.malvo.io/merchants?cnpjs=11222333000182,11444777000162" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Lookup result, partitioned into three buckets.

```json
{
  "foundMerchants": [
    {
      "businessName": "BANCO EXEMPLO S.A.",
      "cnpj": "11222333000182",
      "name": "BANCO EXEMPLO",
      "cnae": "6422100",
      "category": "Banking"
    }
  ],
  "notFoundMerchants": [],
  "invalidCnpjs": []
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | `cnpjs` parameter missing or malformed. |  |
| `500` | Internal server error. | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
