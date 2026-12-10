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
| `GET /contadores/v1/exports` | Metadados das exportações; o arquivo fica na plataforma |
| `POST /contadores/v1/sandbox/events` | Só no Teste: dispara um `contadores.period.released` fictício para os webhooks da aplicação |

Paginação dos lançamentos: do mais novo para o mais antigo; pare quando `page * pageSize >= totals.count`.

## Regras do cliente

- Só sai o que o cliente liberou. Sem período liberado: `200` com lista vazia.
- Lançamentos ocultos nunca saem, nem em `totals`, nem no saldo, nem como contagem.
- Descrição mascarada vem `""`. Com o detalhe "resumo", todas vêm vazias; com "só totais", `results` vem vazio.
- O saldo é a soma dos lançamentos liberados e visíveis, não o saldo do banco.
- Nunca saem: regras do cliente, contagens de ocultos, investimentos, identidade, destinatário fiscal.
- Cada leitura de dados de um cliente fica registrada na Atividade do cliente.

## Erros

| HTTP | `codeDescription` | O que fazer |
|---|---|---|
| `400` | `VALIDATION_ERROR` | Corrija o parâmetro |
| `401` | `CLIENT_DISABLED`, `CLIENT_REVOKED` | A aplicação foi desativada ou excluída; renovar a `apiKey` não resolve |
| `402` | `ACCOUNTING_BILLING_BLOCKED` | Regularize o plano Contadores (só Produção) |
| `402` | `PLAN_ACCEPTANCE_REQUIRED` | O escritório não aceitou o plano mensal até a véspera da data de início; a API de Produção fica suspensa a partir de 15 dias depois da data de início. Um proprietário ou administrador aceita no painel e o acesso volta na hora (só Produção) |
| `403` | `API_KEY_MISSING_OR_INVALID` | Gere outra `apiKey` em `POST /auth` e repita uma vez |
| `403` | `APPLICATION_PRODUCT_FORBIDDEN`, `CONTADORES_NOT_ENABLED`, `ACCOUNT_CLOSED` | Use a aplicação certa ou ative o Contadores |
| `404` | `CLIENT_NOT_FOUND` | Mesma resposta para cliente inexistente, de outro escritório, fora da aplicação, arquivado, revogado ou em revisão |
| `429` | `TOO_MANY_REQUESTS` | 300 req/min por aplicação (mais o limite por IP); espere `Retry-After` |
| `503` | `FISCAL_UNAVAILABLE` | Repita mais tarde |

## Plano e cobrança

O plano Contadores é **R$ 280 por mês do escritório** mais **R$ 4,00 por consentimento ativo** dos clientes no mês, com faixas graduais: 1–1.000 a R$ 4,00; 1.001–3.000 a R$ 3,80; 3.001–5.000 a R$ 3,10; 5.001 em diante a R$ 2,05. O preço menor vale só para os consentimentos daquela faixa. As leituras pela API não geram cobrança por uso, e o Teste não cobra.

Como os consentimentos são contados:

- Um consentimento ativo é um cliente com um banco conectado num mês. Conta uma vez por mês, por mais sincronizações que haja.
- Renovar ou reconectar o mesmo banco no mês não cobra de novo.
- Com erro o mês inteiro não conta: só entra o banco com ao menos uma sincronização com sucesso no mês.
- Cada CNPJ conta separado: 50 filiais, cada uma com o seu banco conectado, contam 50.
- Um cliente que revogou o acesso no meio do mês conta uma vez naquele mês, se teve sincronização com sucesso enquanto o acesso valia.

Exemplos: 124 consentimentos = R$ 280 + 124 × R$ 4,00 = **R$ 776**. 1.500 consentimentos = R$ 280 + 1.000 × R$ 4,00 + 500 × R$ 3,80 = **R$ 6.180**.

A cobrança é no dia 1 (00:00 de Brasília): a mensalidade adiantada mais os consentimentos do mês que fechou. A primeira fatura é proporcional aos dias que faltam no mês. O plano não tem limite de CNPJs.

Escritórios com pacote recebem um aviso por e-mail com a data de início, 30 dias depois do aviso, e aceitam no painel até a véspera. O pacote mensal troca na data de início (os dias já pagos viram crédito); o anual troca na renovação. Sem o aceite, as novas conexões dos clientes param na data de início e a API de Produção responde `402 PLAN_ACCEPTANCE_REQUIRED` a partir de 15 dias depois, até o aceite. Detalhes: https://docs.malvo.io/contadores/overview#plano-e-cobrança.

## Ambiente Teste

Uma aplicação `SANDBOX` lê uma carteira fictícia de 4 clientes (período liberado, sem período, com ocultos e máscara, pausado), igual em todo o dia e com os mesmos campos da produção. O cliente revogado `5a0d0000-0000-4000-8000-000000000404` responde `404`. Nada é gravado, nada vai para a Atividade e não há cobrança. Detalhes: https://docs.malvo.io/contadores/sandbox.

## Webhooks

Eventos novos, só para aplicações Contadores que alcançam o cliente: `contadores.period.released`, `contadores.period.revoked`, `contadores.access.updated`, `contadores.access.paused` e `contadores.access.resumed`. Payload: `event`, `eventId`, `clientId` e, nos de período, `releaseId`, `periodStart`, `periodEnd`; mais `triggeredBy`. Nenhum valor, descrição ou contagem. Ocultar um lançamento não gera evento.

Toda entrega é assinada com `Malvo-Signature: t=..,v1=..` (HMAC-SHA256 de `{t}.{corpo cru}` com o `whsec_` da aplicação). São até 9 tentativas; a última sai cerca de 5 horas depois da primeira. Deduplique por `eventId`. Detalhes: https://docs.malvo.io/contadores/webhooks.

## Credenciais

- Rotacionar o `clientSecret`: o antigo ainda funciona em `POST /auth` por 24 horas.
- Desativar ou excluir a aplicação: as chamadas respondem `401` na hora, mesmo com uma `apiKey` dentro do prazo.

Detalhes: https://docs.malvo.io/contadores/credentials.
