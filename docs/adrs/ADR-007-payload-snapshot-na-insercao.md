# ADR-007 — Payload do evento como snapshot renderizado na inserção da outbox

## Status

Aceito — decidido em reunião técnica ([09:52] Bruno: "Beleza, snapshot. Decidido.").

## Contexto

A linha da outbox precisa conter o que será enviado ao cliente. Duas modelagens possíveis: guardar o payload já renderizado no momento da inserção, ou guardar apenas `order_id` e renderizar na hora do envio ([09:51] Bruno). Como o envio pode acontecer horas depois da mudança de status (retries de até ~15h — ADR-003), o estado do pedido pode ter mudado entre a inserção e o envio.

## Decisão

O evento é gravado na outbox com o **payload já renderizado (snapshot) no momento da inserção** ([09:52] Larissa). Assim, se o pedido mudar depois, o evento ainda reflete o estado de quando aquele status mudou — sem "caso esquisito" ([09:52] Larissa; [09:52] Diego: "snapshot na inserção").

Complementos fixados na mesma conversa e na discussão de payload:

- PK da outbox em **UUID**, seguindo o padrão do resto do projeto ([09:51] Larissa) — o mesmo UUID exposto como `X-Event-Id` (ADR-005).
- Payload **enxuto**: `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos como `total_cents`; **sem items**, para não inflar — cliente que quiser detalhes consulta `GET /orders/:id` ([09:43] Diego, [09:44] Bruno).

## Alternativas Consideradas

### Guardar só `order_id` e renderizar no envio — descartada

Economizaria espaço na tabela, mas o payload passaria a refletir o estado *do momento do envio*, não o da transição que originou o evento — com retries longos, o cliente receberia dados inconsistentes com o evento anunciado ([09:51–09:52] Bruno/Larissa).

### ID auto-incremental na outbox — descartada

Cogitado por Diego ([09:51]); descartado em favor de UUID para seguir o padrão do projeto ("tudo é uuid" — [09:51] Larissa), que também fornece diretamente o identificador público do evento.

## Consequências

**Positivas:**

- Consistência temporal: o evento entregue sempre descreve a transição que o gerou, independentemente de quando a entrega ocorrer ([09:52] Larissa).
- Envio barato: o worker lê e envia, sem joins nem re-renderização ([09:51] Bruno).
- O snapshot persistido serve de evidência (o que exatamente foi enviado) para suporte e para a DLQ.

**Negativas / trade-offs aceitos:**

- Linhas maiores na outbox (payload completo por evento) — mitigado pelo payload enxuto de ~poucos KB, muito abaixo do limite de 64KB ([09:24] Diego).
- Mudança no formato do payload exige convivência de versões durante a transição (eventos antigos na outbox mantêm o formato da época).

## Relacionados

- Depende de: [ADR-001](ADR-001-padrao-outbox-no-mysql.md). Alimenta: [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) (UUID do evento). Formato completo do payload: FDD, seção "Contratos públicos".
