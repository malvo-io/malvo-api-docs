# Malvo Contadores: API for accounting firms

The Contadores API lets an accounting firm read the data its clients released and, with API writes enabled, manage its client portfolio: register clients, invite them, request periods, export and configure. It lives on the same host: `https://api.malvo.io`. The per-route reference is in [`endpoints/contadores-v1.md`](../endpoints/contadores-v1.md) (Portuguese). The full guide is at https://docs.malvo.io/contadores/overview.

## Authentication

1. Create an application of the **Contadores** product in the Contadores Developer area (firm owner or administrator only). Choose the Test (`SANDBOX`) or Production (`PRODUCTION`) environment and the clients it can reach.
2. On your server, exchange `clientId` and `clientSecret` for an `apiKey` in `POST /auth`. The `apiKey` is valid for 2 hours.
3. Send the `apiKey` in the `X-API-KEY` header.

A Contadores application only calls `/contadores/v1/*`. An Open Finance application gets `403 APPLICATION_PRODUCT_FORBIDDEN` there, and vice versa.

```bash
curl https://api.malvo.io/contadores/v1/clients -H "X-API-KEY: $MALVO_API_KEY"
```

## Routes

| Route | Returns |
|---|---|
| `GET /contadores/v1/clients` | The application's client portfolio, with `accessStatus` (`PENDING_SETUP`, `ACTIVE`, `PAUSED`) |
| `GET /contadores/v1/clients/{id}/transactions` | Released transactions. `from`/`to` (default 90 days, max 366, `to` inclusive), `accountId`, `type`, `page`, `pageSize` (default 100, max 500). Carries `totals` for the whole filter. |
| `GET /contadores/v1/clients/{id}/balances` | Visible accounts and a balance derived from the released transactions |
| `GET /contadores/v1/clients/{id}/fiscal-documents` | Fiscal documents, when the client shares fiscal data. Pagination by `cursor`/`nextCursor`, `limit` up to 100. |
| `GET /contadores/v1/clients/{id}/credit-card-bills` | Bills of the visible cards due in the released period: `id`, `accountId`, `dueDate`, `currencyCode`. No amounts. |
| `GET /contadores/v1/clients/{id}/investments` | Investment positions, when the client shares investments |
| `GET /contadores/v1/clients/{id}/loans` | Loan and financing contracts, when the client shares loans |
| `GET /contadores/v1/clients/{id}/identity` | Registration data, when the client shares registration data |
| `GET /contadores/v1/exports` | Export metadata; the file stays on the platform |
| `POST /contadores/v1/sandbox/events` | Test only: fires a fictitious `contadores.period.released` to the application's webhooks |

Transaction pagination: newest to oldest; stop when `page * pageSize >= totals.count`.

The bills, investments, loans and registration data routes answer `{"results": [...]}`, without pagination.

