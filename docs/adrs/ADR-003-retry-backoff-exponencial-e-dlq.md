# ADR-003 — Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada

## Status

Aceito — decidido em reunião técnica ([09:17] Larissa: "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h").

## Contexto

Endpoints de clientes ficam fora do ar — inclusive por janelas longas: já houve cliente com indisponibilidade de duas horas em manutenção planejada ([09:16] Diego). O worker (ADR-002) precisa de uma política que não desista cedo demais, mas também não deixe eventos pendurados para sempre quando um cliente simplesmente sumiu ([09:15] Diego).

## Decisão

**Backoff exponencial com 5 tentativas** e progressão fixa **1 min → 5 min → 30 min → 2 h → 12 h** (~15 horas entre a primeira falha e a última tentativa) ([09:15–09:17] Diego). Esgotadas as tentativas, o evento é considerado falha permanente e movido para uma **DLQ persistida em tabela separada** (`webhook_dead_letter`), guardando payload, motivo da falha e timestamp ([09:18] Diego).

O reprocessamento é **manual, via endpoint admin** — `POST /admin/webhooks/dead-letter/:id/replay` — que recoloca o evento na outbox como pendente ([09:18] Diego). O endpoint exige role `ADMIN` (reusando o `requireRole` existente) e registra quem executou o replay, para auditoria ([09:36] Sofia/Larissa).

## Alternativas Consideradas

### 3 tentativas (mais agressivo) — descartada

Proposta por Bruno ([09:16]); descartada porque cobriria só ~30 minutos: uma indisponibilidade matinal de duas horas — caso real já vivido — mataria o evento antes de o cliente voltar ([09:16] Diego).

### Retry indefinido com backoff — descartada

Defendida por algumas pessoas no mercado, mas traz o problema de evento pendurado para sempre quando o cliente sumiu ([09:15] Diego).

### Marcar "failed" na própria outbox em vez de tabela separada — descartada

Cogitada por Larissa ([09:17]); a tabela separada deixa a leitura da outbox principal mais limpa e serve de evidência para debug e reprocessamento ([09:18] Diego).

## Consequências

**Positivas:**

- Tolera janelas reais de indisponibilidade (até ~15h de cobertura) sem intervenção ([09:17] Diego; [09:17] Marcos: cliente fora por 15h "já tá com problema sério dele").
- Nenhum evento é perdido silenciosamente: falha permanente vira registro consultável na DLQ com trilha para replay ([09:18] Diego).
- Outbox principal permanece enxuta (linhas mortas saem dela).

**Negativas / trade-offs aceitos:**

- Recuperação de falhas permanentes é manual — depende de um admin acionar o replay ([09:18] Diego); não há alerta automático ao cliente (e-mail ficou para fase futura, [09:37] Larissa).
- Evento pode chegar com até ~15h de atraso após instabilidade — dentro do aceito pelo PM ([09:17] Marcos).
- Mais uma tabela para operar e monitorar (crescimento da DLQ indica clientes com problema crônico).

## Relacionados

- Depende de: [ADR-001](ADR-001-padrao-outbox-no-mysql.md), [ADR-002](ADR-002-worker-processo-separado-em-polling.md). O replay reforça a semântica de entrega do [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) (reenvio ⇒ possível duplicata).
