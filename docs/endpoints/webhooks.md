# Malvo — Webhooks Management API

> Gerado a partir de `openapi/webhooks.json` por `scripts/generate_reference.py`. Não edite à mão.

Endpoints de gerenciamento (CRUD) de webhooks da Malvo. Registre, liste, atualize e remova webhooks que recebem notificações de eventos de itens, transações e conectores.

- Base URL: `https://api.malvo.io`
- Autenticação: troque `clientId` e `clientSecret` por uma `apiKey` em `POST /auth` e envie-a no header `X-API-KEY` (TTL de 2 horas). Faça isso só no servidor.
- Formato: JSON (`Content-Type: application/json`).
- Erros: envelope `GlobalErrorResponse` (`code`, `message`, `codeDescription`). Veja [a visão geral](../overview.md).

## Operações

- `POST /webhooks` — Criar webhook
- `GET /webhooks` — Listar webhooks
- `GET /webhooks/{id}` — Recuperar webhook
- `PATCH /webhooks/{id}` — Atualizar webhook
- `DELETE /webhooks/{id}` — Remover webhook

## POST /webhooks — Criar webhook

Registra um novo webhook na sua aplicação. A `url` deve usar `https://` e não pode ser `localhost`/host privado. O `event` deve ser um valor válido do enum (`all` cobre todos os eventos disparados). O campo `headers` é write-only: aceito aqui, mas nunca retornado.

