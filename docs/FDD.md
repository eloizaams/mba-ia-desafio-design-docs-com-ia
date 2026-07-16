# FDD — Sistema de Webhooks de Notificação de Pedidos

> Especificação de implementação. O racional das decisões está nos [ADRs](adrs/README.md); a proposta arquitetural, no [RFC](RFC.md); requisitos de produto, no [PRD](PRD.md).

## Contexto e motivação técnica

O OMS precisa notificar clientes B2B via HTTP quando o status de um pedido muda, com latência <10s ([09:02] Marcos), sem acoplar a entrega à transação de mudança de status ([09:04] Bruno). A solução aprovada: outbox transacional no MySQL + worker de entrega em processo separado + retry/DLQ + HMAC ([RFC](RFC.md)). Este documento detalha como construir isso sobre a codebase existente (Node.js + TypeScript, Express, Prisma/MySQL).

## Objetivos técnicos

1. Evento registrado atomicamente com a mudança de status: 0% de divergência entre `order_status_history` e `webhook_outbox` (mesma transação).
2. Detecção de evento pendente em ≤2s (polling — [09:09] Diego) e entrega total <10s para destino saudável ([09:02] Marcos).
3. Nenhuma perda silenciosa: evento termina como `DELIVERED` ou como linha na DLQ, nunca some.
4. Requisição verificável pelo cliente: assinatura HMAC-SHA256 + headers de correlação ([09:20] Sofia, [09:44] Diego).
5. Zero regressão nos módulos existentes: mudanças no código atual limitadas ao ponto de integração descrito abaixo.

## Escopo e exclusões

**Incluso**: tabelas outbox/DLQ/configuração/entregas, worker (`src/worker.ts` — proposto), módulo `src/modules/webhooks/` (proposto) com CRUD + deliveries + rotate-secret + replay admin, assinatura HMAC, integração no `changeStatus`.

**Excluído** (decidido na reunião — não implementar): e-mail de alerta de falhas ([09:37] Larissa), rate limiting de saída ([09:39] Larissa), dashboard visual ([09:40] Larissa), arquivamento de linhas entregues ([09:08] Diego), múltiplos workers/particionamento ([09:13] Diego), webhooks inbound ([09:02] Marcos).

## Modelo de dados (proposta — nenhuma dessas tabelas existe em `prisma/schema.prisma`)

Convenções herdadas do schema existente: PK `uuid()` em `@db.Char(36)`, nomes de tabela snake_case via `@@map`, índices explícitos, timestamps `createdAt`/`updatedAt`.

```prisma
// PROPOSTA de modelos novos (a criar em prisma/schema.prisma)

enum WebhookOutboxStatus {
  PENDING      // aguardando processamento          [09:08] Diego: "pendente,
  PROCESSING   // em tentativa de envio              processando, falhou, entregue"
  FAILED       // aguardando próximo retry
  DELIVERED    // entregue com sucesso
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)      // https obrigatório (validação Zod)
  secret                  String    @db.VarChar(255)       // gerada por nós na criação
  previousSecret          String?   @db.VarChar(255)       // rotação: antiga válida por 24h
  previousSecretExpiresAt DateTime?                        // fim do grace period
  statuses                Json                             // filtro: lista de OrderStatus assinados
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  @@index([customerId])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id                String              @id @default(uuid()) @db.Char(36) // = X-Event-Id
  webhookEndpointId String              @db.Char(36)
  orderId           String              @db.Char(36)
  eventType         String              @db.VarChar(64)     // "order.status_changed"
  payload           Json                                    // snapshot renderizado (ADR-007)
  status            WebhookOutboxStatus @default(PENDING)
  attempts          Int                 @default(0)         // teto: 5 (ADR-003)
  nextAttemptAt     DateTime            @default(now())     // agenda do backoff
  lastErrorCode     String?             @db.VarChar(64)     // ex.: WEBHOOK_DELIVERY_TIMEOUT
  createdAt         DateTime            @default(now())
  deliveredAt       DateTime?

  @@index([status, nextAttemptAt])   // leitura do worker
  @@index([createdAt])               // [09:08] Diego: índices em status e created_at
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id                String   @id @default(uuid()) @db.Char(36)
  webhookOutboxId   String   @db.Char(36)
  webhookEndpointId String   @db.Char(36)
  attempt           Int
  success           Boolean
  responseStatus    Int?                          // null em timeout/erro de rede
  responseBody      String?  @db.Text             // truncado (ver Resiliência)
  durationMs        Int
  createdAt         DateTime @default(now())

  @@index([webhookEndpointId, createdAt])         // GET /webhooks/:id/deliveries
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id                String   @id @default(uuid()) @db.Char(36)
  webhookOutboxId   String   @db.Char(36)         // referência ao evento original
  webhookEndpointId String   @db.Char(36)
  payload           Json                          // cópia do snapshot
  failureReason     String   @db.VarChar(500)     // [09:18] Diego: payload, motivo, timestamp
  failedAt          DateTime @default(now())
  replayedAt        DateTime?
  replayedById      String?  @db.Char(36)         // auditoria do replay ([09:36] Sofia)

  @@index([failedAt])
  @@map("webhook_dead_letter")
}
```

