# Malvo API: overview

Malvo is a data layer for Open Finance Brasil and Open Banking AIS (Europe and the United Kingdom). The API aggregates and categorizes data from accounts, credit cards and bills, transactions, investments, loans and identity. Malvo does **data aggregation only**: there is no payment initiation (PISP), no Pix and no boletos.

This English guide is a translation of the Portuguese guides in [`docs/`](..). The per-endpoint reference, with `curl` examples and JSON responses, is in [`docs/endpoints/`](../endpoints) (Portuguese). The full documentation is at https://docs.malvo.io.

- First integration, end to end: [`quickstart.md`](quickstart.md).
- Server, web and mobile SDKs: [`sdks.md`](sdks.md).
- Webhooks (signature, events, retries): [`webhooks.md`](webhooks.md).
- Accounting firms: the Contadores API (`/contadores/v1`, read and write) is in [`contadores.md`](contadores.md).

## Base URL

The whole API lives on a single host: `https://api.malvo.io`. There are no API subdomains.

## Authentication

| Credential | Where it lives | Header | Lifetime | Use |
|---|---|---|---|---|
| `clientId` / `clientSecret` | Server only | — | until rotated | Exchange for an `apiKey` in `POST /auth` |
| `apiKey` | Server | `X-API-KEY` | 2 hours | Server-side access to items, product data, webhooks and connectors |
| `connectToken` | Handed to the browser | used by the Connect Widget | 30 minutes | Only drives the Connect Widget and reads its own item |

1. On your server, call `POST /auth` with `clientId` and `clientSecret`. The response carries an `apiKey` valid for 2 hours.
2. Send the `apiKey` in the `X-API-KEY` header on every other call.
3. The `apiKey` is stateless; issuing a new one does not invalidate older ones. Cache it on the server and renew it at about 1h50.
4. On any route, a missing, malformed or expired `apiKey` returns `403 API_KEY_MISSING_OR_INVALID`, not `401`. Get a new `apiKey` from `POST /auth` and retry the call once.

| HTTP | `codeDescription` | When | What to do |
|---|---|---|---|
| `403` | `API_KEY_MISSING_OR_INVALID` | Missing, malformed or expired `apiKey`, on any route | New `POST /auth`, then retry once |
| `401` | `CLIENT_KEYS_UNAUTHORIZED` | Wrong `clientId` or `clientSecret` in `POST /auth` | Check the credentials; retrying does not help |
| `401` | `CLIENT_DISABLED`, `CLIENT_REVOKED` | The application was disabled or deleted, even with an `apiKey` still within its lifetime | Renewing the `apiKey` does not help; re-enable it or use another application |

Only these three codes use `401`. Do not treat `401` as "renew the `apiKey`".

```bash
curl -X POST "https://api.malvo.io/auth" \
  -H "Content-Type: application/json" \
  -d '{"clientId": "<CLIENT_ID>", "clientSecret": "<CLIENT_SECRET>"}'
```

### Front-end and mobile apps

`clientId`, `clientSecret` and `apiKey` must never reach the browser or a mobile app. Create a `connectToken` on the server with `POST /connect_token` and hand only that token to the Connect Widget. With a `connectToken`, reading product data (accounts, transactions, cards) returns `403`.

The Connect Widget `onSuccess` callback is best-effort: the user may close the tab before it fires. Webhooks are the source of truth for the Item state.

## Connectors

The connector catalog is dynamic. Do not hard-code connector IDs: call `GET /connectors` at runtime and filter by `isOpenFinance`, `countries`, `types` and `products`.

## Consent

Give the user a "Disconnect bank / Revoke consent" action, available at any time, that calls `DELETE /items/{id}`.

`DELETE /items/{id}` can return `503 ITEM_DELETION_TEMPORARILY_UNAVAILABLE` with a `Retry-After` header (in seconds). Nothing was lost: wait for `Retry-After` and send the same `DELETE` again.

## Pagination

| Type | Where | End of iteration |
|---|---|---|
| Page-based | Most lists (`/connectors`, `/accounts/{id}/statements`, `/bills`, `/investments`, `/categories`, `/webhooks`) | `page >= totalPages` |
| Cursor-based | Only `GET /v2/transactions` | `next` is `null` |

- Page-based: parameters `page` (1-based, default `1`) and `pageSize`; the response carries `page`, `total`, `totalPages` and `results`.
- Cursor-based: the response carries `results` and `next`; follow `next` until it is `null`.
- Use `GET /v2/transactions` in new integrations; `GET /transactions` is deprecated.

## Errors

Every error uses the `GlobalErrorResponse` envelope:

```json
{
  "code": 429,
  "message": "Too many requests. Please try again later (see Retry-After header in seconds)",
  "codeDescription": "TOO_MANY_REQUESTS"
}
```

Handle errors by `codeDescription`, which is stable. The `message` text is not stable: never parse it.

