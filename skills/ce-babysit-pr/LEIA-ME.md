# ce-babysit-pr (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Babysits an open GitHub PR until merge-ready, first judging whether an old PR still belongs. Use when asked to watch a PR over time or update an old one — not for one-shot comment resolution or one CI failure. GitHub (incl. Enterprise) only.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Keep an open PR moving toward merge by reacting to three streams as each arrives: review comments (handed to `ce-resolve-pr-feedback`), CI failures (handed to `ce-debug`), and branch-currency items the snapshot flags.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/branch-currency.md`
- `references/envelope.md`
- `references/intake.md`
- `references/pipeline.md`
- `references/report.md`
- `references/settle.md`
- `references/setup.md`
- `references/stack-commands.md`
- `references/stack.md`
- `references/takeover.md`
- `references/tick.md`
- `references/watch-loop.md`
- `scripts/intake-overlap`
- `scripts/pr-snapshot`

## Como usar

Copie a pasta para `~/.claude/skills/ce-babysit-pr/` e invoque com `/ce-babysit-pr` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