`WebhookDelivery` materializa o requisito do histórico de entregas ("sucesso/falha, payload, response, tempo de resposta" — [09:34] Marcos); é proposta nossa de modelagem, pois a reunião fixou o requisito e não a tabela.

## Fluxos detalhados

### 1. Criação do evento na outbox (dentro da transação de status)

```mermaid
sequenceDiagram
    participant C as Controller (orders)
    participant S as OrderService.changeStatus
    participant TX as prisma.$transaction
    participant W as publishWebhookEvent (novo)
    C->>S: PATCH status (toStatus, reason)
    S->>TX: abre transação
    TX->>TX: valida canTransition / debita ou repõe estoque
    TX->>TX: UPDATE orders / INSERT order_status_history
    S->>W: publishWebhookEvent(tx, order, from, to)
    W->>W: busca webhook_endpoints ativos do customer<br/>cujo filtro statuses contém "to"
    alt nenhum endpoint interessado
        W-->>S: não insere nada ([09:34] Bruno)
    else para cada endpoint interessado
        W->>W: renderiza payload (snapshot) e valida ≤64KB
        W->>TX: INSERT webhook_outbox (PENDING, uuid=event_id)
    end
    TX-->>S: commit (status + history + outbox atômicos)
    Note over TX: falha na outbox ⇒ rollback de tudo<br/>([09:40] Bruno)
```

`publishWebhookEvent(tx, order, fromStatus, toStatus)` é função pura que recebe o `Prisma.TransactionClient` da transação corrente — sem injetar repository no `OrderService` ([09:41] Bruno/Diego).

### 2. Processamento pelo worker (polling)

Loop a cada 2s ([09:09] Diego), single-worker ([09:12] Diego):

1. `SELECT ... WHERE status IN (PENDING, FAILED) AND nextAttemptAt <= now() ORDER BY createdAt ASC LIMIT <batch pequeno>` ([09:08] Diego); marca o lote como `PROCESSING`.
2. Para cada evento: monta headers (tabela abaixo), assina o corpo com HMAC-SHA256 usando a secret vigente do endpoint (e também a `previousSecret` se dentro do grace — o cliente valida com qualquer uma), faz `POST url` com timeout de 10s ([09:42] Diego).
3. Grava uma linha em `webhook_deliveries` com resultado, HTTP status e `durationMs`.
4. Resposta 2xx ⇒ `DELIVERED` + `deliveredAt`. Qualquer outra resposta, timeout ou erro de rede ⇒ fluxo de retry.

### 3. Retry com backoff

Falha em tentativa `n` (1-indexada): se `n < 5`, `status = FAILED`, `attempts = n`, `nextAttemptAt = now() + intervalo[n]` com `intervalo = [1min, 5min, 30min, 2h, 12h]` ([09:17] Diego). O worker só re-seleciona quando `nextAttemptAt` vence — nenhum scheduler adicional.

### 4. DLQ e replay manual

```mermaid
sequenceDiagram
    participant WK as Worker
    participant DLQ as webhook_dead_letter
    participant A as Admin (role ADMIN)
    participant OB as webhook_outbox
    WK->>WK: 5ª tentativa falhou ([09:15] Diego)
    WK->>DLQ: INSERT (payload, failureReason, failedAt)
    WK->>OB: evento original → status terminal (não re-selecionável)
    A->>DLQ: POST /admin/webhooks/dead-letter/:id/replay
    DLQ->>OB: reinsere como PENDING, attempts=0 ([09:18] Diego)
    DLQ->>DLQ: marca replayedAt/replayedById (auditoria [09:36] Sofia)
    Note over A: log de auditoria com o usuário do JWT
```

