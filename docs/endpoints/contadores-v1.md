# Malvo Contadores API

> Gerado a partir de `openapi/contadores-v1.json` por `scripts/generate_reference.py`. Não edite à mão.

API de leitura do escritório contábil. Só aceita token de aplicação do produto CONTADORES (POST /auth com clientId e clientSecret da app). Cada cliente aparece com as regras da política que ele aprovou: os mesmos lançamentos, a mesma descrição mascarada e o mesmo saldo que o escritório vê na tela. Lançamentos ocultos, regras do cliente e contadores de ocultos nunca saem. Faturas de cartão, investimentos, empréstimos e dados cadastrais só saem quando o cliente marca o tipo na política; um tipo não marcado responde a mesma lista vazia de um cliente que não tem o dado. Cada leitura de dados de um cliente fica registrada na Atividade do cliente. Ambiente Teste: o token de uma aplicação CONTADORES com environment=SANDBOX lê uma carteira fictícia, gerada em memória e igual em toda chamada do mesmo dia. Ela tem 4 clientes: período liberado (o mês anterior), sem período liberado (listas vazias), com lançamentos ocultos e descrições mascaradas (sem nenhum sinal na saída) e pausado (status PAUSED; o que já foi liberado continua legível, como em produção). O cliente revogado 5a0d0000-0000-4000-8000-000000000404 não aparece na lista e responde 404, como em produção. O token SANDBOX nunca vê clientes reais e não gera evento na Atividade. As respostas têm as mesmas chaves de produção. Escrita (só com a escrita da API habilitada; desabilitada, as rotas respondem 404): carteira de clientes, convites, pedidos de período, exportações, modelos, de-para e agendas, com escopos por aplicação (x-required-scopes), Idempotency-Key nas escritas e Cache-Control: no-store nas respostas de escrita.

- Base URL: `https://api.malvo.io`
- Autenticação: troque `clientId` e `clientSecret` por uma `apiKey` em `POST /auth` e envie-a no header `X-API-KEY` (TTL de 2 horas). Faça isso só no servidor.
- Formato: JSON (`Content-Type: application/json`).
- Erros: envelope `GlobalErrorResponse` (`code`, `message`, `codeDescription`). Veja [a visão geral](../overview.md).

## Operações

- `GET /contadores/v1/clients` — Lista a carteira que a aplicação lê, com o status de cada acesso
- `POST /contadores/v1/clients` — Cadastra um cliente e, se pedido, envia o convite
- `GET /contadores/v1/clients/{id}/transactions` — Lançamentos dos períodos liberados, com as regras do cliente aplicadas
- `GET /contadores/v1/clients/{id}/balances` — Saldos calculados do recorte
- `GET /contadores/v1/clients/{id}/fiscal-documents` — Documentos fiscais, quando o cliente inclui o fiscal na liberação
- `GET /contadores/v1/clients/{id}/credit-card-bills` — Faturas de cartão do recorte
- `GET /contadores/v1/clients/{id}/investments` — Investimentos
- `GET /contadores/v1/clients/{id}/loans` — Empréstimos e financiamentos
- `GET /contadores/v1/clients/{id}/identity` — Dados cadastrais
- `GET /contadores/v1/exports` — Os arquivos gerados na plataforma
- `POST /contadores/v1/exports` — Gera exportações de um ou mais clientes
- `POST /contadores/v1/sandbox/events` — Dispara um contadores.period.released fictício (só ambiente Teste)
- `GET /contadores/v1/clients/{id}` — Um cliente, com o status do vínculo e o convite aberto
- `PATCH /contadores/v1/clients/{id}` — Edita nome, contato, e-mail e telefone do cliente
- `POST /contadores/v1/clients/{id}/invitations` — Envia ou reenvia o convite do cliente
- `DELETE /contadores/v1/clients/{id}/invitations/current` — Cancela o convite aberto do cliente
- `POST /contadores/v1/clients/{id}/period-requests` — Pede ao cliente a liberação de um período
- `GET /contadores/v1/clients/{id}/period-requests` — Pedidos de período do cliente
- `GET /contadores/v1/period-requests` — Pedidos de período de toda a carteira da aplicação
- `GET /contadores/v1/clients/{id}/releases` — Períodos liberados do cliente
- `POST /contadores/v1/clients/{id}/archive` — Arquiva o cliente
- `POST /contadores/v1/clients/{id}/restore` — Restaura o cliente
- `GET /contadores/v1/exports/{id}` — Situação de uma exportação
- `GET /contadores/v1/exports/{id}/download` — Baixa o arquivo de uma exportação
- `GET /contadores/v1/export-templates` — Modelos de exportação do escritório
- `POST /contadores/v1/export-templates` — Cria um modelo de exportação
- `PATCH /contadores/v1/export-templates/{id}` — Edita um modelo de exportação
- `DELETE /contadores/v1/export-templates/{id}` — Apaga um modelo de exportação
- `GET /contadores/v1/clients/{id}/account-mapping` — De-para do cliente
- `PUT /contadores/v1/clients/{id}/account-mapping` — Troca o de-para do cliente
- `GET /contadores/v1/clients/{id}/account-mapping/pending` — O que falta no de-para
- `GET /contadores/v1/export-schedules` — Agendas de exportação desta aplicação
- `POST /contadores/v1/export-schedules` — Cria uma agenda de exportação
- `PATCH /contadores/v1/export-schedules/{id}` — Edita uma agenda de exportação
- `DELETE /contadores/v1/export-schedules/{id}` — Apaga uma agenda de exportação
- `GET /contadores/v1/clients/{id}/fiscal-status` — Estado da captura fiscal do cliente
- `GET /contadores/v1/clients/{id}/fiscal-summary` — Resumo fiscal do mês do cliente
- `GET /contadores/v1/audit-trail` — Trilha de auditoria do escritório
- `GET /contadores/v1/notifications` — Notificações do escritório
- `GET /contadores/v1/plan` — Plano do escritório

## GET /contadores/v1/clients — Lista a carteira que a aplicação lê, com o status de cada acesso

Só clientes com vínculo V2 ativo e política fora de revisão. Esta listagem não gera evento na Atividade do cliente.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `include` | query | `string` | não | pending: inclui os clientes ainda sem conta (convidados ou não) e cada linha ganha linkStatus. Sem o parâmetro a resposta é a de sempre, byte a byte. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. Valores: `pending`. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Clientes da aplicação. Com include=pending, as linhas seguem PendingClientRow.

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
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |

## POST /contadores/v1/clients — Cadastra um cliente e, se pedido, envia o convite

