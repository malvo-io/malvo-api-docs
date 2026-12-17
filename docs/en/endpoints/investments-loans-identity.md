# Malvo — Investments, Credit & Identity

> Generated from `openapi/investments-loans-identity.json` by `scripts/generate_reference.py`. Do not edit by hand.

Read endpoints for Malvo's **Investments**, **Credit (Loans/Financing)** and **Identity** products. The API keeps paths, fields and enums stable and runs on a single host: `https://api.malvo.io`.

All products hang off an **item** (`itemId` = a user↔institution connection). These endpoints only read what the item's last run collected — they do not trigger a sync.

**Authentication:** every endpoint requires the header `X-API-KEY: <apiKey>`. A missing/invalid key returns `403` with `codeDescription: API_KEY_MISSING_OR_INVALID`.

**Conventions:** dates in ISO 8601 UTC; monetary values always as JSON numbers (never strings); currency codes in ISO 4217 (`BRL`, `USD`); resource ids in UUID. Prose is in English; fields and enums remain in English.

- Base URL: `https://api.malvo.io`
- Authentication: exchange `clientId` and `clientSecret` for an `apiKey` in `POST /auth` and send it in the `X-API-KEY` header (2-hour TTL). Do this on the server only.
- Format: JSON (`Content-Type: application/json`).
- Errors: `GlobalErrorResponse` envelope (`code`, `message`, `codeDescription`). See [the overview](../overview.md).

## Operations

- `GET /investments` — List investments
- `GET /investments/{id}` — Retrieve investment
- `GET /investments/{id}/transactions` — List investment transactions
- `GET /loans` — List credit operations
- `GET /loans/{id}` — Retrieve credit operation
- `GET /identity` — Get identity by item
- `GET /identity/{id}` — Retrieve identity

## GET /investments — List investments

Retrieves all investment positions collected for the given item. Response in page format `{ page, total, totalPages, results }`.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `itemId` | query | `string (uuid)` | yes | Primary identifier of the item. |
| `type` | query | `string` | no | Filters by investment type. Values: `COE`, `EQUITY`, `ETF`, `FIXED_INCOME`, `MUTUAL_FUND`, `SECURITY`, `OTHER`. |
| `pageSize` | query | `integer` | no | Page size. Default 500. Default: `20`. |
| `page` | query | `integer` | no | Page (1-based). Default 1. Default: `1`. |

### Request example

