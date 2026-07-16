# PLANO-EXECUCAO — Pacote de Design Docs (Webhooks OMS)

> **Fonte de verdade do loop autônomo.** Ao iniciar qualquer sessão: leia SOMENTE este arquivo,
> execute a primeira fase não marcada, marque o checkbox, registre no Diário de Iterações se
> houve correção, e commite. Não releia `TRANSCRICAO.md` nem `src/` — todas as âncoras
> necessárias já estão no Mapa de Âncoras abaixo (extraídas em leitura única em 2026-07-16).

## Regras invioláveis

1. **Não alterar** `src/`, `prisma/`, `tests/`, configs, `TRANSCRICAO.md`. Entrega é 100% documental.
2. Toda afirmação nos docs precisa de âncora: `[hh:mm] Nome` da transcrição ou caminho real de arquivo.
3. Itens **descartados/adiados** na reunião JAMAIS viram requisito — entram só em "Fora de escopo".
4. Usar a skill `design-docs` (`~/.claude/skills/design-docs/`): carregar apenas o `references/<doc>.md` do documento em produção.
5. **Git**: trabalhar SEMPRE na branch `docs/design-docs-webhooks` (nunca commitar direto na main). Commits devem ser feitos via agent `caverman-commit`; se ele não estiver disponível, perguntar à usuária antes de commitar de outra forma.

## Protocolo de economia de tokens

- **Leitura única**: fontes (transcrição + 4 arquivos-chave do código) já foram lidas; use apenas o Mapa de Âncoras. Se precisar conferir um trecho, use `grep` pontual, nunca leitura integral.
- **1 fase por sessão** (ou até 2 curtas): ao concluir e commitar, sugerir `/compact` ou nova sessão.
- **Modelo por fase**: Fases 1–4 (redação: ADRs, RFC, FDD, PRD) → Opus/Fable (qualidade de escrita e fidelidade). Fase 5 (tracker, varredura mecânica) e Fase 7 (verificação por script) → Sonnet. Correções pontuais de formatação → Haiku.
- **Verificação por script, não por releitura**: usar `~/.claude/skills/design-docs/scripts/check_traceability.py`.
- **Não usar subagentes** para redação (cada spawn re-deriva contexto do zero = desperdício).

## Estado das fases

- [x] **Fase 0** — Este arquivo criado na raiz
- [x] **Fase 0.5** — Skill `design-docs` criada em `~/.claude/skills/design-docs/` (SKILL.md + 5 references + script de verificação)
- [x] **Fase 1** — 7 ADRs em `docs/adrs/` + índice no `docs/adrs/README.md` → commit `docs: ADRs 001-007`
- [x] **Fase 2** — `docs/RFC.md` (2–4 págs) → commit `docs: RFC`
- [x] **Fase 3** — `docs/FDD.md` → commit `docs: FDD`
- [x] **Fase 4** — `docs/PRD.md` → commit `docs: PRD`
- [x] **Fase 5** — `docs/TRACKER.md` (101 linhas; 85% TRANSCRICAO / 15 CODIGO) → commit `docs: tracker de rastreabilidade`
- [x] **Fase 6** — `README.md` substituído pelo processo (enunciado original em `git show aabb758:README.md`) → commit `docs: README do processo`
- [x] **Fase 7** — Verificação automatizada verde (525 timestamps, 190 caminhos, 14 docs) + `DESAFIOS.md` → commit final

> Todas as fases concluídas e verificadas; entrega consolidada no PR da branch `docs/design-docs-webhooks`.

---

## Mapa de Âncoras (extraído de TRANSCRICAO.md — NÃO reler a fonte)

### Decisões → ADRs (formato MADR: Status, Contexto, Decisão, Alternativas Consideradas, Consequências ±)