Escopo contadores.clients.write. sendInvite:true envia o convite V2 por e-mail e devolve o link em invitation.inviteUrl; para isso a aplicação precisa também de contadores.invites.send. Sem esse escopo, o cliente é criado e invitation vem null. Um CNPJ que o escritório já tem, visível ou não, responde 409 CLIENT_CNPJ_UNAVAILABLE sem id. Limite: 500 clientes novos por escritório por dia (CLIENT_CREATE_RATE_LIMITED). Limites de convite: 1 por cliente a cada 10 min, 5 por cliente por dia e 200 por escritório por dia (INVITE_RATE_LIMITED). Gera na Atividade do cliente o registro com applicationId, applicationName e keyId. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste (SANDBOX) a escrita é um eco sem estado: exige os mesmos escopos e a Idempotency-Key, devolve a resposta de produção com dados fictícios, não grava cliente nem convite e não manda e-mail.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `legalName` | `string` | sim |  |
| `cnpj` | `string` | sim | 14 dígitos, com ou sem pontuação. |
| `contactName` | `string` | sim |  |
| `contactEmail` | `string (email)` | sim |  |
| `contactPhone` | `string` | não |  |
| `sendInvite` | `boolean` | não | Padrão: `false`. |

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "legalName": "Mercado Novo LTDA",
  "cnpj": "11222333000100",
  "contactName": "Bia",
  "contactEmail": "bia@example.com",
  "sendInvite": true
}'
```

### Resposta 201

Cliente criado.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legalName": "string",
  "cnpj": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string",
  "linkStatus": "NOT_INVITED",
  "invitation": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "expiresAt": "2026-01-15T12:00:00.000Z",
    "inviteUrl": "https://your.app/callback"
  },
  "createdAt": "2026-01-15T12:00:00.000Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo inválido ou campo desconhecido (VALIDATION_ERROR). Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `409` | CNPJ já cadastrado no escritório (CLIENT_CNPJ_UNAVAILABLE, sem id), limite de empresas do teste (ACCOUNTING_TRIAL_COMPANY_LIMIT_REACHED) ou pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | O e-mail do contato teve bounce ou reclamação de spam (CONTACT_EMAIL_UNDELIVERABLE), ou a Idempotency-Key já foi usada com outro corpo (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite de clientes novos (CLIENT_CREATE_RATE_LIMITED) ou de convites (INVITE_RATE_LIMITED). | `string` |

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
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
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
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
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
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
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
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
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
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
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
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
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
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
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
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora da lista da app, arquivado, revogado, sem vínculo V2 ou com política em revisão. Todos dão a mesma resposta (CLIENT_NOT_FOUND). | `string` |

## POST /contadores/v1/exports — Gera exportações de um ou mais clientes

Escopo contadores.exports.write. Cria uma exportação por cliente (até 50), tudo ou nada, e responde 202 com elas em QUEUED; acompanhe em GET /exports/{id} ou pelo webhook contadores.export.completed. O arquivo nunca traz o que o cliente ocultou nem itens de outra aplicação (só os da aplicação do vínculo). Limites no Postgres (EXPORT_RATE_LIMITED): 60 exportações por hora por aplicação e 500 por escritório por dia (meia-noite de São Paulo); um pedido com N clientes conta N. Pede Idempotency-Key. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste (SANDBOX), eco sem estado: responde exportações QUEUED de mentira para clientes da carteira de teste, nada entra na fila, e os webhooks da própria app recebem contadores.export.completed de teste.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `clientIds` | `array<string (uuid)>` | sim |  |
| `templateId` | `string (uuid)` | não | Modelo do escritório; define o formato. |
| `format` | `string` | não | Layout padrão do formato. TXT só com modelo posicional (templateId). Valores: `CSV`, `XLSX`, `OFX`. |
| `from` | `string (date)` | sim |  |
| `to` | `string (date)` | sim | No máximo 24 meses depois de from. |
| `accountIds` | `array<string (uuid)>` | não | Só com um cliente. Vazio: todas as contas que o cliente compartilha. |

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/contadores/v1/exports" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "clientIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "format": "CSV",
  "from": "2026-01-15",
  "to": "2026-01-15",
  "accountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ]
}'
```

### Resposta 202

Exportações na fila.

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
| `400` | Corpo inválido ou com campo desconhecido, sem clientes, cliente repetido, mais de 50, accountIds com mais de um cliente, período inválido ou maior que 24 meses, formato inválido, TXT sem modelo, templateId e format juntos (VALIDATION_ERROR); Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, arquivado, revogado, legado do portal V1, sem vínculo V2 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). Basta um cliente assim para recusar o pedido inteiro. Modelo inexistente (TEMPLATE_NOT_FOUND). Conta que não é do cliente, de outra aplicação ou oculta pelo cliente: a mesma resposta (ACCOUNT_NOT_FOUND). | `string` |
| `409` | Período ainda não liberado pelo cliente, ou cliente sem conta compartilhada (PERIOD_NOT_RELEASED); pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | A mesma Idempotency-Key com outro pedido (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite de exportações (EXPORT_RATE_LIMITED): 60 por hora por aplicação, 500 por escritório por dia. | `string` |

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
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID). App não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Token de Produção (NOT_FOUND: a rota não existe fora do Teste). Cliente revogado 5a0d0000-0000-4000-8000-000000000404, desconhecido ou real (CLIENT_NOT_FOUND). | `string` |
| `409` | Cliente fictício sem período liberado (NO_RELEASED_PERIOD). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `503` | Webhooks indisponíveis (SERVICE_UNAVAILABLE). | `string` |

## GET /contadores/v1/clients/{id} — Um cliente, com o status do vínculo e o convite aberto

Leitura de um cliente da carteira, vinculado ou ainda sem conta. Nunca traz o link do convite. O que a listagem esconde, esta rota responde 404. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Cliente.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legalName": "string",
  "cnpj": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string",
  "linkStatus": "NOT_INVITED",
  "accessStatus": "PENDING_SETUP",
  "invitation": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "expiresAt": "2026-01-15T12:00:00.000Z"
  },
  "createdAt": "2026-01-15T12:00:00.000Z",
  "archivedAt": "2026-01-15T12:00:00.000Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, arquivado, revogado, legado do portal V1 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). A escrita esconde o que a leitura esconde. | `string` |

## PATCH /contadores/v1/clients/{id} — Edita nome, contato, e-mail e telefone do cliente

Escopo contadores.clients.write. Só os campos enviados mudam; o CNPJ não muda (campo desconhecido dá 400). contactPhone vazio ou null apaga o telefone. Trocar o contactEmail cancela o convite aberto, avisa o e-mail antigo (sem link e sem o e-mail novo) e trava o convite pela API por 24 h (CONTACT_EMAIL_RECENTLY_CHANGED). Pede Idempotency-Key. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste (SANDBOX), eco sem estado: a resposta traz a mudança, nada é guardado, e os webhooks da própria app recebem contadores.client.updated de teste.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `legalName` | `string` | não |  |
| `contactName` | `string` | não |  |
| `contactEmail` | `string (email)` | não |  |
| `contactPhone` | `string` | não | Vazio ou null apaga o telefone. |

### Exemplo de requisição

```bash
curl -X PATCH "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "legalName": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string"
}'
```

### Resposta 200

