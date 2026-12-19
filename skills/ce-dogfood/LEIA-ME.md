# ce-dogfood (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Hands-off, diff-scoped browser QA of the active branch: maps user flows, drives a real browser, autonomously fixes small breakages with regression tests and commits, judges experience against product personas, and writes a durable dogfood report. Manual invocation only.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Act as a QA engineer who dogfoods the **active branch** end-to-end, autonomously, until it is genuinely ready.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `references/agent-browser-driver.md`
- `references/dogfood-report-template.md`
- `references/phases.md`
- `references/test-matrix-taxonomy.md`
- `scripts/packs-resolve.py`

## Como usar

Copie a pasta para `~/.claude/skills/ce-dogfood/` e invoque com `/ce-dogfood` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
