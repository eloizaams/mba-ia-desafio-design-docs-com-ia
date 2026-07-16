# Da Reunião ao Documento — processo de produção com IA

Documentação do processo usado para produzir o pacote de design docs deste desafio.
O enunciado original foi substituído por este README (como pedido) e permanece acessível no histórico: `git show aabb758:README.md`.

## Sobre o desafio

A partir **apenas** da transcrição de uma reunião técnica (`TRANSCRICAO.md`) e do código existente de um Order Management System (Node.js + TypeScript + Prisma/MySQL), produzir o pacote completo de design docs de uma feature de Webhooks de Notificação de Pedidos: PRD, RFC, FDD, ADRs e um tracker de rastreabilidade — sem inventar nenhum requisito, decisão ou restrição sem origem identificável.

O desafio é menos sobre "escrever documentos" e mais sobre **reger a IA**: separar o que foi decidido do que foi descartado na reunião, ancorar cada afirmação em um timestamp ou em um arquivo real do código, e manter cada documento na sua altura (produto / arquitetura / decisão / implementação) sem duplicação.

## Ferramentas de IA utilizadas

- **Claude Code (modelo Fable 5)** — ferramenta única de produção: exploração do código, extração de âncoras da transcrição, redação de todos os documentos e verificação final.
- **Plan mode do Claude Code** — o planejamento foi feito em modo somente-leitura e aprovado antes de qualquer escrita, gerando o `PLANO-EXECUCAO.md` (fonte de verdade do loop autônomo entre sessões).
- **Skill customizada `design-docs`** (criada durante o desafio, em `~/.claude/skills/design-docs/`) — empacota o método: princípio "nada sem fonte", mapa de âncoras com leitura única das fontes, um template/checklist por tipo de documento (`references/{prd,rfc,adr,fdd,tracker}.md`) e um script de verificação mecânica (`scripts/check_traceability.py`). Reutilizável em projetos futuros.

## Workflow adotado

1. **Planejamento em plan mode**: leitura integral do enunciado e da transcrição, levantamento dos caminhos reais de `src/`/`prisma/`, e produção de um plano aprovado pela autora antes de qualquer documento.
2. **Materialização do plano** em `PLANO-EXECUCAO.md`: regras invioláveis, protocolo de economia de tokens (ler as fontes **uma única vez** e extrair tudo para um Mapa de Âncoras; nas fases seguintes, consultar só o mapa), fases com checkboxes e critérios de aceite condensados — permitindo retomar o trabalho em sessões novas sem reler transcrição nem código.
3. **Criação da skill `design-docs`** antes dos documentos, usando o próprio desafio como validação real (dogfooding).
4. **Produção na ordem de dependência**: ADRs (esqueleto de decisões) → RFC (consolida a proposta e referencia os ADRs) → FDD (implementação sobre a proposta) → PRD (consolidação de mais alto nível) → Tracker (varredura final dos documentos prontos).
5. **Verificação mecânica**: script valida todo `[hh:mm] Nome` citado contra a transcrição, todo caminho de arquivo contra o repositório e as contagens do tracker — sem releitura manual.
6. **Git**: trabalho em branch (`docs/design-docs-webhooks`), um commit por fase.

## Prompts customizados

Prompt inicial (define o modo de trabalho — planejar antes de produzir, com execução autônoma):

```text
Faça o planejamento completo de implementação do desafio proposto no README.md.
Gere um arquivo (use o padrão para esse tipo de demanda) onde tenha tudo que
precisa ser feito para que a implementação completa possa rodar em loop
autônomo sem minha intervenção.
```

Instrução de extração que virou o "Mapa de Âncoras" do `PLANO-EXECUCAO.md` (adaptada do método da skill `design-docs`):

