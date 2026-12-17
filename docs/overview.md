# Malvo API: visão geral

A Malvo é uma camada de dados de Open Finance Brasil e Open Banking AIS (Europa e Reino Unido). A API agrega e categoriza dados de contas, cartões e faturas, transações, investimentos, empréstimos e identidade. A Malvo faz **apenas agregação de dados**: não há iniciação de pagamentos (ITP), Pix nem boletos.

A referência de cada endpoint, com exemplos em `curl` e respostas JSON, está em [`endpoints/`](endpoints). A documentação completa fica em https://docs.malvo.io.

- Primeira integração, ponta a ponta: [`quickstart.md`](quickstart.md).
- SDKs de servidor, web e mobile: [`sdks.md`](sdks.md).
- Webhooks (assinatura, eventos, reentregas): [`webhooks.md`](webhooks.md).
- Escritórios contábeis: a API do Contadores (`/contadores/v1`, leitura e escrita) está em [`contadores.md`](contadores.md).

## Base URL

Toda a API vive sob um único host: `https://api.malvo.io`. Não existem subdomínios de API.

## Autenticação

| Credencial | Onde fica | Header | Validade | Uso |
|---|---|---|---|---|
| `clientId` / `clientSecret` | Apenas no servidor | — | até a rotação | Trocar por `apiKey` em `POST /auth` |
| `apiKey` | Servidor | `X-API-KEY` | 2 horas | Acesso server-side a items, dados de produto, webhooks e conectores |
| `connectToken` | Entregue ao browser | usado pelo Connect Widget | 30 minutos | Só dirigir o Connect Widget e ler o próprio item |

1. No servidor, chame `POST /auth` com `clientId` e `clientSecret`. A resposta traz uma `apiKey` válida por 2 horas.
2. Envie a `apiKey` no header `X-API-KEY` em todas as outras chamadas.
3. A `apiKey` é stateless; emitir uma nova não invalida as anteriores. Guarde-a em cache no servidor e renove por volta de 1h50.
4. Em qualquer rota, a `apiKey` ausente, malformada ou expirada responde `403 API_KEY_MISSING_OR_INVALID`, não `401`. Gere outra `apiKey` em `POST /auth` e repita a chamada uma vez.

| HTTP | `codeDescription` | Quando | O que fazer |
|---|---|---|---|
| `403` | `API_KEY_MISSING_OR_INVALID` | `apiKey` ausente, malformada ou expirada, em qualquer rota | Novo `POST /auth` e repita uma vez |
| `401` | `CLIENT_KEYS_UNAUTHORIZED` | `clientId` ou `clientSecret` errados em `POST /auth` | Confira as credenciais; repetir não resolve |
| `401` | `CLIENT_DISABLED`, `CLIENT_REVOKED` | A aplicação foi desativada ou excluída, mesmo com a `apiKey` dentro do prazo | Renovar a `apiKey` não resolve; reative ou use outra aplicação |

Só esses três códigos usam `401`. Não trate `401` como "renove a `apiKey`".

```bash
curl -X POST "https://api.malvo.io/auth" \
  -H "Content-Type: application/json" \
  -d '{"clientId": "<CLIENT_ID>", "clientSecret": "<CLIENT_SECRET>"}'
```

### Front-end e apps móveis

`clientId`, `clientSecret` e `apiKey` nunca podem chegar ao browser ou a apps móveis. Gere no servidor um `connectToken` com `POST /connect_token` e entregue só ele ao Connect Widget. Com um `connectToken`, a leitura de dados de produto (contas, transações, cartões) retorna `403`.

O `onSuccess` do Connect Widget é best-effort: o usuário pode fechar a aba antes do callback. Os webhooks são a fonte da verdade do estado do Item.

## Conectores

O catálogo de conectores é dinâmico. Não fixe IDs de conectores no código: consulte `GET /connectors` em tempo de execução e filtre por `isOpenFinance`, `countries`, `types` e `products`.

## Consentimento

Ofereça ao usuário uma ação "Desconectar banco / Revogar consentimento", disponível a qualquer momento, que chame `DELETE /items/{id}`.

`DELETE /items/{id}` pode responder `503 ITEM_DELETION_TEMPORARILY_UNAVAILABLE` com o header `Retry-After` (em segundos). Nada se perdeu: espere o `Retry-After` e repita o mesmo `DELETE`.

## Paginação

| Tipo | Onde | Fim da iteração |
|---|---|---|
| Por página | Maioria das listas (`/connectors`, `/accounts/{id}/statements`, `/bills`, `/investments`, `/categories`, `/webhooks`) | `page >= totalPages` |
| Por cursor | Só `GET /v2/transactions` | `next` é `null` |

- Por página: parâmetros `page` (base 1, padrão `1`) e `pageSize`; a resposta traz `page`, `total`, `totalPages` e `results`.
- Por cursor: a resposta traz `results` e `next`; siga `next` até ele ser `null`.
- Use `GET /v2/transactions` em integrações novas; `GET /transactions` está depreciado.

## Erros

Todos os erros usam o envelope `GlobalErrorResponse`:

```json
{
  "code": 429,
  "message": "Too many requests. Please try again later (see Retry-After header in seconds)",
  "codeDescription": "TOO_MANY_REQUESTS"
}
```

Trate erros pelo `codeDescription`, que é estável. O texto de `message` não é estável: nunca faça parse dele.

### Erros de cobrança (402)

