# Malvo — Contas & Faturas

> Gerado a partir de `openapi/accounts.json` por `scripts/generate_reference.py`. Não edite à mão.

API de Contas (Accounts) e Faturas de cartão de crédito (Credit Card Bills) da Malvo, com contrato público estável. Autenticação por header X-API-KEY em todas as rotas. Os produtos pendem de um item (itemId = uma conexão usuário↔instituição). Convenção de saldo (campo `balance` em Account): para contas bancárias (type=BANK) representa o dinheiro disponível agora (negativo indica uso de cheque especial); para cartões de crédito (type=CREDIT) representa o valor da fatura atualmente em aberto. Host único: https://api.malvo.io.

- Base URL: `https://api.malvo.io`
- Autenticação: troque `clientId` e `clientSecret` por uma `apiKey` em `POST /auth` e envie-a no header `X-API-KEY` (TTL de 2 horas). Faça isso só no servidor.
- Formato: JSON (`Content-Type: application/json`).
- Erros: envelope `GlobalErrorResponse` (`code`, `message`, `codeDescription`). Veja [a visão geral](../overview.md).

## Operações

- `GET /accounts` — Listar contas
- `GET /accounts/{id}` — Recuperar conta
- `GET /accounts/{id}/balance` — Saldo mais recente
- `GET /accounts/{id}/statements` — Listar extratos da conta
- `GET /bills` — Listar faturas
- `GET /bills/{id}` — Recuperar fatura

## GET /accounts — Listar contas

Recupera todas as contas coletadas para o item informado.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `itemId` | query | `string (uuid)` | sim | Identificador primário do item. |
| `type` | query | `string` | não | Filtra entre contas bancárias e contas de crédito. Valores: `BANK`, `CREDIT`. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/accounts?itemId=3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Envelope paginado com a lista de contas.

