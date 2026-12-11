# Malvo Contadores API

> Gerado a partir de `openapi/contadores-v1.json` por `scripts/generate_reference.py`. Não edite à mão.

API de leitura do escritório contábil. Só aceita token de aplicação do produto CONTADORES (POST /auth com clientId e clientSecret da app). Cada cliente aparece com as regras da política que ele aprovou: os mesmos lançamentos, a mesma descrição mascarada e o mesmo saldo que o escritório vê na tela. Lançamentos ocultos, regras do cliente e contadores de ocultos nunca saem. Faturas de cartão, investimentos, empréstimos e dados cadastrais só saem quando o cliente marca o tipo na política; um tipo não marcado responde a mesma lista vazia de um cliente que não tem o dado. Cada leitura de dados de um cliente fica registrada na Atividade do cliente. Ambiente Teste: o token de uma aplicação CONTADORES com environment=SANDBOX lê uma carteira fictícia, gerada em memória e igual em toda chamada do mesmo dia. Ela tem 4 clientes: período liberado (o mês anterior), sem período liberado (listas vazias), com lançamentos ocultos e descrições mascaradas (sem nenhum sinal na saída) e pausado (status PAUSED; o que já foi liberado continua legível, como em produção). O cliente revogado 5a0d0000-0000-4000-8000-000000000404 não aparece na lista e responde 404, como em produção. O token SANDBOX nunca vê clientes reais e não gera evento na Atividade. As respostas têm as mesmas chaves de produção.

- Base URL: `https://api.malvo.io`
- Autenticação: troque `clientId` e `clientSecret` por uma `apiKey` em `POST /auth` e envie-a no header `X-API-KEY` (TTL de 2 horas). Faça isso só no servidor.
- Formato: JSON (`Content-Type: application/json`).
- Erros: envelope `GlobalErrorResponse` (`code`, `message`, `codeDescription`). Veja [a visão geral](../overview.md).

## Operações

- `GET /contadores/v1/clients` — Lista a carteira que a aplicação lê, com o status de cada acesso
- `GET /contadores/v1/clients/{id}/transactions` — Lançamentos dos períodos liberados, com as regras do cliente aplicadas
- `GET /contadores/v1/clients/{id}/balances` — Saldos calculados do recorte
- `GET /contadores/v1/clients/{id}/fiscal-documents` — Documentos fiscais, quando o cliente inclui o fiscal na liberação
- `GET /contadores/v1/clients/{id}/credit-card-bills` — Faturas de cartão do recorte
- `GET /contadores/v1/clients/{id}/investments` — Investimentos
- `GET /contadores/v1/clients/{id}/loans` — Empréstimos e financiamentos
- `GET /contadores/v1/clients/{id}/identity` — Dados cadastrais
- `GET /contadores/v1/exports` — Os arquivos gerados na plataforma
- `POST /contadores/v1/sandbox/events` — Dispara um contadores.period.released fictício (só ambiente Teste)

## GET /contadores/v1/clients — Lista a carteira que a aplicação lê, com o status de cada acesso

