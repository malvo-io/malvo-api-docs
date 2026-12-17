# Malvo — Alertas de conta

> Gerado a partir de `openapi/account-alerts.json` por `scripts/generate_reference.py`. Não edite à mão.

Regras simples de alerta por webhook avaliadas durante a sincronização: saldo disponível abaixo de um limite e crédito ou débito efetivado acima de um limite. Independe da Inteligência Financeira. Recurso disponível por solicitação; quando não habilitado, as rotas respondem 404. A aplicação e o time vêm da chave de API (ou da sessão do dashboard) e nunca do corpo. Veja o guia em /guides/account-alerts.

- Base URL: `https://api.malvo.io`
- Autenticação: troque `clientId` e `clientSecret` por uma `apiKey` em `POST /auth` e envie-a no header `X-API-KEY` (TTL de 2 horas). Faça isso só no servidor.
- Formato: JSON (`Content-Type: application/json`).
- Erros: envelope `GlobalErrorResponse` (`code`, `message`, `codeDescription`). Veja [a visão geral](../overview.md).

## Operações

- `GET /account-alert-rules` — Lista as regras da aplicação
- `POST /account-alert-rules` — Cria uma regra
- `GET /account-alert-rules/{id}` — Lê uma regra
- `PATCH /account-alert-rules/{id}` — Altera limite e/ou estado
- `DELETE /account-alert-rules/{id}` — Apaga uma regra

## GET /account-alert-rules — Lista as regras da aplicação

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `itemId` | query | `string (uuid)` | não |  |
| `accountId` | query | `string (uuid)` | não |  |
| `type` | query | `AccountAlertRuleType` | não | Valores: `balance_below`, `credit_above`, `debit_above`. |
| `enabled` | query | `string` | não | Valores: `true`, `false`. |
| `page` | query | `integer` | não | Padrão: `1`. |
| `pageSize` | query | `integer` | não | Padrão: `20`. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/account-alert-rules" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Página de regras, mais recentes primeiro.

```json
{
  "total": 2,
  "totalPages": 1,
  "page": 1,
  "results": [
    {
      "id": "5b7c1f0e-3a52-4c1d-9a2e-8b4f6d1e2a90",
      "type": "balance_below",
      "scope": "account",
      "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
      "accountId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "thresholdCents": 10000,
      "enabled": true,
      "createdAt": "2026-10-18T12:00:00Z",
      "updatedAt": "2026-10-18T12:00:00Z"
    },
    {
      "id": "9d1f0c2b-6e8a-4f3d-8b7c-2a1e0d9c8b77",
      "type": "debit_above",
      "scope": "item",
      "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
      "accountId": null,
      "thresholdCents": 500000,
      "enabled": true,
      "createdAt": "2026-10-18T12:00:00Z",
      "updatedAt": "2026-10-18T12:00:00Z"
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo, filtro ou limite inválido. | `VALIDATION_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |

## POST /account-alert-rules — Cria uma regra

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `type` | `AccountAlertRuleType` | sim | balance_below: saldo disponível estritamente menor que o limite. credit_above / debit_above: crédito ou débito efetivado estritamente maior que o limite. Valores: `balance_below`, `credit_above`, `debit_above`. |
| `scope` | `AccountAlertScope` | sim | account: uma conta bancária BRL. item: cada conta bancária BRL do item, avaliada separadamente (sem somar contas). Valores: `account`, `item`. |
| `itemId` | `string (uuid)` | não | Obrigatório no escopo item; proibido no escopo account. |
| `accountId` | `string (uuid)` | não | Obrigatório no escopo account; proibido no escopo item. |
| `thresholdCents` | `integer (int64)` | sim | Limite em centavos de BRL. Inteiro de 0 a 99999999999999 (teto seguro para JavaScript). Texto, fração ou expoente são recusados. |
| `enabled` | `boolean` | não | Padrão: `true`. |

### Exemplo de requisição

