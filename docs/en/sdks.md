# SDKs

| Package | Platform | Published version | Install |
|---|---|---|---|
| `@malvo/server` | Node.js 18+ (server) | 0.2.2 (npm) | `npm install @malvo/server` |
| `@malvo/react-connect` | React (web) | 0.1.0 (npm) | `npm install @malvo/react-connect` |
| `@malvo/react-native-connect` | React Native | 0.1.0 (npm) | `npm install @malvo/react-native-connect react-native-webview` |
| `flutter_malvo_connect` | Flutter | 0.1.0 (pub.dev) | `flutter pub add flutter_malvo_connect` |

The server SDK holds `clientId` and `clientSecret`. The front-end and mobile SDKs only receive the connect token (`accessToken`, 30 minutes) that your server creates with `POST /connect_token`. Guides for each SDK: https://docs.malvo.io.

## `@malvo/server` 0.2.2

```ts
import { MalvoClient, MalvoApiError } from "@malvo/server";

const malvo = new MalvoClient({
  clientId: process.env.MALVO_CLIENT_ID!,
  clientSecret: process.env.MALVO_CLIENT_SECRET!,
});

// Connect token for the widget (no itemId = new connection)
const { accessToken } = await malvo.createConnectToken(undefined, {
  clientUserId: "user-123",
  webhookUrl: "https://api.your-app.com/webhooks/malvo",
});

// Reads
const { results: accounts } = await malvo.fetchAccounts(itemId);
const transactions = await malvo.fetchAllTransactions(accounts[0].id);
```

- The `apiKey` is fetched, cached and renewed on its own at about 1h50.
- Every failure becomes a `MalvoApiError`, with `statusCode`, `codeDescription`, `data` and `requestId`. Handle it by `codeDescription`.
- `429` is retried honoring `Retry-After`.

### Expired `apiKey`: `403`, not `401`

Version 0.2.2 only creates a new `apiKey` and retries when the response is `401`. The API answers `403 API_KEY_MISSING_OR_INVALID` for a missing or expired `apiKey`. In practice the time-based renewal avoids this case, but handle the `403` like this: create a new client (which runs another `POST /auth`) and retry once.

```ts
let malvo = new MalvoClient({ clientId, clientSecret });

async function withMalvo<T>(call: (client: MalvoClient) => Promise<T>): Promise<T> {
  try {
    return await call(malvo);
  } catch (err) {
    if (err instanceof MalvoApiError && err.codeDescription === "API_KEY_MISSING_OR_INVALID") {
      malvo = new MalvoClient({ clientId, clientSecret });
      return call(malvo);
    }
    throw err;
  }
}

const item = await withMalvo((client) => client.fetchItem(itemId));
```

### Webhooks

Version 0.2.2 ships `parseWebhookEvent(body)`, which only types the body: it does not check the signature. Check the `Malvo-Signature` header yourself first, as in [`webhooks.md`](webhooks.md#node-express), and only then call `parseWebhookEvent(JSON.parse(rawBody))`.

## Connect Widget (web and mobile)

The three widget SDKs share the same props and callbacks:

| Prop | Purpose |
|---|---|
| `connectToken` | Required. The `accessToken` from `POST /connect_token` |
| `includeSandbox` | Shows test connectors (development only) |
| `updateItem` | Item id, to reconnect |
| `connectorTypes`, `connectorIds`, `countries`, `language`, `selectedConnectorId` | Screen filters and preferences |
| `onSuccess`, `onError`, `onOpen`, `onClose`, `onEvent` | Widget lifecycle |

- `onSuccess` receives `{ item }`. It is only a UI convenience: store the Item from the `item/created` or `item/updated` webhook.
- `onError` receives `{ code, message }`. Handle it by `code`: `PLAN_CONSENT_LIMIT_REACHED` and `PLAN_ACCEPTANCE_REQUIRED` (billing, see [Billing errors](overview.md#billing-errors-402)), `SERVICE_UNAVAILABLE` (account unavailable: contact support), `TOKEN_EXPIRED` (create another connect token). Do not reopen the widget in a loop.

### React

```tsx
import { MalvoConnect } from "@malvo/react-connect";

<MalvoConnect
  connectToken={accessToken}
  onSuccess={({ item }) => saveItemId(item.id)}
  onError={(error) => console.warn(error.code, error.message)}
  onClose={() => setOpen(false)}
/>;
```

With Open Finance, the bank opens in its own window (popup) and the widget continues on its own when the user returns. Do not block popups from your domain.

### React Native

```tsx
import { MalvoConnect } from "@malvo/react-native-connect";

<MalvoConnect
  connectToken={accessToken}
  onSuccess={({ item }) => saveItemId(item.id)}
  onError={(error) => console.warn(error.code, error.message)}
  onClose={onClose}
/>;
```

Requires `react-native-webview`. For banks that refuse a WebView, use the `oauthRedirectScheme` prop and send the same address in `options.oauthRedirectUri` on `POST /connect_token`.

### Flutter

```dart
import 'package:flutter_malvo_connect/flutter_malvo_connect.dart';

MalvoConnect(
  connectToken: connectToken,
  onSuccess: (data) => saveItemId(data['item']['id']),
  onError: (error) => debugPrint('${error['code']}: ${error['message']}'),
  onClose: () => Navigator.of(context).maybePop(),
);
```

Uses `webview_flutter`; follow its platform setup.