| ADR | Arquivo | Decisão | Âncoras |
|---|---|---|---|
| 001 | `ADR-001-padrao-outbox-no-mysql.md` | Outbox no MySQL, inserção na mesma transação do status | [09:04] Bruno (síncrono descartado: transação pesada, rollback impossível), [09:06] Diego (define outbox), [09:07] Larissa+Diego (Redis Streams descartado: infra extra, time pequeno), [09:08] Diego (índices status+created_at, batch), [09:08] Larissa (decisão) |
| 002 | `ADR-002-worker-processo-separado-em-polling.md` | Worker separado, polling 2s | [09:09] Diego (polling 2s; trigger MySQL descartada: não notifica processo externo), [09:10] Larissa (latência mín. 2s aceita), [09:11] Diego (processo separado; se API reinicia perde worker), [09:11] Larissa (`src/worker.ts` proposto, `npm run worker`), [09:30] Bruno (PrismaClient separado por processo, mesma DATABASE_URL) |
| 003 | `ADR-003-retry-backoff-exponencial-e-dlq.md` | 5 tentativas, backoff 1m/5m/30m/2h/12h (~15h), DLQ em tabela separada | [09:15] Diego (backoff; retry infinito descartado: evento pendurado), [09:16] Diego (3 descartado: mata cliente em manutenção de 2h), [09:17] Diego (progressão), [09:17] Larissa (decisão), [09:18] Diego (`webhook_dead_letter` separada vs flag failed; replay admin) |
| 004 | `ADR-004-hmac-sha256-com-secret-por-endpoint.md` | HMAC-SHA256 sobre o corpo, secret única por endpoint, rotação com grace 24h | [09:19–09:20] Sofia (autenticidade+integridade, X-Signature), [09:20] Sofia (SHA-256 padrão de mercado), [09:21] Sofia (secret global descartada: vaza uma vaza tudo; rotação 24h), [09:22] Diego (caso real de vazamento), [09:22] Sofia (decisão) |
| 005 | `ADR-005-entrega-at-least-once-com-x-event-id.md` | At-least-once; dedup pelo cliente via X-Event-Id (UUID gerado na inserção) | [09:24] Diego (at-least-once), [09:25] Diego (X-Event-Id UUID; exactly-once descartado: coordenação bilateral complexa; padrão Stripe/GitHub), [09:25] Sofia (responsabilidade no cliente), [09:26] Marcos (documenta no portal), [09:26] Larissa (decisão) |
| 006 | `ADR-006-reuso-dos-padroes-existentes.md` | Módulo `src/modules/webhooks` no padrão do projeto; AppError/WEBHOOK_*/Pino/error middleware/Zod | [09:27] Bruno (padrão modular controller/service/repository/routes/schemas), [09:28] Bruno (worker: entry `src/worker.ts` proposto + `webhook.processor.ts` no módulo; códigos WEBHOOK_NOT_FOUND, WEBHOOK_INVALID_URL, WEBHOOK_SECRET_REQUIRED), [09:29] Larissa (prefixo WEBHOOK_), [09:29] Bruno (Pino; error middleware sem mudança), [09:30] Larissa (decisão: reuso máximo). **Referencia arquivos reais** (ver lista CÓDIGO) |
| 007 | `ADR-007-payload-snapshot-na-insercao.md` | Payload renderizado (snapshot) na inserção da outbox; PK UUID | [09:51] Diego+Larissa (UUID segue padrão do projeto), [09:51] Bruno (dúvida snapshot vs render no envio), [09:52] Larissa (snapshot: evento reflete estado do momento; render tardio descartado: "caso esquisito" se pedido mudar), [09:52] Diego+Bruno (decidido) |

### Fora de escopo / adiado (NUNCA como requisito)

| Item | Âncora |
|---|---|
| E-mail de alerta de falhas ao cliente | [09:37] Marcos (pediu), [09:37] Larissa (negou; "talvez próxima fase"), [09:38] Marcos ("futuro") |
| Rate limiting de envio | [09:38] Diego (levantou), [09:39] Diego+Larissa ("observar e decidir depois") |
| Dashboard visual | [09:39] Marcos (pediu), [09:40] Larissa (projeto separado do frontend) |
| Arquivamento de linhas entregues (~30 dias) | [09:08] Diego ("fora do escopo dessa feature") |
| Escala multi-worker / particionamento | [09:13] Diego ("problema do futuro") |
| Ordering global | [09:13] Larissa (limitação conhecida: só por order_id, single-worker) |
| Webhooks inbound | [09:02] Marcos (só outbound) |
| Endurecimento de roles no CRUD | [09:37] Sofia ("mais pra frente") |
| Exactly-once | [09:25] Diego (descartado) |

