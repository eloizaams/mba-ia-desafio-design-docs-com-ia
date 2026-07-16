# ADR-002 — Worker de entrega em processo separado, consumindo a outbox por polling

## Status

Aceito — decidido em reunião técnica ([09:10] Larissa: "vamos registrar isso como uma decisão").

## Contexto

Com o padrão outbox (ADR-001), é preciso definir como os eventos registrados na tabela chegam aos clientes. O requisito de latência é folgado: para os clientes, "tempo real" é qualquer coisa abaixo de 10 segundos ([09:02] Marcos). O MySQL, diferentemente do Postgres (NOTIFY/LISTEN), não tem mecanismo nativo de notificação de processo externo ([09:09] Diego).

Também é preciso decidir *onde* esse consumidor roda: embutido na API ou como processo próprio.

## Decisão

Um **worker em processo separado**, consumindo a outbox por **polling em loop a cada 2 segundos**: busca os eventos pendentes mais antigos, processa e marca ([09:09] Diego).

- O worker roda fora da instância da API — se a API reinicia, não se perde o worker ([09:11] Diego).
- Nova entry-point no projeto, espelhando `src/server.ts`: um `src/worker.ts` (proposto, a criar) com script `npm run worker` ([09:11] Larissa).
- Mesmo banco e mesma stack, mas **instância própria de `PrismaClient`** — o client é por processo; mesma `DATABASE_URL` ([09:11] Bruno/Diego, [09:30] Bruno).
- Latência mínima de detecção: 2 segundos no pior caso — aceita explicitamente ([09:10] Larissa).
- Single-worker nesta fase: ordering implícito por `created_at`, garantido apenas por `order_id` e enquanto houver um único worker — documentado como limitação conhecida, não como garantia global ([09:12–09:13] Diego/Larissa). Os clientes não pediram ordering global ([09:14] Marcos).

## Alternativas Consideradas

### Trigger de banco para reatividade — descartada

Trigger no MySQL só executa SQL; não notifica processo externo. Para avisar o worker seria preciso improvisar (escrever em arquivo, bater em endpoint), o que "fica esquisito". Polling de 2s atende o requisito de <10s com folga ([09:09] Bruno propôs, [09:09] Diego descartou).

### Worker embutido no processo da API — descartada

Reinício ou crash da API derrubaria a entrega de eventos junto ([09:11] Diego).

### Múltiplos workers em paralelo — adiada

Perderia a garantia de ordering por `order_id`. Possíveis saídas futuras (particionar por `order_id`, lock pessimista) são "problema do futuro, não agora" ([09:13] Diego).

## Consequências

**Positivas:**

- Isolamento de falhas: API e entrega de webhooks têm ciclos de vida independentes ([09:11] Diego).
- Simplicidade operacional: nenhum broker novo; só mais um processo Node na mesma stack ([09:11] Diego).
- Latência de detecção ≤2s, muito abaixo do teto de 10s ([09:10] Marcos: "2 segundos serve, perfeito").

**Negativas / trade-offs aceitos:**

- Polling gera consultas constantes ao MySQL mesmo sem eventos pendentes.
- Latência mínima estrutural de até 2s ([09:10] Larissa).
- Um único worker é ponto único de processamento: throughput limitado e necessidade de supervisão do processo; escalar exigirá o trabalho adiado de particionamento ([09:13] Diego).

## Relacionados

- Depende de: [ADR-001](ADR-001-padrao-outbox-no-mysql.md). Complementado por: [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md) (o que o worker faz quando a entrega falha), [ADR-006](ADR-006-reuso-dos-padroes-existentes.md) (localização do código do worker).
