# Malvo — Intelligence & Enrichment

> Generated from `openapi/intelligence.json` by `scripts/generate_reference.py`. Do not edit by hand.

Malvo's Intelligence and Enrichment APIs, served on the single host `https://api.malvo.io` with a stable wire contract. Authentication via the `X-API-KEY` header on all operations. These APIs deliver aggregated KPIs per item (Item Insights), enrichment/categorization of the customer's own transactions (Enrich) and detection of recurring payments (subscriptions, salaries, bills). There is no payment initiation (no ITP). Prose in English; field and enum names in English, as in the specification.

- Base URL: `https://api.malvo.io`
- Authentication: exchange `clientId` and `clientSecret` for an `apiKey` in `POST /auth` and send it in the `X-API-KEY` header (2-hour TTL). Do this on the server only.
- Format: JSON (`Content-Type: application/json`).
- Errors: `GlobalErrorResponse` envelope (`code`, `message`, `codeDescription`). See [the overview](../overview.md).

## Operations

- `POST /book` — Generate Item Insights
- `POST /categorization` — Categorize and enrich transactions
- `POST /recurring-payments` — Detect recurring payments

## POST /book — Generate Item Insights

Returns aggregated, precomputed KPIs per item and per account class. Computes cash flow (debits vs. credits), distributions of transaction counts by day-of-month range (`1-5`, `6-10`, `11-15`, `16-20`, `21-25`, `26-31`) and by amount range (`0-50`, `50-100`, … up to `50000-MAX`), credit/debit ratio (`creditDebitRatio`), average/minimum/maximum amount, breakdown by category and breakdown by account subtype (`SAVINGS_ACCOUNT` vs. `CHECKING_ACCOUNT`). The KPIs are delivered in the time windows `M1`, `M3`, `M12` and `allTime`. The `itemIds` parameter accepts one or more item ids (CSV); the response groups the insights by item and by account class (`bankAccount`, `creditCard`). Recomputed when the item is re-synced — call again after a sync.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `itemIds` | query | `string` | yes | Comma-separated list of item ids (1 or more). E.g.: `a0922d6f-2007-4169-a181-b961500608db,207f5bcd-312a-439c-abbe-166b6632c980`. |

### Request example

