# Malvo — Verificação de titularidade

> Gerado a partir de `openapi/account-verifications.json` por `scripts/generate_reference.py`. Não edite à mão.

Em breve. Disponível por solicitação; enquanto não estiver habilitado para sua aplicação, POST /account-verifications responde 403 FEATURE_NOT_ENABLED. Uso único, TTL de 30 minutos e resultado mínimo por 30 dias. Não representa autorização de pagamento. Sandbox não acessa instituições reais; catálogo real exige aplicação de produção com acesso vigente. Erros de execução não são divergência. Webhook apenas para completed, sempre assinado pelo mecanismo existente; falhas/expirações são consultadas no GET.

- Base URL: `https://api.malvo.io`
- Autenticação: troque `clientId` e `clientSecret` por uma `apiKey` em `POST /auth` e envie-a no header `X-API-KEY` (TTL de 2 horas). Faça isso só no servidor.
- Formato: JSON (`Content-Type: application/json`).
- Erros: envelope `GlobalErrorResponse` (`code`, `message`, `codeDescription`). Veja [a visão geral](../overview.md).

## Operações

- `POST /account-verifications` — Cria verificação isolada de uso único
- `GET /account-verifications/{id}` — Lê resultado mínimo com chave de API da aplicação
- `GET /connect/api/account-verifications/{id}` — Sessão dedicada, sem resultado bancário
- `POST /connect/api/account-verifications/{id}/consent` — Cria uma autorização específica, recebendo novamente o documento

## POST /account-verifications — Cria verificação isolada de uso único

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `Idempotency-Key` | header | `string` | sim |  |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `document` | `string` | sim | CPF ou CNPJ esperado; preserva letras do CNPJ. |
| `bankCode` | `string` | sim |  |
| `branch` | `string` | sim |  |
| `account` | `string` | sim |  |
| `accountDigit` | `string` | não |  |
| `expectedName` | `string` | não |  |

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/account-verifications" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "document": "12345678900",
  "bankCode": "001",
  "branch": "0001",
  "account": "00000123",
  "accountDigit": "4",
  "expectedName": "Maria Exemplo"
}'
```

### Resposta 201

Nova jornada, com token dedicado e link de Connect.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "awaiting_consent",
  "expiresAt": "2026-01-15T12:00:00.000Z",
  "revocationStatus": "not_required",
  "errorCode": "consent_creation_unknown",
  "result": {
    "overallResult": "match",
    "checks": {
      "bank": {
        "result": "match",
        "reason": "equal"
      },
      "branch": {
        "result": "match",
        "reason": "equal"
      },
      "account": {
        "result": "match",
        "reason": "equal"
      },
      "document": {
        "result": "match",
        "reason": "equal"
      },
      "name": {
        "result": "match",
        "reason": "normalized_equal"
      }
    },
    "maskedHolderName": "M*** E***"
  },
  "connectUrl": "https://your.app/callback",
  "connectToken": "string"
}
```

### Resposta 200

Replay durante o prazo, sem estender expiração.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "awaiting_consent",
  "expiresAt": "2026-01-15T12:00:00.000Z",
  "revocationStatus": "not_required",
  "errorCode": "consent_creation_unknown",
  "result": {
    "overallResult": "match",
    "checks": {
      "bank": {
        "result": "match",
        "reason": "equal"
      },
      "branch": {
        "result": "match",
        "reason": "equal"
      },
      "account": {
        "result": "match",
        "reason": "equal"
      },
      "document": {
        "result": "match",
        "reason": "equal"
      },
      "name": {
        "result": "match",
        "reason": "normalized_equal"
      }
    },
    "maskedHolderName": "M*** E***"
  },
  "connectUrl": "https://your.app/callback",
  "connectToken": "string"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | VALIDATION_ERROR | `string` |
| `403` | FEATURE_NOT_ENABLED ou aplicação indisponível. Também: `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `409` | IDEMPOTENCY_KEY_CONFLICT ou IDEMPOTENCY_KEY_EXPIRED; não cria nova jornada. | `string` |
| `503` | `ACCOUNT_VERIFICATION_BILLING_UNAVAILABLE`: a verificação não está disponível para a cobrança desta conta. | `ACCOUNT_VERIFICATION_BILLING_UNAVAILABLE` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |

## GET /account-verifications/{id} — Lê resultado mínimo com chave de API da aplicação

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/account-verifications/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Resultado mínimo; token e dados esperados não são retornados.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "awaiting_consent",
  "expiresAt": "2026-01-15T12:00:00.000Z",
  "revocationStatus": "not_required",
  "errorCode": "consent_creation_unknown",
  "result": {
    "overallResult": "match",
    "checks": {
      "bank": {
        "result": "match",
        "reason": "equal"
      },
      "branch": {
        "result": "match",
        "reason": "equal"
      },
      "account": {
        "result": "match",
        "reason": "equal"
      },
      "document": {
        "result": "match",
        "reason": "equal"
      },
      "name": {
        "result": "match",
        "reason": "normalized_equal"
      }
    },
    "maskedHolderName": "M*** E***"
  },
  "connectUrl": "https://your.app/callback",
  "connectToken": "string"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `403` | Widget não pode ler resultados; feature ou aplicação indisponível. Também: `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `404` | NOT_FOUND, inclusive para outra aplicação/team. | `string` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |

## GET /connect/api/account-verifications/{id} — Sessão dedicada, sem resultado bancário

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/connect/api/account-verifications/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

id, status, expiresAt, subjectType e catálogo permitido; sem resultado.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "awaiting_consent",
  "expiresAt": "2026-01-15T12:00:00.000Z",
  "subjectType": "personal",
  "connectors": [
    {}
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | Token inválido, expirado ou vinculado a outra verificação. | `string` |
| `403` | Feature ou acesso indisponível. | `string` |

## POST /connect/api/account-verifications/{id}/consent — Cria uma autorização específica, recebendo novamente o documento

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `connectorId` | `integer` | sim |  |
| `document` | `string` | sim |  |
| `representativeCpf` | `string` | não | Obrigatório para PJ; CPF do representante, usado apenas na criação do consentimento. |

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/connect/api/account-verifications/3fa85f64-5717-4562-b3fc-2c963f66afa6/consent" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectorId": 0,
  "document": "string",
  "representativeCpf": "string"
}'
```

### Resposta 201

URL de autorização não persistida; abrir uma vez. O estado real é confirmado pela Malvo depois do retorno do banco.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "authorizationUrl": "https://your.app/callback"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Entrada, instituição ou sujeito inválido/expirado. | `string` |
| `401` | Token inválido ou expirado. | `string` |
| `403` | Acesso indisponível. | `string` |
| `409` | Autorização já reservada/criada; não foi repetida. | `string` |
| `502` | Criação indisponível ou de resultado desconhecido; não repetir esta verificação. | `string` |
