# RFC — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Autora | Larissa (Tech Lead) |
| Revisores | Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. de Segurança) |
| Status | Em revisão |
| Data | Reunião técnica de quinta-feira, 09:00 (`TRANSCRICAO.md`) |
| Documentos relacionados | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) |

## TL;DR

Clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) precisam ser notificados em até 10 segundos quando o status de seus pedidos muda; hoje fazem polling em `GET /orders`, caro e lento, e há risco de churn ([09:00–09:02] Marcos). Propomos webhooks outbound baseados em **padrão Outbox no MySQL existente**: o evento é gravado na mesma transação que muda o status do pedido, e um **worker em processo separado** o entrega por polling de 2s, com **retry exponencial + DLQ**, assinatura **HMAC-SHA256 por endpoint** e garantia **at-least-once**. Nenhuma infraestrutura nova; reuso integral dos padrões do projeto. Pontos que pedem atenção dos revisores: as quatro questões em aberto ao final.

## Contexto e problema

O OMS não possui hoje nenhum mecanismo de notificação externa, eventos, filas ou webhooks — os clientes descobrem mudanças de status consultando `GET /orders` repetidamente, o que "deixando a integração lenta e cara" e motivou pedido formal de três clientes, com a Atlas condicionando a permanência à entrega até o fim do trimestre ([09:00] Marcos). Para os clientes, "tempo real" é qualquer latência abaixo de 10 segundos ([09:02] Marcos). O escopo é apenas outbound: nós notificamos os clientes, nunca o contrário ([09:02] Marcos/Sofia).

A restrição técnica central: a mudança de status (`OrderService.changeStatus`, em `src/modules/orders/order.service.ts`) já executa uma transação pesada — atualiza o pedido, insere histórico e ajusta estoque. A notificação não pode nem travar essa transação nem se dessincronizar dela ([09:04] Bruno).

## Proposta técnica

```mermaid
flowchart LR
    subgraph API["API (processo existente)"]
        CS["OrderService.changeStatus\n(transação MySQL)"]
    end
    subgraph DB["MySQL existente"]
        OB[("webhook_outbox")]
        DLQ[("webhook_dead_letter")]
        CFG[("config de webhooks\n(url, secret, filtros)")]
    end
    subgraph WK["Worker (processo novo — src/worker.ts, proposto)"]
        POLL["polling 2s → batch\n+ retry backoff"]
    end
    CLI["Endpoint HTTPS do cliente"]

    CS -- "mesma transação:\ninsere evento (snapshot)" --> OB
    POLL -- "lê pendentes" --> OB
    POLL -- "POST assinado\n(HMAC, X-Event-Id)" --> CLI
    POLL -- "5 falhas" --> DLQ
    CFG -. "filtro de status\nna inserção" .-> CS
    DLQ -- "replay manual (ADMIN)" --> OB
```

1. **Origem do evento — Outbox transacional** ([ADR-001](adrs/ADR-001-padrao-outbox-no-mysql.md)): quando `changeStatus` commita, a mesma transação insere em `webhook_outbox` o evento `order.status_changed` com payload já renderizado (snapshot do momento da transição — [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md)). Commit e evento são atômicos: sem evento fantasma, sem status não notificado ([09:06] Diego, [09:40–09:41] Bruno/Diego). O filtro por status assinado pelo cliente é aplicado **na inserção**: se nenhum webhook do customer escuta aquele status, a linha nem é criada ([09:34] Bruno).

2. **Entrega — Worker separado em polling** ([ADR-002](adrs/ADR-002-worker-processo-separado-em-polling.md)): processo próprio (`src/worker.ts` — proposto; mesmo repo e stack, `PrismaClient` próprio) lê pendentes a cada 2s em batch pequeno e faz o POST no endpoint do cliente com timeout de 10s. Latência de detecção ≤2s, confortável para o teto de 10s ([09:09–09:10] Diego/Marcos). Single-worker nesta fase: ordering garantido apenas por pedido, documentado como limitação conhecida ([09:13] Larissa).

3. **Falhas — Retry exponencial + DLQ** ([ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)): 5 tentativas (1m/5m/30m/2h/12h, ~15h de cobertura); depois disso o evento vai para `webhook_dead_letter` com motivo e timestamp, reprocessável manualmente por endpoint admin (role `ADMIN`, auditado) ([09:15–09:18] Diego, [09:36] Sofia).

4. **Segurança — HMAC por endpoint** ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)): corpo assinado com HMAC-SHA256 e secret única por endpoint, rotacionável com grace de 24h; URLs apenas `https`; limite de payload de 64KB ([09:19–09:24] Sofia/Diego).

