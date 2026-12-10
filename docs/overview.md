# Malvo API: visão geral

A Malvo é uma camada de dados de Open Finance Brasil e Open Banking AIS (Europa e Reino Unido). A API agrega e categoriza dados de contas, cartões e faturas, transações, investimentos, empréstimos e identidade. A Malvo faz **apenas agregação de dados**: não há iniciação de pagamentos (ITP), Pix nem boletos.

A referência de cada endpoint, com exemplos em `curl` e respostas JSON, está em [`endpoints/`](endpoints). A documentação completa fica em https://docs.malvo.io.

Escritórios contábeis: a API de leitura do Contadores (`/contadores/v1`) está em [`contadores.md`](contadores.md).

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
3. A `apiKey` é stateless; emitir uma nova não invalida as anteriores. Guarde-a em cache no servidor e renove por volta de 1h50 ou no primeiro `401`.
4. Em `POST /connect_token`, a `apiKey` ausente, malformada ou expirada retorna `403`, não `401`: renove a `apiKey` e repita.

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

O Open Finance em Produção tem dois planos: **Personal** (R$ 79 por mês, até 5 consentimentos ativos ao mesmo tempo, sem excedente) e **Business** (R$ 230 por mês que voltam como crédito de uso). Veja [Planos Personal e Business](https://docs.malvo.io/dashboard/billing).

| `codeDescription` | Quando | O que fazer |
|---|---|---|
| `PLAN_CONSENT_LIMIT_REACHED` | Conta no plano Personal, ou no Business com a volta para o Personal pendente (o limite vale desde o pedido de volta), com 5 consentimentos em uso: `POST /connect_token` sem `itemId`, `POST /items` e reconexão de item sem consentimento ativo. A conexão não é criada e nada é cobrado | Desconecte um consentimento, troque para o Business ou cancele a volta pendente. Renovar item com consentimento ativo continua liberado |
| `PLAN_ACCEPTANCE_REQUIRED` | Novos termos não aceitos até a véspera da data de início | Um OWNER ou ADMIN aceita no Dashboard |
| `BILLING_ACCESS_SUSPENDED` | Fatura não paga ou conta nova sem cartão | Pague a fatura ou cadastre o cartão |
| `CREDITS_EXHAUSTED` | Saldo pré-pago zerado, só antes da data de início do novo plano | Recarregue o saldo |

```json
{
  "code": 402,
  "message": "O plano Personal inclui até 5 consentimentos ativos. A nova conexão não foi criada e nada foi cobrado. Para conectar mais, troque para o plano Business ou desconecte um dos atuais.",
  "codeDescription": "PLAN_CONSENT_LIMIT_REACHED",
  "data": { "plan": "personal", "limit": 5, "active": 5 },
  "requestId": "f3a1c9e2-..."
}
```

`data.plan` é o plano atual da conta. Na conta Business com a volta para o Personal pendente, ele vem `business`, e o `message` pede para cancelar a volta até as 18h do último dia do mês ou desconectar um dos atuais.

No Connect Widget e nos SDKs, o mesmo código chega em `onError` como `error.code`. Não reabra o widget em loop.

### Erros da escolha e da troca de plano (Dashboard)

A escolha, a recusa e a troca de plano são feitas nas rotas do Dashboard, com a sessão de um OWNER ou ADMIN. A API pública (`X-API-KEY`) nunca responde estes códigos. Os schemas ficam em `openapi/items.json` (`PlanTierUnavailableError` e `PlanTierChangePaymentFailedError`).

| Rota | Para quê |
|---|---|
| `POST /dashboard/v1/plan-acceptance` | Aceitar os novos termos e escolher o plano (`planTier`: `personal` ou `business`) |
| `POST /dashboard/v1/plan-acceptance/tier` | Mudar a escolha antes da data de início, sem cobrança |
| `POST /dashboard/v1/plan-acceptance/decline` | Recusar os novos planos antes da data de início ("Não quero continuar") |
| `POST /dashboard/v1/billing/of-plan/tier` | Trocar depois da data de início: `{"tier": "business"}` na hora, `{"tier": "personal"}` no dia 1 do mês seguinte (na hora, se a primeira mensalidade ainda não foi cobrada) |
| `DELETE /dashboard/v1/billing/of-plan/tier` | Cancelar a volta para o Personal ainda pendente, até as 18h do último dia do mês (horário de Brasília). A partir desse horário responde `409` |

| `codeDescription` | HTTP | Quando | O que fazer |
|---|---|---|---|
| `PLAN_TIER_UNAVAILABLE` | 409 | Personal pedido com mais de 5 consentimentos em uso, ou com o Personal desligado. Nada muda. `data` traz `plan`, `limit` e `active` | Escolha o Business ou desconecte o que não usa |
| `PLAN_TIER_CHANGE_PAYMENT_FAILED` | 402 | Cartão recusado na troca para o Business. A fatura da troca é anulada e a conta segue no Personal. Sem `data` | Confira o cartão e tente de novo |

```json
{
  "code": 409,
  "message": "O plano Personal inclui até 5 consentimentos ativos e esta conta tem mais. Escolha o plano Business ou desconecte o que não usa antes de escolher o Personal.",
  "codeDescription": "PLAN_TIER_UNAVAILABLE",
  "data": { "plan": "personal", "limit": 5, "active": 7 }
}
```

```json
{
  "code": 402,
  "message": "O pagamento da troca foi recusado. Nada mudou. Confira o cartão e tente de novo.",
  "codeDescription": "PLAN_TIER_CHANGE_PAYMENT_FAILED"
}
```

## Rate limit

- Respostas `429` trazem os headers `RateLimit-Limit`, `RateLimit-Reset` (segundos até o contador zerar) e `Retry-After`.
- No `429`, aguarde `RateLimit-Reset` (ou `Retry-After`) e repita. No `429` e no `500`, use backoff exponencial com jitter.
- `PATCH /items/{id}` tem o menor limite da API: 20 requisições por minuto por IP.

## Webhooks

Toda entrega inclui o header `Malvo-Signature`:

```http
Malvo-Signature: t=<unix>,v1=<hex>
```

- A assinatura é HMAC-SHA256 de `{t}.{corpo HTTP cru}`, em hex minúsculo, com o signing secret da aplicação. Use os bytes exatos do POST, nunca `JSON.parse` seguido de `JSON.stringify`.
- Compare em tempo constante e aceite qualquer `v1` do header (durante uma rotação podem vir dois).
- A janela de replay padrão é de 5 minutos.
- Verifique a assinatura antes de aplicar qualquer efeito e deduplique por `eventId`: o mesmo `eventId` é reusado em todas as reentregas de um evento.
- O SDK `@malvo/server` oferece `verifyWebhookSignature(body, header, secrets)`.
- Padrão recomendado: o webhook é o gatilho e a API REST é a fonte da verdade.
