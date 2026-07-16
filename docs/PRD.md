# PRD — Sistema de Webhooks de Notificação de Pedidos

## Resumo e contexto

Feature que notifica clientes B2B, via HTTP push (webhooks outbound), sempre que o status de um pedido deles muda no OMS. Nasce de um pedido formal de três clientes — Atlas Comercial, MaxDistribuição e Nova Cargo — recebido na semana anterior à reunião de decisão ([09:00] Marcos). A solução técnica foi definida em reunião entre Tech Lead, PM, engenharia e segurança (registro completo em [`TRANSCRICAO.md`](../TRANSCRICAO.md); decisões nos [ADRs](adrs/README.md)).

## Problema e motivação

Hoje o OMS não tem nenhum mecanismo de notificação externa. Para saber se um pedido mudou de status, os clientes fazem polling em `GET /orders` "de tempos em tempos", o que deixa a integração deles **lenta e cara** ([09:00] Marcos). O custo de não resolver é concreto: a Atlas sinalizou que pode migrar para o concorrente se a notificação em tempo real não for entregue até o fim do trimestre ([09:00] Marcos). Para esses clientes, "tempo real" significa latência abaixo de 10 segundos — o essencial é não ficar pendurado esperando atualização manual ([09:02] Marcos).

## Público-alvo e cenários de uso

**Público-alvo primário**: times de integração dos clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo — [09:00] Marcos), consumindo a API via JWT do nosso sistema (usuários que representam o cliente — [09:32] Marcos). **Secundário**: administradores internos da plataforma (role `ADMIN`) que operam a fila de entregas ([09:36] Sofia).

- **Integrador configura notificações**: o time da Atlas cadastra um webhook informando URL HTTPS e os status que quer ouvir ("só quero saber quando vira SHIPPED e DELIVERED" — [09:33] Marcos), recebe a secret na criação e passa a receber POSTs assinados a cada mudança relevante.
- **Sistema do cliente reage a pedido enviado**: quando um pedido vira `SHIPPED`, o ERP do cliente recebe o evento em segundos e dispara o próprio fluxo logístico — sem polling ([09:02] Marcos).
- **Integrador diagnostica falha**: o cliente consulta o histórico das últimas 100 entregas (sucesso/falha, payload, response, tempo de resposta) para investigar por que não recebeu um evento ([09:34] Marcos).
- **Cliente rotaciona credencial**: após incidente interno (já houve cliente vazando secret em log — [09:22] Diego), o integrador pede nova secret pela API e tem 24h para migrar seus sistemas ([09:21] Sofia).
- **Admin recupera entrega perdida**: cliente ficou >15h fora do ar; o evento foi para a DLQ; um admin executa o replay e o evento é reentregue ([09:18] Diego).

## Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta |
| --- | --- | --- |
| Notificar mudanças de status em "tempo real" | Latência entre commit da mudança e entrega ao cliente (destino saudável) | **< 10 segundos** ([09:02] Marcos); detecção pelo worker ≤ 2s ([09:09] Diego) |
| Eliminar o polling dos clientes integrados | Consultas de polling em `GET /orders` pelos 3 clientes | Redução drástica após adoção (baseline a medir; motivação em [09:00] Marcos) |
| Reter os clientes que pediram a feature | Atlas, MaxDistribuição e Nova Cargo ativos e integrados | Entrega até fim de novembro / fim do trimestre ([09:45] Marcos) |
| Nenhuma notificação perdida silenciosamente | Eventos gerados = entregues + em retry + na DLQ | 100% rastreáveis (garantia do outbox — [09:06] Diego) |

## Escopo

### Incluso

- Cadastro, edição, remoção e listagem de webhooks por customer, com filtro de status por endpoint ([09:31–09:33] Marcos/Bruno)
- Entrega assinada (HMAC-SHA256) com headers de correlação e payload padronizado ([09:20] Sofia, [09:43–09:44] Diego)
- Retry automático com backoff, DLQ e replay manual admin ([09:15–09:18] Diego)
- Histórico de entregas consultável pelo cliente ([09:34] Marcos)
- Rotação de secret self-service com grace period de 24h ([09:21] Sofia)

### Fora de escopo (descartado ou adiado na reunião)