### Questões em aberto (RFC, ≥2)
Rate limiting [09:39]; escala multi-worker [09:13]; endurecimento de roles [09:37]; política de arquivamento da outbox [09:08].

### Alternativas descartadas (RFC, ≥2 com trade-off)
Dispatch síncrono no changeStatus [09:04–09:06]; Redis Streams [09:07]; trigger de banco [09:09]; retry 3x / infinito [09:15–09:16]; secret global [09:21]; exactly-once [09:25]; flag "failed" na outbox em vez de DLQ separada [09:17–09:18].

### Endpoints (FDD, ≥4 com request/response; temos 7)

| # | Endpoint | Âncora |
|---|---|---|
| 1 | `POST /api/v1/webhooks` — cria; secret gerada e devolvida; customer_id no body (não do JWT [09:32] Larissa) | [09:31] Marcos |
| 2 | `GET /api/v1/webhooks` — lista por customer | [09:33] Bruno |
| 3 | `PATCH /api/v1/webhooks/:id` | [09:33] Bruno |
| 4 | `DELETE /api/v1/webhooks/:id` | [09:33] Bruno |
| 5 | `GET /api/v1/webhooks/:id/deliveries` — últimos 100, sucesso/falha, payload, response, tempo | [09:34] Marcos |
| 6 | `POST /api/v1/webhooks/:id/rotate-secret` — grace 24h | [09:21] Sofia |
| 7 | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — role ADMIN, log de auditoria | [09:18] Diego, [09:35] Diego, [09:36] Sofia+Larissa (requireRole) |

CRUD: qualquer role autenticada [09:36] Marcos + [09:37] Sofia. Envelope de erro `{ error: { code, message, details? } }` de `src/middlewares/error.middleware.ts`.

### Detalhes técnicos fixados (FDD)

- Payload JSON: event_id, event_type `order.status_changed`, timestamp ISO 8601, order_id, order_number, from_status, to_status, customer_id, total_cents; **sem items** (cliente usa GET /orders/:id) — [09:43] Diego; enxuto [09:44] Bruno
- Headers: `X-Event-Id`, `X-Signature`, `X-Timestamp` (anti-replay), `Content-Type: application/json` [09:44] Diego; `X-Webhook-Id` [09:44] Sofia
- Timeout HTTP worker: 10s [09:42] Diego; polling 2s [09:09]; payload máx 64KB → erro [09:23] Sofia + [09:24] Diego/Larissa; HTTPS obrigatório validado no Zod [09:23] Sofia
- Filtro de status aplicado **na inserção** da outbox (se nenhum webhook quer o status, não insere) [09:33] Marcos + [09:34] Bruno/Diego
- Integração: `publishWebhookEvent(tx, order, fromStatus, toStatus)` — função que recebe o tx client, chamada dentro da transação do changeStatus [09:41] Bruno + [09:41] Diego ("função pura recebendo tx"); se outbox falhar → rollback [09:40] Bruno
- Config webhook: url + secret + customer_id + ativo [09:21] Bruno/Sofia + lista de status [09:31/09:33] Marcos
- Outbox: status pendente/processando/falhou/entregue, índices em status e created_at, batch pequeno [09:08] Diego
- Estimativa: 3 sprints [09:46] Larissa; +2 dias revisão de segurança Sofia [09:46]; prazo Atlas fim de novembro [09:45] Marcos
- Negócio: clientes Atlas Comercial, MaxDistribuição, Nova Cargo; hoje fazem polling em GET /orders (integração lenta e cara); ameaça de churn da Atlas até fim do trimestre [09:00] Marcos; "tempo real" = <10s [09:02] Marcos

### Fatos do CÓDIGO (leitura única já feita — citar sem reler)

