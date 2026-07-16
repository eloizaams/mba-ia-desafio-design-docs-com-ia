# Tracker de Rastreabilidade — Webhooks de Notificação de Pedidos

Cada item registrado em [PRD](PRD.md), [RFC](RFC.md), [FDD](FDD.md) e [ADRs](adrs/README.md) mapeado à sua origem: `TRANSCRICAO` (timestamp + falante em [`TRANSCRICAO.md`](../TRANSCRICAO.md)) ou `CODIGO` (caminho real no repositório).

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Contexto | Pedido formal de Atlas, MaxDistribuição e Nova Cargo; polling atual lento/caro; ameaça de churn da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-01 | docs/PRD.md | Objetivo/Métrica | Latência de notificação <10s ("tempo real" para o cliente) | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo/Métrica | Entrega até fim de novembro/trimestre para retenção da Atlas | TRANSCRICAO | [09:45] Marcos |
| PRD-RF-01 | docs/PRD.md | Requisito Funcional | Cadastro de webhook via POST; secret gerada e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-RF-01b | docs/PRD.md | Restrição | customer_id vem do body/path, não do JWT | TRANSCRICAO | [09:32] Larissa |
| PRD-RF-02 | docs/PRD.md | Requisito Funcional | Listagem de webhooks do customer (GET) | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-03 | docs/PRD.md | Requisito Funcional | Edição de webhook (PATCH) | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-04 | docs/PRD.md | Requisito Funcional | Remoção de webhook (DELETE) | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-05 | docs/PRD.md | Requisito Funcional | Filtro de status por endpoint, aplicado na inserção na outbox | TRANSCRICAO | [09:34] Bruno |
| PRD-RF-06 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas (sucesso/falha, payload, response, tempo) | TRANSCRICAO | [09:34] Marcos |
| PRD-RF-07 | docs/PRD.md | Requisito Funcional | Rotação de secret self-service com grace de 24h | TRANSCRICAO | [09:21] Sofia |
| PRD-RF-08 | docs/PRD.md | Requisito Funcional | Replay de DLQ por admin (role ADMIN) com auditoria | TRANSCRICAO | [09:36] Sofia |
| PRD-RF-09 | docs/PRD.md | Requisito Funcional | Entrega assinada com HMAC-SHA256 e headers de correlação | TRANSCRICAO | [09:20] Sofia |
| PRD-RF-10 | docs/PRD.md | Requisito Funcional | Evento order.status_changed com payload snapshot enxuto (sem items) | TRANSCRICAO | [09:43] Diego |
| PRD-RNF-01 | docs/PRD.md | Requisito Não Funcional | Latência <10s; detecção ≤2s | TRANSCRICAO | [09:09] Diego |
| PRD-RNF-02 | docs/PRD.md | Requisito Não Funcional | Evento gravado na mesma transação da mudança de status | TRANSCRICAO | [09:06] Diego |
| PRD-RNF-03 | docs/PRD.md | Requisito Não Funcional | At-least-once com dedup por X-Event-Id | TRANSCRICAO | [09:25] Diego |
| PRD-RNF-04 | docs/PRD.md | Requisito Não Funcional | 5 tentativas com backoff 1m/5m/30m/2h/12h + DLQ | TRANSCRICAO | [09:17] Diego |
| PRD-RNF-05 | docs/PRD.md | Requisito Não Funcional | URL apenas HTTPS | TRANSCRICAO | [09:23] Sofia |
| PRD-RNF-06 | docs/PRD.md | Requisito Não Funcional | Limite de payload 64KB, com erro (não trunca) | TRANSCRICAO | [09:24] Diego |
| PRD-RNF-07 | docs/PRD.md | Restrição | Ordering só por pedido, single-worker (limitação documentada) | TRANSCRICAO | [09:13] Larissa |
| PRD-RNF-08 | docs/PRD.md | Requisito Não Funcional | Sem infraestrutura nova (MySQL existente) | TRANSCRICAO | [09:07] Diego |
| PRD-ESC-01 | docs/PRD.md | Fora de Escopo | E-mail de alerta de falhas — adiado para próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-ESC-02 | docs/PRD.md | Fora de Escopo | Dashboard visual — projeto separado do frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-ESC-03 | docs/PRD.md | Fora de Escopo | Rate limiting de envio — observar e decidir depois | TRANSCRICAO | [09:39] Diego |
| PRD-ESC-04 | docs/PRD.md | Fora de Escopo | Arquivamento de linhas entregues (~30 dias) | TRANSCRICAO | [09:08] Diego |
| PRD-ESC-05 | docs/PRD.md | Fora de Escopo | Múltiplos workers/particionamento — "problema do futuro" | TRANSCRICAO | [09:13] Diego |
| PRD-ESC-06 | docs/PRD.md | Fora de Escopo | Webhooks inbound — escopo é só outbound | TRANSCRICAO | [09:02] Marcos |
| PRD-RISCO-01 | docs/PRD.md | Risco | Churn da Atlas se prazo não cumprido | TRANSCRICAO | [09:00] Marcos |
| PRD-RISCO-02 | docs/PRD.md | Risco | Vazamento de secret pelo cliente (caso real citado) | TRANSCRICAO | [09:22] Diego |
| PRD-RISCO-03 | docs/PRD.md | Risco | Cliente indisponível >15h perde janela de retry (aceito pelo PM) | TRANSCRICAO | [09:17] Marcos |
| PRD-RISCO-04 | docs/PRD.md | Risco | Cliente sem dedup processa duplicatas (responsabilidade transferida) | TRANSCRICAO | [09:25] Sofia |
| PRD-RISCO-05 | docs/PRD.md | Risco | Acúmulo de eventos na outbox degrada o worker | TRANSCRICAO | [09:07] Bruno |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança da Sofia (≥2 dias úteis) antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Documentação de integração no portal de desenvolvedor (PM) | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Ponto de integração: transação do changeStatus | CODIGO | src/modules/orders/order.service.ts |
| RFC-PROP-01 | docs/RFC.md | Decisão | Outbox transacional no MySQL como origem dos eventos | TRANSCRICAO | [09:06] Diego |
| RFC-PROP-02 | docs/RFC.md | Decisão | Worker em processo separado com polling de 2s | TRANSCRICAO | [09:09] Diego |
| RFC-PROP-03 | docs/RFC.md | Decisão | Retry exponencial + DLQ com replay manual | TRANSCRICAO | [09:17] Larissa |
| RFC-PROP-04 | docs/RFC.md | Decisão | HMAC-SHA256 com secret por endpoint e rotação | TRANSCRICAO | [09:22] Sofia |
| RFC-PROP-05 | docs/RFC.md | Decisão | Semântica at-least-once | TRANSCRICAO | [09:26] Larissa |
| RFC-PROP-06 | docs/RFC.md | Decisão | Reuso integral dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Disparo síncrono dentro do changeStatus (trava status; rollback inviável) | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Redis Streams — infra nova, overengineering para time pequeno | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Trigger de banco — MySQL não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa Descartada | Exactly-once — coordenação bilateral complexa demais | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa Descartada | Secret global da plataforma — "se vaza uma, vaza tudo" | TRANSCRICAO | [09:21] Sofia |
| RFC-QA-01 | docs/RFC.md | Questão em Aberto | Rate limiting de envio — observar em produção | TRANSCRICAO | [09:39] Diego |
| RFC-QA-02 | docs/RFC.md | Questão em Aberto | Escala para múltiplos workers (particionamento/lock) | TRANSCRICAO | [09:13] Diego |
| RFC-QA-03 | docs/RFC.md | Questão em Aberto | Endurecimento de roles no CRUD ("mais pra frente") | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-04 | docs/RFC.md | Questão em Aberto | Política de arquivamento da outbox | TRANSCRICAO | [09:08] Diego |
| RFC-EST-01 | docs/RFC.md | Estimativa | 3 sprints incluindo revisão de segurança | TRANSCRICAO | [09:46] Larissa |
| RFC-CTX-01 | docs/RFC.md | Restrição | Transação de status já pesada (orders + history + estoque) | CODIGO | src/modules/orders/order.service.ts |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /api/v1/webhooks — criação com secret devolvida | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /api/v1/webhooks — listagem por customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | PATCH /api/v1/webhooks/:id — edição | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | DELETE /api/v1/webhooks/:id — remoção | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | GET /api/v1/webhooks/:id/deliveries — últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | POST /api/v1/webhooks/:id/rotate-secret — rotação com grace 24h | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | POST /api/v1/admin/webhooks/dead-letter/:id/replay — role ADMIN | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Headers de saída: X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato | Payload JSON enxuto (event_id, order_number, from/to_status, total_cents; sem items) | TRANSCRICAO | [09:43] Diego |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Inserção na outbox dentro da transação; falha ⇒ rollback total | TRANSCRICAO | [09:40] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | publishWebhookEvent(tx, order, from, to) — função pura recebendo tx | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Worker lê pendentes em batch pequeno, mais antigos primeiro | TRANSCRICAO | [09:08] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | Backoff 1m/5m/30m/2h/12h agendado por nextAttemptAt | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | 5ª falha move evento para DLQ; replay recoloca como pendente | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-01 | docs/FDD.md | Decisão | Status da outbox: pendente/processando/falhou/entregue; índices em status e created_at | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-02 | docs/FDD.md | Decisão | PK UUID ("segue o padrão do resto do projeto") | TRANSCRICAO | [09:51] Larissa |
| FDD-DADOS-03 | docs/FDD.md | Decisão | Payload snapshot renderizado na inserção | TRANSCRICAO | [09:52] Larissa |
| FDD-DADOS-04 | docs/FDD.md | Restrição | Convenções de schema (uuid Char(36), @@map snake_case, índices) | CODIGO | prisma/schema.prisma |
| FDD-DADOS-05 | docs/FDD.md | Decisão | Config do webhook: url + secret + customer_id + estado ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-ERRO-01 | docs/FDD.md | Decisão | Códigos WEBHOOK_NOT_FOUND / WEBHOOK_INVALID_URL / WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Decisão | Prefixo WEBHOOK_ para todos os códigos do módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-03 | docs/FDD.md | Restrição | Erros como subclasses de AppError no padrão existente | CODIGO | src/shared/errors/http-errors.ts |
| FDD-ERRO-04 | docs/FDD.md | Requisito Não Funcional | Payload >64KB gera erro, sem truncamento | TRANSCRICAO | [09:24] Larissa |
| FDD-RES-01 | docs/FDD.md | Requisito Não Funcional | Timeout de 10s por tentativa de entrega | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Decisão | At-least-once; duplicata esperada; dedup por X-Event-Id | TRANSCRICAO | [09:25] Diego |
| FDD-OBS-01 | docs/FDD.md | Requisito Não Funcional | Auditoria do replay: registrar quem executou | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-02 | docs/FDD.md | Restrição | Logs via Pino existente; nenhum logger novo | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-03 | docs/FDD.md | Restrição | Child logger com request id como padrão de referência | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus: outbox inserida no mesmo prisma.$transaction | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Enum/validações de status a partir da máquina de estados | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | docs/FDD.md | Integração | AppError como base dos erros WEBHOOK_* | CODIGO | src/shared/errors/app-error.ts |
| FDD-INT-04 | docs/FDD.md | Integração | Error middleware serializa erros novos sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração | authenticate + requireRole('ADMIN') no replay | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | Schemas Zod no pipeline de validação existente | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-07 | docs/FDD.md | Integração | Logger Pino compartilhado com o worker | CODIGO | src/shared/logger/index.ts |
| FDD-INT-08 | docs/FDD.md | Integração | Controller no buildControllers e router sob /api/v1 | CODIGO | src/routes/index.ts |
| FDD-INT-09 | docs/FDD.md | Integração | server.ts como espelho do bootstrap do worker novo | CODIGO | src/server.ts |
| FDD-SEG-01 | docs/FDD.md | Requisito Não Funcional | URL https obrigatória, validada no schema Zod | TRANSCRICAO | [09:23] Sofia |
| FDD-SEG-02 | docs/FDD.md | Decisão | Worker com PrismaClient próprio (por processo), mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| FDD-SEG-03 | docs/FDD.md | Decisão | Entry separada src/worker.ts (proposto) + npm run worker | TRANSCRICAO | [09:11] Larissa |
| ADR-001 | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Decisão | Outbox no MySQL na mesma transação da mudança de status | TRANSCRICAO | [09:08] Larissa |
| ADR-002 | docs/adrs/ADR-002-worker-processo-separado-em-polling.md | Decisão | Worker separado em polling de 2s (latência mínima aceita) | TRANSCRICAO | [09:10] Larissa |
| ADR-003 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão | 5 tentativas com backoff + DLQ em tabela separada | TRANSCRICAO | [09:17] Larissa |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256, secret por endpoint, rotação com grace 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | At-least-once com dedup via X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | Reuso máximo: módulos, AppError, Pino, error middleware, Zod | TRANSCRICAO | [09:30] Larissa |
| ADR-006b | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Restrição | Padrão concreto de subclasses de erro citado no ADR | CODIGO | src/shared/errors/http-errors.ts |
| ADR-007 | docs/adrs/ADR-007-payload-snapshot-na-insercao.md | Decisão | Payload snapshot renderizado na inserção; PK UUID | TRANSCRICAO | [09:52] Larissa |

## Contagens

| Fonte | Linhas | % |
| --- | --- | --- |
| TRANSCRICAO | 86 | 85% |
| CODIGO | 15 | 15% |
| **Total** | **101** | 100% |

Metas do enunciado: ≥70% com Fonte=TRANSCRICAO ✔ · ≥5 linhas com Fonte=CODIGO ✔ · cobertura ≥80% dos itens identificáveis dos documentos ✔ (requisitos, decisões, restrições, contratos, riscos, exclusões e questões em aberto de todos os documentos têm linha correspondente).