Sandbox é grátis. A cobrança e os erros `402` só valem para aplicações de Produção.

O Open Finance em Produção tem dois planos: **Personal** (R$ 79 por mês, até 10 consentimentos ativos ao mesmo tempo, sem excedente) e **Business** (R$ 230 por mês que voltam como crédito de uso). Veja [Planos Personal e Business](https://docs.malvo.io/dashboard/billing).

| `codeDescription` | Quando | O que fazer |
|---|---|---|
| `PLAN_CONSENT_LIMIT_REACHED` | Conta no plano Personal, ou no Business com a volta para o Personal pendente (o limite vale desde o pedido de volta), com 10 consentimentos em uso: `POST /connect_token` sem `itemId`, `POST /items` e reconexão de item sem consentimento ativo (`PATCH /items/{id}` ou `POST /connect_token` com `itemId`). A conexão não é criada e nada é cobrado | Desconecte um consentimento, troque para o Business ou cancele a volta pendente. Renovar item com consentimento ativo continua liberado |
| `PLAN_ACCEPTANCE_REQUIRED` | Novos termos não aceitos até a véspera da data de início. Novas conexões param na data de início; toda a API de Produção, 15 dias depois. `DELETE /items/{id}` continua liberado | Um proprietário ou administrador aceita no painel da Malvo; o acesso volta na hora |
| `BILLING_ACCESS_SUSPENDED` | Fatura não paga ou conta nova sem cartão. Vale para toda a API de Produção, menos `DELETE /items/{id}`. Traz `Retry-After` de 1 hora | Pague a fatura; o acesso volta depois da confirmação. Não repita antes |
| `CREDITS_EXHAUSTED` | Conta com saldo pré-pago zerado. Só novas conexões (`POST /connect_token`, `POST /items`, `PATCH /items/{id}`) | Recarregue o saldo |

```json
{
  "code": 402,
  "message": "O plano Personal inclui até 10 consentimentos ativos. A nova conexão não foi criada e nada foi cobrado. Para conectar mais, troque para o plano Business ou desconecte um dos atuais.",
  "codeDescription": "PLAN_CONSENT_LIMIT_REACHED",
  "data": { "plan": "personal", "limit": 10, "active": 10 },
  "requestId": "f3a1c9e2-7b4d-4c1a-9e2f-0a1b2c3d4e5f"
}
```

`data.plan` é o plano atual da conta. Na conta Business com a volta para o Personal pendente, ele vem `business`, e o `message` pede para cancelar a volta até as 18h do último dia do mês ou desconectar um dos atuais.

No Connect Widget e nos SDKs, `PLAN_CONSENT_LIMIT_REACHED` e `PLAN_ACCEPTANCE_REQUIRED` chegam em `onError` como `error.code`. Não reabra o widget em loop.

### Conta indisponível (403 `TEAM_SUSPENDED`)

| Onde | Resposta | O que fazer |
|---|---|---|
| API (`apiKey`, também uma `apiKey` emitida antes) | `403 TEAM_SUSPENDED` em qualquer rota | A conta está indisponível. Não repita: fale com o suporte da Malvo |
| Connect Widget (`connectToken`) | O widget fecha com `onError` e `error.code` `SERVICE_UNAVAILABLE` ("Serviço indisponível.") | Trate como conta indisponível e fale com o suporte. Não reabra o widget |

A resposta não traz motivo nem data. Quando a conta volta, as mesmas credenciais e a mesma `apiKey` (se ainda no prazo) voltam a funcionar.

## Rate limit

O limite é por IP, separado por família de rota:

| Família | Limite |
|---|---|
| `POST /auth` | 360 por minuto |
| `/transactions` e `/v2/transactions` | 360 por minuto |
| `/investments` | 360 por minuto |
| `PATCH /items/{id}` | 20 por minuto (o menor da API) |
| Demais rotas | 360 por minuto |

- Respostas `429 TOO_MANY_REQUESTS` trazem `RateLimit-Limit` (o limite da família), `RateLimit-Reset` e `Retry-After`, os dois em 60 segundos.
- No `429`, aguarde `Retry-After` e repita. No `429` e no `500`, use backoff exponencial com jitter.
- No `/contadores/v1` vale também o limite de 300 por minuto por aplicação (veja [`contadores.md`](contadores.md#limites)).

## Webhooks

Toda entrega inclui o header `Malvo-Signature`:

```http
Malvo-Signature: t=<unix>,v1=<hex>
```

- A assinatura é HMAC-SHA256 de `{t}.{corpo HTTP cru}`, em hex minúsculo, com o signing secret da aplicação. Use os bytes exatos do POST, nunca `JSON.parse` seguido de `JSON.stringify`.
- Compare em tempo constante e aceite qualquer `v1` do header (durante uma rotação podem vir dois).
- A janela de replay padrão é de 5 minutos.
- Verifique a assinatura antes de aplicar qualquer efeito e deduplique por `eventId`: o mesmo `eventId` é reusado em todas as reentregas de um evento.
- Padrão recomendado: o webhook é o gatilho e a API REST é a fonte da verdade.
- Os dois produtos não se misturam: uma aplicação Contadores só assina eventos `contadores.*`, e uma aplicação de Open Finance não recebe os eventos de acesso e de escrita do Contadores (períodos, convites, clientes e exportações).

Exemplos de verificação em Node e Python, a lista de eventos e as reentregas: [`webhooks.md`](webhooks.md).