- **Alerta por e-mail quando o webhook do cliente está falhando** — "Email tá fora de escopo dessa fase. Talvez próxima fase, depois que a gente medir o impacto" ([09:37] Larissa; pedido de Marcos em [09:37])
- **Dashboard visual para o cliente** — "Não, agora não. Só endpoints. Painel é projeto separado do time de frontend" ([09:40] Larissa; pedido de Marcos em [09:39])
- **Rate limiting de envio** — registrado como ponto em aberto: "a gente observa e implementa se virar problema" ([09:39] Diego/Larissa)
- **Arquivamento das linhas entregues da outbox (~30 dias)** — "fora do escopo dessa feature" ([09:08] Diego)
- **Escala para múltiplos workers** — "problema do futuro, não agora" ([09:13] Diego)
- **Webhooks inbound (cliente → OMS)** — escopo é só outbound ([09:02] Marcos)

## Requisitos funcionais

| ID | Requisito | Âncora |
| --- | --- | --- |
| RF-01 | Cliente cadastra webhook via `POST` informando URL e lista de status desejados; a secret é gerada pela plataforma e devolvida na criação; `customer_id` vai no body/path (não no JWT) | [09:31] Marcos, [09:32] Larissa |
| RF-02 | Cliente lista os webhooks de um customer (`GET`) | [09:33] Bruno |
| RF-03 | Cliente edita um webhook (`PATCH`) | [09:33] Bruno |
| RF-04 | Cliente remove um webhook (`DELETE`) | [09:33] Bruno |
| RF-05 | Cada endpoint escolhe quais status quer receber; o filtro é aplicado na inserção na outbox (status não assinado nem gera linha) | [09:33] Marcos, [09:34] Bruno |
| RF-06 | Cliente consulta o histórico das últimas 100 entregas: sucesso/falha, payload, response e tempo de resposta (`GET /webhooks/:id/deliveries`) | [09:34] Marcos |
| RF-07 | Cliente rotaciona a secret pela API; a antiga permanece válida por 24h | [09:21] Sofia |
| RF-08 | Admin reprocessa evento da DLQ via endpoint exclusivo de role `ADMIN`, com registro de quem executou (auditoria) | [09:18] Diego, [09:36] Sofia/Larissa |
| RF-09 | Toda entrega é assinada com HMAC-SHA256 (header `X-Signature`) e carrega `X-Event-Id`, `X-Timestamp` e `X-Webhook-Id` | [09:20] Sofia, [09:44] Diego/Sofia |
| RF-10 | Mudança de status de pedido gera evento `order.status_changed` com payload snapshot (event_id, order_number, from/to_status, total_cents; sem items) | [09:43] Diego, [09:52] Larissa |

## Requisitos não funcionais

| ID | Requisito | Âncora |
| --- | --- | --- |
| RNF-01 | Latência de notificação < 10s (percepção de tempo real do cliente); detecção ≤ 2s via polling | [09:02] Marcos, [09:09] Diego |
| RNF-02 | Consistência: evento registrado na mesma transação da mudança de status (sem evento fantasma/perdido) | [09:06] Diego, [09:40] Bruno |
| RNF-03 | Entrega at-least-once; cliente deduplica por `X-Event-Id` | [09:24–09:25] Diego |
| RNF-04 | Resiliência: 5 tentativas com backoff 1m/5m/30m/2h/12h; falha permanente vai para DLQ persistida | [09:17] Diego/Larissa |
| RNF-05 | Segurança: URL apenas HTTPS; secret única por endpoint; rotação com grace de 24h; timeout de 10s por chamada | [09:23] Sofia, [09:21] Sofia, [09:42] Diego |
| RNF-06 | Limite de payload: 64KB — evento maior gera erro, não truncamento | [09:24] Diego/Larissa |
| RNF-07 | Ordering garantido apenas por pedido, com worker único (limitação documentada; sem garantia global) | [09:13] Larissa |
| RNF-08 | Nenhuma infraestrutura nova: MySQL + processo Node adicional na mesma stack | [09:07] Diego |

## Decisões e trade-offs principais

