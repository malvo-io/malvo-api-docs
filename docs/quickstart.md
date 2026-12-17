# Início rápido

Do zero até ler as transações de um banco conectado, em cinco passos. Use uma aplicação **Sandbox** (Teste): é grátis e mostra conectores de teste. Guia completo: https://docs.malvo.io.

| Passo | Onde | O quê |
|---|---|---|
| 1 | Servidor | `POST /auth` troca `clientId` e `clientSecret` por uma `apiKey` (2 horas) |
| 2 | Servidor | `POST /connect_token` gera um `accessToken` para o widget (30 minutos) |
| 3 | Front-end ou app | O Connect Widget abre com o `accessToken`; o usuário conecta o banco |
| 4 | Servidor | O webhook `item/updated` avisa que os dados chegaram |
| 5 | Servidor | `GET /accounts` e `GET /v2/transactions` leem os dados |

`clientId`, `clientSecret` e `apiKey` ficam só no servidor. Só o `accessToken` vai para o browser ou o app.

## 1. Autenticar

```bash
curl -X POST "https://api.malvo.io/auth" \
  -H "Content-Type: application/json" \
  -d '{"clientId": "<CLIENT_ID>", "clientSecret": "<CLIENT_SECRET>"}'
```

```json
{ "apiKey": "<API_KEY>" }
```

Guarde a `apiKey` em cache e renove por volta de 1h50. Se uma chamada responder `403 API_KEY_MISSING_OR_INVALID`, gere outra em `POST /auth` e repita uma vez.

## 2. Gerar o connect token

```bash
curl -X POST "https://api.malvo.io/connect_token" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"options": {"clientUserId": "user-123", "webhookUrl": "https://api.your-app.com/webhooks/malvo"}}'
```

```json
{ "accessToken": "<CONNECT_TOKEN>" }
```

- `clientUserId`: o id do usuário no seu sistema; volta nos webhooks.
- `webhookUrl`: opcional; recebe os eventos deste Item.
- Para reconectar um Item que já existe, mande `"itemId": "<ITEM_ID>"`.

## 3. Abrir o Connect Widget

Entregue o `accessToken` ao front-end e abra o widget com o SDK da sua plataforma ([`sdks.md`](sdks.md)). Em React:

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

O `onSuccess` é só conforto de tela: o usuário pode fechar a aba antes. Guarde o Item a partir do webhook.

## 4. Receber o webhook

Cadastre o webhook uma vez por aplicação (ou use o `webhookUrl` do passo 2):

```bash
curl -X POST "https://api.malvo.io/webhooks" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://api.your-app.com/webhooks/malvo", "event": "all"}'
```

Cada entrega traz `event`, `eventId`, `itemId` e o header `Malvo-Signature`. Verifique a assinatura, responda `2xx` rápido e deduplique por `eventId`. Exemplos de verificação: [`webhooks.md`](webhooks.md).

```json
{ "event": "item/updated", "eventId": "6c3e1f0a-2b7d-4e9a-8c51-3d2f4a6b7c8d", "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "clientUserId": "user-123", "triggeredBy": "SYNC" }
```

## 5. Ler os dados

```bash
curl "https://api.malvo.io/accounts?itemId=$ITEM_ID" -H "X-API-KEY: $MALVO_API_KEY"
```

```bash
curl "https://api.malvo.io/v2/transactions?accountId=$ACCOUNT_ID" -H "X-API-KEY: $MALVO_API_KEY"
```

Siga `next` até ele vir `null`. Detalhes de cada rota: [`endpoints/accounts.md`](endpoints/accounts.md) e [`endpoints/transactions.md`](endpoints/transactions.md).

## Antes de ir para Produção

- Crie uma aplicação de Produção. A cobrança e os erros `402` só valem lá (veja [Erros de cobrança](overview.md#erros-de-cobrança-402)).
- Trate `403 TEAM_SUSPENDED` (conta indisponível: fale com o suporte) e, no widget, `onError` com `SERVICE_UNAVAILABLE`.
- Ofereça ao usuário "Desconectar banco", que chama `DELETE /items/{id}`. Num `503` com `Retry-After`, repita.
- Não fixe ids de conectores: consulte `GET /connectors`.
