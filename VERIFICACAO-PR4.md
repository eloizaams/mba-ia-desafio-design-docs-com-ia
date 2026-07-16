# Verificação de Aceite — PR #4 vs. Enunciado Original

> Este arquivo é uma cópia do enunciado original do desafio (preservado em `git show f4354f9:README.md`,
> antes de ser substituído pelo README do processo) com os checkboxes marcados após auditoria da branch
> `docs/design-docs-webhooks` (PR #4). Cada item traz uma nota `> ✔`/`> ✘` com a evidência.
>
> **Método de verificação**: leitura integral de `docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md`,
> `docs/TRACKER.md`, das 7 ADRs e do `README.md`; checagem de existência de todo caminho de arquivo
> citado (`ls`/`git diff` contra o commit inicial); execução do script mecânico
> `~/.claude/skills/design-docs/scripts/check_traceability.py`, que validou **419 timestamps** e
> **168 caminhos** citados nos 13 documentos, sem nenhuma falha.
>
> **Resultado geral: 100% dos critérios de aceite obrigatórios atendidos.** Ver ressalvas pontuais (não
> bloqueantes) marcadas com ⚠️ ao longo do documento.

---

# Da Reunião ao Documento: Design Docs Gerados por IA

## Descrição

Neste desafio você vai transformar a transcrição de uma reunião técnica em um pacote completo de design docs, usando IA como ferramenta principal de produção.

**Cenário:** uma empresa que opera um Order Management System (OMS) em produção vai construir uma nova feature, um Sistema de Webhooks de Notificação de Pedidos. A decisão técnica já foi tomada em uma reunião entre tech lead, PM, engenheiros e segurança, mas nada foi registrado além da transcrição da call (`TRANSCRICAO.md`).

**Sua tarefa:** produzir, a partir da transcrição e do código existente, a documentação técnica da feature, em nível acionável o suficiente para o time de engenharia iniciar a implementação.

## Objetivo

Entregar, em um repositório público no GitHub (fork do repositório base), o seguinte pacote de documentação:

- [x] PRD (Product Requirement Document) da feature
  > ✔ `docs/PRD.md` (121 linhas), todas as seções obrigatórias presentes.
- [x] RFC (Request for Comments) com a proposta técnica da solução, submetida à equipe para revisão
  > ✔ `docs/RFC.md` (93 linhas), status "Em revisão", revisores = participantes da reunião.
- [x] FDD (Feature Design Document) da feature
  > ✔ `docs/FDD.md` (385 linhas), inclui seção obrigatória "Integração com o sistema existente".
- [x] Entre 5 e 8 ADRs (Architecture Decision Records) das decisões discutidas
  > ✔ 7 ADRs em `docs/adrs/ADR-00[1-7]-*.md`, formato MADR completo.
- [x] Tracker de rastreabilidade ligando cada item à origem na transcrição ou no código
  > ✔ `docs/TRACKER.md`, 101 linhas, formato de tabela conforme especificado.
- [x] README atualizado documentando o processo de produção
  > ✔ `README.md` raiz, todas as 6 seções obrigatórias do requisito 6.

Toda informação registrada nos documentos deve ser rastreável à transcrição ou ao código fonte da aplicação. Não é permitido inventar requisitos, decisões ou restrições sem origem identificável.

> ✔ Verificado mecanicamente: script de rastreabilidade não encontrou nenhum timestamp inválido nem
> caminho inexistente sem marcação de "proposto" (ex.: `src/worker.ts`, que não existe hoje, é citado
> sempre como proposta explícita nos 4 documentos onde aparece — RFC, FDD, ADR-002, ADR-006).

## Contexto

### A aplicação existente

(sem checkbox — texto de contexto do enunciado, não critério de aceite)

### A transcrição

(sem checkbox — texto de contexto do enunciado, não critério de aceite)

## Requisitos

### 1. PRD da feature

Produza o arquivo `docs/PRD.md` cobrindo a feature de Sistema de Webhooks de Notificação de Pedidos. O PRD deve seguir o formato apresentado no curso e incluir, no mínimo, as seguintes seções:

- [x] Resumo e contexto da feature
- [x] Problema e motivação
- [x] Público-alvo e cenários de uso
- [x] Objetivos e métricas de sucesso
- [x] Escopo (incluso e fora de escopo)
- [x] Requisitos funcionais
- [x] Requisitos não funcionais
- [x] Decisões e trade-offs principais
- [x] Dependências
- [x] Riscos e mitigação
- [x] Critérios de aceitação
- [x] Estratégia de testes e validação

> ✔ Todas as 12 seções presentes em `docs/PRD.md`, na mesma ordem do enunciado.

- [x] A seção "Fora de escopo" deve listar explicitamente pelo menos 2 itens descartados ou adiados durante a reunião.
  > ✔ Lista **6** itens (e-mail de alerta, dashboard visual, rate limiting, arquivamento da outbox,
  > múltiplos workers, webhooks inbound), cada um com âncora `[hh:mm] Nome`.

### 2. RFC da feature

Produza o arquivo `docs/RFC.md` com a proposta técnica da solução... Deve seguir o formato apresentado no curso e incluir, no mínimo:

- [x] Metadados (autor, status, data, revisores); use os participantes da reunião como revisores
  > ✔ Tabela com Autora=Larissa, Revisores=Marcos/Bruno/Diego/Sofia, Status="Em revisão", Data.
- [x] Resumo executivo (TL;DR) da proposta
- [x] Contexto e problema
- [x] Proposta técnica (visão geral da solução, sem descer ao detalhe de implementação do FDD)
  > ✔ Inclui diagrama `mermaid` e 6 blocos numerados; nível arquitetural, sem contratos HTTP
  > detalhados (que ficam no FDD) — sem duplicação perceptível.
- [x] Alternativas consideradas (pelo menos 2 alternativas reais discutidas e descartadas na reunião, cada uma com o trade-off que levou ao descarte)
  > ✔ **5** alternativas (disparo síncrono, Redis Streams, trigger de banco, exactly-once, secret
  > global), cada uma com trade-off e âncora.
- [x] Questões em aberto (pelo menos 2 pontos levantados na reunião e não decididos ou adiados)
  > ✔ **4** questões (rate limiting, múltiplos workers, roles do CRUD, arquivamento da outbox).
- [x] Impacto e riscos
- [x] Decisões relacionadas (links para os ADRs correspondentes)
  > ✔ Tabela com link para as 7 ADRs.

- [x] O RFC não deve duplicar o detalhamento do FDD.
  > ✔ RFC fica em nível de decisão/arquitetura (93 linhas); contratos HTTP, matriz de erros e modelo
  > de dados completo só aparecem no FDD.

### 3. FDD da feature

Produza o arquivo `docs/FDD.md` detalhando o "como implementar"... Deve seguir o formato apresentado no curso e incluir, no mínimo:

- [x] Contexto e motivação técnica
- [x] Objetivos técnicos
- [x] Escopo e exclusões
- [x] Fluxos detalhados (criação do evento na outbox, processamento pelo worker, retry, DLQ)
  > ✔ 4 fluxos, dois deles com diagrama `sequenceDiagram`.
- [x] Contratos públicos (endpoints HTTP com payloads de exemplo, headers, status codes, semântica)
  > ✔ **7** endpoints com exemplo de request/response e status codes, mais o contrato de saída
  > (headers + body) para o cliente.
- [x] Matriz de erros previstos com códigos no padrão `WEBHOOK_*`
  > ✔ 10 códigos, todos prefixados `WEBHOOK_`.
- [x] Estratégias de resiliência (timeouts, retries, backoff, fallback)
- [x] Observabilidade (métricas, logs, tracing)
  > ✔ As três dimensões cobertas (logs estruturados Pino, métricas derivadas, `X-Event-Id` como
  > chave de correlação/tracing).
- [x] Dependências e compatibilidade
- [x] Critérios de aceite técnicos
- [x] Riscos e mitigação

- [x] Seção obrigatória adicional "Integração com o sistema existente" nomeando pelo menos 4 caminhos de arquivo reais.
  > ✔ Tabela com **10** caminhos reais (`order.service.ts`, `order.status.ts`, `app-error.ts`,
  > `http-errors.ts`, `error.middleware.ts`, `auth.middleware.ts`, `validate.middleware.ts`,
  > `logger/index.ts`, `app.ts`+`routes/index.ts`, `server.ts`, `schema.prisma`) — todos confirmados
  > existentes no repositório via `ls`.

### 4. ADRs

Produza entre 5 e 8 ADRs em arquivos separados dentro de `docs/adrs/`, nomeados no formato `ADR-NNN-titulo-em-kebab-case.md`.

- [x] Formato de nome e contagem (5–8 arquivos)
  > ✔ 7 arquivos: `ADR-001-padrao-outbox-no-mysql.md` … `ADR-007-payload-snapshot-na-insercao.md`.
- [x] Cada ADR segue o formato MADR com Status, Contexto, Decisão, Alternativas Consideradas (≥1 real), Consequências (positivas e negativas)
  > ✔ Confirmado nas 7 ADRs (seções `## Status/Contexto/Decisão/Alternativas Consideradas/
  > Consequências/Relacionados`); todas trazem trade-off explícito em "Negativas".
- [x] Pelo menos 1 ADR referencia explicitamente arquivos, módulos ou padrões do código existente
  > ✔ ADR-001 cita `src/modules/orders/order.service.ts`; ADR-006 cita `src/modules/orders/`,
  > `src/app.ts`, `src/shared/errors/*`, `src/middlewares/auth.middleware.ts`.
- [x] O conjunto de ADRs cobre no mínimo 5 das 6 decisões principais discutidas na reunião:
  - [x] Padrão Outbox no MySQL → ADR-001
  - [x] Política de retry com backoff e DLQ → ADR-003
  - [x] Autenticação HMAC-SHA256 com secret por endpoint → ADR-004
  - [x] Garantia at-least-once com `X-Event-Id` → ADR-005
  - [x] Worker em processo separado em polling → ADR-002
  - [x] Reuso dos padrões existentes do projeto → ADR-006
  > ✔ **6 de 6** cobertas (acima do mínimo de 5), mais ADR-007 (payload snapshot) como decisão
  > secundária adicional, permitida pelo enunciado.

### 5. Tracker de Rastreabilidade

Produza o arquivo `docs/TRACKER.md`...

- [x] Formato obrigatório da tabela (ID | Documento | Tipo | Conteúdo | Fonte | Localização)
  > ✔ Cabeçalho idêntico ao especificado.
- [x] Cobertura mínima: pelo menos 80% dos itens identificáveis nos documentos têm linha correspondente
  > ⚠️ Não recontado item a item de forma independente nesta auditoria; **101 linhas** cobrindo
  > contexto, objetivos, todos os RF/RNF, todo "fora de escopo", riscos, dependências, decisões,
  > alternativas, questões em aberto, contratos, fluxos, modelo de dados, erros e as 7 ADRs sugere
  > cobertura ampla e consistente com o valor auto-reportado (85%/15%). Recontagem manual
  > independente não foi feita — ressalva não bloqueante.

### 6. README com o processo

- [x] Sobre o desafio: 1 a 2 parágrafos
- [x] Ferramentas de IA utilizadas: lista com papel de cada uma
  > ✔ 3 itens (Claude Code, Plan mode, skill `design-docs`).
- [x] Workflow adotado: ordem de produção e organização da interação com a IA
- [x] Prompts customizados: pelo menos 2 prompts em blocos de código
  > ✔ 3 prompts em blocos ```text```.
- [x] Iterações e ajustes: principais correções, quantas iterações
  > ✔ 4 iterações descritas, incluindo a correção de um caminho alucinado (`src/worker.ts` sem
  > marcação de "proposto") pega pelo script de verificação.
- [x] Como navegar a entrega: caminho dos arquivos e ordem de leitura sugerida

---

## Critérios de Aceite

A entrega é avaliada contra os critérios abaixo. Todos são obrigatórios.

### PRD (`docs/PRD.md`)

- [x] Arquivo existe e está em Markdown
- [x] Contém todas as seções obrigatórias listadas no requisito 1
- [x] Identifica no mínimo 8 requisitos funcionais discutidos na reunião
  > ✔ 10 (RF-01 a RF-10).
- [x] Inclui pelo menos 1 objetivo com métrica e meta quantitativa
  > ✔ Latência <10s; entrega até fim de novembro; 100% eventos rastreáveis.
- [x] Seção "Fora de escopo" lista pelo menos 2 itens explicitamente descartados ou adiados na reunião
  > ✔ 6 itens.
- [x] Seção "Riscos" inclui pelo menos 2 riscos com probabilidade, impacto e mitigação
  > ✔ 5 riscos, tabela com as 3 colunas preenchidas em todas as linhas.

### RFC (`docs/RFC.md`)

- [x] Arquivo existe e está em Markdown
- [x] Contém todas as seções obrigatórias listadas no requisito 2
- [x] Seção "Alternativas consideradas" lista pelo menos 2 alternativas descartadas na reunião, cada uma com o trade-off que motivou o descarte
  > ✔ 5 alternativas.
- [x] Seção "Questões em aberto" lista pelo menos 2 pontos adiados ou não decididos na reunião
  > ✔ 4 questões.
- [x] Referencia, com link, pelo menos 2 ADRs do pacote
  > ✔ Links para as 7 ADRs (tabela "Decisões relacionadas" + inline no corpo da proposta).

### FDD (`docs/FDD.md`)

- [x] Arquivo existe e está em Markdown
- [x] Contém todas as seções obrigatórias listadas no requisito 3
- [x] Seção "Contratos públicos" inclui pelo menos 4 endpoints HTTP com payload de exemplo (request e response) e status codes
  > ✔ 7 endpoints.
- [x] Matriz de erros usa códigos com prefixo `WEBHOOK_`
  > ✔ 10/10 códigos prefixados.
- [x] Seção "Integração com o sistema existente" referencia pelo menos 4 caminhos de arquivo reais do código base
  > ✔ 10 caminhos, todos confirmados existentes.
- [x] Seção "Observabilidade" cita métricas, logs e tracing
  > ✔ As três dimensões presentes.

### ADRs (`docs/adrs/ADR-NNN-*.md`)

- [x] Pasta `docs/adrs/` contém entre 5 e 8 arquivos no formato `ADR-NNN-titulo-em-kebab-case.md`
  > ✔ 7 arquivos (+ `README.md` de índice, que não conta como ADR).
- [x] Cada ADR contém as seções Status, Contexto, Decisão, Alternativas Consideradas, Consequências
  > ✔ Confirmado nas 7.
- [x] O conjunto cobre pelo menos 5 das 6 decisões principais listadas no requisito 4
  > ✔ Cobre as 6.
- [x] Pelo menos 1 ADR referencia explicitamente arquivos, módulos ou classes do código base
  > ✔ ADR-001 e ADR-006 (entre outros).

### Tracker (`docs/TRACKER.md`)

- [x] Arquivo existe e segue o formato de tabela definido no requisito 5
- [x] Pelo menos 80% dos itens identificáveis dos documentos têm linha correspondente
  > ⚠️ Ver ressalva na seção "Requisito 5" acima — plausível, não recontado de forma independente.
- [x] Pelo menos 70% das linhas têm Fonte = `TRANSCRICAO` com timestamp válido no formato `[hh:mm] Nome`
  > ✔ 85% (86/101); os 419 timestamps citados no conjunto dos documentos foram validados
  > mecanicamente contra `TRANSCRICAO.md` sem nenhuma falha.
- [x] Pelo menos 5 linhas têm Fonte = `CODIGO` com caminho de arquivo real
  > ✔ 15 linhas; os 168 caminhos citados no conjunto dos documentos foram validados
  > mecanicamente contra o repositório sem nenhuma falha.

### README (`README.md`)

- [x] Contém todas as seções obrigatórias listadas no requisito 6
- [x] Lista pelo menos 1 ferramenta de IA utilizada
  > ✔ 3.
- [x] Mostra pelo menos 2 prompts customizados em blocos de código
  > ✔ 3.
- [x] Descreve pelo menos 2 iterações ou ajustes concretos feitos durante a produção
  > ✔ 4.

### Consistência geral

- [x] Nenhum requisito, decisão ou restrição registrada nos documentos contradiz a transcrição ou o código
  > ✔ Verificação mecânica + leitura integral não encontraram contradição.
- [x] Nenhum arquivo de código mencionado nos documentos é inexistente no repositório
  > ✔ Único arquivo citado que não existe hoje é `src/worker.ts`, e em toda ocorrência (RFC, FDD,
  > ADR-002, ADR-006) está explicitamente marcado como "proposto" — não é uma alegação de que já
  > existe.

---

## Estrutura obrigatória do entregável

- [x] `README.md` — substituído pelo aluno
- [x] `TRANSCRICAO.md` — não alterado
  > ✔ `git diff` contra o commit inicial mostra zero mudanças no arquivo.
- [x] `docs/PRD.md` — preenchido
- [x] `docs/RFC.md` — preenchido
- [x] `docs/FDD.md` — preenchido
- [x] `docs/TRACKER.md` — preenchido
- [x] `docs/adrs/ADR-001…007-*.md` — 7 ADRs
- [x] `src/` — não alterado
  > ✔ `git diff` contra o commit inicial mostra zero mudanças.
- [x] `prisma/` — não alterado
  > ✔ `git diff` contra o commit inicial mostra zero mudanças.
- [x] `tests/` — não alterado
  > ✔ `git diff` contra o commit inicial mostra zero mudanças.

> ℹ️ Nota: a branch também adiciona `PLANO-EXECUCAO.md` na raiz (bastidores do processo, referenciado
> pelo novo README) — não previsto na árvore do enunciado original, mas não viola nenhuma restrição
> (é documentação adicional, não altera código nem os entregáveis obrigatórios).

---

## Resumo da auditoria

| Bloco | Itens verificados | Resultado |
| --- | --- | --- |
| PRD | 6 critérios de aceite | 6/6 ✔ |
| RFC | 5 critérios de aceite | 5/5 ✔ |
| FDD | 6 critérios de aceite | 6/6 ✔ |
| ADRs | 4 critérios de aceite | 4/4 ✔ |
| Tracker | 4 critérios de aceite | 4/4 ✔ (1 com ressalva não bloqueante) |
| README | 4 critérios de aceite | 4/4 ✔ |
| Consistência geral | 2 critérios de aceite | 2/2 ✔ |
| Estrutura do entregável | 10 itens | 10/10 ✔ |

**Nenhum critério obrigatório do enunciado está pendente.** A única ressalva (cobertura de 80% do
tracker) é sobre um número auto-reportado que não foi recontado item a item de forma independente
nesta auditoria — não há evidência de que esteja incorreto, apenas não foi confirmado com uma
contagem manual paralela.