The write routes and the supporting reads are in [Writes](#writes).

```bash
curl https://api.malvo.io/contadores/v1/clients/$CLIENT_ID/investments -H "X-API-KEY: $MALVO_API_KEY"
```

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "FIXED_INCOME",
      "subtype": "CDB",
      "name": "CDB Banco X 110% CDI",
      "code": null,
      "isin": null,
      "balance": 10500.42,
      "amount": null,
      "quantity": null,
      "currencyCode": "BRL",
      "date": "2026-11-30T00:00:00.000Z",
      "lastMonthRate": null,
      "lastTwelveMonthsRate": null,
      "annualRate": null,
      "rate": 110,
      "rateType": "CDI",
      "fixedAnnualRate": null,
      "dueDate": "2028-01-15T00:00:00.000Z",
      "issueDate": null,
      "issuer": "Banco X",
      "issuerCNPJ": null,
      "status": "ACTIVE"
    }
  ]
}
```

## Writes

Writes only exist when API writes are enabled. When disabled, every route below answers `404`, and so does `GET /contadores/v1/clients?include=pending`. Without `include`, `GET /contadores/v1/clients` answers the same, byte for byte.

| Route | Scope | Does |
|---|---|---|
| `POST /contadores/v1/clients` | `contadores.clients.write` | Registers the client. `sendInvite: true` also invites, if the application has `contadores.invites.send`; without it, `invitation` is `null` |
| `GET /contadores/v1/clients/{id}` | read | One client, with `linkStatus`, `accessStatus` and the open invitation (without the link) |
| `PATCH /contadores/v1/clients/{id}` | `contadores.clients.write` | Changes `legalName`, `contactName`, `contactEmail` or `contactPhone`. The CNPJ does not change |
| `POST /contadores/v1/clients/{id}/archive` | `contadores.clients.write` | Archives: the client disappears from reads and open invitations are canceled |
| `POST /contadores/v1/clients/{id}/restore` | `contadores.clients.write` | Restores. A canceled invitation does not come back |
| `POST /contadores/v1/clients/{id}/invitations` | `contadores.invites.send` | Sends or resends the invitation. Creates a new link and expires the previous ones |
| `DELETE /contadores/v1/clients/{id}/invitations/current` | `contadores.invites.send` | Cancels every open link. `204` even with no open invitation |
| `POST /contadores/v1/clients/{id}/period-requests` | `contadores.access_requests.write` | Asks the client to release a period (up to 366 days) |
| `GET /contadores/v1/clients/{id}/period-requests`, `GET /contadores/v1/period-requests` | read | The last 100 requests. `status` filter: `PENDING`, `APPROVED` or `CLOSED` |
| `GET /contadores/v1/clients/{id}/releases` | read | The released periods that reads honor today |
| `POST /contadores/v1/exports` | `contadores.exports.write` | Creates exports for 1 to 50 clients, all or nothing. `202` in `QUEUED` |
| `GET /contadores/v1/exports/{id}` | read | Status: `QUEUED`, `RUNNING`, `DONE` or `ERROR` |
| `GET /contadores/v1/exports/{id}/download` | `contadores.exports.write` | The file, directly in the response. Only exports created through the API |
| `GET`/`POST /contadores/v1/export-templates`, `PATCH`/`DELETE /contadores/v1/export-templates/{id}` | `contadores.config.write` for writes | The firm's export templates. `DELETE` archives |
| `GET`/`PUT /contadores/v1/clients/{id}/account-mapping`, `GET .../account-mapping/pending` | `contadores.config.write` for `PUT` | The client's account mapping. `PUT` replaces the mapping the application sees (see [Account mapping and schedules](#account-mapping-and-schedules)) |
| `GET`/`POST /contadores/v1/export-schedules`, `PATCH`/`DELETE /contadores/v1/export-schedules/{id}` | `contadores.schedules.write` for writes | `WEEKLY` or `MONTHLY` schedules of this application |
| `GET /contadores/v1/clients/{id}/fiscal-status` | read | Certificate and fiscal capture channels, or just `{"enabled": false}` |
| `GET /contadores/v1/clients/{id}/fiscal-summary?month=YYYY-MM` | read | Count of NF-e, NFS-e and CT-e for the month, by type and direction |
| `GET /contadores/v1/audit-trail` | read | Actions by the firm's members and applications, ids only. Pagination by `cursor` |
| `GET /contadores/v1/notifications` | read | The firm's notices, without their content. No route marks them as read |
| `GET /contadores/v1/plan` | read | Plan status, usage and limit. Nothing about payment |

Out of the API, on purpose: enabling the product, uploading the A1 certificate, browser download links, marking a notification as read, payment and plan, accepting a referral, and managing apps, keys, scopes, webhooks and team.

### Scopes

Reads need no scope. Each write needs the route's scope; without it, `403 PERMISSION_REQUIRED`.

| Scope | Allows |
|---|---|
| `contadores.clients.write` | Create, edit, archive and restore clients |
| `contadores.invites.send` | Send, resend and cancel the invitation |
| `contadores.access_requests.write` | Request the release of a period |
| `contadores.exports.write` | Create exports and download the files |
| `contadores.config.write` | Change export templates and the account mapping |
| `contadores.schedules.write` | Create, change and delete export schedules |

- Only a firm owner or administrator grants or removes a scope, in the application's Credentials tab ("Write permissions").
- The scope belongs to the application. Every key of the application inherits the same scopes.

### Invitation and `inviteUrl`

`POST /contadores/v1/clients/{id}/invitations` (and `POST /contadores/v1/clients` with `sendInvite: true`) emails the contact and returns the link:

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients/$CLIENT_ID/invitations" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: invite-$CLIENT_ID-1" \
  -H "Content-Type: application/json" \
  -d '{}'
```

```json
{
  "invitationId": "8c1f0b7e-2d4a-4e6b-9a1c-3f5d7e9b0a24",
  "expiresAt": "2026-12-18T15:04:05Z",
  "inviteUrl": "https://malvo.io/convite/contador/<token>"
}
```

