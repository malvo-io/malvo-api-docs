# Webhooks

A Malvo avisa o seu servidor por `POST` JSON quando algo muda num Item. O webhook é o gatilho; a API REST é a fonte da verdade: ao receber um evento, leia o estado atual pela API. Guia completo: https://docs.malvo.io.

## Cadastro

```bash
curl -X POST "https://api.malvo.io/webhooks" \
  -H "X-API-KEY: $MALVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://api.your-app.com/webhooks/malvo", "event": "all", "headers": {"X-Webhook-Token": "<SEU_SEGREDO>"}}'
```

- `event`: um nome da lista abaixo, ou `all` para todos que a aplicação pode assinar.
- `headers`: enviados em toda entrega; nunca voltam nas respostas da API.
- `enabled`: `false` pausa o webhook sem apagar.
- Até 5 webhooks por evento por aplicação (`400 WEBHOOK_LIMIT_REACHED`).
- Um `webhookUrl` em `options` do `POST /connect_token` recebe os eventos daquele Item, além dos webhooks da aplicação.

Referência das rotas: [`endpoints/webhooks.md`](endpoints/webhooks.md).

## Corpo da entrega

```json
{
  "event": "item/updated",
  "eventId": "6c3e1f0a-2b7d-4e9a-8c51-3d2f4a6b7c8d",
  "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "clientUserId": "user-123",
  "triggeredBy": "SYNC"
}
```

- Sempre vêm `event` e `eventId`; `itemId` vem nos eventos de Item.
- `triggeredBy`: `USER`, `CLIENT`, `SYNC` ou `INTERNAL` (no Contadores, também `API`).
- `transactions/created` e `transactions/updated` trazem `transactionsCount`.
- Novos campos e novos eventos podem chegar: ignore o que você não conhece.

## Eventos enviados

| Evento | Quando |
|---|---|
| `item/created` | Primeira sincronização com sucesso de um Item novo |
| `item/updated` | Sincronização terminou com sucesso |
| `item/error` | Sincronização terminou com erro |
| `item/deleted` | Item apagado (consentimento revogado) |
| `item/waiting_user_input` | O banco pede um dado do usuário (MFA) |
| `item/waiting_user_action` | O usuário precisa agir no banco |
| `item/login_succeeded` | Login no banco aceito, antes do fim da sincronização |
| `transactions/created`, `transactions/updated`, `transactions/deleted` | Lançamentos novos, alterados ou removidos |
| `connector/status_updated` | Mudou a situação de um conector |
| `account_verification.completed`, `account_alert.triggered` | Verificação de conta e alertas de saldo, quando o módulo está ligado para a aplicação |
| `contadores.*` | Só para aplicações Contadores. Veja [`contadores.md`](contadores.md#webhooks) |

Os eventos de pagamento (`payment_intent/*`, `scheduled_payment/*`, `automatic_pix_payment/*`, `smart_transfer_*`, `payment_request/updated`, `boleto/updated`) são aceitos no cadastro por compatibilidade, mas **nunca são enviados**: a Malvo não inicia pagamentos.

Os dois produtos não se misturam. Uma aplicação Contadores só assina eventos `contadores.*`. Uma aplicação de Open Finance não recebe os eventos de acesso e de escrita do Contadores (períodos, convites, clientes e exportações).

## Assinatura `Malvo-Signature`

```http
Malvo-Signature: t=1765987200,v1=5d41402abc4b2a76b9719d911017c592...
```

1. Separe `t` (segundos Unix) e cada `v1` do header. Durante uma rotação do segredo podem vir dois `v1`: aceite se qualquer um bater.
2. Calcule HMAC-SHA256 de `{t}.{corpo cru}` com o signing secret da aplicação, em hex minúsculo.
3. Use os bytes exatos do corpo recebido. Nunca faça `JSON.parse` e depois `JSON.stringify`.
4. Compare em tempo constante.
5. Recuse se `t` estiver a mais de 5 minutos do seu relógio (replay).
6. Só depois aplique o efeito, e deduplique por `eventId`.

### Node (Express)

```js
import crypto from "node:crypto";
import express from "express";

function verifyMalvoSignature(rawBody, header, secret, toleranceSec = 300) {
  const parts = String(header || "").split(",").map((p) => p.trim().split("="));
  const t = Number(parts.find(([k]) => k === "t")?.[1]);
  const signatures = parts.filter(([k]) => k === "v1").map(([, v]) => v.toLowerCase());
  if (!t || signatures.length === 0) return false;
  if (Math.abs(Math.floor(Date.now() / 1000) - t) > toleranceSec) return false;
  const expected = crypto.createHmac("sha256", secret).update(`${t}.`).update(rawBody).digest("hex");
  return signatures.some(
    (sig) => sig.length === expected.length && crypto.timingSafeEqual(Buffer.from(sig), Buffer.from(expected)),
  );
}

const app = express();

app.post("/webhooks/malvo", express.raw({ type: "application/json" }), (req, res) => {
  if (!verifyMalvoSignature(req.body, req.get("Malvo-Signature"), process.env.MALVO_WEBHOOK_SECRET)) {
    return res.sendStatus(400);
  }
  const event = JSON.parse(req.body.toString("utf8"));
  res.sendStatus(200); // responda rápido; deduplique por event.eventId
  // ... depois, leia o estado atual pela API
});
```

### Python

```python
import hashlib, hmac, time

def verify_malvo_signature(raw_body: bytes, header: str, secret: str, tolerance: int = 300) -> bool:
    pairs = [p.strip().split("=", 1) for p in (header or "").split(",") if "=" in p]
    t = next((v for k, v in pairs if k == "t"), "")
    signatures = [v.lower() for k, v in pairs if k == "v1"]
    if not t.isdigit() or not signatures or abs(int(time.time()) - int(t)) > tolerance:
        return False
    expected = hmac.new(secret.encode(), f"{t}.".encode() + raw_body, hashlib.sha256).hexdigest()
    return any(hmac.compare_digest(sig, expected) for sig in signatures)
```

## Reentregas

- Uma entrega vale quando o seu servidor responde `2xx`. Responda rápido e processe depois.
- Sem `2xx`, a Malvo tenta de novo: até 9 tentativas, a última cerca de 5 horas depois da primeira. `item/login_succeeded` tem até 3 tentativas, com segundos entre elas.
- Toda reentrega leva o mesmo `eventId`. Deduplique por ele.
- A ordem de chegada não é garantida. Leia o estado pela API em vez de confiar na ordem dos eventos.