```json
{
  "page": 1,
  "total": 2,
  "totalPages": 1,
  "results": [
    {
      "id": "a658c848-e475-457b-8565-d1fffba127c4",
      "type": "BANK",
      "subtype": "CHECKING_ACCOUNT",
      "number": "0001/12345-0",
      "name": "Conta Corrente",
      "marketingName": "GOLD Conta Corrente",
      "balance": 120950,
      "balanceAvailable": true,
      "balanceUpdatedAt": "2026-07-19T12:00:00.000Z",
      "itemId": "a0922d6f-2007-4169-a181-b961500608db",
      "taxNumber": "416.799.495-01",
      "owner": "John Doe",
      "currencyCode": "BRL",
      "bankData": {
        "transferNumber": "0001/12345-0",
        "closingBalance": 120950,
        "automaticallyInvestedBalance": 100,
        "overdraftContractedLimit": 0,
        "overdraftUsedLimit": 0,
        "unarrangedOverdraftAmount": 0
      },
      "createdAt": "2026-10-15T12:00:00.000Z",
      "updatedAt": "2026-10-15T12:00:00.000Z"
    },
    {
      "id": "a658c848-e475-457b-8565-d1fffba127c4",
      "type": "CREDIT",
      "subtype": "CREDIT_CARD",
      "number": "xxxx8670",
      "name": "Mastercard Black",
      "marketingName": "BANCO EXEMPLO MASTERCARD BLACK",
      "balance": 120950,
      "balanceAvailable": true,
      "balanceUpdatedAt": "2026-07-19T12:00:00.000Z",
      "itemId": "a0922d6f-2007-4169-a181-b961500608db",
      "taxNumber": "416.799.495-01",
      "owner": "John Doe",
      "currencyCode": "BRL",
      "creditData": {
        "level": "BLACK",
        "brand": "MASTERCARD",
        "balanceCloseDate": "2022-01-03",
        "balanceDueDate": "2022-01-03",
        "availableCreditLimit": 200000,
        "balanceForeignCurrency": 0,
        "minimumPayment": 16190,
        "creditLimit": 300000,
        "status": "ACTIVE",
        "holderType": "MAIN"
      },
      "createdAt": "2026-10-15T12:00:00.000Z",
      "updatedAt": "2026-10-15T12:00:00.000Z"
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | itemId ausente ou inválido. |  |
| `500` | Erro interno. | `INTERNAL_SERVER_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `409` | ITEM_CONSENT_TERMINATED: leitura com escopo em Item/conta cuja autorização terminou. Reconecte o mesmo Item. Listagens sem itemId omitem fontes sem autorização. | `ITEM_CONSENT_TERMINATED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /accounts/{id} — Recuperar conta

Recupera uma única conta pelo seu identificador primário.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Identificador primário da conta. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/accounts/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Objeto Account.

```json
{
  "id": "a658c848-e475-457b-8565-d1fffba127c4",
  "type": "BANK",
  "subtype": "CHECKING_ACCOUNT",
  "number": "0001/12345-0",
  "name": "Conta Corrente",
  "marketingName": "GOLD Conta Corrente",
  "balance": 120950,
  "balanceAvailable": true,
  "balanceUpdatedAt": "2026-07-19T12:00:00.000Z",
  "itemId": "a0922d6f-2007-4169-a181-b961500608db",
  "taxNumber": "416.799.495-01",
  "owner": "John Doe",
  "currencyCode": "BRL",
  "bankData": {
    "transferNumber": "0001/12345-0",
    "closingBalance": 120950,
    "automaticallyInvestedBalance": 100,
    "overdraftContractedLimit": 0,
    "overdraftUsedLimit": 0,
    "unarrangedOverdraftAmount": 0
  },
  "createdAt": "2026-10-15T12:00:00.000Z",
  "updatedAt": "2026-10-15T12:00:00.000Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `404` | Conta não encontrada. | `ACCOUNT_NOT_FOUND` |
| `500` | Erro interno. | `INTERNAL_SERVER_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /accounts/{id}/balance — Saldo mais recente

Retorna o último saldo persistido pela sincronização do Item; esta leitura não chama a instituição. `updateDateTime` informa quando o provedor coletou o saldo. Em contas multimoeda ou respostas que não admitem um scalar fiel, `balanceAvailable=false`, `balance=null` e `balances` preserva o conjunto recebido.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Identificador primário da conta. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/accounts/3fa85f64-5717-4562-b3fc-2c963f66afa6/balance" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Último saldo coletado.

```json
{
  "balance": 1500.5,
  "balanceAvailable": true,
  "blockedBalance": 0,
  "automaticallyInvestedBalance": 200,
  "currencyCode": "BRL",
  "updateDateTime": "2024-01-15T10:30:00Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `404` | Conta não encontrada. |  |
| `500` | Erro ao carregar o saldo persistido. |  |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /accounts/{id}/statements — Listar extratos da conta

Valida a conta e responde página vazia (page=1, total=0, totalPages=1, results=[]). Arquivos de extrato ainda não são coletados; não use esta operação para exportar transações.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Identificador primário da conta. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/accounts/3fa85f64-5717-4562-b3fc-2c963f66afa6/statements" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Envelope paginado com os extratos.

```json
{
  "total": 2,
  "totalPages": 1,
  "page": 1,
  "results": [
    {
      "id": "a8534c85-53ce-4f21-94d7-50e9d2ee4957",
      "monthYear": "01-2025",
      "url": "https://files.example.com/bills/statement.pdf?signature=<SIGNATURE>"
    },
    {
      "id": "05c693bf-c196-47ea-a28c-8251d6bb8a06",
      "monthYear": "02-2025",
      "url": "https://files.example.com/bills/statement.pdf?signature=<SIGNATURE>"
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | accountId ausente ou inválido. |  |
| `500` | Erro interno. | `INTERNAL_SERVER_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /bills — Listar faturas

Lista as faturas de uma conta de cartão de crédito. O parâmetro accountId é obrigatório e deve referenciar uma conta de subtipo CREDIT_CARD.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `accountId` | query | `string (uuid)` | sim | Identificador da conta de cartão de crédito (subtipo CREDIT_CARD). |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/bills?accountId=3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Envelope paginado com a lista de faturas.

```json
{
  "page": 1,
  "total": 1,
  "totalPages": 1,
  "results": [
    {
      "id": "05c693bf-c196-47ea-a28c-8251d6bb8a06",
      "dueDate": "2023-07-20T00:00:00",
      "totalAmount": 50000,
      "totalAmountCurrencyCode": "BRL",
      "minimumPaymentAmount": 50000,
      "allowsInstallments": true,
      "financeCharges": [
        {
          "id": "123456bf-c196-47ea-a28c-8251d6bb8777",
          "type": "IOF",
          "amount": 20.51,
          "currencyCode": "BRL",
          "additionalInfo": "NA"
        }
      ],
      "accountId": "562b795d-1653-429f-be86-74ead9502813",
      "payments": []
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | accountId ausente ou inválido. |  |
| `500` | Erro interno. | `INTERNAL_SERVER_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `409` | ITEM_CONSENT_TERMINATED: leitura com escopo em Item/conta cuja autorização terminou. Reconecte o mesmo Item. Listagens sem itemId omitem fontes sem autorização. | `ITEM_CONSENT_TERMINATED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |

## GET /bills/{id} — Recuperar fatura

Recupera uma única fatura pelo seu identificador. Na recuperação individual, os campos `accountId` (na fatura) e `creditCardBillId` (em cada finance charge) também são retornados.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Identificador primário da fatura. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/bills/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Objeto Bill.

```json
{
  "id": "05c693bf-c196-47ea-a28c-8251d6bb8a06",
  "accountId": "5e9f8f8f-f8f8-4f8f-8f8f-8f8f8f8f8f8f",
  "dueDate": "2023-07-20T00:00:00",
  "totalAmount": 50000,
  "totalAmountCurrencyCode": "BRL",
  "minimumPaymentAmount": 50000,
  "allowsInstallments": true,
  "financeCharges": [
    {
      "id": "123456bf-c196-47ea-a28c-8251d6bb8777",
      "creditCardBillId": "05c693bf-c196-47ea-a28c-8251d6bb8a06",
      "type": "IOF",
      "amount": 20.51,
      "currencyCode": "BRL",
      "additionalInfo": "NA"
    }
  ],
  "payments": []
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `404` | Fatura não encontrada. | `CREDIT_CARD_BILL_NOT_FOUND` |
| `500` | Erro interno. | `INTERNAL_SERVER_ERROR` |
| `403` | Acesso recusado. `API_KEY_MISSING_OR_INVALID`: `X-API-KEY` ausente, inválida ou vencida, em qualquer rota (o corpo traz `errorId`); gere outra em `POST /auth` e repita a chamada uma vez. `TEAM_SUSPENDED`: a conta está indisponível; pare as chamadas e fale com o suporte da Malvo, porque repetir não resolve. `ACCOUNT_CLOSED`: a conta foi encerrada. `PRODUCTION_COMPLIANCE_REQUIRED`: o acesso de produção está restrito até a conta concluir o cadastro no painel. | `API_KEY_MISSING_OR_INVALID`, `TEAM_SUSPENDED` |
| `429` | `TOO_MANY_REQUESTS`: limite por IP e por família de rotas: 360 por minuto em `POST /auth`, em `/transactions`, em `/investments` e nas demais rotas; 20 por minuto em `PATCH /items/...`. Espere o `Retry-After` (60 s) antes de repetir. | `TOO_MANY_REQUESTS` |
| `401` | A aplicação não vale mais, mesmo com uma `apiKey` ainda no prazo. `CLIENT_DISABLED`: a aplicação foi desativada no painel; reative-a antes de repetir. `CLIENT_REVOKED`: a aplicação foi removida; gere credenciais de uma aplicação ativa. Gerar outra `apiKey` com a mesma aplicação não resolve. | `CLIENT_DISABLED`, `CLIENT_REVOKED` |
| `402` | Só em aplicações de Produção; o Sandbox não é cobrado. `BILLING_ACCESS_SUSPENDED`: a produção da conta está suspensa por fatura em aberto; pague em `invoiceUrl` (ou veja `billingUrl`) e não repita antes de `Retry-After` (3600 s), porque o acesso volta sozinho após a confirmação do pagamento. `PLAN_ACCEPTANCE_REQUIRED`: a conta ainda não aceitou o plano vigente; um proprietário ou administrador aceita no painel e o acesso volta na hora. Trate pelo `codeDescription`, não pelo texto. | `BILLING_ACCESS_SUSPENDED`, `PLAN_ACCEPTANCE_REQUIRED` |
