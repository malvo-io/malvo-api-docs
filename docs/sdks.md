# SDKs

| Pacote | Plataforma | Versão publicada | Instalação |
|---|---|---|---|
| `@malvo/server` | Node.js 18+ (servidor) | 0.2.2 (npm) | `npm install @malvo/server` |
| `@malvo/react-connect` | React (web) | 0.1.0 (npm) | `npm install @malvo/react-connect` |
| `@malvo/react-native-connect` | React Native | 0.1.0 (npm) | `npm install @malvo/react-native-connect react-native-webview` |
| `flutter_malvo_connect` | Flutter | 0.1.0 (pub.dev) | `flutter pub add flutter_malvo_connect` |

O SDK de servidor guarda `clientId` e `clientSecret`. Os SDKs de front-end e mobile só recebem o connect token (`accessToken`, 30 minutos) que o seu servidor gera em `POST /connect_token`. Guias de cada SDK: https://docs.malvo.io.

## `@malvo/server` 0.2.2

```ts
import { MalvoClient, MalvoApiError } from "@malvo/server";

const malvo = new MalvoClient({
  clientId: process.env.MALVO_CLIENT_ID!,
  clientSecret: process.env.MALVO_CLIENT_SECRET!,
});

// Connect token para o widget (sem itemId = conexão nova)
const { accessToken } = await malvo.createConnectToken(undefined, {
  clientUserId: "user-123",
  webhookUrl: "https://api.your-app.com/webhooks/malvo",
});

// Leitura
const { results: accounts } = await malvo.fetchAccounts(itemId);
const transactions = await malvo.fetchAllTransactions(accounts[0].id);
```

- A `apiKey` é obtida, guardada e renovada sozinha por volta de 1h50.
- Toda falha vira `MalvoApiError`, com `statusCode`, `codeDescription`, `data` e `requestId`. Trate pelo `codeDescription`.
- O `429` é repetido respeitando `Retry-After`.

### `apiKey` vencida: `403`, não `401`

A versão 0.2.2 só gera outra `apiKey` e repete quando a resposta é `401`. A API responde `403 API_KEY_MISSING_OR_INVALID` para `apiKey` ausente ou vencida. Na prática a renovação por tempo evita o caso, mas trate o `403` assim: crie um cliente novo (que faz outro `POST /auth`) e repita uma vez.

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

A 0.2.2 traz `parseWebhookEvent(body)`, que só tipa o corpo: ela não confere a assinatura. Confira o header `Malvo-Signature` à mão antes, como em [`webhooks.md`](webhooks.md#node-express), e só depois chame `parseWebhookEvent(JSON.parse(rawBody))`.

## Connect Widget (web e mobile)

Os três SDKs de widget têm as mesmas props e callbacks:

| Prop | Para quê |
|---|---|
| `connectToken` | Obrigatório. O `accessToken` do `POST /connect_token` |
| `includeSandbox` | Mostra conectores de teste (só em desenvolvimento) |
| `updateItem` | Id do Item, para reconectar |
| `connectorTypes`, `connectorIds`, `countries`, `language`, `selectedConnectorId` | Filtros e preferências da tela |
| `onSuccess`, `onError`, `onOpen`, `onClose`, `onEvent` | Ciclo de vida do widget |

- `onSuccess` recebe `{ item }`. É só conforto de tela: guarde o Item a partir do webhook `item/created` ou `item/updated`.
- `onError` recebe `{ code, message }`. Trate pelo `code`: `PLAN_CONSENT_LIMIT_REACHED` e `PLAN_ACCEPTANCE_REQUIRED` (cobrança, veja [Erros de cobrança](overview.md#erros-de-cobrança-402)), `SERVICE_UNAVAILABLE` (conta indisponível: fale com o suporte), `TOKEN_EXPIRED` (gere outro connect token). Não reabra o widget em loop.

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

No Open Finance, o banco abre numa janela própria (popup) e o widget continua sozinho na volta. Não bloqueie popups do seu domínio.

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

Requer `react-native-webview`. Para bancos que recusam WebView, use a prop `oauthRedirectScheme` e mande o mesmo endereço em `options.oauthRedirectUri` no `POST /connect_token`.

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

Usa `webview_flutter`; siga a configuração de plataforma dele.
