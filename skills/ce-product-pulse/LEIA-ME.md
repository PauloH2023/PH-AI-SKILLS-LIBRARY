# ce-product-pulse (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Generate time-windowed product pulse reports from configured signals.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> `ce-product-pulse` queries the product's data sources for a given time window and produces a compact, single-page report covering usage, performance, errors, and followups. The report is saved to `<root>/pulse-reports/` and the key points are shown in chat.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `references/config.md`
- `references/interview.md`
- `references/report-template.md`
- `references/run.md`
- `references/setup.md`

## Como usar

Copie a pasta para `~/.claude/skills/ce-product-pulse/` e invoque com `/ce-product-pulse` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
