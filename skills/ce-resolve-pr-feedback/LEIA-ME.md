# ce-resolve-pr-feedback (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Judge PR feedback centrally, apply valid fixes, and complete review conversations with publication verified. Use when addressing feedback already left on a PR, preparing local fixes for a caller to publish, or completing a saved feedback batch. Use ce-code-review for reviewing code before feedback exists.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Judge fresh PR review feedback centrally, then dispatch generic subagents seeded with the bundled fixer prompt only for approved fixes. Publish the fixes before replying and resolving. Resume completes saved judgments without another fix pass.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/evaluation-rubric.md`
- `references/full-mode.md`
- `references/pipeline-mode.md`
- `references/resume.md`
- `references/return-to-caller.md`
- `references/targeted-mode.md`
- `references/agents/pr-comment-resolver.md`
- `scripts/get-pr-comments`
- `scripts/get-thread-for-comment`
- `scripts/pending-feedback.py`
- `scripts/reply-to-pr-thread`
- `scripts/resolve-pr-thread`

## Como usar

Copie a pasta para `~/.claude/skills/ce-resolve-pr-feedback/` e invoque com `/ce-resolve-pr-feedback` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
