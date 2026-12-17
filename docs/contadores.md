# Malvo Contadores: API para escritórios contábeis

A API do Contadores deixa o escritório contábil ler os dados que os clientes liberaram e, com a escrita habilitada, cuidar da carteira: cadastrar clientes, convidar, pedir períodos, exportar e configurar. Ela vive no mesmo host: `https://api.malvo.io`. A referência de cada rota está em [`endpoints/contadores-v1.md`](endpoints/contadores-v1.md). O guia completo fica em https://docs.malvo.io/contadores/overview.

## Autenticação

1. Crie uma aplicação do produto **Contadores** na área Desenvolvedor do Contadores (só proprietário ou administrador do escritório). Escolha o ambiente Teste (`SANDBOX`) ou Produção (`PRODUCTION`) e os clientes que ela alcança.
2. No servidor, troque `clientId` e `clientSecret` por uma `apiKey` em `POST /auth`. A `apiKey` vale 2 horas.
3. Envie a `apiKey` no header `X-API-KEY`.

Uma aplicação Contadores só chama `/contadores/v1/*`. Uma aplicação de Open Finance recebe `403 APPLICATION_PRODUCT_FORBIDDEN` lá, e vice-versa.

```bash
curl https://api.malvo.io/contadores/v1/clients -H "X-API-KEY: $MALVO_API_KEY"
```

## Rotas

| Rota | Entrega |
|---|---|
| `GET /contadores/v1/clients` | Carteira da aplicação, com `accessStatus` (`PENDING_SETUP`, `ACTIVE`, `PAUSED`) |
| `GET /contadores/v1/clients/{id}/transactions` | Lançamentos liberados. `from`/`to` (padrão 90 dias, máximo 366, `to` inclusive), `accountId`, `type`, `page`, `pageSize` (padrão 100, máximo 500). Traz `totals` do filtro inteiro. |
| `GET /contadores/v1/clients/{id}/balances` | Contas visíveis e saldo derivado dos lançamentos liberados |
| `GET /contadores/v1/clients/{id}/fiscal-documents` | Documentos fiscais, quando o cliente compartilha o fiscal. Paginação por `cursor`/`nextCursor`, `limit` até 100. |
| `GET /contadores/v1/clients/{id}/credit-card-bills` | Faturas dos cartões visíveis que vencem no período liberado: `id`, `accountId`, `dueDate`, `currencyCode`. Nenhum valor. |
| `GET /contadores/v1/clients/{id}/investments` | Posições de investimento, quando o cliente compartilha investimentos |
| `GET /contadores/v1/clients/{id}/loans` | Contratos de empréstimo e financiamento, quando o cliente compartilha empréstimos |
| `GET /contadores/v1/clients/{id}/identity` | Dados cadastrais, quando o cliente compartilha dados cadastrais |
| `GET /contadores/v1/exports` | Metadados das exportações; o arquivo fica na plataforma |
| `POST /contadores/v1/sandbox/events` | Só no Teste: dispara um `contadores.period.released` fictício para os webhooks da aplicação |

Paginação dos lançamentos: do mais novo para o mais antigo; pare quando `page * pageSize >= totals.count`.

As rotas de faturas, investimentos, empréstimos e dados cadastrais respondem `{"results": [...]}`, sem paginação.

