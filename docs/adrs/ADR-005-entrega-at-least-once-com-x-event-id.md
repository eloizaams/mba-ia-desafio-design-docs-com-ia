# ADR-005 — Garantia de entrega at-least-once com deduplicação via X-Event-Id

## Status

Aceito — decidido em reunião técnica ([09:26] Larissa: "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão.").

## Contexto

Com retries (ADR-003) e replay manual de DLQ, o mesmo evento pode ser enviado mais de uma vez — por exemplo, quando o cliente recebe mas a resposta se perde, ou quando um admin reprocessa um evento que já havia chegado. É preciso definir a semântica de entrega prometida ao cliente e o mecanismo para ele lidar com duplicatas ([09:24] Diego).

## Decisão

Garantiremos **at-least-once**: o cliente pode receber o mesmo evento duas vezes e precisa estar preparado ([09:24] Diego).

- Cada evento carrega um **`X-Event-Id`** no header: um **UUID gerado quando o evento entra na outbox**, único por evento. Se o cliente recebeu duas vezes, deduplica pelo event_id do lado dele ([09:25] Diego).
- A responsabilidade de deduplicação é do cliente — decisão consciente, e o PM documentará isso em destaque no portal de desenvolvedor ([09:25] Sofia levantou a ressalva; [09:26] Marcos assumiu a documentação).

## Alternativas Consideradas

### Exactly-once — descartada

Exigiria coordenação dos dois lados (nosso e do cliente) e ficaria muito mais complexa. At-least-once com event_id "resolve 99% dos casos" e é o padrão de mercado — Stripe e GitHub fazem assim ([09:25] Diego).

### At-most-once (sem retry) — incompatível

Nunca esteve na mesa: perder notificações silenciosamente contradiz o motivo da feature (clientes que hoje fazem polling justamente para não perder mudanças — [09:00] Marcos). Registrada aqui como análise, não como discussão da reunião.

## Consequências

**Positivas:**

- Semântica simples de implementar sobre outbox + retry, sem coordenação bilateral ([09:25] Diego).
- Padrão familiar aos integradores (mesmo modelo de Stripe/GitHub) ([09:25] Diego).
- O `X-Event-Id` também serve de chave de correlação ponta a ponta para suporte e observabilidade.

**Negativas / trade-offs aceitos:**

- Complexidade transferida ao cliente: quem não deduplicar processará duplicatas ([09:25] Sofia). Mitigação: documentação destacada no portal ([09:26] Marcos).
- A promessa é de entrega, não de unicidade nem de ordem — ordering é garantido apenas por `order_id` com worker único (limitação registrada em [ADR-002](ADR-002-worker-processo-separado-em-polling.md)).

## Relacionados

- Depende de: [ADR-001](ADR-001-padrao-outbox-no-mysql.md) (o evento nasce na outbox, onde o UUID é gerado), [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md) (retries são a origem das duplicatas). Complementa: [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) (headers de envio).