```bash
curl -X POST "https://api.malvo.io/book?itemIds=a0922d6f-2007-4169-a181-b961500608db" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Response 200

Array of aggregated insights, one `ItemInsights` object per requested `itemId`.

```json
[
  {
    "itemId": "a0922d6f-2007-4169-a181-b961500608db",
    "bankAccount": {
      "M1": {
        "count": 42,
        "amount": 12345.67,
        "avg": 293.94,
        "min": 1,
        "max": 1200,
        "creditDebitRatio": 0.8,
        "categories": {
          "Transfers": 5230.5,
          "Third-party transfers": 1200,
          "Credit-card fees": 89.9,
          "Uncategorized": 410.2
        },
        "byDate": {
          "1-5": 6,
          "6-10": 8,
          "11-15": 7,
          "16-20": 5,
          "21-25": 9,
          "26-31": 7
        },
        "byAmount": {
          "0-50": 12,
          "50-100": 9,
          "100-500": 14,
          "500-1000": 4,
          "1000-50000": 3,
          "50000-MAX": 0
        },
        "bySubtype": {
          "CHECKING_ACCOUNT": 11800.47,
          "SAVINGS_ACCOUNT": 545.2
        },
        "byType": {
          "CREDIT": 6890.3,
          "DEBIT": 5455.37
        }
      },
      "M3": {
        "count": 128,
        "amount": 37210.11,
        "avg": 290.7,
        "min": 1,
        "max": 4200,
        "creditDebitRatio": 0.92,
        "categories": {
          "Transfers": 15800.1,
          "Uncategorized": 980.4
        },
        "byDate": {
          "1-5": 20,
          "6-10": 22,
          "11-15": 21,
          "16-20": 18,
          "21-25": 25,
          "26-31": 22
        },
        "byAmount": {
          "0-50": 38,
          "50-100": 27,
          "100-500": 41,
          "500-1000": 12,
          "1000-50000": 10,
          "50000-MAX": 0
        },
        "bySubtype": {
          "CHECKING_ACCOUNT": 35100.0,
          "SAVINGS_ACCOUNT": 2110.11
        },
        "byType": {
          "CREDIT": 19200.5,
          "DEBIT": 18009.61
        }
      },
      "M12": {
        "count": 503,
        "amount": 148922.4,
        "avg": 296.07,
        "min": 1,
        "max": 12000,
        "creditDebitRatio": 0.97,
        "categories": {
          "Transfers": 62000.0,
          "Uncategorized": 3120.5
        },
        "byDate": {
          "1-5": 80,
          "6-10": 86,
          "11-15": 83,
          "16-20": 79,
          "21-25": 90,
          "26-31": 85
        },
        "byAmount": {
          "0-50": 150,
          "50-100": 110,
          "100-500": 160,
          "500-1000": 45,
          "1000-50000": 38,
          "50000-MAX": 0
        },
        "bySubtype": {
          "CHECKING_ACCOUNT": 140000.0,
          "SAVINGS_ACCOUNT": 8922.4
        },
        "byType": {
          "CREDIT": 75500.0,
          "DEBIT": 73422.4
        }
      },
      "allTime": {
        "count": 1290,
        "amount": 402311.88,
        "avg": 311.87,
        "min": 1,
        "max": 25000,
        "creditDebitRatio": 1.01,
        "categories": {
          "Transfers": 180000.0,
          "Uncategorized": 9800.2
        },
        "byDate": {
          "1-5": 205,
          "6-10": 218,
          "11-15": 212,
          "16-20": 201,
          "21-25": 230,
          "26-31": 224
        },
        "byAmount": {
          "0-50": 380,
          "50-100": 280,
          "100-500": 410,
          "500-1000": 120,
          "1000-50000": 100,
          "50000-MAX": 0
        },
        "bySubtype": {
          "CHECKING_ACCOUNT": 380000.0,
          "SAVINGS_ACCOUNT": 22311.88
        },
        "byType": {
          "CREDIT": 203000.0,
          "DEBIT": 199311.88
        }
      }
    },
    "creditCard": {
      "M1": {
        "count": 18,
        "amount": 4210.55,
        "avg": 233.92,
        "min": 9.9,
        "max": 980,
        "creditDebitRatio": 0.0,
        "categories": {
          "Eating out": 1200.3,
          "Video streaming": 58,
          "Uncategorized": 210.0
        },
        "byDate": {
          "1-5": 3,
          "6-10": 4,
          "11-15": 2,
          "16-20": 3,
          "21-25": 4,
          "26-31": 2
        },
        "byAmount": {
          "0-50": 8,
          "50-100": 4,
          "100-500": 5,
          "500-1000": 1,
          "1000-50000": 0,
          "50000-MAX": 0
        },
        "bySubtype": {
          "CREDIT_CARD": 4210.55
        },
        "byType": {
          "DEBIT": 4210.55,
          "CREDIT": 0
        }
      },
      "M3": {
        "count": 51,
        "amount": 12880.0,
        "avg": 252.55,
        "min": 9.9,
        "max": 1500,
        "creditDebitRatio": 0.0,
        "categories": {
          "Eating out": 3400.0,
          "Uncategorized": 620.0
        },
        "byDate": {
          "1-5": 9,
          "6-10": 10,
          "11-15": 8,
          "16-20": 7,
          "21-25": 9,
          "26-31": 8
        },
        "byAmount": {
          "0-50": 22,
          "50-100": 12,
          "100-500": 14,
          "500-1000": 2,
          "1000-50000": 1,
          "50000-MAX": 0
        },
        "bySubtype": {
          "CREDIT_CARD": 12880.0
        },
        "byType": {
          "DEBIT": 12880.0,
          "CREDIT": 0
        }
      },
      "M12": {
        "count": 205,
        "amount": 51200.0,
        "avg": 249.76,
        "min": 5.5,
        "max": 3200,
        "creditDebitRatio": 0.0,
        "categories": {
          "Eating out": 13800.0,
          "Uncategorized": 2400.0
        },
        "byDate": {
          "1-5": 34,
          "6-10": 36,
          "11-15": 33,
          "16-20": 32,
          "21-25": 36,
          "26-31": 34
        },
        "byAmount": {
          "0-50": 90,
          "50-100": 48,
          "100-500": 55,
          "500-1000": 8,
          "1000-50000": 4,
          "50000-MAX": 0
        },
        "bySubtype": {
          "CREDIT_CARD": 51200.0
        },
        "byType": {
          "DEBIT": 51200.0,
          "CREDIT": 0
        }
      },
      "allTime": {
        "count": 540,
        "amount": 138900.0,
        "avg": 257.22,
        "min": 5.5,
        "max": 6800,
        "creditDebitRatio": 0.0,
        "categories": {
          "Eating out": 37000.0,
          "Uncategorized": 6100.0
        },
        "byDate": {
          "1-5": 88,
          "6-10": 92,
          "11-15": 86,
          "16-20": 84,
          "21-25": 95,
          "26-31": 95
        },
        "byAmount": {
          "0-50": 230,
          "50-100": 130,
          "100-500": 150,
          "500-1000": 20,
          "1000-50000": 10,
          "50000-MAX": 0
        },
        "bySubtype": {
          "CREDIT_CARD": 138900.0
        },
        "byType": {
          "DEBIT": 138900.0,
          "CREDIT": 0
        }
      }
    }
  }
]
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Standard error response. Applies to 400 (invalid request) and 500 (internal error). | `INTERNAL_SERVER_ERROR` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `500` | Standard error response. Applies to 400 (invalid request) and 500 (internal error). | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## POST /categorization — Categorize and enrich transactions

Runs customer-owned transactions through the classifier (no item required). Accepts up to 5,000 transactions per request (split larger batches). For each transaction, `id`, `amount`, `date` and `description` are required; the optional fields (`accountType`, `isBusinessAccount`, `paymentData`, `creditCardMcc`) materially improve accuracy. Returns, per transaction, the merchant identification, the normalized `description`, the `category` and the `DEBIT`/`CREDIT` typing.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `transactions` | `array<EnrichTransactionInput>` | yes | List of transactions to enrich. Maximum of 5,000 items per request. |