Cliente depois da edição.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legalName": "string",
  "cnpj": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string",
  "linkStatus": "NOT_INVITED",
  "accessStatus": "PENDING_SETUP",
  "invitation": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "expiresAt": "2026-01-15T12:00:00.000Z"
  },
  "createdAt": "2026-01-15T12:00:00.000Z",
  "archivedAt": "2026-01-15T12:00:00.000Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo inválido, vazio, com campo desconhecido (como cnpj) ou dado inválido (VALIDATION_ERROR); Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, revogado, legado do portal V1 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). A escrita esconde o que a leitura esconde. Um cliente arquivado também dá 404: restaure antes de editar. | `string` |
| `409` | Pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `422` | A mesma Idempotency-Key com outro pedido (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite de escritas na carteira (CLIENT_UPDATE_RATE_LIMITED): 30 por cliente e 1000 por escritório por dia (meia-noite de São Paulo); no PATCH, também 3 trocas de e-mail do contato por cliente por dia. | `string` |

## POST /contadores/v1/clients/{id}/invitations — Envia ou reenvia o convite do cliente

Escopo contadores.invites.send. Gera um link novo, vence os anteriores e manda o e-mail ao contato cadastrado. O convite não troca o e-mail: o corpo é vazio ou {}. Limites de convite: 1 por cliente a cada 10 min, 5 por cliente por dia e 200 por escritório por dia (INVITE_RATE_LIMITED). Se o e-mail do contato mudou há menos de 24 h, responde 409 CONTACT_EMAIL_RECENTLY_CHANGED com Retry-After. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste (SANDBOX) a escrita é um eco sem estado: exige os mesmos escopos e a Idempotency-Key, devolve a resposta de produção com dados fictícios, não grava cliente nem convite e não manda e-mail.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Corpo da requisição

Schema: `object`. Veja o exemplo na requisição.

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/invitations" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Resposta 201

Convite enviado.

```json
{
  "invitationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "expiresAt": "2026-01-15T12:00:00.000Z",
  "inviteUrl": "https://your.app/callback"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo com campos (VALIDATION_ERROR) ou Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, arquivado, revogado, legado do portal V1 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). A escrita esconde o que a leitura esconde. | `string` |
| `409` | O cliente já tem conta (CLIENT_ALREADY_LINKED), o e-mail do contato mudou há menos de 24 h (CONTACT_EMAIL_RECENTLY_CHANGED) ou pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | O e-mail do contato teve bounce ou reclamação de spam (CONTACT_EMAIL_UNDELIVERABLE), ou a Idempotency-Key já foi usada com outro corpo (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite de convites (INVITE_RATE_LIMITED). | `string` |

## DELETE /contadores/v1/clients/{id}/invitations/current — Cancela o convite aberto do cliente

Escopo contadores.invites.send. Fecha todo link aberto do cliente; o link passa a responder 410. Sem convite aberto, também 204. Idempotente por natureza: não pede Idempotency-Key. Depois, linkStatus fica NOT_INVITED. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste (SANDBOX), 204 sem efeito.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Exemplo de requisição

```bash
curl -X DELETE "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/invitations/current" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 204

Cancelado, ou nada aberto.

Sem corpo de resposta.

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, arquivado, revogado, legado do portal V1 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). A escrita esconde o que a leitura esconde. | `string` |

## POST /contadores/v1/clients/{id}/period-requests — Pede ao cliente a liberação de um período

Escopo contadores.access_requests.write. O cliente recebe o pedido no painel e por e-mail; o motivo não vai no e-mail. O período tem até 366 dias. O motivo é só texto: até 500 caracteres, sem link, sem e-mail, sem marcação e sem caractere de controle. Um período que cruza um pedido pendente do cliente responde 409 PERIOD_REQUEST_PENDING. Limite: 10 pedidos por cliente por dia (PERIOD_REQUEST_RATE_LIMITED). Gera na Atividade do cliente o registro com applicationId, applicationName e keyId. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste (SANDBOX) é um eco sem estado: nada é gravado, nada é enviado ao cliente e um contadores.period_request.created fictício vai aos webhooks da própria aplicação.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `periodStart` | `string (date)` | sim |  |
| `periodEnd` | `string (date)` | sim |  |
| `reason` | `string` | não | Padrão: `""`. |

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/period-requests" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "periodStart": "2026-04-01",
  "periodEnd": "2026-04-30",
  "reason": "Fechamento de abril"
}'
```

### Resposta 201

Pedido criado, PENDING.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "periodStart": "2026-01-15",
  "periodEnd": "2026-01-15",
  "reason": "string",
  "status": "PENDING",
  "releaseId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "closedAt": "2026-01-15T12:00:00.000Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Data inválida, fim antes do início, período acima de 366 dias, motivo com link ou fora do formato, ou campo desconhecido (VALIDATION_ERROR). Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, ainda sem conta, arquivado, revogado, legado do portal V1 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND), como nas leituras. | `string` |
| `409` | O cliente pausou o acesso (ACCESS_PAUSED), ainda não configurou o acesso (ACCESS_NOT_CONFIGURED), já há pedido pendente no período (PERIOD_REQUEST_PENDING) ou pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | A Idempotency-Key já foi usada com outro corpo (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite de pedidos do cliente (PERIOD_REQUEST_RATE_LIMITED). | `string` |

## GET /contadores/v1/clients/{id}/period-requests — Pedidos de período do cliente

Os últimos 100 pedidos do cliente, do mais novo ao mais antigo, feitos pela tela ou pela API. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste, lista vazia.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |
| `status` | query | `string` | não | Filtra pelo status. Outro valor: 400 VALIDATION_ERROR. Valores: `PENDING`, `APPROVED`, `CLOSED`. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/period-requests" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Pedidos.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "periodStart": "2026-01-15",
      "periodEnd": "2026-01-15",
      "reason": "string",
      "status": "PENDING",
      "releaseId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdAt": "2026-01-15T12:00:00.000Z",
      "closedAt": "2026-01-15T12:00:00.000Z"
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | status inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, ainda sem conta, arquivado, revogado, legado do portal V1 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND), como nas leituras. | `string` |

## GET /contadores/v1/period-requests — Pedidos de período de toda a carteira da aplicação

Os últimos 100 pedidos dos clientes que a aplicação lê (a mesma carteira de GET /clients). Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste, lista vazia.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `status` | query | `string` | não | Filtra pelo status. Outro valor: 400 VALIDATION_ERROR. Valores: `PENDING`, `APPROVED`, `CLOSED`. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/period-requests" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Pedidos.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "periodStart": "2026-01-15",
      "periodEnd": "2026-01-15",
      "reason": "string",
      "status": "PENDING",
      "releaseId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdAt": "2026-01-15T12:00:00.000Z",
      "closedAt": "2026-01-15T12:00:00.000Z"
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | status inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |

## GET /contadores/v1/clients/{id}/releases — Períodos liberados do cliente

Os períodos que as leituras respeitam hoje, com datas e origem. Sem contagem e sem total. Uma liberação revogada sai da lista, como sai das leituras. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste, o período liberado do cliente fictício.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/releases" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

Liberações.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "periodStart": "2026-01-15",
      "periodEnd": "2026-01-15",
      "createdAt": "2026-01-15T12:00:00.000Z",
      "triggeredBy": "USER"
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, ainda sem conta, arquivado, revogado, legado do portal V1 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND), como nas leituras. | `string` |

## POST /contadores/v1/clients/{id}/archive — Arquiva o cliente

Escopo contadores.clients.write. Arquivar não apaga nada: o cliente some das leituras (404), não recebe convite nem pedido de período, e todo link de convite aberto é cancelado. Restaure com POST /restore. Corpo vazio ou {}. Pede Idempotency-Key. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste (SANDBOX), eco sem estado; os webhooks da própria app recebem contadores.client.archived de teste.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/archive" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string"
```