O replay reinicia o ciclo de entrega; o cliente pode receber duplicata — coberto pela semântica at-least-once ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).

## Contratos públicos

Todas as rotas sob `/api/v1` (montagem em `src/routes/index.ts`), autenticadas com JWT bearer (`src/middlewares/auth.middleware.ts`). CRUD aceita qualquer role autenticada ([09:37] Sofia); replay exige `ADMIN` ([09:36] Larissa). Erros seguem o envelope `{ "error": { "code", "message", "details?" } }` do `src/middlewares/error.middleware.ts`.

### 1. `POST /api/v1/webhooks` — cadastrar webhook ([09:31] Marcos)

Request:

```json
{
  "customerId": "9f8a2c4e-1b3d-4a5f-8c7e-2d1f0a9b8c7d",
  "url": "https://integracao.atlas.com.br/oms/webhook",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created` — a secret é gerada por nós e **devolvida apenas na criação** ([09:31] Marcos):

```json
{
  "id": "3e7b9d21-6a4c-4f0e-9b2a-5c8d7e6f1a2b",
  "customerId": "9f8a2c4e-1b3d-4a5f-8c7e-2d1f0a9b8c7d",
  "url": "https://integracao.atlas.com.br/oms/webhook",
  "statuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_9tK2mQ7xP4vN8rL5jH3fD6sA1zC0bY9e",
  "createdAt": "2025-11-06T12:00:00.000Z"
}
```

Erros: `400 WEBHOOK_INVALID_URL` (url não-https — [09:23] Sofia), `400 VALIDATION_ERROR` (Zod), `400 WEBHOOK_INVALID_STATUS_FILTER`, `404 NOT_FOUND` (customer inexistente), `401 UNAUTHORIZED`.

### 2. `GET /api/v1/webhooks?customerId=...` — listar webhooks do customer ([09:33] Bruno)

Response `200 OK` (a secret nunca reaparece na listagem):

```json
{
  "data": [
    {
      "id": "3e7b9d21-6a4c-4f0e-9b2a-5c8d7e6f1a2b",
      "customerId": "9f8a2c4e-1b3d-4a5f-8c7e-2d1f0a9b8c7d",
      "url": "https://integracao.atlas.com.br/oms/webhook",
      "statuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2025-11-06T12:00:00.000Z"
    }
  ]
}
```

### 3. `PATCH /api/v1/webhooks/:id` — editar ([09:33] Bruno)

Request (campos opcionais):

```json
{ "url": "https://nova.atlas.com.br/webhook", "statuses": ["PAID", "SHIPPED", "DELIVERED"], "active": false }
```

Response `200 OK` com o recurso atualizado (sem secret). Erros: `404 WEBHOOK_NOT_FOUND`, `400 WEBHOOK_INVALID_URL`, `400 WEBHOOK_INVALID_STATUS_FILTER`.

### 4. `DELETE /api/v1/webhooks/:id` — remover ([09:33] Bruno)

Response `204 No Content`. Erros: `404 WEBHOOK_NOT_FOUND`.

### 5. `GET /api/v1/webhooks/:id/deliveries` — histórico de entregas ([09:34] Marcos)

Últimos 100 envios: sucesso/falha, payload, response, tempo de resposta.

Response `200 OK`:

```json
{
  "data": [
    {
      "eventId": "b4c8e2f6-0a1d-4e3b-9c5f-7d2a8b6e4f0c",
      "attempt": 2,
      "success": true,
      "responseStatus": 200,
      "responseBody": "{\"ok\":true}",
      "durationMs": 340,
      "payload": { "event_type": "order.status_changed", "to_status": "SHIPPED" },
      "createdAt": "2025-11-06T14:03:12.000Z"
    }
  ]
}
```

### 6. `POST /api/v1/webhooks/:id/rotate-secret` — rotacionar secret ([09:21] Sofia)

Gera nova secret; a antiga permanece válida por 24h (grace period) e depois expira.