### Request example

```bash
curl -X POST "https://api.malvo.io/categorization" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "transactions": [
    {
      "id": "tx-001",
      "amount": -89.9,
      "date": "2026-04-12",
      "description": "PAGTO PIX MERCADO PAO",
      "accountType": "CHECKING_ACCOUNT",
      "isBusinessAccount": false,
      "paymentData": {
        "payer": {
          "document": "12345678900"
        },
        "receiver": {
          "document": "11222333000182"
        }
      },
      "creditCardMcc": 5411
    }
  ]
}'
```

### Response 200

Enrichment results, one per transaction sent.

```json
{
  "results": [
    {
      "id": "tx-001",
      "amount": -89.9,
      "date": "2026-04-12",
      "description": "Mercado Pão",
      "type": "DEBIT",
      "merchant": {
        "name": "Mercado Pão",
        "businessName": "Mercado Pão Ltda",
        "cnpj": "11.222.333/0001-82"
      },
      "category": "Eating out"
    }
  ]
}
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Standard error response. Applies to 400 (invalid request) and 500 (internal error). | `INTERNAL_SERVER_ERROR` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `500` | Standard error response. Applies to 400 (invalid request) and 500 (internal error). | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## POST /recurring-payments — Detect recurring payments

Detects subscriptions, salaries, bills (utilities) and other repetitive cash movements from an item's transactions. Detection rules: at least 3 occurrences; approximately monthly cadence within a ±5-day window; amount variance ≤ 10%; descriptions are lowercased and have special characters removed before matching. The response is an array of recurring patterns.

**Authentication:** `X-API-KEY` header with the `apiKey` from `POST /auth` (2-hour TTL).

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `itemId` | `string (uuid)` | yes | Primary identifier of the item whose transactions will be analyzed. |

### Request example

```bash
curl -X POST "https://api.malvo.io/recurring-payments" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "itemId": "aaaaaaa1-aaaa-aaaa-aaaa-aaaaaaaaaaaa"
}'
```

### Response 200

Array of detected recurring payment patterns.

```json
[
  {
    "description": "netflix",
    "averageAmount": -58.0,
    "occurrences": [
      "a8534c85-53ce-4f21-94d7-50e9d2ee4957",
      "05c693bf-c196-47ea-a28c-8251d6bb8a06",
      "ff9ed929-edc4-408c-a959-d51f79ab1814"
    ],
    "regularityScore": 0.97
  },
  {
    "description": "salario empresa xyz",
    "averageAmount": 7500.0,
    "occurrences": [
      "6ec156fe-e8ac-4d9a-a4b3-7770529ab01c",
      "123456bf-c196-47ea-a28c-8251d6bb8777",
      "abced929-edc4-408c-a959-d51f79ab1123"
    ],
    "regularityScore": 0.88
  }
]
```

### Errors

| Status | Description | `codeDescription` |
|---|---|---|
| `400` | Standard error response. Applies to 400 (invalid request) and 500 (internal error). | `INTERNAL_SERVER_ERROR` |
| `429` | `TOO_MANY_REQUESTS`: limit per IP and per route family: 360 per minute on `POST /auth`, on `/transactions`, on `/investments` and on the other routes; 20 per minute on `PATCH /items/...`. Wait for `Retry-After` (60 s) before retrying. | `TOO_MANY_REQUESTS` |
| `500` | Standard error response. Applies to 400 (invalid request) and 500 (internal error). | `INTERNAL_SERVER_ERROR` |
| `403` | Access denied. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` missing, invalid or expired, on any route (the body carries `errorId`); generate another one with `POST /auth` and retry the call once. `TEAM_SUSPENDED`: the account is unavailable; stop the calls and contact Malvo support, because retrying does not help. `ACCOUNT_CLOSED`: the account was closed. `PRODUCTION_COMPLIANCE_REQUIRED`: Production access is restricted until the account completes its registration in the dashboard. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `409` | ITEM_CONSENT_TERMINATED: read scoped to an Item/account whose authorization has ended. Reconnect the same Item. Listings without itemId omit sources without authorization. | `ITEM_CONSENT_TERMINATED` |
| `401` | The application is no longer valid, even with an `apiKey` still within its validity period. `CLIENT_DISABLED`: the application was disabled in the dashboard; re-enable it before retrying. `CLIENT_REVOKED`: the application was removed; generate credentials from an active application. Generating another `apiKey` with the same application does not fix it. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Production applications only; Sandbox is not billed. `BILLING_ACCESS_SUSPENDED`: the account's production access is suspended due to an open invoice; pay at `invoiceUrl` (or see `billingUrl`) and do not retry before `Retry-After` (3600 s), because access is restored automatically once payment is confirmed. `PLAN_ACCEPTANCE_REQUIRED`: the account has not yet accepted the current plan; an owner or administrator accepts it in the dashboard and access is restored immediately. Handle by `codeDescription`, not by the text. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
