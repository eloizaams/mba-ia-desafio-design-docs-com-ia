# DESAFIOS — fricções e aprendizados do projeto

> Lido no início de cada sessão (regra do CLAUDE.md global). Aprendizados que são de skill foram aplicados diretamente na skill `design-docs` (`~/.claude/skills/design-docs/`), não aqui.

## Ambiente / processo (não corrigíveis por código)

1. **Agent `caverman-commit` não instalado neste ambiente** (2026-07-16). A regra da usuária é: nunca commitar na main e commitar sempre via esse agent. Enquanto ele não estiver disponível em `.claude/agents/`, `~/.claude/agents/` ou plugin, **não commitar por conta própria** — perguntar. Estado atual: Fases 1–7 do `PLANO-EXECUCAO.md` concluídas na branch `docs/design-docs-webhooks` com commits pendentes.
2. **Branch duplicada**: além de `docs/design-docs-webhooks` (trabalho atual), existe `docs/plano-execucao` criada pela usuária apontando para o mesmo commit inicial — confirmar com ela qual manter antes de abrir PR.
3. **Arquivos de terceiros aparecem e somem no repo** (`.agents/skills/prd/` existiu e foi removido durante a sessão; `skills-lock.json` segue untracked). Não assumir presença deles entre sessões; conferir com `ls` antes de citar.
4. **Edição concorrente**: o `PLANO-EXECUCAO.md` foi editado externamente durante a sessão (linha 1 ganhou um caractere `2` antes do `#`, quebrando o H1). Tratado como intencional por instrução do sistema — se incomodar a usuária, é só remover o `2`.

## Aprendizados já corrigidos (registrados para contexto)

- Citação de arquivos **propostos** (ex.: `src/worker.ts`) precisa da palavra "proposto"/"a criar" na mesma linha, senão o `check_traceability.py` acusa caminho inexistente — convenção agora documentada na skill e aplicada nos docs.
- O regex de caminhos do script tinha falso-positivo com prefixos tipo `design-docs/scripts/...` — corrigido na skill com lookbehind.