| Arquivo | Fato relevante |
|---|---|
| `src/modules/orders/order.service.ts` | `changeStatus` roda em `prisma.$transaction`: valida `canTransition`, debita/repõe estoque, `tx.order.update`, `tx.orderStatusHistory.create`. Inserção na outbox entra após o history, no mesmo `tx` (`Prisma.TransactionClient`) |
| `src/modules/orders/order.status.ts` | Máquina de estados: PENDING→PAID→PROCESSING→SHIPPED→DELIVERED; CANCELLED de PENDING/PAID/PROCESSING; `canTransition`, `isTerminal` |
| `src/shared/errors/app-error.ts` | `AppError(message, statusCode, code, details)` — base dos `WEBHOOK_*` |
| `src/shared/errors/http-errors.ts` | `ValidationError`(400), `NotFoundError`(404), `ConflictError`(409), `UnprocessableEntityError`(422); padrão de subclasse com código fixo (ex.: `InsufficientStockError`) |
| `src/middlewares/error.middleware.ts` | Mapeia AppError/Zod/Prisma → `{ error: { code, message, details? } }`; pega WEBHOOK_* sem alteração |
| `src/middlewares/auth.middleware.ts` | JWT bearer + `requireRole` (roles ADMIN/OPERATOR) — replay DLQ usa `requireRole('ADMIN')` |
| `src/middlewares/validate.middleware.ts` | Validação Zod por rota — schema de webhook valida https/64KB |
| `src/shared/logger/index.ts` | Pino; `request-logger.middleware.ts` cria child logger com request id |
| `src/app.ts` + `src/routes/index.ts` | DI manual em `buildControllers`; routers montados sob `/api/v1` |
| `src/server.ts` | Entry da API — espelho para novo `src/worker.ts` (proposto) |
| `prisma/schema.prisma` | Convenções p/ tabelas novas: PK `uuid()` `@db.Char(36)`, `@@map` snake_case, índices explícitos; enum `OrderStatus`; `Order.orderNumber/totalCents/customerId`. Modelos `WebhookEndpoint`/`WebhookOutbox`/`WebhookDelivery`/`WebhookDeadLetter` são PROPOSTAS, não existem |

### Matriz de erros (FDD)

WEBHOOK_NOT_FOUND (404), WEBHOOK_INVALID_URL (400, inclui não-https), WEBHOOK_SECRET_REQUIRED (400) — nomeados em [09:28] Bruno; derivados no mesmo padrão: WEBHOOK_PAYLOAD_TOO_LARGE (422, 64KB [09:24]), WEBHOOK_INVALID_STATUS_FILTER (400, status fora do enum de `order.status.ts`), WEBHOOK_DEAD_LETTER_NOT_FOUND (404, replay [09:18]), WEBHOOK_DELIVERY_TIMEOUT (interno worker, 10s [09:42]), WEBHOOK_MAX_ATTEMPTS_EXCEEDED (interno → DLQ, 5 tentativas [09:15]).

### PRD — mínimos obrigatórios
≥8 RFs (usar RF-01..RF-10: cadastrar/listar/editar/remover/filtro de status/deliveries/rotação/replay-admin/HMAC-headers/notificação at-least-once — âncoras nas tabelas acima); ≥1 objetivo com métrica quantitativa (notificação <10s [09:02]; detecção ≤2s via polling [09:09]); Fora de escopo ≥2 (tabela acima); ≥2 riscos com probabilidade/impacto/mitigação (churn Atlas [09:00]; vazamento de secret [09:21–09:22]; indisponibilidade >15h → DLQ [09:17]).

---

## Especificação por fase