### Resposta 200

Cliente depois da mudança; archivedAt preenchido quando arquivado.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legalName": "string",
  "cnpj": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string",
  "linkStatus": "NOT_INVITED",
  "accessStatus": "PENDING_SETUP",
  "invitation": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "expiresAt": "2026-01-15T12:00:00.000Z"
  },
  "createdAt": "2026-01-15T12:00:00.000Z",
  "archivedAt": "2026-01-15T12:00:00.000Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo com campos (VALIDATION_ERROR) ou Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, revogado, legado do portal V1 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). A escrita esconde o que a leitura esconde. | `string` |
| `409` | O cliente já está arquivado (CLIENT_ALREADY_ARCHIVED) ou pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `422` | A mesma Idempotency-Key com outro pedido (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite de escritas na carteira (CLIENT_UPDATE_RATE_LIMITED): 30 por cliente e 1000 por escritório por dia (meia-noite de São Paulo); no PATCH, também 3 trocas de e-mail do contato por cliente por dia. | `string` |

## POST /contadores/v1/clients/{id}/restore — Restaura o cliente

Escopo contadores.clients.write. Desfaz o arquivamento: o cliente volta às leituras. Um convite cancelado ao arquivar não volta; mande um novo. Corpo vazio ou {}. Pede Idempotency-Key. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste (SANDBOX), eco sem estado; os webhooks da própria app recebem contadores.client.restored de teste.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/restore" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string"
```

### Resposta 200

Cliente depois da mudança; archivedAt preenchido quando arquivado.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legalName": "string",
  "cnpj": "string",
  "contactName": "string",
  "contactEmail": "user@example.com",
  "contactPhone": "string",
  "linkStatus": "NOT_INVITED",
  "accessStatus": "PENDING_SETUP",
  "invitation": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "expiresAt": "2026-01-15T12:00:00.000Z"
  },
  "createdAt": "2026-01-15T12:00:00.000Z",
  "archivedAt": "2026-01-15T12:00:00.000Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo com campos (VALIDATION_ERROR) ou Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, revogado, legado do portal V1 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). A escrita esconde o que a leitura esconde. | `string` |
| `409` | O cliente não está arquivado (CLIENT_NOT_ARCHIVED) ou pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `422` | A mesma Idempotency-Key com outro pedido (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite de escritas na carteira (CLIENT_UPDATE_RATE_LIMITED): 30 por cliente e 1000 por escritório por dia (meia-noite de São Paulo); no PATCH, também 3 trocas de e-mail do contato por cliente por dia. | `string` |

## GET /contadores/v1/exports/{id} — Situação de uma exportação

QUEUED, RUNNING, DONE ou ERROR, com rowCount e tamanho quando pronta. Só metadados. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste (SANDBOX), responde as exportações fixas da carteira de teste (as de GET /exports).

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id da exportação. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/exports/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

A exportação.

```json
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
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | App desativada ou apagada, ou chave revogada ou expirada, mesmo com a apiKey dentro do prazo (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID): gere outra em POST /auth e repita. Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Exportação inexistente, de outro escritório, de um cliente que a leitura esconde (fora do alcance, arquivado, revogado, legado, em revisão) ou de uma política ou período que o cliente já mudou: a mesma resposta para todos (EXPORT_NOT_FOUND). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |

## GET /contadores/v1/exports/{id}/download — Baixa o arquivo de uma exportação

Escopo contadores.exports.write. A própria API entrega o arquivo (stream), com Content-Disposition attachment e Cache-Control no-store; nenhuma URL assinada é gerada, então nenhuma vai para log ou auditoria. Cada download fica na auditoria do escritório e na atividade do cliente. Só exportações criadas pela API: as da tela se baixam na tela (EXPORT_NOT_DOWNLOADABLE). Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. No ambiente Teste (SANDBOX), baixa o CSV fixo da carteira de teste.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id da exportação. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/exports/3fa85f64-5717-4562-b3fc-2c963f66afa6/download" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

O arquivo (CSV, XLSX, OFX ou TXT).

Sem corpo de resposta.

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Exportação inexistente, de outro escritório, de um cliente que a leitura esconde (fora do alcance, arquivado, revogado, legado, em revisão) ou de uma política ou período que o cliente já mudou: a mesma resposta para todos (EXPORT_NOT_FOUND). | `string` |
| `409` | Ainda gerando (EXPORT_NOT_READY), falhou (EXPORT_FAILED: crie outra) ou criada na tela (EXPORT_NOT_DOWNLOADABLE). | `string` |
| `410` | O arquivo expirou (EXPORT_EXPIRED): crie outra exportação. | `string` |
| `503` | Armazenamento de arquivos indisponível (EXPORT_STORAGE_UNAVAILABLE): tente mais tarde. | `string` |

## GET /contadores/v1/export-templates — Modelos de exportação do escritório

Os modelos do escritório e os padrão do sistema, o catálogo de colunas (fields) e os formatos. No ambiente Teste (SANDBOX), os modelos padrão com ids fixos por aplicação. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. Leitura: não pede escopo.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/export-templates" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

OK.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string",
      "format": "CSV",
      "fields": [
        {
          "key": "string",
          "label": "string",
          "order": 0,
          "start": 0,
          "length": 0,
          "align": "left",
          "pad": "string",
          "overflow": "string"
        }
      ],
      "options": {},
      "systemKey": "string",
      "createdAt": "2026-01-15T12:00:00.000Z",
      "updatedAt": "2026-01-15T12:00:00.000Z"
    }
  ],
  "fields": [
    {
      "key": "string",
      "label": "string",
      "order": 0,
      "start": 0,
      "length": 0,
      "align": "left",
      "pad": "string",
      "overflow": "string"
    }
  ],
  "formats": [
    "string"
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID). Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |

## POST /contadores/v1/export-templates — Cria um modelo de exportação

