# Quickstart

From zero to reading the transactions of a connected bank, in five steps. Use a **Sandbox** (Test) application: it is free and shows test connectors. Full guide: https://docs.malvo.io.

| Step | Where | What |
|---|---|---|
| 1 | Server | `POST /auth` exchanges `clientId` and `clientSecret` for an `apiKey` (2 hours) |
| 2 | Server | `POST /connect_token` creates an `accessToken` for the widget (30 minutes) |
| 3 | Front-end or app | The Connect Widget opens with the `accessToken`; the user connects the bank |
| 4 | Server | The `item/updated` webhook says the data has arrived |
| 5 | Server | `GET /accounts` and `GET /v2/transactions` read the data |

`clientId`, `clientSecret` and `apiKey` stay on the server. Only the `accessToken` goes to the browser or the app.

## 1. Authenticate

```bash
curl -X POST "https://api.malvo.io/auth" \
  -H "Content-Type: application/json" \
  -d '{"clientId": "<CLIENT_ID>", "clientSecret": "<CLIENT_SECRET>"}'
```

```json
{ "apiKey": "<API_KEY>" }
```

Cache the `apiKey` and renew it at about 1h50. If a call returns `403 API_KEY_MISSING_OR_INVALID`, get a new one from `POST /auth` and retry once.

## 2. Create the connect token

```bash
curl -X POST "https://api.malvo.io/connect_token" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"options": {"clientUserId": "user-123", "webhookUrl": "https://api.your-app.com/webhooks/malvo"}}'
```

```json
{ "accessToken": "<CONNECT_TOKEN>" }
```

- `clientUserId`: the user's id in your system; it comes back in the webhooks.
- `webhookUrl`: optional; receives the events of this Item.
- To reconnect an existing Item, send `"itemId": "<ITEM_ID>"`.

## 3. Open the Connect Widget

Hand the `accessToken` to the front-end and open the widget with your platform's SDK ([`sdks.md`](sdks.md)). In React:

```tsx
import { MalvoConnect } from "@malvo/react-connect";

<MalvoConnect
  connectToken={accessToken}
  includeSandbox
  onSuccess={({ item }) => saveItemId(item.id)}
  onError={(error) => console.warn(error.code, error.message)}
  onClose={() => setOpen(false)}
/>;
```

`onSuccess` is only a UI convenience: the user may close the tab first. Store the Item from the webhook.

## 4. Receive the webhook

Register the webhook once per application (or use the `webhookUrl` from step 2):

```bash
curl -X POST "https://api.malvo.io/webhooks" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://api.your-app.com/webhooks/malvo", "event": "all"}'
```

Each delivery carries `event`, `eventId`, `itemId` and the `Malvo-Signature` header. Verify the signature, answer `2xx` quickly and deduplicate by `eventId`. Verification examples: [`webhooks.md`](webhooks.md).

```json
{ "event": "item/updated", "eventId": "6c3e1f0a-2b7d-4e9a-8c51-3d2f4a6b7c8d", "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "clientUserId": "user-123", "triggeredBy": "SYNC" }
```

## 5. Read the data

```bash
curl "https://api.malvo.io/accounts?itemId=$ITEM_ID" -H "X-API-KEY: $MALVO_API_KEY"
```

```bash
curl "https://api.malvo.io/v2/transactions?accountId=$ACCOUNT_ID" -H "X-API-KEY: $MALVO_API_KEY"
```

Follow `next` until it is `null`. Details for each route: [`endpoints/accounts.md`](../endpoints/accounts.md) and [`endpoints/transactions.md`](../endpoints/transactions.md) (Portuguese).

## Before going to Production

- Create a Production application. Billing and the `402` errors apply only there (see [Billing errors](overview.md#billing-errors-402)).
- Handle `403 TEAM_SUSPENDED` (account unavailable: contact support) and, in the widget, `onError` with `SERVICE_UNAVAILABLE`.
- Give the user a "Disconnect bank" action that calls `DELETE /items/{id}`. On a `503` with `Retry-After`, retry.
- Do not hard-code connector ids: call `GET /connectors`.