Response `200 OK`:

```json
{
  "id": "3e7b9d21-6a4c-4f0e-9b2a-5c8d7e6f1a2b",
  "secret": "whsec_5rW8nB2kJ6mT0qX4vZ7cP1gF9dS3hL6a",
  "previousSecretExpiresAt": "2025-11-07T12:00:00.000Z"
}
```

Erros: `404 WEBHOOK_NOT_FOUND`.

### 7. `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — reprocessar DLQ ([09:18][09:35] Diego)

Requer role `ADMIN` via `requireRole` ([09:36] Larissa); registra quem executou ([09:36] Sofia).

Response `202 Accepted`:

```json
{ "deadLetterId": "77aa1b2c-3d4e-5f60-8899-aabbccddeeff", "requeuedEventId": "b4c8e2f6-0a1d-4e3b-9c5f-7d2a8b6e4f0c", "status": "PENDING" }
```

Erros: `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`, `403 FORBIDDEN` (role insuficiente), `409 WEBHOOK_ALREADY_REPLAYED`.

### Requisição enviada ao cliente (contrato de saída)

Headers ([09:44] Diego/Sofia):

| Header | Conteúdo |
| --- | --- |
| `X-Event-Id` | UUID do evento (gerado na inserção na outbox) — chave de dedup |
| `X-Signature` | HMAC-SHA256 (hex) do corpo, com a secret do endpoint |
| `X-Timestamp` | Timestamp do envio (detecção de replay attack pelo cliente) |
| `X-Webhook-Id` | Id do endpoint de webhook (cliente com vários cadastros identifica qual caiu) |
| `Content-Type` | `application/json` |

Body ([09:43] Diego — enxuto, sem items; detalhes via `GET /orders/:id`):

```json
{
  "event_id": "b4c8e2f6-0a1d-4e3b-9c5f-7d2a8b6e4f0c",
  "event_type": "order.status_changed",
  "timestamp": "2025-11-06T14:01:57.000Z",
  "order_id": "1a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
  "order_number": "ORD-000042",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "9f8a2c4e-1b3d-4a5f-8c7e-2d1f0a9b8c7d",
  "total_cents": 1099000
}
```

Resposta esperada do cliente: qualquer `2xx` em ≤10s = sucesso; o corpo da resposta é armazenado (truncado) no histórico de entregas.

## Matriz de erros

Códigos com prefixo `WEBHOOK_` ([09:29] Larissa), implementados como subclasses de `AppError` (`src/shared/errors/app-error.ts`) no padrão de `src/shared/errors/http-errors.ts`; o `error.middleware.ts` os serializa sem alteração ([09:29] Bruno).

| Código | HTTP | Classe base sugerida | Quando ocorre | Âncora |
| --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | `NotFoundError` | Webhook id inexistente em GET/PATCH/DELETE/rotate | [09:28] Bruno |
| `WEBHOOK_INVALID_URL` | 400 | `ValidationError` | URL malformada ou não-`https` | [09:28] Bruno, [09:23] Sofia |
| `WEBHOOK_SECRET_REQUIRED` | 400 | `ValidationError` | Operação de assinatura sem secret vigente (estado inválido do cadastro) | [09:28] Bruno |
| `WEBHOOK_INVALID_STATUS_FILTER` | 400 | `ValidationError` | `statuses` com valor fora do enum `OrderStatus` (`src/modules/orders/order.status.ts`) | derivado do código |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | `UnprocessableEntityError` | Payload renderizado >64KB — erra, não trunca | [09:23] Sofia, [09:24] Diego/Larissa |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `NotFoundError` | Replay de id inexistente na DLQ | [09:18] Diego |
| `WEBHOOK_ALREADY_REPLAYED` | 409 | `ConflictError` | Replay repetido da mesma linha da DLQ | derivado (proteção de idempotência do admin) |
| `WEBHOOK_DELIVERY_TIMEOUT` | — (interno, `lastErrorCode`) | — | Cliente não respondeu em 10s; agenda retry | [09:42] Diego |
| `WEBHOOK_DELIVERY_FAILED` | — (interno, `lastErrorCode`) | — | Resposta não-2xx ou erro de rede; agenda retry | [09:14] Larissa (contexto de retry) |
| `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` | — (interno, `failureReason`) | — | 5ª tentativa falhou; evento movido à DLQ | [09:15] Diego |

