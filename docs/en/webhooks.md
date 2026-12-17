# Webhooks

Malvo notifies your server with a JSON `POST` when something changes in an Item. The webhook is the trigger; the REST API is the source of truth: when an event arrives, read the current state through the API. Full guide: https://docs.malvo.io.

## Registration

```bash
curl -X POST "https://api.malvo.io/webhooks" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://api.your-app.com/webhooks/malvo", "event": "all", "headers": {"X-Webhook-Token": "<YOUR_SECRET>"}}'
```

- `event`: a name from the list below, or `all` for every event the application can subscribe to.
- `headers`: sent on every delivery; never returned in API responses.
- `enabled`: `false` pauses the webhook without deleting it.
- Up to 5 webhooks per event per application (`400 WEBHOOK_LIMIT_REACHED`).
- A `webhookUrl` in the `options` of `POST /connect_token` receives the events of that Item, in addition to the application's webhooks.

Route reference: [`endpoints/webhooks.md`](../endpoints/webhooks.md) (Portuguese).

## Delivery body

```json
{
  "event": "item/updated",
  "eventId": "6c3e1f0a-2b7d-4e9a-8c51-3d2f4a6b7c8d",
  "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "clientUserId": "user-123",
  "triggeredBy": "SYNC"
}
```

- `event` and `eventId` are always present; `itemId` comes with Item events.
- `triggeredBy`: `USER`, `CLIENT`, `SYNC` or `INTERNAL` (in Contadores, also `API`).
- `transactions/created` and `transactions/updated` carry `transactionsCount`.
- New fields and new events may arrive: ignore what you do not know.

## Events sent

| Event | When |
|---|---|
| `item/created` | First successful sync of a new Item |
| `item/updated` | A sync finished successfully |
| `item/error` | A sync finished with an error |
| `item/deleted` | Item deleted (consent revoked) |
| `item/waiting_user_input` | The bank asks the user for input (MFA) |
| `item/waiting_user_action` | The user must act at the bank |
| `item/login_succeeded` | Bank login accepted, before the sync ends |
| `transactions/created`, `transactions/updated`, `transactions/deleted` | New, changed or removed transactions |
| `connector/status_updated` | A connector's status changed |
| `account_verification.completed`, `account_alert.triggered` | Account verification and balance alerts, when the module is on for the application |
| `contadores.*` | Contadores applications only. See [`contadores.md`](contadores.md#webhooks) |

Payment events (`payment_intent/*`, `scheduled_payment/*`, `automatic_pix_payment/*`, `smart_transfer_*`, `payment_request/updated`, `boleto/updated`) are accepted at registration for compatibility, but **are never sent**: Malvo does not initiate payments.

The two products do not mix. A Contadores application only subscribes to `contadores.*` events. An Open Finance application does not receive the Contadores access and write events (periods, invitations, clients and exports).

## `Malvo-Signature` signature

```http
Malvo-Signature: t=1765987200,v1=5d41402abc4b2a76b9719d911017c592...
```

1. Split `t` (Unix seconds) and each `v1` from the header. During a secret rotation two `v1` values may arrive: accept if either matches.
2. Compute HMAC-SHA256 of `{t}.{raw body}` with the application's signing secret, as lowercase hex.
3. Use the exact bytes of the received body. Never `JSON.parse` and then `JSON.stringify`.
4. Compare in constant time.
5. Reject if `t` is more than 5 minutes away from your clock (replay).
6. Only then apply the effect, and deduplicate by `eventId`.

### Node (Express)

```js
import crypto from "node:crypto";
import express from "express";

function verifyMalvoSignature(rawBody, header, secret, toleranceSec = 300) {
  const parts = String(header || "").split(",").map((p) => p.trim().split("="));
  const t = Number(parts.find(([k]) => k === "t")?.[1]);
  const signatures = parts.filter(([k]) => k === "v1").map(([, v]) => v.toLowerCase());
  if (!t || signatures.length === 0) return false;
  if (Math.abs(Math.floor(Date.now() / 1000) - t) > toleranceSec) return false;
  const expected = crypto.createHmac("sha256", secret).update(`${t}.`).update(rawBody).digest("hex");
  return signatures.some(
    (sig) => sig.length === expected.length && crypto.timingSafeEqual(Buffer.from(sig), Buffer.from(expected)),
  );
}

const app = express();

app.post("/webhooks/malvo", express.raw({ type: "application/json" }), (req, res) => {
  if (!verifyMalvoSignature(req.body, req.get("Malvo-Signature"), process.env.MALVO_WEBHOOK_SECRET)) {
    return res.sendStatus(400);
  }
  const event = JSON.parse(req.body.toString("utf8"));
  res.sendStatus(200); // answer fast; deduplicate by event.eventId
  // ... then read the current state through the API
});
```

### Python

```python
import hashlib, hmac, time

def verify_malvo_signature(raw_body: bytes, header: str, secret: str, tolerance: int = 300) -> bool:
    pairs = [p.strip().split("=", 1) for p in (header or "").split(",") if "=" in p]
    t = next((v for k, v in pairs if k == "t"), "")
    signatures = [v.lower() for k, v in pairs if k == "v1"]
    if not t.isdigit() or not signatures or abs(int(time.time()) - int(t)) > tolerance:
        return False
    expected = hmac.new(secret.encode(), f"{t}.".encode() + raw_body, hashlib.sha256).hexdigest()
    return any(hmac.compare_digest(sig, expected) for sig in signatures)
```

## Retries

- A delivery counts when your server answers `2xx`. Answer fast and process later.
- Without a `2xx`, Malvo tries again: up to 9 attempts, the last about 5 hours after the first. `item/login_succeeded` has up to 3 attempts, seconds apart.
- Every retry carries the same `eventId`. Deduplicate by it.
- Arrival order is not guaranteed. Read the state through the API instead of relying on event order.