```text
Leia TRANSCRICAO.md UMA ÚNICA VEZ e extraia para o arquivo de trabalho:
1. Decisões fechadas — com âncoras de quem propôs, alternativas descartadas
   (com o trade-off do descarte) e quem/quando bateu o martelo;
2. Requisitos funcionais e não funcionais — com âncora de quem pediu;
3. Itens DESCARTADOS ou ADIADOS — com âncora do descarte (eles nunca viram
   requisito; viram "Fora de escopo");
4. Questões levantadas e não decididas;
5. Fatos do código que os docs vão citar (assinaturas, convenções de schema,
   hierarquia de erros) — verificando cada caminho com ls, nunca de memória.
Depois disso, nunca mais releia as fontes: trabalhe só com o mapa.
```

Especificação de fase usada na redação dos ADRs (do `PLANO-EXECUCAO.md`):

```text
Escreva os 7 ADRs da tabela do Mapa de Âncoras, formato MADR (Status, Contexto,
Decisão, Alternativas Consideradas, Consequências positivas E negativas).
Alternativas devem ser as realmente discutidas na reunião, com o trade-off do
descarte e âncora [hh:mm] Nome. Todo número fechado (5 tentativas, 2s, 24h,
64KB) pertence ao ADR. Consequência negativa é obrigatória — ADR sem trade-off
é propaganda. Carregue apenas references/adr.md da skill design-docs.
```

## Iterações e ajustes

1. **Escopo replanejado após aprovação**: o plano original foi aprovado e, antes da execução, a autora pediu duas mudanças — criar uma skill reutilizável para projetos futuros e incorporar economia de tokens como requisito. O plano ganhou a Fase 0.5 (skill) e o protocolo de leitura única + mapa de âncoras; o loop de avaliação automática do skill-creator foi descartado conscientemente (custo alto de tokens) em favor de validar a skill no próprio desafio.
2. **Correção de processo em git**: a IA commitou a Fase 0 diretamente na `main`; a autora interrompeu e definiu a regra (nunca commitar na main; usar agent dedicado de commit). A `main` foi restaurada, o trabalho movido para branch e a regra gravada em três lugares (CLAUDE.md global, `PLANO-EXECUCAO.md` e memória persistente) para não depender de repetição.
3. **Leitura de código questionada e justificada**: ao ver a IA lendo arquivos de `src/`, a autora questionou o gasto; a justificativa (ancorar o FDD em detalhes reais — ponto exato da transação do `changeStatus`, hierarquia de `AppError`, convenções do `schema.prisma` — em leitura única) foi validada e virou política registrada no plano.
4. **Alucinação de caminho pega pelo script**: a primeira rodada do `check_traceability.py` acusou 4 citações de `src/worker.ts` (arquivo que **não existe** — é proposta da feature) sem a marcação "proposto" na linha. As 4 ocorrências (RFC, ADR-002 e Tracker) foram corrigidas e a re-execução fechou verde: 419 timestamps e 158 caminhos válidos, tracker com 101 linhas (85% TRANSCRICAO / 15 CODIGO).

## Como navegar a entrega

| Ordem | Arquivo | O que é |
| --- | --- | --- |
| 1 | [`docs/PRD.md`](docs/PRD.md) | Por que e o quê: problema, escopo, requisitos, métricas, riscos |
| 2 | [`docs/RFC.md`](docs/RFC.md) | Proposta técnica em revisão: abordagem, alternativas descartadas, questões em aberto |
| 3 | [`docs/adrs/`](docs/adrs/README.md) | 7 decisões arquiteturais (MADR), com índice |
| 4 | [`docs/FDD.md`](docs/FDD.md) | Como construir: modelo de dados, fluxos, contratos, erros `WEBHOOK_*`, integração com o código existente |
| 5 | [`docs/TRACKER.md`](docs/TRACKER.md) | Rastreabilidade: 101 itens mapeados a `[hh:mm] Nome` ou caminho de arquivo |
| — | [`TRANSCRICAO.md`](TRANSCRICAO.md) | Fonte primária (inalterada) |
| — | [`PLANO-EXECUCAO.md`](PLANO-EXECUCAO.md) | Bastidores: plano do loop autônomo, mapa de âncoras e diário de iterações |

Sugestão de leitura: PRD → RFC → ADRs → FDD, com o TRACKER ao lado como índice reverso ("de onde veio isso?").
1