Escopo contadores.config.write. Modelo do escritório, igual ao do portal (vale para todos os clientes). Limite no Postgres (CONFIG_RATE_LIMITED): 300 escritas de modelo e de-para por escritório por dia (meia-noite de São Paulo). No ambiente Teste (SANDBOX), eco sem estado: valida e devolve o modelo sem gravar nada. Pede Idempotency-Key. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `name` | `string` | não |  |
| `format` | `string` | não | Valores: `CSV`, `XLSX`, `OFX`, `TXT`. |
| `fields` | `array<ExportField>` | não |  |
| `options` | `ExportOptions` | não | Opções do arquivo: delimiter, encoding, dateFormat, decimalSeparator, omitHeader, bom e, no TXT, txt (widthUnit, startBase, maxLineLength, lineLength, decimalPlaces, precision, negativeMode, stripAccents...). As mesmas do portal; o servidor normaliza e valida. |

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/contadores/v1/export-templates" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "name": "string",
  "format": "CSV",
  "fields": [
    {
      "key": "string",
      "label": "string",
      "order": 0,
      "start": 0,
      "length": 0,
      "align": "left",
      "pad": "string",
      "overflow": "string"
    }
  ],
  "options": {}
}'
```

### Resposta 201

Criado.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "string",
  "format": "CSV",
  "fields": [
    {
      "key": "string",
      "label": "string",
      "order": 0,
      "start": 0,
      "length": 0,
      "align": "left",
      "pad": "string",
      "overflow": "string"
    }
  ],
  "options": {},
  "systemKey": "string",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Falta name, format ou fields, coluna fora do catálogo ou opções inválidas. Corpo inválido ou com campo desconhecido (VALIDATION_ERROR); Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `409` | Pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | A mesma Idempotency-Key com outro pedido (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite no Postgres (CONFIG_RATE_LIMITED): 300 escritas de modelo e de-para por escritório por dia (meia-noite de São Paulo). Também o limite por aplicação de 300 requisições por minuto (TOO_MANY_REQUESTS). | `string` |

## PATCH /contadores/v1/export-templates/{id} — Edita um modelo de exportação

Escopo contadores.config.write. Muda só o que vier, como no portal. Limite no Postgres (CONFIG_RATE_LIMITED): 300 escritas de modelo e de-para por escritório por dia (meia-noite de São Paulo). No ambiente Teste (SANDBOX), eco sem estado: valida e devolve o modelo sem gravar nada. Pede Idempotency-Key. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id do modelo. |
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `name` | `string` | não |  |
| `format` | `string` | não | Valores: `CSV`, `XLSX`, `OFX`, `TXT`. |
| `fields` | `array<ExportField>` | não |  |
| `options` | `ExportOptions` | não | Opções do arquivo: delimiter, encoding, dateFormat, decimalSeparator, omitHeader, bom e, no TXT, txt (widthUnit, startBase, maxLineLength, lineLength, decimalPlaces, precision, negativeMode, stripAccents...). As mesmas do portal; o servidor normaliza e valida. |

### Exemplo de requisição

```bash
curl -X PATCH "https://api.malvo.io/contadores/v1/export-templates/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "name": "string",
  "format": "CSV",
  "fields": [
    {
      "key": "string",
      "label": "string",
      "order": 0,
      "start": 0,
      "length": 0,
      "align": "left",
      "pad": "string",
      "overflow": "string"
    }
  ],
  "options": {}
}'
```

### Resposta 200

OK.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "string",
  "format": "CSV",
  "fields": [
    {
      "key": "string",
      "label": "string",
      "order": 0,
      "start": 0,
      "length": 0,
      "align": "left",
      "pad": "string",
      "overflow": "string"
    }
  ],
  "options": {},
  "systemKey": "string",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo vazio ou modelo resultante inválido. Corpo inválido ou com campo desconhecido (VALIDATION_ERROR); Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Modelo inexistente, de outro escritório ou arquivado (TEMPLATE_NOT_FOUND). | `string` |
| `409` | Pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | A mesma Idempotency-Key com outro pedido (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite no Postgres (CONFIG_RATE_LIMITED): 300 escritas de modelo e de-para por escritório por dia (meia-noite de São Paulo). Também o limite por aplicação de 300 requisições por minuto (TOO_MANY_REQUESTS). | `string` |

## DELETE /contadores/v1/export-templates/{id} — Apaga um modelo de exportação

Escopo contadores.config.write. Arquiva o modelo, como no portal; exportações já feitas não mudam. Limite no Postgres (CONFIG_RATE_LIMITED): 300 escritas de modelo e de-para por escritório por dia (meia-noite de São Paulo). No ambiente Teste (SANDBOX), eco sem estado: responde 204 para qualquer id válido. Pede Idempotency-Key. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id do modelo. |
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Exemplo de requisição

```bash
curl -X DELETE "https://api.malvo.io/contadores/v1/export-templates/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string"
```

### Resposta 204

Feito, sem corpo.

Sem corpo de resposta.

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo inválido ou com campo desconhecido (VALIDATION_ERROR); Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Modelo inexistente, de outro escritório ou arquivado (TEMPLATE_NOT_FOUND). | `string` |
| `409` | Pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | A mesma Idempotency-Key com outro pedido (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite no Postgres (CONFIG_RATE_LIMITED): 300 escritas de modelo e de-para por escritório por dia (meia-noite de São Paulo). Também o limite por aplicação de 300 requisições por minuto (TOO_MANY_REQUESTS). | `string` |

## GET /contadores/v1/clients/{id}/account-mapping — De-para do cliente

Contas do cliente e categorias para os códigos do plano do escritório, e a contrapartida padrão. Segue a regra da leitura: o que o cliente oculta não aparece, nem as entradas de contas e categorias que o cliente ocultou depois de mapeadas (elas ficam guardadas e voltam se o cliente mostrar de novo). Assim, o corpo do GET serve tal qual no PUT. No ambiente Teste (SANDBOX), eco sem estado para os clientes da carteira de teste. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. Leitura: não pede escopo.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/account-mapping" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

OK.

```json
{
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "bankAccounts": [
    {
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "reducedCode": "string"
    }
  ],
  "categories": [
    {
      "categoryId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "counterpartReducedCode": "string"
    }
  ],
  "fallback": {
    "counterpartReducedCode": "string"
  }
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID). Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, arquivado, revogado, legado do portal V1, sem vínculo V2 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |

## PUT /contadores/v1/clients/{id}/account-mapping — Troca o de-para do cliente

Escopo contadores.config.write. Substitui o de-para do cliente que a aplicação vê. As entradas de contas e categorias que o cliente oculta ficam como estão: o PUT não as mostra nem as apaga. A contrapartida padrão (fallback) é do escritório, para todos os clientes, como no portal: sem a chave fallback, ela fica como está; com fallback (objeto ou null), só uma aplicação com acesso a todos os clientes pode mudá-la. Outra aplicação recebe 403 MAPPING_FALLBACK_REQUIRES_ALL_CLIENTS; mandar o mesmo valor guardado é aceito. Limite no Postgres (CONFIG_RATE_LIMITED): 300 escritas de modelo e de-para por escritório por dia e 30 escritas de de-para por cliente por dia (meia-noite de São Paulo). No ambiente Teste (SANDBOX), eco sem estado para os clientes da carteira de teste. Pede Idempotency-Key. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `clientId` | `string (uuid)` | não | Opcional. Se vier, tem de ser o cliente do caminho. |
| `bankAccounts` | `array<object>` | sim |  |
| `categories` | `array<object>` | sim |  |
| `fallback` | `object` | não | Contrapartida padrão do escritório, para todos os clientes (como no portal). Ausente: fica como está. null: nenhuma. Só uma aplicação com acesso a todos os clientes pode mudá-la (403 MAPPING_FALLBACK_REQUIRES_ALL_CLIENTS). |