**conta**

```bash
curl -X POST "https://api.malvo.io/account-alert-rules" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "type": "balance_below",
  "scope": "account",
  "accountId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "thresholdCents": 10000
}'
```

**item**

```bash
curl -X POST "https://api.malvo.io/account-alert-rules" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "type": "debit_above",
  "scope": "item",
  "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
  "thresholdCents": 500000,
  "enabled": true
}'
```

### Resposta 201

Regra criada.

```json
{
  "id": "5b7c1f0e-3a52-4c1d-9a2e-8b4f6d1e2a90",
  "type": "balance_below",
  "scope": "account",
  "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
  "accountId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "thresholdCents": 10000,
  "enabled": true,
  "createdAt": "2026-10-18T12:00:00Z",
  "updatedAt": "2026-10-18T12:00:00Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo, filtro ou limite inválido. | `VALIDATION_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Item ou conta inexistente ou de outra aplicação. | `ACCOUNT_ALERT_TARGET_NOT_FOUND` |
| `422` | Conta que não é bancária em BRL (`ACCOUNT_ALERT_TARGET_UNSUPPORTED`) ou fonte não elegível (`ACCOUNT_ALERT_SOURCE_UNAUTHORIZED`): consentimento ausente, não autorizado, expirado, de outra aplicação ou sem a permissão de saldo (`balance_below`) ou de transações (`credit_above`, `debit_above`). | `ACCOUNT_ALERT_TARGET_UNSUPPORTED` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |

## GET /account-alert-rules/{id} — Lê uma regra

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/account-alert-rules/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Regra.

```json
{
  "id": "5b7c1f0e-3a52-4c1d-9a2e-8b4f6d1e2a90",
  "type": "balance_below",
  "scope": "account",
  "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
  "accountId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "thresholdCents": 10000,
  "enabled": true,
  "createdAt": "2026-10-18T12:00:00Z",
  "updatedAt": "2026-10-18T12:00:00Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Regra inexistente ou de outra aplicação. | `NOT_FOUND` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |

## PATCH /account-alert-rules/{id} — Altera limite e/ou estado

Só `thresholdCents` e `enabled` mudam. Para trocar tipo, escopo ou alvo, apague e crie outra regra. Desligar cancela as entregas pendentes. Religar não reenvia nem reavalia o passado: a mesma transação ou a mesma posição de saldo nunca gera um segundo evento para a regra.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `thresholdCents` | `integer (int64)` | não | Limite em centavos de BRL. Inteiro de 0 a 99999999999999 (teto seguro para JavaScript). Texto, fração ou expoente são recusados. |
| `enabled` | `boolean` | não |  |

### Exemplo de requisição

```bash
curl -X PATCH "https://api.malvo.io/account-alert-rules/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "thresholdCents": 20000,
  "enabled": false
}'
```

### Resposta 200

Regra alterada.

```json
{
  "id": "5b7c1f0e-3a52-4c1d-9a2e-8b4f6d1e2a90",
  "type": "balance_below",
  "scope": "account",
  "itemId": "0e6b0d4c-7f1a-4b8e-9d2c-1a3e5f7b9c11",
  "accountId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "thresholdCents": 20000,
  "enabled": false,
  "createdAt": "2026-10-18T12:00:00Z",
  "updatedAt": "2026-10-18T13:00:00Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo, filtro ou limite inválido. | `VALIDATION_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Regra inexistente ou de outra aplicação. | `NOT_FOUND` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |

## DELETE /account-alert-rules/{id} — Apaga uma regra

Cancela as entregas pendentes da regra. No dashboard a exclusão exige a confirmação de segurança (`X-Action-Token`).

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Exemplo de requisição

```bash
curl -X DELETE "https://api.malvo.io/account-alert-rules/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 204

Regra apagada.

Sem corpo de resposta.

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | Regra inexistente ou de outra aplicação. | `NOT_FOUND` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