**Dica:** prefira `event: "all"` com um único endpoint e roteie internamente, evitando o limite de 5 webhooks por tipo de evento.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `url` | `string (uri)` | sim | URL de destino. Deve ser `https://` e não pode ser `localhost`/host privado. |
| `event` | `WebhookEvent` | sim | Tipo de evento a assinar. Aceita qualquer valor do enum. |
| `headers` | `object` | não | Mapa write-only na API pública. Substituído integralmente no PATCH; envie {} para limpar. Editável no Dashboard por owners/admins. Não confundir com o signing secret HMAC. |
| `enabled` | `boolean` | não | Ativa ou desativa entregas; padrão true na criação. |

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/webhooks" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "url": "https://api.your-app.com/webhooks/malvo",
  "event": "all",
  "headers": {
    "Authorization": "Bearer <your-shared-secret>",
    "X-CLIENT-ID": "<secret>"
  }
}'
```

### Resposta 201

Webhook criado. O corpo é o objeto Webhook (sem `headers`).

```json
{
  "id": "39e1d11f-3c12-44a8-a788-75c5747e1a8e",
  "event": "all",
  "url": "https://api.your-app.com/webhooks/malvo",
  "createdAt": "2026-06-10T12:00:00.000Z",
  "updatedAt": "2026-06-10T12:00:00.000Z",
  "disabledAt": null
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | URL inválida (`http://`, `localhost` ou host privado), valor de `event` desconhecido ou não permitido para a aplicação, ou corpo malformado (`VALIDATION_ERROR`). Limite atingido (`WEBHOOK_LIMIT_REACHED`): já existem 5 webhooks para esse tipo de evento. | `VALIDATION_ERROR`, `WEBHOOK_LIMIT_REACHED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
| `500` | Erro transitório do lado da plataforma. Tente novamente com backoff; se persistir, consulte a status page. | `INTERNAL_SERVER_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /webhooks — Listar webhooks

Lista todos os webhooks da sua aplicação no envelope paginado padrão da Malvo. O campo `headers` é omitido de todos os resultados (write-only).

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/webhooks" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Envelope paginado com os webhooks da aplicação.

```json
{
  "total": 2,
  "totalPages": 1,
  "page": 1,
  "results": [
    {
      "id": "39e1d11f-3c12-44a8-a788-75c5747e1a8e",
      "event": "all",
      "url": "https://api.your-app.com/webhooks/malvo",
      "createdAt": "2026-06-10T12:00:00.000Z",
      "updatedAt": "2026-06-10T12:00:00.000Z",
      "disabledAt": null
    },
    {
      "id": "7d2a02c1-9c1b-43c5-b144-1bb39b0e8f3c",
      "event": "item/error",
      "url": "https://api.your-app.com/webhooks/malvo-errors",
      "createdAt": "2026-06-01T09:30:00.000Z",
      "updatedAt": "2026-06-01T09:30:00.000Z",
      "disabledAt": null
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
| `500` | Erro transitório do lado da plataforma. Tente novamente com backoff; se persistir, consulte a status page. | `INTERNAL_SERVER_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /webhooks/{id} — Recuperar webhook

Recupera um único webhook pelo `id`. O campo `headers` nunca é retornado. Retorna `404` se o id não existir ou pertencer a outra aplicação.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Identificador (UUID) do webhook. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/webhooks/39e1d11f-3c12-44a8-a788-75c5747e1a8e" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Objeto Webhook (sem `headers`).

```json
{
  "id": "39e1d11f-3c12-44a8-a788-75c5747e1a8e",
  "event": "all",
  "url": "https://api.your-app.com/webhooks/malvo",
  "createdAt": "2026-06-10T12:00:00.000Z",
  "updatedAt": "2026-06-10T12:00:00.000Z",
  "disabledAt": null
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `404` | Webhook não encontrado, ou pertence a outra aplicação. |  |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
| `500` | Erro transitório do lado da plataforma. Tente novamente com backoff; se persistir, consulte a status page. | `INTERNAL_SERVER_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## PATCH /webhooks/{id} — Atualizar webhook

Atualiza url, event, headers e enabled. Para desativar envie enabled=false; para reativar enabled=true. Headers são write-only na API pública e editáveis no Dashboard por owners/admins. A resposta informa disabledAt.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Identificador (UUID) do webhook. |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `url` | `string (uri)` | não | Nova URL de destino (HTTPS, não-localhost). |
| `event` | `WebhookEvent` | não | Novo tipo de evento assinado. |
| `headers` | `object` | não | Mapa write-only na API pública. Substituído integralmente no PATCH; envie {} para limpar. Editável no Dashboard por owners/admins. Não confundir com o signing secret HMAC. |
| `enabled` | `boolean` | não | Ativa ou desativa entregas; padrão true na criação. |

### Exemplo de requisição

```bash
curl -X PATCH "https://api.malvo.io/webhooks/39e1d11f-3c12-44a8-a788-75c5747e1a8e" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "headers": {
    "Authorization": "Bearer <rotated-secret>"
  }
}'
```

### Resposta 200

Objeto Webhook atualizado (sem `headers`).

```json
{
  "id": "39e1d11f-3c12-44a8-a788-75c5747e1a8e",
  "event": "all",
  "url": "https://api.your-app.com/webhooks/malvo",
  "createdAt": "2026-06-10T12:00:00.000Z",
  "updatedAt": "2026-06-12T08:15:00.000Z",
  "disabledAt": null
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | URL inválida (`http://`/`localhost`/host privado), valor de `event` desconhecido, ou corpo malformado. | `VALIDATION_ERROR` |
| `404` | Webhook não encontrado, ou pertence a outra aplicação. |  |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
| `500` | Erro transitório do lado da plataforma. Tente novamente com backoff; se persistir, consulte a status page. | `INTERNAL_SERVER_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## DELETE /webhooks/{id} — Remover webhook

Remove permanentemente um webhook. Retorna `204` sem corpo. Retorna `404` se o webhook não for encontrado.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Identificador (UUID) do webhook. |

### Exemplo de requisição

```bash
curl -X DELETE "https://api.malvo.io/webhooks/39e1d11f-3c12-44a8-a788-75c5747e1a8e" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 204

Webhook excluído; sem corpo.

Sem corpo de resposta.

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `404` | Webhook não encontrado, ou pertence a outra aplicação. |  |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
| `500` | Erro transitório do lado da plataforma. Tente novamente com backoff; se persistir, consulte a status page. | `INTERNAL_SERVER_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