### Exemplo de requisição

```bash
curl -X PUT "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/account-mapping" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "clientId": "<CLIENT_ID>",
  "bankAccounts": [
    {
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "reducedCode": "string"
    }
  ],
  "categories": [
    {
      "categoryId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "counterpartReducedCode": "string"
    }
  ],
  "fallback": {
    "counterpartReducedCode": "string"
  }
}'
```

### Resposta 200

OK.

```json
{
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "bankAccounts": [
    {
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "reducedCode": "string"
    }
  ],
  "categories": [
    {
      "categoryId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "counterpartReducedCode": "string"
    }
  ],
  "fallback": {
    "counterpartReducedCode": "string"
  }
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Falta bankAccounts ou categories; clientId diferente do caminho; conta ou categoria desconhecida, oculta pelo cliente ou código inválido: a mesma resposta para todos. Corpo inválido ou com campo desconhecido (VALIDATION_ERROR); Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). A aplicação não tem acesso a todos os clientes e o corpo muda o fallback do escritório (MAPPING_FALLBACK_REQUIRES_ALL_CLIENTS). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, arquivado, revogado, legado do portal V1, sem vínculo V2 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). | `string` |
| `409` | Pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | A mesma Idempotency-Key com outro pedido (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite no Postgres (CONFIG_RATE_LIMITED): 300 escritas de modelo e de-para por escritório por dia e 30 escritas de de-para por cliente por dia (meia-noite de São Paulo). Também o limite por aplicação de 300 requisições por minuto (TOO_MANY_REQUESTS). | `string` |

## GET /contadores/v1/clients/{id}/account-mapping/pending — O que falta no de-para

Contas e categorias do cliente, visíveis à leitura, ainda sem código. Uma linha oculta pelo cliente nunca conta. No ambiente Teste (SANDBOX), eco sem estado para os clientes da carteira de teste. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. Leitura: não pede escopo.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/account-mapping/pending" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

OK.

```json
{
  "bankAccountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "categoryIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID). Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, arquivado, revogado, legado do portal V1, sem vínculo V2 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |

## GET /contadores/v1/export-schedules — Agendas de exportação desta aplicação

Só as agendas criadas por esta aplicação, de clientes que a leitura mostra, com o fuso das execuções. No ambiente Teste (SANDBOX), lista vazia (eco sem estado). Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. Leitura: não pede escopo.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/export-schedules" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

OK.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "format": "CSV",
      "accountIds": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ],
      "cadence": "WEEKLY",
      "dayOfWeek": 0,
      "dayOfMonth": 1,
      "active": true,
      "nextRunAt": "2026-01-15T12:00:00.000Z",
      "createdAt": "2026-01-15T12:00:00.000Z",
      "updatedAt": "2026-01-15T12:00:00.000Z",
      "lastError": "string"
    }
  ],
  "timeZone": "America/Sao_Paulo"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID). Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |

## POST /contadores/v1/export-schedules — Cria uma agenda de exportação

Escopo contadores.schedules.write. Exportação recorrente (WEEKLY ou MONTHLY) de um cliente. A agenda é desta aplicação: roda enquanto ela está ativa, tem contadores.schedules.write e alcança o cliente. Se a aplicação for revogada ou desativada, perder o escopo ou deixar de alcançar o cliente, a agenda para (active false) com o motivo em lastError. O aviso de pronto é o webhook contadores.export.completed (export.completed), nunca e-mail. A API só vê e muda as agendas desta aplicação; as criadas por pessoas ficam no portal. Limite no Postgres (SCHEDULE_RATE_LIMITED): 200 escritas de agenda por escritório por dia (meia-noite de São Paulo). No ambiente Teste (SANDBOX), eco sem estado: valida contra a carteira de teste e devolve a agenda sem gravar nada. Pede Idempotency-Key. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `clientId` | `string (uuid)` | não |  |
| `templateId` | `string (uuid)` | não |  |
| `format` | `string` | não | Valores: `CSV`, `XLSX`, `OFX`. |
| `accountIds` | `array<string (uuid)>` | não |  |
| `cadence` | `string` | não | Valores: `WEEKLY`, `MONTHLY`. |
| `dayOfWeek` | `integer` | não |  |
| `dayOfMonth` | `integer` | não |  |
| `active` | `boolean` | não |  |

### Exemplo de requisição

```bash
curl -X POST "https://api.malvo.io/contadores/v1/export-schedules" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "clientId": "<CLIENT_ID>",
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "format": "CSV",
  "accountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "cadence": "WEEKLY",
  "dayOfWeek": 0,
  "dayOfMonth": 1,
  "active": true
}'
```

### Resposta 201

Criado.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "format": "CSV",
  "accountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "cadence": "WEEKLY",
  "dayOfWeek": 0,
  "dayOfMonth": 1,
  "active": true,
  "nextRunAt": "2026-01-15T12:00:00.000Z",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z",
  "lastError": "string"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Falta clientId ou cadence, templateId e format juntos, TXT sem modelo, dia fora da cadência. Corpo inválido ou com campo desconhecido (VALIDATION_ERROR); Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, arquivado, revogado, legado do portal V1, sem vínculo V2 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). Modelo inexistente (TEMPLATE_NOT_FOUND). Conta que não é do cliente ou oculta: a mesma resposta (ACCOUNT_NOT_FOUND). | `string` |