- Treat `inviteUrl` like a password. It only comes in this response. Do not store it, do not log it, and send it only to the client.
- A retry with the same `Idempotency-Key` returns `inviteUrl: null`. The email is not sent again.
- The link is valid for 7 days and works once.
- Resending creates a new link. The previous one stops working. Canceling also invalidates the link.
- Changing `contactEmail` cancels the open invitation and locks API invitations for 24 hours (`409 CONTACT_EMAIL_RECENTLY_CHANGED`, with `Retry-After`).
- Email with a bounce or spam complaint: `422 CONTACT_EMAIL_UNDELIVERABLE`. Change the contact's email.

### Idempotency-Key

Every write `POST`, `PATCH`, `PUT` and `DELETE` needs the `Idempotency-Key` header (1 to 255 characters). Two routes do not: `DELETE .../invitations/current`, which is already idempotent, and `POST /contadores/v1/sandbox/events`.

| Case | Response |
|---|---|
| No header | `400 IDEMPOTENCY_KEY_REQUIRED` |
| Key longer than 255 characters | `400 VALIDATION_ERROR` |
| Same key, same request, already done (up to 24 h) | The status and body of the first time, with `Idempotent-Replayed: true`. Nothing is redone |
| Same key, different request | `422 IDEMPOTENCY_KEY_REUSED` |
| Same key while the first one runs | `409 IDEMPOTENCY_KEY_IN_PROGRESS`, with `Retry-After: 1` |
| The write failed | The key is released; you can retry with it |

The key is scoped to the application. Every write response carries `Cache-Control: no-store`.

### Account mapping and schedules

`GET .../account-mapping` only shows what the application sees. The `GET` body can be sent back in the `PUT` without changing anything.

In `PUT .../account-mapping`:

- `bankAccounts` and `categories` are required.
- `clientId` is optional. If present, it must be the client in the path; another one gives `400 VALIDATION_ERROR`.
- `fallback` is optional. When absent, the default counterpart stays as it is. `null` clears it.
- The default counterpart applies to every client of the firm. Only an application with access to the whole portfolio changes `fallback`; another one gets `403 MAPPING_FALLBACK_REQUIRES_ALL_CLIENTS`. Sending the same stored value is accepted.
- Account and category entries outside the application's reach are kept. The `PUT` neither shows nor deletes them.

In `PATCH /contadores/v1/export-schedules/{id}`, accounts are only checked when `accountIds` is in the body. Pausing (`{"active": false}`) and changing another field always work. With `accountIds`, an account the application does not see answers `404 ACCOUNT_NOT_FOUND`.

When the schedule runs, an account in `accountIds` that is no longer available to the application makes the run fail, with no file. `lastError` is always the same, whatever the reason.

In `POST /contadores/v1/exports` and in schedules, the file carries only the accounts requested in `accountIds`, in every format. Without `accountIds`, it carries every account available to the application.

### Limits

Besides the 300 per minute per application, each write has its own limit. "Per day" resets at midnight São Paulo time. The `429` carries `Retry-After` in seconds.

| Action | Limit | `codeDescription` |
|---|---|---|
| New clients | 500 per firm per day | `CLIENT_CREATE_RATE_LIMITED` |
| Invitations | 1 per client every 10 min, 5 per client per day, 200 per firm per day | `INVITE_RATE_LIMITED` |
| Edit, archive and restore | 30 per client and 1000 per firm per day; 3 contact email changes per client per day | `CLIENT_UPDATE_RATE_LIMITED` |
| Period requests | 10 per client per day | `PERIOD_REQUEST_RATE_LIMITED` |
| Exports | 60 per hour per application, 500 per firm per day. A request with N clients counts N | `EXPORT_RATE_LIMITED` |
| Templates and account mapping | 300 per firm per day; account mapping, 30 per client per day | `CONFIG_RATE_LIMITED` |
| Schedules | 200 per firm per day | `SCHEDULE_RATE_LIMITED` |
| Fiscal summary | 1000 per firm per day | `FISCAL_RATE_LIMITED` |

### Privacy in writes

Writes follow the same rule as reads. What a read hides, a write answers with `404`, always the same. An account or category not visible to the application answers like an unknown one. No response, event or count shows what is outside the application's reach. Writes are recorded in the firm's audit trail with `applicationId`, `applicationName` and `keyId`. Invitations, period requests and exports (create and download) also appear in the client's Activity.

## Client rules