As rotas de escrita e as leituras de apoio estão em [Escrita](#escrita).

```bash
curl https://api.malvo.io/contadores/v1/clients/$CLIENT_ID/investments -H "X-API-KEY: $MALVO_API_KEY"
```

```json
{
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "FIXED_INCOME",
      "subtype": "CDB",
      "name": "CDB Banco X 110% CDI",
      "code": null,
      "isin": null,
      "balance": 10500.42,
      "amount": null,
      "quantity": null,
      "currencyCode": "BRL",
      "date": "2026-11-30T00:00:00.000Z",
      "lastMonthRate": null,
      "lastTwelveMonthsRate": null,
      "annualRate": null,
      "rate": 110,
      "rateType": "CDI",
      "fixedAnnualRate": null,
      "dueDate": "2028-01-15T00:00:00.000Z",
      "issueDate": null,
      "issuer": "Banco X",
      "issuerCNPJ": null,
      "status": "ACTIVE"
    }
  ]
}
```

## Escrita

A escrita só existe com a escrita da API habilitada. Desabilitada, todas as rotas abaixo respondem `404`, e `GET /contadores/v1/clients?include=pending` também. Sem `include`, `GET /contadores/v1/clients` responde igual, byte a byte.

| Rota | Escopo | Faz |
|---|---|---|
| `POST /contadores/v1/clients` | `contadores.clients.write` | Cadastra o cliente. `sendInvite: true` também convida, se a aplicação tiver `contadores.invites.send`; sem ele, `invitation` vem `null` |
| `GET /contadores/v1/clients/{id}` | leitura | Um cliente, com `linkStatus`, `accessStatus` e o convite aberto (sem o link) |
| `PATCH /contadores/v1/clients/{id}` | `contadores.clients.write` | Muda `legalName`, `contactName`, `contactEmail` ou `contactPhone`. O CNPJ não muda |
| `POST /contadores/v1/clients/{id}/archive` | `contadores.clients.write` | Arquiva: o cliente some das leituras e os convites abertos são cancelados |
| `POST /contadores/v1/clients/{id}/restore` | `contadores.clients.write` | Restaura. O convite cancelado não volta |
| `POST /contadores/v1/clients/{id}/invitations` | `contadores.invites.send` | Envia ou reenvia o convite. Gera um link novo e vence os anteriores |
| `DELETE /contadores/v1/clients/{id}/invitations/current` | `contadores.invites.send` | Cancela todo link aberto. `204` também sem convite aberto |
| `POST /contadores/v1/clients/{id}/period-requests` | `contadores.access_requests.write` | Pede ao cliente a liberação de um período (até 366 dias) |
| `GET /contadores/v1/clients/{id}/period-requests`, `GET /contadores/v1/period-requests` | leitura | Os últimos 100 pedidos. Filtro `status`: `PENDING`, `APPROVED` ou `CLOSED` |
| `GET /contadores/v1/clients/{id}/releases` | leitura | Os períodos liberados que as leituras respeitam hoje |
| `POST /contadores/v1/exports` | `contadores.exports.write` | Gera exportações de 1 a 50 clientes, tudo ou nada. `202` em `QUEUED` |
| `GET /contadores/v1/exports/{id}` | leitura | Situação: `QUEUED`, `RUNNING`, `DONE` ou `ERROR` |
| `GET /contadores/v1/exports/{id}/download` | `contadores.exports.write` | O arquivo, direto na resposta. Só exportações criadas pela API |
| `GET`/`POST /contadores/v1/export-templates`, `PATCH`/`DELETE /contadores/v1/export-templates/{id}` | `contadores.config.write` na escrita | Modelos de exportação do escritório. `DELETE` arquiva |
| `GET`/`PUT /contadores/v1/clients/{id}/account-mapping`, `GET .../account-mapping/pending` | `contadores.config.write` no `PUT` | De-para do cliente. O `PUT` troca o de-para que a aplicação vê (veja [De-para e agendas](#de-para-e-agendas)) |
| `GET`/`POST /contadores/v1/export-schedules`, `PATCH`/`DELETE /contadores/v1/export-schedules/{id}` | `contadores.schedules.write` na escrita | Agendas `WEEKLY` ou `MONTHLY` desta aplicação |
| `GET /contadores/v1/clients/{id}/fiscal-status` | leitura | Certificado e canais da captura fiscal, ou só `{"enabled": false}` |
| `GET /contadores/v1/clients/{id}/fiscal-summary?month=AAAA-MM` | leitura | Contagem de NF-e, NFS-e e CT-e do mês, por tipo e direção |
| `GET /contadores/v1/audit-trail` | leitura | Ações dos membros e das aplicações do escritório, só com ids. Paginação por `cursor` |
| `GET /contadores/v1/notifications` | leitura | Avisos do escritório, sem o conteúdo. Nenhuma rota marca como lido |
| `GET /contadores/v1/plan` | leitura | Situação, uso e limite do plano. Nada de pagamento |

Fora da API, de propósito: ativar o produto, enviar o certificado A1, link de download para navegador, marcar notificação como lida, pagamento e plano, aceitar indicação, e gerir apps, chaves, escopos, webhooks e equipe.

### Escopos

As leituras não pedem escopo. Cada escrita pede o escopo da rota; sem ele, `403 PERMISSION_REQUIRED`.

| Escopo | Libera |
|---|---|
| `contadores.clients.write` | Criar, editar, arquivar e restaurar clientes |
| `contadores.invites.send` | Enviar, reenviar e cancelar o convite |
| `contadores.access_requests.write` | Pedir a liberação de um período |
| `contadores.exports.write` | Criar exportações e baixar os arquivos |
| `contadores.config.write` | Mudar modelos de exportação e o de-para |
| `contadores.schedules.write` | Criar, mudar e apagar agendas de exportação |

- Só proprietário ou administrador do escritório concede ou tira um escopo, na aba Credenciais da aplicação ("Permissões de escrita").
- O escopo é da aplicação. Toda chave dela herda os mesmos escopos.

### Convite e `inviteUrl`

`POST /contadores/v1/clients/{id}/invitations` (e `POST /contadores/v1/clients` com `sendInvite: true`) manda o e-mail ao contato e devolve o link:

```bash
curl -X POST "https://api.malvo.io/contadores/v1/clients/$CLIENT_ID/invitations" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Idempotency-Key: convite-$CLIENT_ID-1" \
  -H "Content-Type: application/json" \
  -d '{}'
```

```json
{
  "invitationId": "8c1f0b7e-2d4a-4e6b-9a1c-3f5d7e9b0a24",
  "expiresAt": "2026-12-18T15:04:05Z",
  "inviteUrl": "https://malvo.io/convite/contador/<token>"
}
```

- Trate o `inviteUrl` como senha. Ele só vem nesta resposta. Não grave, não registre em log e mande só ao cliente.
- A repetição com a mesma `Idempotency-Key` devolve `inviteUrl: null`. O e-mail não sai de novo.
- O link vale 7 dias e serve uma vez só.
- Reenviar gera um link novo. O anterior deixa de valer. Cancelar também invalida o link.
- Trocar o `contactEmail` cancela o convite aberto e trava o convite pela API por 24 horas (`409 CONTACT_EMAIL_RECENTLY_CHANGED`, com `Retry-After`).
- E-mail com bounce ou reclamação de spam: `422 CONTACT_EMAIL_UNDELIVERABLE`. Troque o e-mail do contato.

### Idempotency-Key

Todo `POST`, `PATCH`, `PUT` e `DELETE` de escrita pede o header `Idempotency-Key` (1 a 255 caracteres). Duas rotas não pedem: `DELETE .../invitations/current`, que já é idempotente, e `POST /contadores/v1/sandbox/events`.

| Caso | Resposta |
|---|---|
| Sem o header | `400 IDEMPOTENCY_KEY_REQUIRED` |
| Chave com mais de 255 caracteres | `400 VALIDATION_ERROR` |
| Mesma chave, mesmo pedido, já feito (até 24 h) | O status e o corpo da primeira vez, com `Idempotent-Replayed: true`. Nada é refeito |
| Mesma chave, outro pedido | `422 IDEMPOTENCY_KEY_REUSED` |
| Mesma chave enquanto a primeira roda | `409 IDEMPOTENCY_KEY_IN_PROGRESS`, com `Retry-After: 1` |
| A escrita falhou | A chave é liberada; pode repetir com ela |

A chave vale por aplicação. Toda resposta de escrita leva `Cache-Control: no-store`.

### De-para e agendas

O `GET .../account-mapping` só mostra o que a aplicação vê. O corpo do `GET` pode ser mandado de volta no `PUT`, sem mudar nada.

No `PUT .../account-mapping`:

- `bankAccounts` e `categories` são obrigatórios.
- `clientId` é opcional. Se vier, tem de ser o cliente do caminho; outro dá `400 VALIDATION_ERROR`.
- `fallback` é opcional. Ausente, a contrapartida padrão fica como está. `null` limpa.
- A contrapartida padrão vale para todos os clientes do escritório. Só uma aplicação com acesso a toda a carteira muda o `fallback`; outra recebe `403 MAPPING_FALLBACK_REQUIRES_ALL_CLIENTS`. Mandar o mesmo valor guardado é aceito.
- Entradas de contas e categorias fora do alcance da aplicação ficam guardadas. O `PUT` não as mostra nem as apaga.

No `PATCH /contadores/v1/export-schedules/{id}`, as contas só são conferidas quando `accountIds` vem no corpo. Pausar (`{"active": false}`) e mudar outro campo sempre funcionam. Com `accountIds`, uma conta que a aplicação não vê responde `404 ACCOUNT_NOT_FOUND`.

Quando a agenda roda, uma conta de `accountIds` que não está mais disponível para a aplicação faz a execução falhar, sem arquivo. O `lastError` é sempre o mesmo, qualquer que seja o motivo.

No `POST /contadores/v1/exports` e nas agendas, o arquivo traz só as contas pedidas em `accountIds`, em todos os formatos. Sem `accountIds`, ele traz todas as contas disponíveis para a aplicação.

### Limites

Além dos 300 por minuto por aplicação, cada escrita tem limite próprio. "Por dia" vira à meia-noite de São Paulo. O `429` traz `Retry-After` em segundos.

| Ação | Limite | `codeDescription` |
|---|---|---|
| Clientes novos | 500 por escritório por dia | `CLIENT_CREATE_RATE_LIMITED` |
| Convites | 1 por cliente a cada 10 min, 5 por cliente por dia, 200 por escritório por dia | `INVITE_RATE_LIMITED` |
| Editar, arquivar e restaurar | 30 por cliente e 1000 por escritório por dia; 3 trocas de e-mail do contato por cliente por dia | `CLIENT_UPDATE_RATE_LIMITED` |
| Pedidos de período | 10 por cliente por dia | `PERIOD_REQUEST_RATE_LIMITED` |
| Exportações | 60 por hora por aplicação, 500 por escritório por dia. Um pedido com N clientes conta N | `EXPORT_RATE_LIMITED` |
| Modelos e de-para | 300 por escritório por dia; de-para, 30 por cliente por dia | `CONFIG_RATE_LIMITED` |
| Agendas | 200 por escritório por dia | `SCHEDULE_RATE_LIMITED` |
| Resumo fiscal | 1000 por escritório por dia | `FISCAL_RATE_LIMITED` |

### Privacidade na escrita

A escrita segue a mesma regra das leituras. O que a leitura esconde, a escrita responde `404`, sempre igual. Uma conta ou categoria não visível para a aplicação responde como uma desconhecida. Nenhuma resposta, evento ou contagem mostra o que está fora do alcance da aplicação. As escritas ficam na auditoria do escritório com `applicationId`, `applicationName` e `keyId`. Convites, pedidos de período e exportações (criar e baixar) também aparecem na Atividade do cliente.

## Regras do cliente

- Só sai o que o cliente liberou. Sem período liberado: `200` com lista vazia.
- Lançamentos ocultos nunca saem, nem em `totals`, nem no saldo, nem como contagem.
- Descrição mascarada vem `""`. Com o detalhe "resumo", todas vêm vazias; com "só totais", `results` vem vazio.
- O saldo é a soma dos lançamentos liberados e visíveis, não o saldo do banco.
- Faturas, investimentos, empréstimos e dados cadastrais só saem quando o cliente marca o tipo. Um tipo não marcado responde a mesma lista vazia de um cliente que não tem o dado.
- Só entram as conexões com uma conta que o escritório já vê. Com liberações, investimentos, empréstimos e dados cadastrais são a foto da última liberação; no modo contínuo, a posição atual.
- Cada tipo sai com uma lista fechada de campos. Fatura: sem nenhum valor (nem total, nem pagamento, nem contagem de compras). Investimento: sem data de compra, valor original e resgates. Empréstimo: sem parcelas pagas, pagamentos, liberação do crédito e quitação. Dados cadastrais: sem relacionamentos financeiros, qualificações e perfil de investidor.
- Nunca saem: regras do cliente, contagens de ocultos, destinatário fiscal.
- Nenhuma resposta revela que o cliente ocultou algo: nem contagem, nem campo, nem aviso, nem evento.
- Cada leitura de dados de um cliente fica registrada na Atividade do cliente.

## Erros

| HTTP | `codeDescription` | O que fazer |
|---|---|---|
| `400` | `VALIDATION_ERROR` | Corrija o parâmetro |
| `401` | `CLIENT_DISABLED`, `CLIENT_REVOKED` | A aplicação foi desativada ou excluída; renovar a `apiKey` não resolve |
| `401` | `CLIENT_KEY_REVOKED` | A chave que gerou a `apiKey` foi revogada ou venceu; use outra chave ativa |
| `402` | `ACCOUNTING_BILLING_BLOCKED` | Regularize o plano Contadores (só Produção) |
| `402` | `ACCOUNTING_BILLING_READ_ONLY` | O plano está em modo só leitura por pagamento atrasado: as leituras (`GET`) seguem, as escritas param. Regularize o pagamento (só Produção) |
| `402` | `PLAN_ACCEPTANCE_REQUIRED` | O escritório não aceitou o plano mensal até a véspera da data de início; a API de Produção fica suspensa a partir de 15 dias depois da data de início. Um proprietário ou administrador aceita no painel e o acesso volta na hora (só Produção) |
| `403` | `API_KEY_MISSING_OR_INVALID` | Gere outra `apiKey` em `POST /auth` e repita uma vez |
| `403` | `APPLICATION_PRODUCT_FORBIDDEN`, `CONTADORES_NOT_ENABLED`, `ACCOUNT_CLOSED` | Use a aplicação certa ou ative o Contadores |
| `403` | `CONTADORES_APPLICATION_PENDING_APPROVAL` | A aplicação de Produção aguarda a aprovação da Malvo; use o Teste até lá |
| `403` | `TEAM_SUSPENDED` | A conta do escritório está indisponível. Não repita: fale com o suporte da Malvo |
| `403` | `PERMISSION_REQUIRED` | Falta o escopo da escrita na aplicação; peça a um proprietário ou administrador |
| `403` | `MAPPING_FALLBACK_REQUIRES_ALL_CLIENTS` | O `PUT` do de-para muda o `fallback` e a aplicação não tem acesso a toda a carteira; tire `fallback` do corpo |
| `404` | `CLIENT_NOT_FOUND` | Mesma resposta para cliente inexistente, de outro escritório, fora da aplicação, arquivado, revogado ou em revisão |
| `404` | `EXPORT_NOT_FOUND`, `TEMPLATE_NOT_FOUND`, `SCHEDULE_NOT_FOUND`, `ACCOUNT_NOT_FOUND` | O recurso não existe para a aplicação (mesma resposta para o que está fora do alcance dela) |
| `409` | `CLIENT_CNPJ_UNAVAILABLE`, `ACCOUNTING_TRIAL_COMPANY_LIMIT_REACHED` | CNPJ já cadastrado no escritório, ou limite de empresas do teste |
| `409` | `CLIENT_ALREADY_LINKED`, `CONTACT_EMAIL_RECENTLY_CHANGED` | O cliente já tem conta; ou o e-mail mudou há menos de 24 h (`Retry-After`) |
| `409` | `CLIENT_ALREADY_ARCHIVED`, `CLIENT_NOT_ARCHIVED` | Arquivar o que já está arquivado, ou restaurar o que não está |
| `409` | `ACCESS_PAUSED`, `ACCESS_NOT_CONFIGURED`, `PERIOD_REQUEST_PENDING` | O cliente pausou, ainda não configurou o acesso, ou já há pedido pendente no período |
| `409` | `PERIOD_NOT_RELEASED` | Exportação de período não liberado, ou cliente sem conta compartilhada |
| `409` | `EXPORT_NOT_READY`, `EXPORT_FAILED`, `EXPORT_NOT_DOWNLOADABLE` | Arquivo ainda gerando, falhou (crie outro) ou criado na tela |
| `409` | `IDEMPOTENCY_KEY_IN_PROGRESS` | A mesma chave ainda está rodando; espere `Retry-After` |
| `410` | `EXPORT_EXPIRED` | O arquivo expirou; crie outra exportação |
| `422` | `IDEMPOTENCY_KEY_REUSED` | A mesma chave com outro pedido; use uma chave nova |
| `422` | `CONTACT_EMAIL_UNDELIVERABLE` | O e-mail do contato teve bounce ou reclamação de spam |
| `400` | `IDEMPOTENCY_KEY_REQUIRED` | Mande o header `Idempotency-Key` |
| `429` | `TOO_MANY_REQUESTS` | 300 req/min por aplicação (mais o limite por IP); espere `Retry-After` |
| `429` | `CLIENT_CREATE_RATE_LIMITED`, `INVITE_RATE_LIMITED`, `CLIENT_UPDATE_RATE_LIMITED`, `PERIOD_REQUEST_RATE_LIMITED`, `EXPORT_RATE_LIMITED`, `CONFIG_RATE_LIMITED`, `SCHEDULE_RATE_LIMITED`, `FISCAL_RATE_LIMITED` | Limite da escrita (veja [Limites](#limites)); espere `Retry-After` |
| `503` | `FISCAL_UNAVAILABLE` | Repita mais tarde |
| `503` | `EXPORT_STORAGE_UNAVAILABLE`, `PLAN_UNAVAILABLE` | Repita mais tarde |

## Plano e cobrança

O plano Contadores é **R$ 280 por mês do escritório** mais **R$ 4,00 por consentimento ativo** dos clientes no mês. É separado dos planos Personal e Business do Open Finance, que não valem aqui. As leituras pela API não geram cobrança por uso, e o Teste não cobra. Preços por faixa, contagem e exemplos: https://docs.malvo.io/contadores/overview.

Sem o aceite do plano até a véspera da data de início, a API de Produção responde `402 PLAN_ACCEPTANCE_REQUIRED` a partir de 15 dias depois dessa data, até o aceite.

## Ambiente Teste

Uma aplicação `SANDBOX` lê uma carteira fictícia de 4 clientes (período liberado, sem período, com ocultos e máscara, pausado), igual em todo o dia e com os mesmos campos da produção. As rotas de faturas, investimentos, empréstimos e dados cadastrais respondem lista vazia no Teste. O cliente revogado `5a0d0000-0000-4000-8000-000000000404` responde `404`. Nada é gravado, nada vai para a Atividade e não há cobrança. A escrita no Teste é um eco sem estado: pede os mesmos escopos e a `Idempotency-Key`, devolve a resposta de produção com dados fictícios, não grava nada e não manda e-mail. Criar, convidar, pedir período, editar, arquivar, restaurar e exportar disparam o evento de teste correspondente (`contadores.client.*`, `contadores.invitation.sent`, `contadores.period_request.created`, `contadores.export.completed`) só para os webhooks da própria aplicação. Detalhes: https://docs.malvo.io/contadores/sandbox.

## Webhooks

Eventos novos, só para aplicações Contadores que alcançam o cliente: `contadores.period.released`, `contadores.period.revoked`, `contadores.access.updated`, `contadores.access.paused` e `contadores.access.resumed`. Payload: `event`, `eventId`, `clientId` e, nos de período, `releaseId`, `periodStart`, `periodEnd`; mais `triggeredBy`. Nenhum valor, descrição ou contagem. Ocultar um lançamento não gera evento.

Eventos da escrita, também só para aplicações Contadores que alcançam o cliente:

| Evento | Campos além de `event`, `eventId`, `clientId` e `triggeredBy` |
|---|---|
| `contadores.client.created`, `.updated`, `.archived`, `.restored` | nenhum (`triggeredBy`: `USER` ou `API`) |
| `contadores.invitation.sent` | `invitationId`, `expiresAt` (`USER` ou `API`) |
| `contadores.invitation.accepted` | `invitationId` (`CLIENT`) |
| `contadores.invitation.expired` | `invitationId` (`INTERNAL`) |
| `contadores.invitation.canceled` | `invitationId` (`USER` ou `API`) |
| `contadores.period_request.created` | `requestId`, `periodStart`, `periodEnd` (`USER` ou `API`) |
| `contadores.period_request.closed` | `requestId`, `status` (`APPROVED` ou `CLOSED`), `releaseId` (`CLIENT`) |
| `contadores.export.failed` | `exportId` (`INTERNAL`) |

Nenhum evento leva link, e-mail ou o motivo do pedido. Ignore um `event` que você não conhece: novos tipos podem chegar.

Mudança de compatibilidade: `contadores.export.completed` não vai mais para aplicações de Open Finance. Ele sai só para aplicações Contadores que alcançam o cliente, com o mesmo payload de antes mais `clientId`. Uma aplicação de Open Finance não consegue mais assinar esse evento, e um webhook antigo assinado nele deixa de disparar.

Toda entrega é assinada com `Malvo-Signature: t=..,v1=..` (HMAC-SHA256 de `{t}.{corpo cru}` com o `whsec_` da aplicação). São até 9 tentativas; a última sai cerca de 5 horas depois da primeira. Deduplique por `eventId`. Detalhes: https://docs.malvo.io/contadores/webhooks.

## Credenciais

- Cada aplicação tem várias chaves, cada uma com o próprio `clientSecret`, nome, validade opcional e último uso. O segredo que a aplicação já tinha é a "Chave inicial".
- Rotacionar uma chave: o segredo antigo ainda funciona em `POST /auth` por 24 horas.
- Revogar uma chave, ou deixá-la vencer: as chamadas com uma `apiKey` dela respondem `401 CLIENT_KEY_REVOKED` na hora. As outras chaves seguem valendo.
- Desativar ou excluir a aplicação: as chamadas respondem `401` na hora, mesmo com uma `apiKey` dentro do prazo.

Detalhes: https://docs.malvo.io/contadores/credentials.
