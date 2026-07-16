# CLAUDE.md

Este arquivo fornece orientação ao Claude Code (claude.ai/code) para trabalhar com código neste repositório.

## O que é este repositório

Este é um repositório de entrega **somente documental**, não um repositório de desenvolvimento de feature. O enunciado completo do desafio está em `README.md` (conteúdo atual, até ser substituído — ver abaixo). Resumindo:

- Um time fictício de um Order Management System (OMS) fez uma reunião para decidir uma nova feature de "Webhooks de Notificação de Pedidos". Nada foi registrado além da transcrição literal da call em `TRANSCRICAO.md` (formato `[hh:mm] Nome: fala`, ~55 min, 5 participantes: Larissa/Tech Lead, Marcos/PM, Bruno/Eng Pleno, Diego/Eng Sênior, Sofia/Segurança).
- A tarefa é produzir um pacote completo de design docs para essa feature de webhooks, derivado **apenas** de `TRANSCRICAO.md` e do código existente em `src/`/`prisma/` — sem inventar requisitos.
- O entregável é documentação. **`src/`, `prisma/`, `tests/` e arquivos de configuração não devem ser modificados.** A aplicação serve apenas como contexto/referência; hoje ela não tem nenhum mecanismo de webhook, evento, fila ou notificação — essa ausência é proposital (é exatamente o que a feature vai preencher).

## Entregáveis e onde ficam

| Arquivo | Propósito |
| --- | --- |
| `docs/PRD.md` | Product Requirements — problema, escopo, métricas de sucesso. Atualmente é um stub (`<!-- documento a ser elaborado -->`). |
| `docs/RFC.md` | Proposta técnica para revisão — abordagem, alternativas discutidas e descartadas, questões em aberto. Conciso (2–4 páginas); sem detalhe de nível de implementação. Atualmente é um stub. |
| `docs/FDD.md` | Feature Design Document — detalhe de implementação: fluxos, contratos HTTP, matriz de erros (códigos `WEBHOOK_*`), resiliência, observabilidade, e uma seção obrigatória "Integração com o sistema existente" citando ≥4 caminhos de arquivo reais. Atualmente é um stub. |
| `docs/adrs/ADR-NNN-titulo-em-kebab-case.md` | 5–8 Architecture Decision Records individuais (estilo MADR: Status, Contexto, Decisão, Alternativas Consideradas, Consequências). O diretório atualmente só tem um `README.md` de placeholder. |
| `docs/TRACKER.md` | Tabela de rastreabilidade mapeando cada requisito/decisão/restrição dos outros documentos de volta a um timestamp+falante de `TRANSCRICAO` ou a um caminho de arquivo de `CODIGO`. Atualmente é um stub. |
| `README.md` | Deve ser substituído pela documentação do *processo de produção* (ferramentas usadas, workflow, prompts, iterações) — não o README da aplicação. O conteúdo atual é o próprio enunciado do desafio. |

A altura de cada documento importa e está detalhada em `README.md`: PRD = produto/por quê, RFC = arquitetura/o que propomos, ADRs = decisões pontuais fechadas, FDD = implementação/como construir, Tracker = rastreabilidade transversal. Profundidade duplicada entre RFC e FDD é sinal de que algo está no lugar errado.

As seis decisões arquiteturais candidatas a cobrir nos ADRs (vindas da transcrição) são: padrão Outbox no MySQL, política de retry com backoff + DLQ, autenticação HMAC-SHA256 com secret por endpoint, garantia at-least-once via `X-Event-Id`, worker em processo separado em polling, e reuso dos padrões existentes do projeto.

Os critérios de aceite completos (seções obrigatórias, contagens mínimas, restrições de formato) estão enumerados em `README.md` na seção "Critérios de Aceite" — consulte essa checklist diretamente em vez de confiar numa paráfrase.

## Método de trabalho