5. **Semântica — At-least-once** ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)): duplicatas são possíveis e esperadas; o cliente deduplica pelo header `X-Event-Id` (UUID gerado na inserção na outbox) ([09:24–09:26] Diego).

6. **Forma do código — Reuso integral** ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md)): novo módulo `src/modules/webhooks/` no padrão controller/service/repository/routes/schemas; erros `WEBHOOK_*` como subclasses de `AppError`; Pino, error middleware e `requireRole` sem alteração ([09:27–09:30] Bruno/Larissa). CRUD de configuração de webhooks (criar com secret gerada, listar, editar, remover, histórico de entregas) autenticado com JWT normal; `customer_id` vem do body/path, não do token ([09:31–09:34] Marcos/Bruno/Larissa).

Estimativa: **3 sprints**, incluindo a revisão de segurança da Sofia (≥2 dias úteis para HMAC e geração de secret) ([09:46–09:47] Larissa/Sofia).

## Alternativas consideradas

| Alternativa | Trade-off que motivou o descarte |
| --- | --- |
| **Disparo síncrono dentro do `changeStatus`** | Cliente lento travaria mudanças de status de outros pedidos (a transação já é pesada); destino fora do ar não tem resposta boa — rollback do status é inaceitável ([09:04] Bruno; [09:06] Diego: "fora de questão") |
| **Redis Streams / fila dedicada** | Resolveria o desacoplamento, mas exige subir e operar infra nova — overengineering para um time pequeno quando o outbox no MySQL existente resolve ([09:07] Larissa/Diego) |
| **Trigger de banco para reatividade** | Trigger MySQL só executa SQL, não notifica processo externo; o improviso necessário "fica esquisito", e polling de 2s já atende <10s ([09:09] Bruno/Diego) |
| **Exactly-once** | Exigiria coordenação dos dois lados e muito mais complexidade; at-least-once + `X-Event-Id` é o padrão de mercado (Stripe, GitHub) ([09:25] Diego) |
| **Secret global da plataforma** | "Se vaza uma, vaza tudo" — já houve vazamento real de secret por cliente ([09:21] Sofia, [09:22] Diego) |

## Questões em aberto

1. **Rate limiting de envio**: cliente com 50 pedidos mudando de status em um minuto recebe 50 chamadas. Decisão: observar em produção e implementar se virar problema ([09:38–09:39] Diego/Larissa).
2. **Escala para múltiplos workers**: perde a garantia de ordering por pedido; particionamento por `order_id` ou lock pessimista são caminhos possíveis, adiados ([09:13] Diego).
3. **Endurecimento de roles no CRUD**: hoje qualquer role autenticada gerencia webhooks; pode ser restringido "mais pra frente" ([09:36–09:37] Marcos/Sofia).
4. **Arquivamento da outbox**: linhas entregues serão arquivadas (~30 dias), mas a política ficou fora do escopo desta feature ([09:08] Diego).

## Impacto e riscos

- **Para os clientes**: passam de polling para push; precisam expor endpoint HTTPS, verificar HMAC e deduplicar por `X-Event-Id` — responsabilidades que o PM documentará no portal de desenvolvedor ([09:26] Marcos, [09:40] Marcos).
- **Para o sistema**: a transação de `changeStatus` ganha uma escrita adicional; um processo novo (worker) entra na operação; duas a quatro tabelas novas no MySQL. Nenhuma mudança de infraestrutura.
- **Riscos principais**: crescimento da outbox sem arquivamento definido (questão em aberto 4); recuperação de falha permanente depende de replay manual (sem alerta automático — e-mail ficou para fase futura, [09:37] Larissa); janela de retry de ~15h significa que eventos podem chegar muito atrasados após instabilidade longa ([09:17] Marcos considerou aceitável). Detalhamento de riscos de produto no [PRD](PRD.md); riscos de implementação no [FDD](FDD.md).

## Decisões relacionadas

| ADR | Decisão |
| --- | --- |
| [ADR-001](adrs/ADR-001-padrao-outbox-no-mysql.md) | Padrão Outbox no MySQL, evento na mesma transação |
| [ADR-002](adrs/ADR-002-worker-processo-separado-em-polling.md) | Worker em processo separado, polling 2s |
| [ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) | Retry 5× com backoff exponencial + DLQ separada |
| [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256, secret por endpoint, rotação com grace 24h |
| [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | At-least-once com dedup via `X-Event-Id` |
| [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md) | Reuso integral dos padrões do projeto |
| [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md) | Payload snapshot renderizado na inserção |