## Estratégias de resiliência

- **Timeout**: 10s por tentativa de POST ([09:42] Diego) — cliente lento é tratado como falha e entra no retry.
- **Retry**: backoff exponencial 1m/5m/30m/2h/12h, 5 tentativas, ~15h de cobertura ([09:17] Diego); agenda via `nextAttemptAt`, sem scheduler externo.
- **Fallback (falha permanente)**: DLQ persistida com payload e motivo; recuperação por replay manual admin ([09:18] Diego). Sem alerta automático nesta fase ([09:37] Larissa).
- **Idempotência**: at-least-once; duplicata é comportamento esperado e o cliente deduplica por `X-Event-Id` ([09:25] Diego). O replay do admin é protegido por `WEBHOOK_ALREADY_REPLAYED`.
- **Limites**: payload máx. 64KB (erro `WEBHOOK_PAYLOAD_TOO_LARGE`, sem truncamento — [09:24] Larissa); `responseBody` armazenado truncado (proposta: 4KB) para a tabela de deliveries não inflar.
- **Isolamento**: worker fora do processo da API — reinício da API não interrompe entregas ([09:11] Diego); crash do worker no meio de um batch deixa eventos em `PROCESSING`, que voltam a ser elegíveis após um lease-timeout (proposta: re-selecionar `PROCESSING` mais antigos que 60s), preservando at-least-once.

## Observabilidade

Sem stack nova ([09:29] Bruno): tudo via Pino (`src/shared/logger/index.ts`) e métricas derivadas de logs/consultas.

- **Logs estruturados** (worker cria child logger por evento, espelhando o padrão do `request-logger.middleware.ts`): campos `eventId`, `webhookId`, `orderId`, `attempt`, `durationMs`, `responseStatus`. Eventos-chave: `webhook.enqueued`, `webhook.delivered`, `webhook.retry_scheduled`, `webhook.dead_lettered`, `webhook.replayed` (este com o usuário admin — auditoria [09:36] Sofia).
- **Métricas** (derivadas da outbox/deliveries; expostas via consulta ou agregador de logs): profundidade da fila (`COUNT status=PENDING`), idade do evento pendente mais antigo (alerta de worker parado), taxa de sucesso por endpoint, p95 de `durationMs`, tamanho da DLQ, distribuição de tentativas por entrega.
- **Tracing/correlação**: `X-Event-Id` é a chave ponta a ponta — aparece no log da inserção (request id da API), nos logs do worker, no histórico de deliveries e no sistema do cliente. Suporte investiga um evento com um único identificador.

## Integração com o sistema existente

| Arquivo real | Integração |
| --- | --- |
| `src/modules/orders/order.service.ts` | **Única alteração em código existente.** Dentro da transação de `changeStatus` — após `tx.order.update` e `tx.orderStatusHistory.create` — chamar `publishWebhookEvent(tx, order, from, to)`, que insere na outbox usando o mesmo `Prisma.TransactionClient`. Falha na inserção ⇒ rollback de toda a transição ([09:40–09:41] Bruno/Diego) |
| `src/modules/orders/order.status.ts` | Fonte dos status válidos: o filtro `statuses` do webhook e o payload (`from_status`/`to_status`) usam o mesmo enum `OrderStatus` da máquina de transições; o schema Zod do filtro valida contra ele |
| `src/shared/errors/app-error.ts` + `src/shared/errors/http-errors.ts` | Erros `WEBHOOK_*` como novas subclasses no padrão existente (`AppError(message, statusCode, code, details)`), análogas a `InsufficientStockError`/`InvalidStatusTransitionError` ([09:28] Bruno) |
| `src/middlewares/error.middleware.ts` | Nenhuma alteração: já converte `AppError` (e Zod/Prisma) no envelope `{ error: { code, message, details? } }` — pega os erros novos automaticamente ([09:29] Bruno) |
| `src/middlewares/auth.middleware.ts` | Rotas do módulo usam `authenticate` + `requireRole('ADMIN')` no replay da DLQ ([09:36] Larissa); CRUD com autenticação simples ([09:37] Sofia) |
| `src/middlewares/validate.middleware.ts` + padrão `*.schemas.ts` | Schemas Zod do módulo (`webhook.schemas.ts` — proposto) validam `https` ([09:23] Sofia), filtro de status e payloads de entrada, no mesmo pipeline dos outros módulos |
| `src/shared/logger/index.ts` | Worker e módulo usam o Pino existente; nenhum logger novo ([09:29] Bruno) |
| `src/app.ts` + `src/routes/index.ts` | `webhook.controller` entra no `buildControllers` (DI manual) e o router do módulo é montado sob `/api/v1`, como os cinco módulos atuais |
| `src/server.ts` | Referência para a nova entry `src/worker.ts` (proposto): mesmo padrão de bootstrap/env/shutdown, sem HTTP listener; script `npm run worker` ([09:11] Larissa) |
| `prisma/schema.prisma` | Recebe os 4 modelos novos (seção Modelo de dados) via `prisma migrate dev`, seguindo as convenções de PK UUID `Char(36)` e `@@map` snake_case ([09:51] Larissa) |