- Todo fato, requisito, decisão ou restrição escrito em `docs/` precisa ser rastreável a `TRANSCRICAO.md` (citando `[hh:mm] Nome`) ou a um caminho real em `src/`/`prisma/`. Se uma afirmação não pode ser fixada em uma dessas fontes, ela não deve entrar nos documentos — é exatamente para isso que `docs/TRACKER.md` existe.
- A transcrição contém decisões explicitamente descartadas ou adiadas para uma fase futura. Trate-as como *fora de escopo*, não como requisitos — fazer uma ideia descartada aparecer como requisito real é alucinação, não achado.
- Ordem de produção sugerida (de `README.md`): ADRs primeiro (são o esqueleto) → RFC (referencia os ADRs) → FDD (constrói em cima do RFC) → PRD (mais alto nível, escrito por último como consolidação) → Tracker (em paralelo ou ao final) → README do processo (por último, quando o processo já estiver completo).

## Arquitetura da aplicação (somente referência — para embasar os docs, não para editar)

Node.js + TypeScript (ESM, strict), Express, Prisma ORM sobre MySQL.

- **Camadas por módulo** (`src/modules/{auth,users,customers,products,orders}/`): `*.routes.ts` → `*.controller.ts` → `*.service.ts` → `*.repository.ts`, com `*.schemas.ts` guardando os schemas de validação Zod. Os controllers são conectados via injeção de dependência manual em `src/app.ts` (`buildControllers`); os routers são montados sob `/api/v1` em `src/routes/index.ts`.
- **Máquina de estados do pedido** (`src/modules/orders/order.status.ts`): uma tabela de transições fixa (`PENDING → PAID → PROCESSING → SHIPPED → DELIVERED`, com `CANCELLED` alcançável a partir de `PENDING`/`PAID`/`PROCESSING`). `shouldDebitStock`/`shouldReplenishStock` dependem de transições específicas.
- **`OrderService.changeStatus`** (`src/modules/orders/order.service.ts`) é o núcleo transacional no qual a feature de webhooks vai se conectar: dentro de um único `prisma.$transaction`, valida a transição, debita/repõe `Product.stockQuantity`, atualiza `Order.status`, e insere uma linha em `OrderStatusHistory` — tudo atomicamente. Qualquer escrita de webhook/outbox que precise ser atômica com uma mudança de status precisa entrar nessa mesma transação.
- **Modelo de erros**: `AppError` (`src/shared/errors/app-error.ts`) é a classe base que carrega `statusCode`/`errorCode`/`details`; os erros concretos ficam em `src/shared/errors/http-errors.ts` (`ValidationError`, `NotFoundError`, `ConflictError`, `UnprocessableEntityError`, `InvalidStatusTransitionError`, `InsufficientStockError`, etc.). `src/middlewares/error.middleware.ts` é o único lugar que mapeia erros (incluindo Zod e códigos de erro conhecidos do Prisma) para respostas HTTP no formato `{ error: { code, message, details? } }`. Novos códigos `WEBHOOK_*` devem seguir esse mesmo padrão de subclasse de `AppError`.
- **Auth**: tokens JWT bearer (`src/middlewares/auth.middleware.ts`), papéis `ADMIN`/`OPERATOR`; `requireRole(...)` protege as rotas.
- **Logging**: Pino, via `src/shared/logger/index.ts` e o `request-logger.middleware.ts` (child logger por requisição com request id).
- **Modelo de dados** (`prisma/schema.prisma`): `User`, `Customer`, `Product`, `Order`, `OrderItem`, `OrderStatusHistory`, `OrderNumberSequence`. Nenhuma tabela de webhook/evento/outbox existe ainda — qualquer tabela desse tipo é uma proposta nova, não schema existente.

## Comandos (para explorar/rodar a aplicação de referência apenas — não usar para alterar os entregáveis)

```bash
npm run dev          # servidor de dev com tsx watch
npm run build         # tsc -p tsconfig.build.json
npm test               # vitest run (execução única)
npm run test:watch     # vitest em modo watch
npm run lint            # eslint . --ext .ts
npm run format           # prettier --write .
npm run db:migrate        # prisma migrate dev (requer MySQL, ver docker-compose.yml)
npm run db:seed            # tsx prisma/seed.ts
```

Rodar um único arquivo de teste: `npx vitest run tests/orders.test.ts`. O MySQL para dev/testes locais é provisionado via `docker-compose.yml` (`oms-mysql`, porta 3306); as variáveis de ambiente estão documentadas em `.env.example`.
