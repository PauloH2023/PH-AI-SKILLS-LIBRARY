# ce-commit-push-pr (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Commit, push, and open a PR. Use when asked to ship/open a PR, or for PR-description-only flows like writing, rewriting, or describing a PR body.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> **Asking the user:** use the host's blocking question tool already in the current tool list (match by capability, not by a host-specific name). Presence in the current tool list is proof the tool exists; never call a user-facing question tool to discover whether it exists. If a matching tool is listed but unloaded, use the host's tool-discovery primitive to load that capability — do not search for another host's tool name. Fall back to asking in chat only when no such tool is in the list or a real question call errors, and never silently skip the question.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/apply-and-handoff.md`
- `references/branch-creation.md`
- `references/commit-and-push.md`
- `references/compose.md`
- `references/context.md`
- `references/gh-stack-cli.md`
- `references/pr-description-writing.md`
- `references/stack-submit.md`
- `references/visual-evidence.md`

## Como usar

Copie a pasta para `~/.claude/skills/ce-commit-push-pr/` e invoque com `/ce-commit-push-pr` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