Só clientes com vínculo V2 ativo e política fora de revisão. Esta listagem não gera evento na Atividade do cliente.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Clientes da aplicação.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "legalName": "string",
      "cnpj": "string",
      "accessStatus": "PENDING_SETUP"
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Parâmetro inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada, mesmo com a apiKey dentro do prazo (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado (ACCOUNTING_BILLING_BLOCKED). | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |

## GET /contadores/v1/clients/{id}/transactions — Lançamentos dos períodos liberados, com as regras do cliente aplicadas

Período sem liberação: 200 com lista vazia. detail=summary na política: description vem vazia. detail=aggregate: results vazio, só totals.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id do cliente (accounting_clients.id). |
| `from` | query | `string (date)` | não | Início (YYYY-MM-DD). Padrão: 90 dias antes de to. |
| `to` | query | `string (date)` | não | Fim, inclusive (YYYY-MM-DD). Padrão: hoje (UTC). Janela máxima: 366 dias. |
| `accountId` | query | `string (uuid)` | não | Filtra por conta. |
| `type` | query | `string` | não | CREDIT ou DEBIT. Valores: `CREDIT`, `DEBIT`. |
| `page` | query | `integer` | não | Página (1..). Padrão: `1`. |
| `pageSize` | query | `integer` | não | Itens por página. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/transactions" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Página de lançamentos.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "date": "2026-01-15",
      "description": "string",
      "amount": 0,
      "type": "CREDIT",
      "currencyCode": "string",
      "category": "string",
      "status": "POSTED"
    }
  ],
  "page": 0,
  "totals": {
    "count": 0,
    "credits": 0,
    "debits": 0,
    "net": 0
  },
  "from": "2026-01-15",
  "to": "2026-01-15"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Parâmetro inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada, mesmo com a apiKey dentro do prazo (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado (ACCOUNTING_BILLING_BLOCKED). | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora da lista da app, arquivado, revogado, sem vínculo V2 ou com política em revisão. Todos dão a mesma resposta (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/balances — Saldos calculados do recorte

Sempre derivados dos lançamentos visíveis (o mesmo valor da tela do escritório), qualquer que seja o modo de saldo da política.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id do cliente (accounting_clients.id). |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/balances" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Contas visíveis e seus saldos.

```json
{
  "results": [
    {
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "string",
      "name": "string",
      "number": "string",
      "currencyCode": "string",
      "balance": 0
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Parâmetro inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada, mesmo com a apiKey dentro do prazo (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado (ACCOUNTING_BILLING_BLOCKED). | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora da lista da app, arquivado, revogado, sem vínculo V2 ou com política em revisão. Todos dão a mesma resposta (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/fiscal-documents — Documentos fiscais, quando o cliente inclui o fiscal na liberação

Sem o recurso fiscal na política ou sem captura fiscal ativa: 200 com lista vazia.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id do cliente (accounting_clients.id). |
| `from` | query | `string (date)` | não | Início (YYYY-MM-DD). Padrão: 90 dias antes de to. |
| `to` | query | `string (date)` | não | Fim, inclusive (YYYY-MM-DD). Padrão: hoje (UTC). Janela máxima: 366 dias. |
| `type` | query | `string` | não | Tipo do documento. Valores: `NFe`, `CTe`, `NFSe`, `MDFe`. |
| `cursor` | query | `string` | não | Cursor da página seguinte. |
| `limit` | query | `integer` | não | Itens por página. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/fiscal-documents" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Documentos fiscais.

```json
{
  "results": [
    {
      "accessKey": "string",
      "documentType": "string",
      "number": "string",
      "series": "string",
      "issuedAt": "2026-01-15T12:00:00.000Z",
      "issuerTaxId": "string",
      "issuerName": "string",
      "totalAmount": 0,
      "situation": "string",
      "cancelled": true
    }
  ],
  "nextCursor": "string"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `503` | Fonte fiscal indisponível (FISCAL_UNAVAILABLE). | `string` |
| `400` | Parâmetro inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada, mesmo com a apiKey dentro do prazo (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado (ACCOUNTING_BILLING_BLOCKED). | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora da lista da app, arquivado, revogado, sem vínculo V2 ou com política em revisão. Todos dão a mesma resposta (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/credit-card-bills — Faturas de cartão do recorte

Só quando o cliente compartilha cartões. Faturas dos cartões visíveis ao escritório que vencem no período liberado (ou no período da política, no modo contínuo). Só id, cartão, vencimento e moeda: nenhum valor sai.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id do cliente (accounting_clients.id). |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/credit-card-bills" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Faturas com compras visíveis.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "dueDate": "2026-01-15T12:00:00.000Z",
      "currencyCode": "string"
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Parâmetro inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada, mesmo com a apiKey dentro do prazo (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado (ACCOUNTING_BILLING_BLOCKED). | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora da lista da app, arquivado, revogado, sem vínculo V2 ou com política em revisão. Todos dão a mesma resposta (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/investments — Investimentos

Só quando o cliente compartilha investimentos. Posições das conexões com conta visível ao escritório. Com liberações, é a foto tirada na última liberação; uma liberação antiga não muda. No modo contínuo, é a posição atual.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id do cliente (accounting_clients.id). |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/investments" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Investimentos visíveis.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "string",
      "subtype": "string",
      "name": "string",
      "code": "string",
      "isin": "string",
      "balance": 0,
      "amount": 0,
      "quantity": 0,
      "currencyCode": "string",
      "date": "2026-01-15T12:00:00.000Z",
      "lastMonthRate": 0,
      "lastTwelveMonthsRate": 0,
      "annualRate": 0,
      "rate": 0,
      "rateType": "string",
      "fixedAnnualRate": 0,
      "dueDate": "2026-01-15T12:00:00.000Z",
      "issueDate": "2026-01-15T12:00:00.000Z",
      "issuer": "string",
      "issuerCNPJ": "string",
      "status": "string"
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Parâmetro inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada, mesmo com a apiKey dentro do prazo (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado (ACCOUNTING_BILLING_BLOCKED). | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora da lista da app, arquivado, revogado, sem vínculo V2 ou com política em revisão. Todos dão a mesma resposta (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/loans — Empréstimos e financiamentos

Só quando o cliente compartilha empréstimos. Contratos das conexões com conta visível ao escritório. Com liberações, é a foto tirada na última liberação; uma liberação antiga não muda. No modo contínuo, é a posição atual.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id do cliente (accounting_clients.id). |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/loans" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Contratos visíveis.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "contractNumber": "string",
      "productName": "string",
      "type": "string",
      "kind": "string",
      "contractDate": "2026-01-15T12:00:00.000Z",
      "contractAmount": 0,
      "currencyCode": "string",
      "dueDate": "2026-01-15T12:00:00.000Z",
      "installmentPeriodicity": "string",
      "totalNumberOfInstallments": 0,
      "CET": 0,
      "amortizationScheduled": "string",
      "interestRates": [
        {}
      ],
      "contractedFees": [
        {}
      ],
      "contractedFinanceCharges": [
        {}
      ],
      "outstandingBalance": 0
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Parâmetro inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada, mesmo com a apiKey dentro do prazo (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado (ACCOUNTING_BILLING_BLOCKED). | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora da lista da app, arquivado, revogado, sem vínculo V2 ou com política em revisão. Todos dão a mesma resposta (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/clients/{id}/identity — Dados cadastrais

Só quando o cliente compartilha dados cadastrais. Um registro por conexão com conta visível ao escritório. Com liberações, é a foto tirada na última liberação; uma liberação antiga não muda. No modo contínuo, é a posição atual.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id do cliente (accounting_clients.id). |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/identity" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Dados cadastrais visíveis.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "fullName": "string",
      "companyName": "string",
      "document": "string",
      "documentType": "string",
      "taxNumber": "string",
      "birthDate": "2026-01-15T12:00:00.000Z",
      "jobTitle": "string",
      "socialName": "string",
      "establishmentCode": "string",
      "establishmentName": "string",
      "addresses": [
        {}
      ],
      "phoneNumbers": [
        {}
      ],
      "emails": [
        {}
      ],
      "relations": [
        {}
      ]
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Parâmetro inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada, mesmo com a apiKey dentro do prazo (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado (ACCOUNTING_BILLING_BLOCKED). | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora da lista da app, arquivado, revogado, sem vínculo V2 ou com política em revisão. Todos dão a mesma resposta (CLIENT_NOT_FOUND). | `string` |

## GET /contadores/v1/exports — Os arquivos gerados na plataforma

Só metadados. O arquivo continua na plataforma. Cada exportação segue a política atual do cliente.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `clientId` | query | `string (uuid)` | não | Só as exportações deste cliente. |
| `limit` | query | `integer` | não | Máximo por cliente. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/exports" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Exportações.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "format": "string",
      "periodStart": "2026-01-15",
      "periodEnd": "2026-01-15",
      "status": "string",
      "rowCount": 0,
      "fileName": "string",
      "fileSize": 0,
      "createdAt": "2026-01-15T12:00:00.000Z",
      "finishedAt": "2026-01-15T12:00:00.000Z",
      "expiresAt": "2026-01-15T12:00:00.000Z"
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Parâmetro inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada, mesmo com a apiKey dentro do prazo (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado (ACCOUNTING_BILLING_BLOCKED). | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora da lista da app, arquivado, revogado, sem vínculo V2 ou com política em revisão. Todos dão a mesma resposta (CLIENT_NOT_FOUND). | `string` |

## POST /contadores/v1/sandbox/events — Dispara um contadores.period.released fictício (só ambiente Teste)

Só para token de aplicação CONTADORES do ambiente Teste (SANDBOX). Entrega um contadores.period.released de um cliente fictício aos webhooks da própria aplicação que assinam o evento ou all, com o mesmo payload, a mesma assinatura e as mesmas tentativas da produção. releaseId é fictício e estável. Nada é gravado além do histórico de entregas. deliveries pode ser 0 quando nenhum webhook assina o evento.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `clientId` | `string (uuid)` | não | Cliente fictício com período liberado. Padrão: o cliente fictício do caso período liberado. |

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/contadores/v1/sandbox/events" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Resposta 202

Evento enfileirado.

```json
{
  "eventId": "8d1c6f0e-3b2a-4c5d-9e8f-7a6b5c4d3e2f",
  "deliveries": 1
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada, mesmo com a apiKey dentro do prazo (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID). App não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN). | `string` |
| `404` | Token de Produção (NOT_FOUND: a rota não existe fora do Teste). Cliente revogado 5a0d0000-0000-4000-8000-000000000404, desconhecido ou real (CLIENT_NOT_FOUND). | `string` |
| `409` | Cliente fictício sem período liberado (NO_RELEASED_PERIOD). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `503` | Webhooks indisponíveis (SERVICE_UNAVAILABLE). | `string` |