### Billing errors (402)

Sandbox is free. Billing and the `402` errors apply only to Production applications.

Open Finance in Production has two plans: **Personal** (BRL 79 per month, up to 10 active consents at the same time, no overage) and **Business** (BRL 230 per month, returned as usage credit). See [Personal and Business plans](https://docs.malvo.io/dashboard/billing).

| `codeDescription` | When | What to do |
|---|---|---|
| `PLAN_CONSENT_LIMIT_REACHED` | Account on the Personal plan, or on Business with a pending switch back to Personal (the limit applies from the switch request), with 10 consents in use: `POST /connect_token` without `itemId`, `POST /items`, and reconnecting an item without an active consent (`PATCH /items/{id}` or `POST /connect_token` with `itemId`). The connection is not created and nothing is charged | Disconnect a consent, switch to Business, or cancel the pending switch. Renewing an item with an active consent still works |
| `PLAN_ACCEPTANCE_REQUIRED` | New terms not accepted by the day before the start date. New connections stop on the start date; the whole Production API, 15 days later. `DELETE /items/{id}` keeps working | An owner or administrator accepts in the Malvo dashboard; access returns immediately |
| `BILLING_ACCESS_SUSPENDED` | Unpaid invoice, or a new account without a card. Applies to the whole Production API except `DELETE /items/{id}`. Carries a 1-hour `Retry-After` | Pay the invoice; access returns after confirmation. Do not retry before then |
| `CREDITS_EXHAUSTED` | Account with a zero prepaid balance. Only new connections (`POST /connect_token`, `POST /items`, `PATCH /items/{id}`) | Top up the balance |

```json
{
  "code": 402,
  "message": "O plano Personal inclui até 10 consentimentos ativos. A nova conexão não foi criada e nada foi cobrado. Para conectar mais, troque para o plano Business ou desconecte um dos atuais.",
  "codeDescription": "PLAN_CONSENT_LIMIT_REACHED",
  "data": { "plan": "personal", "limit": 10, "active": 10 },
  "requestId": "f3a1c9e2-7b4d-4c1a-9e2f-0a1b2c3d4e5f"
}
```

`data.plan` is the account's current plan. On a Business account with a pending switch back to Personal, it is `business`, and the `message` asks the user to cancel the switch by 6 p.m. on the last day of the month or to disconnect one of the current consents. The `message` text is in Portuguese.

In the Connect Widget and the SDKs, `PLAN_CONSENT_LIMIT_REACHED` and `PLAN_ACCEPTANCE_REQUIRED` arrive in `onError` as `error.code`. Do not reopen the widget in a loop.

### Account unavailable (403 `TEAM_SUSPENDED`)

| Where | Response | What to do |
|---|---|---|
| API (`apiKey`, including an `apiKey` issued earlier) | `403 TEAM_SUSPENDED` on any route | The account is unavailable. Do not retry: contact Malvo support |
| Connect Widget (`connectToken`) | The widget closes with `onError` and `error.code` `SERVICE_UNAVAILABLE` | Treat it as an unavailable account and contact support. Do not reopen the widget |

The response carries no reason and no date. When the account is back, the same credentials and the same `apiKey` (if still within its lifetime) work again.

## Rate limit

The limit is per IP, split by route family:

| Family | Limit |
|---|---|
| `POST /auth` | 360 per minute |
| `/transactions` and `/v2/transactions` | 360 per minute |
| `/investments` | 360 per minute |
| `PATCH /items/{id}` | 20 per minute (the lowest in the API) |
| Other routes | 360 per minute |

- `429 TOO_MANY_REQUESTS` responses carry `RateLimit-Limit` (the family limit), `RateLimit-Reset` and `Retry-After`, both 60 seconds.
- On `429`, wait for `Retry-After` and retry. On `429` and `500`, use exponential backoff with jitter.
- On `/contadores/v1` there is also a limit of 300 per minute per application (see [`contadores.md`](contadores.md#limits)).

## Webhooks

Every delivery includes the `Malvo-Signature` header:

```http
Malvo-Signature: t=<unix>,v1=<hex>
```

- The signature is HMAC-SHA256 of `{t}.{raw HTTP body}`, lowercase hex, with the application's signing secret. Use the exact bytes of the POST, never `JSON.parse` followed by `JSON.stringify`.
- Compare in constant time and accept any `v1` in the header (two may arrive during a rotation).
- The default replay window is 5 minutes.
- Verify the signature before applying any effect and deduplicate by `eventId`: the same `eventId` is reused on every retry of an event.
- Recommended pattern: the webhook is the trigger and the REST API is the source of truth.
- The two products do not mix: a Contadores application only subscribes to `contadores.*` events, and an Open Finance application does not receive the Contadores access and write events (periods, invitations, clients and exports).

Node and Python verification examples, the event list and retries: [`webhooks.md`](webhooks.md).
