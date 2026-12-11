# Malvo Contadores: API para escritórios contábeis

A API do Contadores deixa o escritório contábil ler os dados que os clientes liberaram. É **somente leitura** e vive no mesmo host: `https://api.malvo.io`. A referência de cada rota está em [`endpoints/contadores-v1.md`](endpoints/contadores-v1.md). O guia completo fica em https://docs.malvo.io/contadores/overview.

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
| `403` | `API_KEY_MISSING_OR_INVALID` | Gere outra `apiKey` em `POST /auth` e repita uma vez |
| `403` | `APPLICATION_PRODUCT_FORBIDDEN`, `CONTADORES_NOT_ENABLED`, `ACCOUNT_CLOSED` | Use a aplicação certa ou ative o Contadores |
| `404` | `CLIENT_NOT_FOUND` | Mesma resposta para cliente inexistente, de outro escritório, fora da aplicação, arquivado, revogado ou em revisão |
| `429` | `TOO_MANY_REQUESTS` | 300 req/min por aplicação (mais o limite por IP); espere `Retry-After` |
| `503` | `FISCAL_UNAVAILABLE` | Repita mais tarde |

## Ambiente Teste

Uma aplicação `SANDBOX` lê uma carteira fictícia de 4 clientes (período liberado, sem período, com ocultos e máscara, pausado), igual em todo o dia e com os mesmos campos da produção. As rotas de faturas, investimentos, empréstimos e dados cadastrais respondem lista vazia no Teste. O cliente revogado `5a0d0000-0000-4000-8000-000000000404` responde `404`. Nada é gravado, nada vai para a Atividade e não há cobrança. Detalhes: https://docs.malvo.io/contadores/sandbox.

## Webhooks

Eventos novos, só para aplicações Contadores que alcançam o cliente: `contadores.period.released`, `contadores.period.revoked`, `contadores.access.updated`, `contadores.access.paused` e `contadores.access.resumed`. Payload: `event`, `eventId`, `clientId` e, nos de período, `releaseId`, `periodStart`, `periodEnd`; mais `triggeredBy`. Nenhum valor, descrição ou contagem. Ocultar um lançamento não gera evento.

Toda entrega é assinada com `Malvo-Signature: t=..,v1=..` (HMAC-SHA256 de `{t}.{corpo cru}` com o `whsec_` da aplicação). São até 9 tentativas; a última sai cerca de 5 horas depois da primeira. Deduplique por `eventId`. Detalhes: https://docs.malvo.io/contadores/webhooks.

## Credenciais

- Cada aplicação tem várias chaves, cada uma com o próprio `clientSecret`, nome, validade opcional e último uso. O segredo que a aplicação já tinha é a "Chave inicial".
- Rotacionar uma chave: o segredo antigo ainda funciona em `POST /auth` por 24 horas.
- Revogar uma chave, ou deixá-la vencer: as chamadas com uma `apiKey` dela respondem `401 CLIENT_KEY_REVOKED` na hora. As outras chaves seguem valendo.
- Desativar ou excluir a aplicação: as chamadas respondem `401` na hora, mesmo com uma `apiKey` dentro do prazo.

Detalhes: https://docs.malvo.io/contadores/credentials.
