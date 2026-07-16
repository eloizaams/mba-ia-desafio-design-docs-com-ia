# Architecture Decision Records — Webhooks de Notificação de Pedidos

Decisões arquiteturais da feature, extraídas da reunião técnica registrada em
[`TRANSCRICAO.md`](../../TRANSCRICAO.md). Formato MADR. A ordem de numeração segue a
dependência entre as decisões (a fundação primeiro).

| ADR | Decisão | Status |
| --- | --- | --- |
| [ADR-001](ADR-001-padrao-outbox-no-mysql.md) | Padrão Outbox no MySQL, evento gravado na mesma transação da mudança de status | Aceito |
| [ADR-002](ADR-002-worker-processo-separado-em-polling.md) | Worker de entrega em processo separado, polling de 2s na outbox | Aceito |
| [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial (5 tentativas, 1m/5m/30m/2h/12h) e DLQ em tabela separada | Aceito |
| [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) | Assinatura HMAC-SHA256, secret única por endpoint, rotação com grace de 24h | Aceito |
| [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) | Garantia at-least-once com deduplicação via `X-Event-Id` | Aceito |
| [ADR-006](ADR-006-reuso-dos-padroes-existentes.md) | Reuso integral dos padrões existentes do projeto (módulos, AppError, Pino, Zod) | Aceito |
| [ADR-007](ADR-007-payload-snapshot-na-insercao.md) | Payload do evento como snapshot renderizado na inserção da outbox | Aceito |