| `409` | Pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | A mesma Idempotency-Key com outro pedido (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite no Postgres (SCHEDULE_RATE_LIMITED): 200 escritas de agenda por escritório por dia (meia-noite de São Paulo). Também o limite por aplicação de 300 requisições por minuto (TOO_MANY_REQUESTS). | `string` |

## PATCH /contadores/v1/export-schedules/{id} — Edita uma agenda de exportação

Escopo contadores.schedules.write. Muda só o que vier; clientId não muda. As contas (accountIds) só são conferidas quando vêm no corpo: uma conta que o cliente ocultou depois não impede pausar (active false) nem mudar outro campo; ao mandar accountIds, conta oculta responde como desconhecida (404 ACCOUNT_NOT_FOUND). Ao rodar, uma conta de accountIds que não está mais disponível para a app (removida ou fora do alcance da app) faz a execução falhar sem arquivo, com o mesmo lastError em todos os casos. Toda escrita limpa lastError; reative com active true. A agenda é desta aplicação: roda enquanto ela está ativa, tem contadores.schedules.write e alcança o cliente. Se a aplicação for revogada ou desativada, perder o escopo ou deixar de alcançar o cliente, a agenda para (active false) com o motivo em lastError. O aviso de pronto é o webhook contadores.export.completed (export.completed), nunca e-mail. A API só vê e muda as agendas desta aplicação; as criadas por pessoas ficam no portal. Limite no Postgres (SCHEDULE_RATE_LIMITED): 200 escritas de agenda por escritório por dia (meia-noite de São Paulo). No ambiente Teste (SANDBOX), eco sem estado: valida contra a carteira de teste e devolve a agenda sem gravar nada. Pede Idempotency-Key. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id da agenda. |
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Corpo da requisição

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `clientId` | `string (uuid)` | não |  |
| `templateId` | `string (uuid)` | não |  |
| `format` | `string` | não | Valores: `CSV`, `XLSX`, `OFX`. |
| `accountIds` | `array<string (uuid)>` | não |  |
| `cadence` | `string` | não | Valores: `WEEKLY`, `MONTHLY`. |
| `dayOfWeek` | `integer` | não |  |
| `dayOfMonth` | `integer` | não |  |
| `active` | `boolean` | não |  |

### Exemplo de requisição

```bash
curl -X PATCH "https://api.malvo.io/contadores/v1/export-schedules/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string" \
  -H "Content-Type: application/json" \
  -d '{
  "clientId": "<CLIENT_ID>",
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "format": "CSV",
  "accountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "cadence": "WEEKLY",
  "dayOfWeek": 0,
  "dayOfMonth": 1,
  "active": true
}'
```

### Resposta 200

OK.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "format": "CSV",
  "accountIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "cadence": "WEEKLY",
  "dayOfWeek": 0,
  "dayOfMonth": 1,
  "active": true,
  "nextRunAt": "2026-01-15T12:00:00.000Z",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z",
  "lastError": "string"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo vazio, clientId, templateId e format juntos, TXT sem modelo, dia fora da cadência. Corpo inválido ou com campo desconhecido (VALIDATION_ERROR); Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Agenda inexistente, de outro escritório, criada por uma pessoa no portal ou por outra aplicação, ou de um cliente que a leitura esconde: a mesma resposta para todos (SCHEDULE_NOT_FOUND). Modelo inexistente (TEMPLATE_NOT_FOUND). Conta que não é do cliente ou oculta (ACCOUNT_NOT_FOUND). | `string` |
| `409` | Pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | A mesma Idempotency-Key com outro pedido (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite no Postgres (SCHEDULE_RATE_LIMITED): 200 escritas de agenda por escritório por dia (meia-noite de São Paulo). Também o limite por aplicação de 300 requisições por minuto (TOO_MANY_REQUESTS). | `string` |

## DELETE /contadores/v1/export-schedules/{id} — Apaga uma agenda de exportação

Escopo contadores.schedules.write. Apaga a agenda; exportações já feitas ficam. Limite no Postgres (SCHEDULE_RATE_LIMITED): 200 escritas de agenda por escritório por dia (meia-noite de São Paulo). No ambiente Teste (SANDBOX), eco sem estado: responde 204 para qualquer id válido. Pede Idempotency-Key. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim | Id da agenda. |
| `Idempotency-Key` | header | `string` | sim | Obrigatória em toda escrita que a pede: POST, PATCH, PUT e DELETE que listam este parâmetro (sem ela, 400 IDEMPOTENCY_KEY_REQUIRED). DELETE /clients/{id}/invitations/current e POST /sandbox/events não a pedem. 1 a 255 caracteres. A mesma chave com o mesmo corpo devolve a mesma resposta por 24 h (Idempotent-Replayed: true), sem refazer a escrita nem reenviar e-mail. A mesma chave com outro corpo responde 422 IDEMPOTENCY_KEY_REUSED; enquanto o primeiro pedido roda, 409 IDEMPOTENCY_KEY_IN_PROGRESS. Uma escrita que falha libera a chave. |

### Exemplo de requisição

```bash
curl -X DELETE "https://api.malvo.io/contadores/v1/export-schedules/3fa85f64-5717-4562-b3fc-2c963f66afa6" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: string"
```

### Resposta 204

Feito, sem corpo.

Sem corpo de resposta.

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Corpo inválido ou com campo desconhecido (VALIDATION_ERROR); Idempotency-Key ausente (IDEMPOTENCY_KEY_REQUIRED). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Plano Contadores em modo somente leitura (ACCOUNTING_BILLING_READ_ONLY): as leituras seguem; as alterações voltam depois de regularizar o pagamento. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | Falta o escopo da rota na aplicação (PERMISSION_REQUIRED). Também: apiKey inválida (API_KEY_MISSING_OR_INVALID), app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Agenda inexistente, de outro escritório, criada por uma pessoa no portal ou por outra aplicação, ou de um cliente que a leitura esconde: a mesma resposta para todos (SCHEDULE_NOT_FOUND). | `string` |
| `409` | Pedido com a mesma chave em andamento (IDEMPOTENCY_KEY_IN_PROGRESS). | `string` |
| `422` | A mesma Idempotency-Key com outro pedido (IDEMPOTENCY_KEY_REUSED). | `string` |
| `429` | Limite no Postgres (SCHEDULE_RATE_LIMITED): 200 escritas de agenda por escritório por dia (meia-noite de São Paulo). Também o limite por aplicação de 300 requisições por minuto (TOO_MANY_REQUESTS). | `string` |

## GET /contadores/v1/clients/{id}/fiscal-status — Estado da captura fiscal do cliente

Certificado e canais de captura, ao vivo do Radar; com o Radar fora, a última verificação guardada. Segue a regra da leitura e a de GET .../fiscal-documents: sem captura ativa, sem compartilhamento do fiscal ou com o Radar desligado, só enabled false. Entra na Atividade do cliente. No ambiente Teste (SANDBOX), eco sem estado: o cliente da carteira de teste que compartilha o fiscal responde um certificado VALID fixo; os outros, enabled false. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. Leitura: não pede escopo.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/fiscal-status" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

OK.

```json
{
  "enabled": true,
  "certificate": {
    "status": "string",
    "notAfter": "2026-01-15T12:00:00.000Z",
    "daysToExpiry": 0
  },
  "channels": [
    {
      "channel": "string",
      "enabled": true,
      "lastRunAt": "2026-01-15T12:00:00.000Z",
      "nextAllowedRunAt": "2026-01-15T12:00:00.000Z",
      "lastOutcome": "string"
    }
  ],
  "coverage": {
    "key": "string"
  },
  "checkedAt": "2026-01-15T12:00:00.000Z"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID). Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, arquivado, revogado, legado do portal V1, sem vínculo V2 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `503` | Radar indisponível e sem verificação guardada (FISCAL_UNAVAILABLE). | `string` |

## GET /contadores/v1/clients/{id}/fiscal-summary — Resumo fiscal do mês do cliente

NF-e, NFS-e e CT-e do mês por tipo e direção, até 5000 documentos. Mesma regra de GET .../fiscal-status. Limite no Postgres (FISCAL_RATE_LIMITED): 1000 resumos por escritório por dia (meia-noite de São Paulo), porque cada um percorre o Radar. Entra na Atividade do cliente. No ambiente Teste (SANDBOX), conta os documentos de teste do mês. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. Leitura: não pede escopo.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `id` | path | `string (uuid)` | sim |  |
| `month` | query | `string` | sim | AAAA-MM. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/fiscal-summary?month=string" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

OK.

```json
{
  "enabled": true,
  "month": "string",
  "total": 0,
  "byType": {
    "NFe": 0,
    "NFSe": 0,
    "CTe": 0
  },
  "byDirection": {
    "IN": 0,
    "OUT": 0
  },
  "truncated": true
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | month ausente ou fora de AAAA-MM (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID). Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `404` | Cliente inexistente, de outro escritório, fora do alcance da aplicação, arquivado, revogado, legado do portal V1, sem vínculo V2 ou com política em revisão: a mesma resposta para todos (CLIENT_NOT_FOUND). | `string` |
| `429` | Limite de resumos (FISCAL_RATE_LIMITED): 1000 por escritório por dia. Também o limite por aplicação de 300 requisições por minuto (TOO_MANY_REQUESTS). | `string` |
| `503` | Radar indisponível (FISCAL_UNAVAILABLE). | `string` |

## GET /contadores/v1/audit-trail — Trilha de auditoria do escritório

Só as ações dos membros atuais do escritório e das aplicações CONTADORES dele, da mais nova para a mais velha. Nunca entram ações do portal do cliente, de quem não é do escritório ou de aplicação de outro escritório, nem linhas sobre clientes que a aplicação não lê. Só ids: nunca nome, e-mail, telefone, URL nem metadados. Paginação por cursor. No ambiente Teste (SANDBOX), eco sem estado: trilha vazia. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. Leitura: não pede escopo.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `limit` | query | `integer` | não | 1 a 100; padrão 50. |
| `cursor` | query | `string` | não | O nextCursor da página anterior. |
| `action` | query | `string` | não | Só esta ação (ex.: CONTADORES_API_EXPORT_TEMPLATE_CREATED). |
| `actorType` | query | `string` | não | MEMBER ou APPLICATION. Valores: `MEMBER`, `APPLICATION`. |
| `userId` | query | `string (uuid)` | não | Só este membro. |
| `applicationId` | query | `string (uuid)` | não | Só esta aplicação. |
| `from` | query | `string (date)` | não | Dia inicial (AAAA-MM-DD, São Paulo), inclusive. |
| `to` | query | `string (date)` | não | Dia final (AAAA-MM-DD, São Paulo), inclusive. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/audit-trail" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

OK.

```json
{
  "results": [
    {
      "id": "string",
      "action": "string",
      "actorType": "MEMBER",
      "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "applicationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "keyId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdAt": "2026-01-15T12:00:00.000Z"
    }
  ],
  "nextCursor": "string"
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | Filtro, limite ou cursor inválido, ou from depois de to (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID). Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |

## GET /contadores/v1/notifications — Notificações do escritório

Só a lista: nenhuma rota marca como lida. Sem o conteúdo (payload). Só os grupos bank, certificate, invites, exports e access; avisos de créditos e cobrança ficam no portal. Um aviso de cliente só aparece se a aplicação lê o cliente; os do escritório (clientId null) sempre. Da mais nova para a mais velha. No ambiente Teste (SANDBOX), eco sem estado: lista vazia. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. Leitura: não pede escopo.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
|---|---|---|---|---|
| `severity` | query | `string` | não | CRITICAL, WARNING ou INFO. Valores: `CRITICAL`, `WARNING`, `INFO`. |
| `group` | query | `string` | não | bank, certificate, invites, exports ou access. Valores: `bank`, `certificate`, `invites`, `exports`, `access`. |
| `unread` | query | `boolean` | não | true: só as não lidas. |
| `limit` | query | `integer` | não | 1 a 200; padrão 50. Avisos de clientes fora do alcance saem depois do limite, então a página pode vir menor. |

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/notifications" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

OK.

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "kind": "string",
      "severity": "CRITICAL",
      "readAt": "2026-01-15T12:00:00.000Z",
      "createdAt": "2026-01-15T12:00:00.000Z"
    }
  ]
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `400` | severity, group, unread ou limit inválido (VALIDATION_ERROR). | `string` |
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID). Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |

## GET /contadores/v1/plan — Plano do escritório

Situação, uso e limite do plano Contadores. Só leitura e nada de pagamento (Q6): sem preço, link de cobrança, vencimento nem compra. No ambiente Teste (SANDBOX), um plano mensal ativo fixo com o tamanho da carteira de teste. Só existe com a escrita da API habilitada; desabilitada, a rota responde 404. Leitura: não pede escopo.

**Autenticação:** header `X-API-KEY` com a `apiKey` obtida em `POST /auth` (TTL de 2 horas).

### Exemplo de requisição

```bash
curl -X GET "https://api.malvo.io/contadores/v1/plan" \
  -H "X-API-KEY: $MALVO_API_KEY"
```

### Resposta 200

OK.

```json
{
  "status": "string",
  "plan": "string",
  "accessState": "full",
  "limit": 0,
  "used": 0,
  "usageWarning": true
}
```

### Erros

| Status | Descrição | `codeDescription` |
|---|---|---|
| `401` | App desativada ou apagada, ou chave revogada ou expirada (CLIENT_DISABLED, CLIENT_REVOKED, CLIENT_KEY_REVOKED). | `string` |
| `402` | Plano Contadores bloqueado por falta de pagamento (ACCOUNTING_BILLING_BLOCKED): regularize a cobrança no painel da Malvo. Novo plano ainda não aceito (PLAN_ACCEPTANCE_REQUIRED): um proprietário ou administrador aceita no painel da Malvo e o acesso volta na hora. Só em produção. | `string` |
| `403` | apiKey ausente, inválida ou expirada (API_KEY_MISSING_OR_INVALID). Também: app não é do produto CONTADORES (APPLICATION_PRODUCT_FORBIDDEN), Contadores não habilitado (CONTADORES_NOT_ENABLED) ou conta encerrada (ACCOUNT_CLOSED). Aplicação de produção aguardando a aprovação da Malvo (CONTADORES_APPLICATION_PENDING_APPROVAL). Conta indisponível (TEAM_SUSPENDED): fale com o suporte da Malvo e não repita a chamada. | `string` |
| `429` | Limite por aplicação: 300 requisições por minuto (TOO_MANY_REQUESTS). Cabeçalhos RateLimit-Limit, RateLimit-Reset e Retry-After. | `string` |
| `503` | Plano indisponível no momento (PLAN_UNAVAILABLE). | `string` |