- Only what the client released goes out. With no released period: `200` with an empty list.
- Hidden transactions never go out, not in `totals`, not in the balance, not as a count.
- A masked description comes as `""`. With the "summary" detail level, all descriptions are empty; with "totals only", `results` is empty.
- The balance is the sum of the released and visible transactions, not the bank balance.
- Bills, investments, loans and registration data only go out when the client checks that type. An unchecked type answers the same empty list as a client who has no such data.
- Only connections with an account the firm already sees are included. With releases, investments, loans and registration data are the snapshot of the last release; in continuous mode, the current position.
- Each type goes out with a closed list of fields. Bill: no amount at all (no total, no payment, no purchase count). Investment: no purchase date, original amount or redemptions. Loan: no paid installments, payments, credit disbursement or payoff. Registration data: no financial relationships, qualifications or investor profile.
- Never sent: the client's rules, counts of hidden items, fiscal recipient.
- No response reveals that the client hid something: no count, no field, no notice, no event.
- Every read of a client's data is recorded in the client's Activity.

## Errors

| HTTP | `codeDescription` | What to do |
|---|---|---|
| `400` | `VALIDATION_ERROR` | Fix the parameter |
| `401` | `CLIENT_DISABLED`, `CLIENT_REVOKED` | The application was disabled or deleted; renewing the `apiKey` does not help |
| `401` | `CLIENT_KEY_REVOKED` | The key that created the `apiKey` was revoked or expired; use another active key |
| `402` | `ACCOUNTING_BILLING_BLOCKED` | Settle the Contadores plan (Production only) |
| `402` | `ACCOUNTING_BILLING_READ_ONLY` | The plan is read-only because of a late payment: reads (`GET`) keep working, writes stop. Settle the payment (Production only) |
| `402` | `PLAN_ACCEPTANCE_REQUIRED` | The firm did not accept the monthly plan by the day before the start date; the Production API is suspended from 15 days after the start date. An owner or administrator accepts in the dashboard and access returns immediately (Production only) |
| `403` | `API_KEY_MISSING_OR_INVALID` | Get a new `apiKey` from `POST /auth` and retry once |
| `403` | `APPLICATION_PRODUCT_FORBIDDEN`, `CONTADORES_NOT_ENABLED`, `ACCOUNT_CLOSED` | Use the right application or enable Contadores |
| `403` | `CONTADORES_APPLICATION_PENDING_APPROVAL` | The Production application is waiting for Malvo approval; use Test until then |
| `403` | `TEAM_SUSPENDED` | The firm's account is unavailable. Do not retry: contact Malvo support |
| `403` | `PERMISSION_REQUIRED` | The application lacks the write scope; ask an owner or administrator |
| `403` | `MAPPING_FALLBACK_REQUIRES_ALL_CLIENTS` | The account mapping `PUT` changes `fallback` and the application does not reach the whole portfolio; remove `fallback` from the body |
| `404` | `CLIENT_NOT_FOUND` | Same response for a client that does not exist, belongs to another firm, is outside the application, archived, revoked or under review |
| `404` | `EXPORT_NOT_FOUND`, `TEMPLATE_NOT_FOUND`, `SCHEDULE_NOT_FOUND`, `ACCOUNT_NOT_FOUND` | The resource does not exist for the application (same response for what is outside its reach) |
| `409` | `CLIENT_CNPJ_UNAVAILABLE`, `ACCOUNTING_TRIAL_COMPANY_LIMIT_REACHED` | CNPJ already registered in the firm, or trial company limit reached |
| `409` | `CLIENT_ALREADY_LINKED`, `CONTACT_EMAIL_RECENTLY_CHANGED` | The client already has an account; or the email changed less than 24 h ago (`Retry-After`) |
| `409` | `CLIENT_ALREADY_ARCHIVED`, `CLIENT_NOT_ARCHIVED` | Archiving what is already archived, or restoring what is not |
| `409` | `ACCESS_PAUSED`, `ACCESS_NOT_CONFIGURED`, `PERIOD_REQUEST_PENDING` | The client paused, has not set up access yet, or there is already a pending request for the period |
| `409` | `PERIOD_NOT_RELEASED` | Export of a period that is not released, or client without a shared account |
| `409` | `EXPORT_NOT_READY`, `EXPORT_FAILED`, `EXPORT_NOT_DOWNLOADABLE` | File still being generated, failed (create another) or created in the UI |
| `409` | `IDEMPOTENCY_KEY_IN_PROGRESS` | The same key is still running; wait for `Retry-After` |
| `410` | `EXPORT_EXPIRED` | The file expired; create another export |
| `422` | `IDEMPOTENCY_KEY_REUSED` | The same key with a different request; use a new key |
| `422` | `CONTACT_EMAIL_UNDELIVERABLE` | The contact's email had a bounce or spam complaint |
| `400` | `IDEMPOTENCY_KEY_REQUIRED` | Send the `Idempotency-Key` header |
| `429` | `TOO_MANY_REQUESTS` | 300 req/min per application (plus the per-IP limit); wait for `Retry-After` |
| `429` | `CLIENT_CREATE_RATE_LIMITED`, `INVITE_RATE_LIMITED`, `CLIENT_UPDATE_RATE_LIMITED`, `PERIOD_REQUEST_RATE_LIMITED`, `EXPORT_RATE_LIMITED`, `CONFIG_RATE_LIMITED`, `SCHEDULE_RATE_LIMITED`, `FISCAL_RATE_LIMITED` | Write limit (see [Limits](#limits)); wait for `Retry-After` |
| `503` | `FISCAL_UNAVAILABLE` | Retry later |
| `503` | `EXPORT_STORAGE_UNAVAILABLE`, `PLAN_UNAVAILABLE` | Retry later |

## Plan and billing

The Contadores plan is **BRL 280 per month per firm** plus **BRL 4.00 per active client consent** in the month. It is separate from the Open Finance Personal and Business plans, which do not apply here. API reads do not generate usage charges, and Test is free. Tiered prices, counting and examples: https://docs.malvo.io/contadores/overview.

Without plan acceptance by the day before the start date, the Production API answers `402 PLAN_ACCEPTANCE_REQUIRED` from 15 days after that date, until acceptance.

## Test environment

A `SANDBOX` application reads a fictitious portfolio of 4 clients (released period, no period, hidden and masked items, paused), the same all day and with the same fields as production. The bills, investments, loans and registration data routes answer an empty list in Test. The revoked client `5a0d0000-0000-4000-8000-000000000404` answers `404`. Nothing is stored, nothing goes to Activity and nothing is charged. Writes in Test are a stateless echo: they need the same scopes and the `Idempotency-Key`, return the production response with fictitious data, store nothing and send no email. Create, invite, request a period, edit, archive, restore and export fire the matching test event (`contadores.client.*`, `contadores.invitation.sent`, `contadores.period_request.created`, `contadores.export.completed`) only to the application's own webhooks. Details: https://docs.malvo.io/contadores/sandbox.

## Webhooks

New events, only for Contadores applications that reach the client: `contadores.period.released`, `contadores.period.revoked`, `contadores.access.updated`, `contadores.access.paused` and `contadores.access.resumed`. Payload: `event`, `eventId`, `clientId` and, for period events, `releaseId`, `periodStart`, `periodEnd`; plus `triggeredBy`. No amounts, descriptions or counts. Hiding a transaction does not create an event.

Write events, also only for Contadores applications that reach the client:

| Event | Fields besides `event`, `eventId`, `clientId` and `triggeredBy` |
|---|---|
| `contadores.client.created`, `.updated`, `.archived`, `.restored` | none (`triggeredBy`: `USER` or `API`) |
| `contadores.invitation.sent` | `invitationId`, `expiresAt` (`USER` or `API`) |
| `contadores.invitation.accepted` | `invitationId` (`CLIENT`) |
| `contadores.invitation.expired` | `invitationId` (`INTERNAL`) |
| `contadores.invitation.canceled` | `invitationId` (`USER` or `API`) |
| `contadores.period_request.created` | `requestId`, `periodStart`, `periodEnd` (`USER` or `API`) |
| `contadores.period_request.closed` | `requestId`, `status` (`APPROVED` or `CLOSED`), `releaseId` (`CLIENT`) |
| `contadores.export.failed` | `exportId` (`INTERNAL`) |

No event carries a link, an email or the reason for the request. Ignore an `event` you do not know: new types may arrive.

Compatibility change: `contadores.export.completed` no longer goes to Open Finance applications. It goes only to Contadores applications that reach the client, with the same payload as before plus `clientId`. An Open Finance application can no longer subscribe to this event, and an old webhook subscribed to it stops firing.

Every delivery is signed with `Malvo-Signature: t=..,v1=..` (HMAC-SHA256 of `{t}.{raw body}` with the application's `whsec_` secret). There are up to 9 attempts; the last is sent about 5 hours after the first. Deduplicate by `eventId`. Details: https://docs.malvo.io/contadores/webhooks.

## Credentials

- Each application has several keys, each with its own `clientSecret`, name, optional expiry and last use. The secret the application already had is the "Initial key".
- Rotating a key: the old secret still works in `POST /auth` for 24 hours.
- Revoking a key, or letting it expire: calls with an `apiKey` from it answer `401 CLIENT_KEY_REVOKED` immediately. The other keys keep working.
- Disabling or deleting the application: calls answer `401` immediately, even with an `apiKey` still within its lifetime.

Details: https://docs.malvo.io/contadores/credentials.