| Decisão | Trade-off aceito | ADR |
| --- | --- | --- |
| Outbox no MySQL (vs. Redis/fila) | Sem infra nova, mas entrega depende de polling | [ADR-001](adrs/ADR-001-padrao-outbox-no-mysql.md) |
| Worker separado, polling 2s | Latência mínima estrutural de 2s | [ADR-002](adrs/ADR-002-worker-processo-separado-em-polling.md) |
| 5 retries + DLQ | Recuperação de falha permanente é manual | [ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) |
| HMAC-SHA256 + secret por endpoint | Gestão de secret compartilhada com o cliente | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| At-least-once + `X-Event-Id` | Cliente precisa deduplicar | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Reuso integral dos padrões do projeto | Herda limitações da arquitetura atual | [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md) |
| Payload snapshot na inserção | Linhas maiores na outbox | [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md) |

## Dependências

- **Código existente**: transação de `changeStatus` (`src/modules/orders/order.service.ts`), máquina de estados (`src/modules/orders/order.status.ts`), auth/roles, modelo de erros e logger — detalhes no [FDD](FDD.md).
- **Clientes**: precisam expor endpoint HTTPS, verificar HMAC e deduplicar eventos; o PM documentará a integração no portal de desenvolvedor ([09:26][09:40] Marcos).
- **Segurança**: revisão da Sofia (≥2 dias úteis) sobre HMAC e geração de secret antes do deploy ([09:46] Sofia).
- **Prazo externo**: Atlas espera a entrega até fim de novembro ([09:45] Marcos).

## Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Churn da Atlas se o prazo (fim de novembro) não for cumprido ([09:00][09:45] Marcos) | Média | Alto | Estimativa fechada em 3 sprints com revisão de segurança incluída ([09:46–09:47] Larissa); PM confirma prazo com o cliente ([09:47] Marcos) |
| Vazamento de secret pelo cliente (caso real já ocorrido — [09:22] Diego) | Média | Alto | Secret única por endpoint (contenção do raio de dano) + rotação self-service com grace de 24h ([09:21] Sofia) |
| Cliente indisponível por mais de ~15h perde a janela de retry ([09:17] Diego) | Baixa | Médio | DLQ persistida + replay manual admin ([09:18] Diego); PM considera aceitável ("cliente fora 15h já tá com problema sério dele" — [09:17] Marcos) |
| Cliente não implementa deduplicação e processa eventos duplicados ([09:25] Sofia) | Média | Médio | Documentação destacada no portal de desenvolvedor sobre at-least-once e `X-Event-Id` ([09:26] Marcos) |
| Acúmulo de eventos na outbox degrada o worker ([09:07] Bruno) | Baixa | Médio | Índices em status e created_at + processamento em batch pequeno ([09:08] Diego) |

## Critérios de aceitação

1. Cliente cadastra um webhook para `SHIPPED`/`DELIVERED` e, ao ocorrer a transição, recebe o POST assinado em <10s, com todos os headers e o payload padronizado (RF-01, RF-09, RF-10, RNF-01).
2. Mudança de status para valor não assinado por nenhum webhook do customer não gera notificação (RF-05).
3. Cliente valida `X-Signature` com a secret recebida na criação; após rotacionar, ambas as secrets funcionam por 24h e só a nova depois disso (RF-07).
4. Com o endpoint do cliente fora do ar, as tentativas seguem o backoff definido e, esgotadas, o evento aparece na DLQ; um admin (e somente um admin) consegue reprocessá-lo com sucesso e auditoria (RF-08, RNF-04).
5. Cliente consulta as últimas 100 entregas e vê sucesso/falha, response e tempo de resposta (RF-06).
6. Cadastro com URL `http://` é recusado com erro de validação (RNF-05).
7. Rollback na transação de mudança de status não deixa nenhum evento na fila (RNF-02).

## Estratégia de testes e validação

- **Validação técnica**: critérios de aceite técnicos e suíte detalhados no [FDD](FDD.md) (a suíte existente `tests/` permanece intacta e verde).
- **Validação com cliente piloto**: integrar primeiro com a Atlas (cliente com prazo e maior risco de churn — [09:00] Marcos), em ambiente de homologação, validando assinatura, dedup e histórico de entregas antes do rollout aos demais.
- **Revisão de segurança**: bloqueante antes do deploy — HMAC e geração de secret revisados pela Sofia com ≥2 dias úteis reservados ([09:46] Sofia).
- **Pós-lançamento**: acompanhar as métricas de sucesso (latência de entrega, fila, DLQ) e o ponto em aberto de rate limiting ("observar e implementar se virar problema" — [09:39] Diego), medindo o impacto que destravaria a fase seguinte (e-mail de alerta — [09:37] Larissa).