## Dependências e compatibilidade

- **Nenhuma biblioteca nova obrigatória**: HMAC-SHA256 via `node:crypto`; HTTP client via `fetch` nativo do Node. Prisma, Express, Zod e Pino já presentes.
- **Migration**: uma migration Prisma cria as 4 tabelas; aditiva, sem tocar em tabelas existentes — deploy sem downtime.
- **Ambiente**: worker usa a mesma `DATABASE_URL` (instância própria de `PrismaClient` — [09:30] Bruno); novo script `worker` no `package.json` (proposto).
- **Compatibilidade de API**: rotas novas apenas; nenhum contrato existente muda. Ordering garantido só por pedido com worker único — limitação documentada ([09:13] Larissa).

## Critérios de aceite técnicos

- [ ] Transição de status com webhook cadastrado no status-alvo gera linha `PENDING` na outbox **na mesma transação** (rollback do status ⇒ nenhuma linha).
- [ ] Transição para status que nenhum webhook do customer escuta não insere linha ([09:34] Bruno).
- [ ] Evento pendente é detectado em ≤2s e entregue com POST assinado; `X-Signature` confere com HMAC-SHA256 do corpo usando a secret do endpoint.
- [ ] Durante grace de rotação (24h), assinaturas com a secret antiga continuam verificáveis; após expirar, não.
- [ ] Falhas seguem exatamente 1m/5m/30m/2h/12h e, na 5ª falha, o evento aparece na DLQ com motivo e some da fila ativa.
- [ ] Replay admin: exige `ADMIN` (403 caso contrário), reenfileira como `PENDING`, loga o usuário executor e recusa replay duplicado (409).
- [ ] `GET /webhooks/:id/deliveries` retorna os últimos 100 envios com sucesso/falha, response e `durationMs` ([09:34] Marcos).
- [ ] Cadastro com URL `http://` retorna `400 WEBHOOK_INVALID_URL`; payload >64KB gera `WEBHOOK_PAYLOAD_TOO_LARGE` e não envia ([09:23–09:24]).
- [ ] Suite existente (`npm test`) permanece verde; nenhum arquivo fora do ponto de integração é modificado.

## Riscos e mitigação (implementação)

| Risco | Mitigação |
| --- | --- |
| Crash do worker no meio do batch deixa eventos presos em `PROCESSING` | Lease-timeout: re-selecionar `PROCESSING` antigos (>60s); duplicata eventual coberta por at-least-once ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) |
| Acúmulo na outbox com worker parado ou cliente em massa falhando | Métrica de profundidade/idade da fila + índice `(status, nextAttemptAt)` para leitura barata ([09:08] Diego); arquivamento é questão em aberto do [RFC](RFC.md) |
| Inserção na outbox aumenta a latência da transação de status | Inserção é INSERT simples com payload ≤64KB; medir p95 do `changeStatus` antes/depois na revisão |
| Secret em log (caso real já ocorrido — [09:22] Diego) | Secret aparece uma única vez (criação/rotação); nunca logada; revisão de segurança da Sofia antes do deploy ([09:46] Sofia) |
| Vazamento de dados no payload para endpoint errado | HTTPS obrigatório + payload enxuto sem items ([09:43] Diego) + assinatura por endpoint |