```bash
curl -X GET "https://api.malvo.io/investments?itemId=3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Page of investments.

```json
{
  "page": 1,
  "total": 3,
  "totalPages": 1,
  "results": [
    {
      "id": "f77eccf4-7714-498e-92a9-1bebe70335d9",
      "code": "12.345.678/0001-00",
      "name": "Fundo Exemplo FIC de FIM",
      "balance": 1359.39,
      "currencyCode": "BRL",
      "type": "MUTUAL_FUND",
      "subtype": "MULTIMARKET_FUND",
      "lastMonthRate": 0.24,
      "annualRate": 3.24,
      "lastTwelveMonthsRate": 3,
      "itemId": "207f5bcd-312a-439c-abbe-166b6632c980",
      "value": 500,
      "quantity": 3,
      "amount": 1500,
      "taxes": 40.61,
      "taxes2": 100,
      "date": "2020-07-19T18:27:41.802Z",
      "owner": "John Doe",
      "number": null,
      "amountProfit": 310.5,
      "amountWithdrawal": 1310.5,
      "amountOriginal": 1000,
      "status": "ACTIVE"
    },
    {
      "id": "2a96b873-53bb-4d16-a3d8-385a57e78d7e",
      "number": null,
      "name": "CDB1194KL0Z - BANCO EXEMPLO S.A.",
      "balance": 2000,
      "currencyCode": "BRL",
      "type": "FIXED_INCOME",
      "subtype": "CDB",
      "itemId": "207f5bcd-312a-439c-abbe-166b6632c980",
      "code": "0001-02",
      "amount": 2500,
      "taxes": null,
      "taxes2": null,
      "date": "2020-07-19T18:27:41.802Z",
      "owner": "John Doe",
      "rate": 30,
      "rateType": "CDI",
      "fixedAnnualRate": 10.5,
      "amountProfit": null,
      "amountWithdrawal": 2000,
      "amountOriginal": 1000,
      "issuer": "Banco Exemplo S.A.",
      "issuerCNPJ": "11.222.333/0001-82",
      "issueDate": "2020-07-19T18:27:41.802Z",
      "purchaseDate": "2020-07-15T10:00:00.000Z",
      "status": "ACTIVE"
    },
    {
      "id": "ded7d2f1-6b90-44a8-9ace-de747b9f5bfe",
      "number": "123456-2",
      "name": "Previdência Exemplo",
      "balance": 1359.39,
      "currencyCode": "BRL",
      "type": "SECURITY",
      "subtype": "RETIREMENT",
      "annualRate": 3.24,
      "itemId": "207f5bcd-312a-439c-abbe-166b6632c980",
      "code": null,
      "value": 500,
      "quantity": 3,
      "amount": 1500,
      "taxes": 0,
      "taxes2": 0,
      "date": "2020-07-19T18:27:41.802Z",
      "owner": "John Doe",
      "amountProfit": 359.39,
      "amountWithdrawal": 1310.5,
      "status": "ACTIVE"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | `itemId` missing or invalid. |  |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `500` | Internal error. | `INTERNAL_SERVER_ERROR` |
| `409` | ITEM_CONSENT_TERMINATED: read scoped to an Item/account whose authorization has ended. Reconnect the same Item. Listings without itemId omit sources without authorization. | `ITEM_CONSENT_TERMINATED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /investments/{id} — Retrieve investment

Returns a single investment position by its identifier.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Primary identifier of the investment. |

### Request example

```bash
curl -X GET "https://api.malvo.io/investments/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Investment object.

```json
{
  "id": "2a96b873-53bb-4d16-a3d8-385a57e78d7e",
  "number": null,
  "name": "CDB1194KL0Z - BANCO EXEMPLO S.A.",
  "balance": 2000,
  "currencyCode": "BRL",
  "type": "FIXED_INCOME",
  "subtype": "CDB",
  "itemId": "207f5bcd-312a-439c-abbe-166b6632c980",
  "code": "0001-02",
  "amount": 2500,
  "taxes": null,
  "taxes2": null,
  "date": "2020-07-19T18:27:41.802Z",
  "owner": "John Doe",
  "rate": 30,
  "rateType": "CDI",
  "fixedAnnualRate": 10.5,
  "amountProfit": null,
  "amountWithdrawal": 2000,
  "amountOriginal": 1000,
  "issuer": "Banco Exemplo S.A.",
  "issuerCNPJ": "11.222.333/0001-82",
  "issueDate": "2020-07-19T18:27:41.802Z",
  "purchaseDate": "2020-07-15T10:00:00.000Z",
  "status": "ACTIVE"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `404` | Investment not found. | `INVESTMENT_NOT_FOUND` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `500` | Internal error. | `INTERNAL_SERVER_ERROR` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /investments/{id}/transactions — List investment transactions

Lists the movements (contributions, redemptions, taxes, interest, amortizations) of an investment. Response in the page format `{ total, totalPages, page, results }`.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Identifier of the investment. |
| `pageSize` | query | `integer` | no | Page size. Default 500. Default: `20`. |
| `page` | query | `integer` | no | Page (1-based). Default 1. Default: `1`. |

### Request example

```bash
curl -X GET "https://api.malvo.io/investments/3fa85f64-5717-4562-b3fc-2c963f66afa6/transactions" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Page of investment transactions.

```json
{
  "total": 2,
  "totalPages": 1,
  "page": 1,
  "results": [
    {
      "id": "910419d2-e833-41f2-af43-080693f7ef8a",
      "amount": 60000,
      "description": null,
      "value": 1200,
      "quantity": 50,
      "tradeDate": "2021-09-15T00:00:00.000Z",
      "date": "2021-09-15T00:00:00.000Z",
      "type": "SELL",
      "movementType": "DEBIT",
      "netAmount": null,
      "agreedRate": null,
      "brokerageNumber": null,
      "expenses": {}
    },
    {
      "id": "f24f7eec-5a5b-4e54-8727-d40b0b91115a",
      "amount": 110000,
      "description": null,
      "value": 1100,
      "quantity": 100,
      "tradeDate": "2021-09-01T00:00:00.000Z",
      "date": "2021-09-01T00:00:00.000Z",
      "type": "BUY",
      "movementType": "CREDIT",
      "netAmount": 10000,
      "agreedRate": null,
      "brokerageNumber": "1234",
      "expenses": {}
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `500` | Internal error. | `INTERNAL_SERVER_ERROR` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /loans — List credit operations

Retrieves all credit operations collected for the given item. Response in page format `{ page, total, totalPages, results }` (single page). The fields `installments.typeNumberOfInstallments` and `installments.typeContractRemaining` are transitioning to English: new or updated operations come in English (e.g. `MONTH`) and older records may come in Portuguese (e.g. `MES`) until the next update. Accept both values when reading.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `itemId` | query | `string (uuid)` | yes | Primary identifier of the item. |

### Request example

```bash
curl -X GET "https://api.malvo.io/loans?itemId=3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Page of credit operations.

```json
{
  "page": 1,
  "total": 1,
  "totalPages": 1,
  "results": [
    {
      "id": "05c693bf-c196-47ea-a28c-8251d6bb8a06",
      "itemId": "5e9f8f8f-f8f8-4f8f-8f8f-8f8f8f8f8f8f",
      "contractNumber": "000000721792794",
      "ipocCode": "92792126019929279212650822221989319252576",
      "productName": "Crédito Pessoal Consignado",
      "type": "CREDITO_PESSOAL_COM_CONSIGNACAO",
      "date": "2023-07-20T00:00:00",
      "contractDate": "2022-08-01T00:00:00",
      "disbursementDates": [
        "2018-01-15T00:00:00"
      ],
      "settlementDate": "2018-01-15T00:00:00",
      "contractAmount": 50000,
      "currencyCode": "BRL",
      "dueDate": "2028-01-15T00:00:00",
      "installmentPeriodicity": "MONTHLY",
      "installmentPeriodicityAdditionalInfo": "",
      "firstInstallmentDueDate": "2018-02-15T00:00:00",
      "CET": 0.29,
      "amortizationScheduled": "SAC",
      "amortizationScheduledAdditionalInfo": "",
      "cnpjConsignee": "11.444.777/0001-62",
      "interestRates": [
        {
          "taxType": "EFETIVA",
          "interestRateType": "SIMPLES",
          "taxPeriodicity": "AA",
          "calculation": "21/252",
          "referentialRateIndexerType": "PRE_FIXADO",
          "referentialRateIndexerSubType": "TJLP",
          "referentialRateIndexerAdditionalInfo": "",
          "preFixedRate": 0.6,
          "postFixedRate": 0.55,
          "additionalInfo": ""
        }
      ],
      "contractedFees": [
        {
          "name": "Renovação de cadastro",
          "code": "CADASTRO",
          "chargeType": "UNICA",
          "charge": "MINIMO",
          "amount": 100000.04,
          "rate": 0.062
        }
      ],
      "contractedFinanceCharges": [
        {
          "type": "JUROS_REMUNERATORIOS_POR_ATRASO",
          "chargeAdditionalInfo": "",
          "chargeRate": 0.07
        }
      ],
      "warranties": [
        {
          "currencyCode": "BRL",
          "type": "CESSAO_DIREITOS_CREDITORIOS",
          "subtype": "NOTAS_PROMISSORIAS_OUTROS_DIREITOS_CREDITO",
          "amount": 1000.04
        }
      ],
      "installments": {
        "typeNumberOfInstallments": "MONTH",
        "totalNumberOfInstallments": 130632,
        "typeContractRemaining": "DAY",
        "contractRemainingNumber": 14600,
        "paidInstallments": 73,
        "dueInstallments": 57,
        "pastDueInstallments": 73,
        "balloonPayments": [
          {
            "dueDate": "2021-05-21T00:00:00",
            "amount": {
              "value": 1000.04,
              "currencyCode": "BRL"
            }
          }
        ]
      },
      "payments": {
        "contractOutstandingBalance": 1000.04,
        "releases": [
          {
            "isOverParcelPayment": true,
            "installmentId": "WGx0aExYcEJMVm93TFRsZFcyRXRla0V0V2pBdE9Wd3RYWH",
            "paidDate": "2021-05-21T00:00:00",
            "currencyCode": "BRL",
            "paidAmount": 1000.04,
            "overParcel": {
              "fees": [
                {
                  "name": "Reavaliação periódica do bem",
                  "code": "aval_bem",
                  "amount": 100000.04
                }
              ],
              "charges": [
                {
                  "type": "JUROS_REMUNERATORIOS_POR_ATRASO",
                  "additionalInfo": "",
                  "amount": 1000.04
                }
              ]
            }
          }
        ]
      },
      "kind": "LOAN"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | `itemId` missing or invalid. |  |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `500` | Internal error. | `INTERNAL_SERVER_ERROR` |
| `409` | ITEM_CONSENT_TERMINATED: read scoped to an Item/account whose authorization has ended. Reconnect the same Item. Listings without itemId omit sources without authorization. | `ITEM_CONSENT_TERMINATED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /loans/{id} — Retrieve credit operation

Returns a single credit operation by its identifier. The `installments.typeNumberOfInstallments` and `installments.typeContractRemaining` fields are transitioning to English: new or updated operations come in English (e.g., `MONTH`) and older records may come in Portuguese (e.g., `MES`) until the next update. Accept both values when reading.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Primary identifier of the credit operation. |

### Request example

```bash
curl -X GET "https://api.malvo.io/loans/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Loan object.

**Operation recorded or updated after the transition (English)**

```json
{
  "id": "05c693bf-c196-47ea-a28c-8251d6bb8a06",
  "itemId": "5e9f8f8f-f8f8-4f8f-8f8f-8f8f8f8f8f8f",
  "contractNumber": "000000721792794",
  "ipocCode": "92792126019929279212650822221989319252576",
  "productName": "Crédito Pessoal Consignado",
  "type": "CREDITO_PESSOAL_COM_CONSIGNACAO",
  "kind": "LOAN",
  "date": "2023-07-20T00:00:00",
  "contractDate": "2022-08-01T00:00:00",
  "disbursementDates": [
    "2018-01-15T00:00:00"
  ],
  "settlementDate": "2018-01-15T00:00:00",
  "contractAmount": 50000,
  "currencyCode": "BRL",
  "dueDate": "2028-01-15T00:00:00",
  "installmentPeriodicity": "MONTHLY",
  "installmentPeriodicityAdditionalInfo": "",
  "firstInstallmentDueDate": "2018-02-15T00:00:00",
  "CET": 0.29,
  "amortizationScheduled": "SAC",
  "amortizationScheduledAdditionalInfo": "",
  "cnpjConsignee": "11.444.777/0001-62",
  "interestRates": [
    {
      "taxType": "EFETIVA",
      "interestRateType": "SIMPLES",
      "taxPeriodicity": "AA",
      "calculation": "21/252",
      "referentialRateIndexerType": "PRE_FIXADO",
      "referentialRateIndexerSubType": "TJLP",
      "referentialRateIndexerAdditionalInfo": "",
      "preFixedRate": 0.6,
      "postFixedRate": 0.55,
      "additionalInfo": ""
    }
  ],
  "contractedFees": [
    {
      "name": "Renovação de cadastro",
      "code": "CADASTRO",
      "chargeType": "UNICA",
      "charge": "MINIMO",
      "amount": 100000.04,
      "rate": 0.062
    }
  ],
  "contractedFinanceCharges": [
    {
      "type": "JUROS_REMUNERATORIOS_POR_ATRASO",
      "chargeAdditionalInfo": "",
      "chargeRate": 0.07
    }
  ],
  "warranties": [
    {
      "currencyCode": "BRL",
      "type": "CESSAO_DIREITOS_CREDITORIOS",
      "subtype": "NOTAS_PROMISSORIAS_OUTROS_DIREITOS_CREDITO",
      "amount": 1000.04
    }
  ],
  "installments": {
    "typeNumberOfInstallments": "MONTH",
    "totalNumberOfInstallments": 130632,
    "typeContractRemaining": "DAY",
    "contractRemainingNumber": 14600,
    "paidInstallments": 73,
    "dueInstallments": 57,
    "pastDueInstallments": 73,
    "balloonPayments": [
      {
        "dueDate": "2021-05-21T00:00:00",
        "amount": {
          "value": 1000.04,
          "currencyCode": "BRL"
        }
      }
    ]
  },
  "payments": {
    "contractOutstandingBalance": 1000.04,
    "releases": [
      {
        "isOverParcelPayment": true,
        "installmentId": "WGx0aExYcEJMVm93TFRsZFcyRXRla0V0V2pBdE9Wd3RYWH",
        "paidDate": "2021-05-21T00:00:00",
        "currencyCode": "BRL",
        "paidAmount": 1000.04,
        "overParcel": {
          "fees": [
            {
              "name": "Reavaliação periódica do bem",
              "code": "aval_bem",
              "amount": 100000.04
            }
          ],
          "charges": [
            {
              "type": "JUROS_REMUNERATORIOS_POR_ATRASO",
              "additionalInfo": "",
              "amount": 1000.04
            }
          ]
        }
      }
    ]
  }
}
```

**Legacy record not yet updated (Portuguese, discontinued)**

```json
{
  "id": "05c693bf-c196-47ea-a28c-8251d6bb8a06",
  "itemId": "5e9f8f8f-f8f8-4f8f-8f8f-8f8f8f8f8f8f",
  "contractNumber": "000000721792794",
  "ipocCode": "92792126019929279212650822221989319252576",
  "productName": "Crédito Pessoal Consignado",
  "type": "CREDITO_PESSOAL_COM_CONSIGNACAO",
  "kind": "LOAN",
  "date": "2023-07-20T00:00:00",
  "contractDate": "2022-08-01T00:00:00",
  "disbursementDates": [
    "2018-01-15T00:00:00"
  ],
  "settlementDate": "2018-01-15T00:00:00",
  "contractAmount": 50000,
  "currencyCode": "BRL",
  "dueDate": "2028-01-15T00:00:00",
  "installmentPeriodicity": "MONTHLY",
  "installmentPeriodicityAdditionalInfo": "",
  "firstInstallmentDueDate": "2018-02-15T00:00:00",
  "CET": 0.29,
  "amortizationScheduled": "SAC",
  "amortizationScheduledAdditionalInfo": "",
  "cnpjConsignee": "11.444.777/0001-62",
  "interestRates": [
    {
      "taxType": "EFETIVA",
      "interestRateType": "SIMPLES",
      "taxPeriodicity": "AA",
      "calculation": "21/252",
      "referentialRateIndexerType": "PRE_FIXADO",
      "referentialRateIndexerSubType": "TJLP",
      "referentialRateIndexerAdditionalInfo": "",
      "preFixedRate": 0.6,
      "postFixedRate": 0.55,
      "additionalInfo": ""
    }
  ],
  "contractedFees": [
    {
      "name": "Renovação de cadastro",
      "code": "CADASTRO",
      "chargeType": "UNICA",
      "charge": "MINIMO",
      "amount": 100000.04,
      "rate": 0.062
    }
  ],
  "contractedFinanceCharges": [
    {
      "type": "JUROS_REMUNERATORIOS_POR_ATRASO",
      "chargeAdditionalInfo": "",
      "chargeRate": 0.07
    }
  ],
  "warranties": [
    {
      "currencyCode": "BRL",
      "type": "CESSAO_DIREITOS_CREDITORIOS",
      "subtype": "NOTAS_PROMISSORIAS_OUTROS_DIREITOS_CREDITO",
      "amount": 1000.04
    }
  ],
  "installments": {
    "typeNumberOfInstallments": "MES",
    "totalNumberOfInstallments": 130632,
    "typeContractRemaining": "DIA",
    "contractRemainingNumber": 14600,
    "paidInstallments": 73,
    "dueInstallments": 57,
    "pastDueInstallments": 73,
    "balloonPayments": [
      {
        "dueDate": "2021-05-21T00:00:00",
        "amount": {
          "value": 1000.04,
          "currencyCode": "BRL"
        }
      }
    ]
  },
  "payments": {
    "contractOutstandingBalance": 1000.04,
    "releases": [
      {
        "isOverParcelPayment": true,
        "installmentId": "WGx0aExYcEJMVm93TFRsZFcyRXRla0V0V2pBdE9Wd3RYWH",
        "paidDate": "2021-05-21T00:00:00",
        "currencyCode": "BRL",
        "paidAmount": 1000.04,
        "overParcel": {
          "fees": [
            {
              "name": "Reavaliação periódica do bem",
              "code": "aval_bem",
              "amount": 100000.04
            }
          ],
          "charges": [
            {
              "type": "JUROS_REMUNERATORIOS_POR_ATRASO",
              "additionalInfo": "",
              "amount": 1000.04
            }
          ]
        }
      }
    ]
  }
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `404` | Credit operation not found. | `LOAN_NOT_FOUND` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `500` | Internal error. | `INTERNAL_SERVER_ERROR` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /identity — Get identity by item

Returns the registration data of the holder of the given item. **The response is a single `IdentityResponse` object** — it is NOT a paginated envelope.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `itemId` | query | `string (uuid)` | yes | Primary identifier of the item. |

### Request example

```bash
curl -X GET "https://api.malvo.io/identity?itemId=3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

IdentityResponse object.

```json
{
  "id": "42888436-62f5-49d2-8cf9-e312c7939509",
  "fullName": "Francisco Sousa",
  "companyName": "Empresa Exemplo Ltda",
  "document": "076.630.975-49",
  "taxNumber": "22.333.444/0001-82",
  "documentType": "CPF",
  "jobTitle": "Comercial",
  "birthDate": "1991-05-01T00:00:00.000Z",
  "establishmentCode": "001",
  "establishmentName": "Estabelecimento Exemplo",
  "addresses": [
    {
      "fullAddress": "Av. Lúcio Costa 1234, Copacabana, Rio de Janeiro, Brasil",
      "country": "Brasil",
      "state": "RJ",
      "city": "Rio de Janeiro",
      "postalCode": "22620-171",
      "primaryAddress": "Av. Lúcio Costa, 1234",
      "type": "Personal",
      "additionalInfo": "Apartamento 101"
    }
  ],
  "phoneNumbers": [
    {
      "type": "Personal",
      "value": "+54 911 12345678"
    }
  ],
  "emails": [
    {
      "type": "Personal",
      "value": "maria.silva@example.com"
    }
  ],
  "relations": [
    {
      "type": "Father",
      "name": "Juan Gonzalez"
    },
    {
      "type": "Spouse",
      "name": "Laura Garcia"
    }
  ],
  "createdAt": "2020-09-30T14:38:12.724Z",
  "updatedAt": "2020-09-30T14:38:12.724Z",
  "itemId": "a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid `itemId`. |  |
| `404` | Identity not found. | `IDENTITY_NOT_FOUND` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `500` | Internal error. | `INTERNAL_SERVER_ERROR` |
| `409` | ITEM_CONSENT_TERMINATED: read scoped to an Item/account whose authorization has ended. Reconnect the same Item. Listings without itemId omit sources without authorization. | `ITEM_CONSENT_TERMINATED` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /identity/{id} — Retrieve identity

Returns the registration data by the identity identifier. **The response is a single `IdentityResponse` object** — it is NOT a paginated envelope.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | yes | Primary identifier of the identity. |

### Request example

```bash
curl -X GET "https://api.malvo.io/identity/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

IdentityResponse object.

```json
{
  "id": "42888436-62f5-49d2-8cf9-e312c7939509",
  "fullName": "Francisco Sousa",
  "companyName": "Empresa Exemplo Ltda",
  "document": "076.630.975-49",
  "taxNumber": "22.333.444/0001-82",
  "documentType": "CPF",
  "jobTitle": "Comercial",
  "birthDate": "1991-05-01T00:00:00.000Z",
  "establishmentCode": "001",
  "establishmentName": "Estabelecimento Exemplo",
  "addresses": [
    {
      "fullAddress": "Av. Lúcio Costa 1234, Copacabana, Rio de Janeiro, Brasil",
      "country": "Brasil",
      "state": "RJ",
      "city": "Rio de Janeiro",
      "postalCode": "22620-171",
      "primaryAddress": "Av. Lúcio Costa, 1234",
      "type": "Personal",
      "additionalInfo": "Apartamento 101"
    }
  ],
  "phoneNumbers": [
    {
      "type": "Personal",
      "value": "+54 911 12345678"
    }
  ],
  "emails": [
    {
      "type": "Personal",
      "value": "maria.silva@example.com"
    }
  ],
  "relations": [
    {
      "type": "Father",
      "name": "Juan Gonzalez"
    },
    {
      "type": "Spouse",
      "name": "Laura Garcia"
    }
  ],
  "createdAt": "2020-09-30T14:38:12.724Z",
  "updatedAt": "2020-09-30T14:38:12.724Z",
  "itemId": "a8f4f3e1-7b2c-4d4e-8f9a-0b1c2d3e4f5a"
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Invalid identifier. |  |
| `404` | Identity not found. | `IDENTITY_NOT_FOUND` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `500` | Internal error. | `INTERNAL_SERVER_ERROR` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