- **Fase 1**: 7 ADRs da tabela + `docs/adrs/README.md` como índice. Carregar `references/adr.md` da skill.
- **Fase 2**: RFC com metadados (autora Larissa; revisores Marcos, Bruno, Diego, Sofia; status "Em revisão"), TL;DR, contexto, proposta com 1 diagrama Mermaid (fluxo outbox→worker→cliente), ≥2 alternativas com trade-off, ≥2 questões em aberto, impacto/riscos, links para os 7 ADRs. SEM payloads/matriz de erros (isso é FDD). Carregar `references/rfc.md`.
- **Fase 3**: FDD com todas as seções do requisito 3 + seção obrigatória "Integração com o sistema existente" (≥4 caminhos da tabela CÓDIGO). Diagramas de sequência Mermaid p/ fluxos (outbox na transação, worker/polling, retry, DLQ/replay). Carregar `references/fdd.md`.
- **Fase 4**: PRD com as 12 seções do requisito 1 + mínimos acima. Carregar `references/prd.md`.
- **Fase 5**: TRACKER varrendo os docs prontos. Formato: `| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |`. Metas: ≥80% dos itens cobertos; ≥70% linhas Fonte=TRANSCRICAO com `[hh:mm] Nome` válido; ≥5 linhas Fonte=CODIGO com caminho existente. Carregar `references/tracker.md`.
- **Fase 6**: README do processo com: Sobre o desafio; Ferramentas de IA; Workflow adotado; ≥2 prompts customizados em blocos de código; Iterações e ajustes (≥2, usar o Diário abaixo); Como navegar a entrega; link para enunciado original (`git show aabb758:README.md`).
- **Fase 7**: rodar `python3 ~/.claude/skills/design-docs/scripts/check_traceability.py --transcript TRANSCRICAO.md --docs docs/ --repo .`; conferir checklist abaixo; corrigir e re-rodar até passar; `git diff` deve estar vazio em `src/ prisma/ tests/`; criar/atualizar `DESAFIOS.md`.

## Checklist de critérios de aceite (condensada do enunciado)

- PRD: todas as seções do req. 1; ≥8 RFs; ≥1 métrica quantitativa; ≥2 itens fora de escopo; ≥2 riscos com prob/impacto/mitigação
- RFC: todas as seções do req. 2; ≥2 alternativas com trade-off; ≥2 questões em aberto; links ≥2 ADRs
- FDD: todas as seções do req. 3; ≥4 endpoints com payloads e status codes; códigos WEBHOOK_*; ≥4 caminhos reais em "Integração"; observabilidade cita métricas+logs+tracing
- ADRs: 5–8 arquivos `ADR-NNN-kebab.md`; seções MADR completas; cobre ≥5 das 6 decisões; ≥1 referencia código real
- TRACKER: formato exato; ≥80% cobertura; ≥70% TRANSCRICAO com timestamp válido; ≥5 linhas CODIGO
- README: seções do req. 6; ≥1 ferramenta de IA; ≥2 prompts em blocos de código; ≥2 iterações concretas
- Geral: nada contradiz transcrição/código; nenhum caminho de arquivo citado é inexistente

## Diário de Iterações (alimenta o README, Fase 6 — registrar fatos reais)

1. **2026-07-16 — Escopo ampliado após aprovação do plano**: usuária pediu skill reutilizável (`design-docs`) para projetos futuros → criada Fase 0.5; escolhida arquitetura de skill suite única com references por documento (DRY) em vez de 5 skills separadas.
2. **2026-07-16 — Requisito de economia de tokens adicionado**: protocolo de leitura única + mapa de âncoras + verificação por script incorporado ao plano e à skill; loop de evals do skill-creator descartado (custo alto) em favor de validação por dogfooding no próprio desafio.
3. **2026-07-16 — Usuária questionou leitura de arquivos do código**: justificada como leitura única para ancorar o FDD em detalhes reais (assinatura do changeStatus, hierarquia de erros, convenções do schema); política registrada: nunca reler fontes, usar o Mapa de Âncoras.
4. **2026-07-16 — Regra de git corrigida em execução**: commit da Fase 0 foi feito direto na main; usuária interrompeu e definiu: nunca commitar na main e usar o agent `caverman-commit`. Main restaurada, trabalho movido para a branch `docs/design-docs-webhooks`, regra persistida em CLAUDE.md global + este plano + memória.
5. **2026-07-16 — Script pegou alucinação de caminho e um falso-positivo**: 1ª rodada acusou `src/worker.ts` citado sem marcação "proposto" (4 ocorrências corrigidas nos docs); 2ª rodada expôs bug do próprio script (regex capturava `docs/scripts/...` dentro de `design-docs/scripts/...`) — corrigido na skill (lookbehind), não em contorno local. Rodada final: verde.
