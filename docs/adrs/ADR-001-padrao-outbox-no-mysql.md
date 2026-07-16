# ADR-001 — Padrão Outbox no MySQL para publicação de eventos de pedido

## Status

Aceito — decidido em reunião técnica (quinta-feira, 09:00), registrado por Larissa em [09:08].

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram notificação em tempo real de mudanças de status de pedidos; hoje eles fazem polling em `GET /orders`, o que torna a integração lenta e cara, e a Atlas ameaça migrar para o concorrente ([09:00] Marcos).

A mudança de status é executada por `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) dentro de uma única transação Prisma que atualiza `orders`, insere em `order_status_history` e ajusta `stock_quantity` dos produtos. Qualquer mecanismo de notificação precisa conviver com essa transação sem quebrar sua atomicidade: um HTTP call síncrono dentro dela travaria mudanças de status quando o cliente estivesse lento, e uma falha do destino não pode causar rollback do status ([09:04] Bruno).

O time é pequeno e quer evitar infraestrutura adicional ([09:07] Diego).

## Decisão

Adotaremos o **padrão Outbox sobre o MySQL já existente**: quando o status do pedido muda, a mesma transação SQL que atualiza `orders` e `order_status_history` insere uma linha na tabela `webhook_outbox` com o evento. Um worker separado lê essa tabela e dispara as chamadas HTTP ([09:06] Diego).

- Se a transação principal commita, o evento está registrado; se dá rollback, o evento some junto — sem inconsistência possível ([09:06] Diego).
- A tabela tem índices no campo de status do evento (pendente, processando, falhou, entregue) e em `created_at`; o worker lê pendentes em batch pequeno, processa e marca como entregue ([09:08] Diego).

## Alternativas Consideradas

### Disparo síncrono dentro do service de orders — descartada

Acrescentar o HTTP call dentro da transação de `changeStatus`. Descartada porque a transação já é pesada e um cliente lento travaria mudanças de status de outros pedidos; além disso, não há resposta razoável para destino fora do ar (rollback do status não é aceitável) ([09:04] Bruno; "síncrono está fora de questão", [09:06] Diego).

### Redis Streams (ou fila dedicada) — descartada

Resolveria o desacoplamento, mas exigiria subir e operar infraestrutura nova. Para um time pequeno, "subir Redis Cluster pra isso é overengineering" — o outbox no MySQL existente resolve ([09:07] Larissa, [09:07] Diego).

## Consequências

**Positivas:**

- Consistência garantida entre mudança de status e evento (atomicidade da transação) — sem evento fantasma nem status sem evento ([09:06] Diego, [09:41] Diego).
- Zero infraestrutura nova: reusa o MySQL e o Prisma já operados pelo time ([09:07] Diego).
- A tabela outbox vira registro auditável dos eventos gerados.

**Negativas / trade-offs aceitos:**

- A entrega passa a depender de um worker de polling — latência mínima igual ao intervalo de polling (ver ADR-002).
- A tabela `webhook_outbox` cresce com o volume de eventos; a limpeza/arquivamento de linhas entregues (~30 dias) ficou explicitamente fora do escopo desta feature ([09:08] Diego).
- Escrita adicional em cada mudança de status (uma linha por evento filtrado), ampliando levemente a transação existente.

## Relacionados

- Depende de: [ADR-002](ADR-002-worker-processo-separado-em-polling.md) (consumo da outbox), [ADR-007](ADR-007-payload-snapshot-na-insercao.md) (conteúdo da linha da outbox).
