# ADR-006 — Reuso dos padrões existentes do projeto para o módulo de webhooks

## Status

Aceito — decidido em reunião técnica ([09:30] Larissa: "Decisão: reuso máximo do que já existe.").

## Contexto

A codebase tem padrões consolidados e a feature de webhooks é o primeiro módulo novo depois deles ([09:27] Bruno). Criar convenções paralelas fragmentaria o projeto e aumentaria o custo de revisão — inclusive o da revisão de segurança já reservada ([09:46] Sofia). Os padrões existentes:

- **Estrutura modular**: cada domínio em `src/modules/<dominio>/` com `*.controller.ts`, `*.service.ts`, `*.repository.ts`, `*.routes.ts` e `*.schemas.ts` (Zod) — ex.: `src/modules/orders/`; controllers ligados por injeção manual em `src/app.ts` e rotas montadas sob `/api/v1` em `src/routes/index.ts`.
- **Erros**: classe base `AppError` (`src/shared/errors/app-error.ts`) com subclasses específicas em `src/shared/errors/http-errors.ts` (ex.: `InsufficientStockError` → `INSUFFICIENT_STOCK`, `InvalidStatusTransitionError` → `INVALID_STATUS_TRANSITION`) ([09:28] Bruno).
- **Tratamento centralizado**: `src/middlewares/error.middleware.ts` já mapeia `AppError`, Zod e Prisma para o envelope HTTP — pegará os erros novos "sem precisar mudar nada" ([09:29] Bruno).
- **Logging**: Pino em todo o projeto (`src/shared/logger/index.ts`) ([09:29] Bruno).
- **Auth**: JWT + `requireRole` (`src/middlewares/auth.middleware.ts`) ([09:36] Larissa).

## Decisão

O módulo de webhooks **segue integralmente os padrões existentes** ([09:30] Larissa):

- Pasta **`src/modules/webhooks/`** (proposta) com a estrutura completa controller/service/repository/routes/schemas ([09:27] Bruno).
- Worker: entry-point separada **`src/worker.ts`** (proposta, espelhando `src/server.ts`), com a lógica de processamento dentro do módulo — `webhook.processor.ts` (proposto) ([09:28] Bruno, [09:11] Larissa).
- Erros como subclasses de `AppError`, com códigos prefixados **`WEBHOOK_`** — ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno, [09:29] Larissa).
- Pino como único logger; nenhum framework novo ([09:29] Bruno).
- Validações nos schemas Zod do módulo (ex.: URL https obrigatória — [09:23] Sofia).
- `requireRole` protege o endpoint admin de replay ([09:36] Larissa).
- Convenções de dados idem: PK UUID como no restante do projeto ([09:51] Larissa: "UUID, segue o padrão do resto do projeto").

## Alternativas Consideradas

### Serviço/stack separado para webhooks — descartada implicitamente

Toda a discussão assumiu "mesmo banco, mesma stack; só não pode ser o mesmo processo" ([09:11] Diego). Um serviço à parte adicionaria deploy, observabilidade e autenticação próprios sem benefício para um time pequeno ([09:07] Diego).

### Novas convenções específicas do módulo (logger novo, formato de erro próprio) — descartada

"Não vamos botar nada novo" ([09:29] Bruno): qualquer convenção paralela quebraria o tratamento centralizado de erros e a uniformidade dos logs, aumentando o custo de manutenção e de revisão.

## Consequências

**Positivas:**

- Curva de entendimento zero para o time: webhooks se lê como qualquer outro módulo ([09:27] Bruno).
- Error middleware e logging funcionam sem alteração ([09:29] Bruno).
- Revisão de segurança mais eficaz por focar no que é realmente novo (HMAC, secrets) ([09:46] Sofia).

**Negativas / trade-offs aceitos:**

- O módulo herda as limitações dos padrões atuais (DI manual em `src/app.ts`, ausência de camada de eventos genérica) — generalizar o outbox para outros domínios ficará para quando houver demanda.
- Worker compartilhando a codebase da API acopla os deploys ao mesmo repositório/artefato, ainda que os processos sejam separados.

## Relacionados

- Concretiza: [ADR-001](ADR-001-padrao-outbox-no-mysql.md) e [ADR-002](ADR-002-worker-processo-separado-em-polling.md) no código existente. Os pontos de integração arquivo a arquivo estão na seção "Integração com o sistema existente" do FDD.
