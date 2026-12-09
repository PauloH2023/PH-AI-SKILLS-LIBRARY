# ce-setup (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Check Compound Engineering's tools and repo config and fix what it finds, scaffold a Compound Pack with `pack:<id>`, or draft and refresh coding standards and review docs from pull request history. Use when setting up or diagnosing Compound Engineering, or when creating or updating CODING_STANDARDS.md or REVIEW.md, including on a schedule.

## Observações

O SKILL.md referencia o `CODING_STANDARDS.md` do repositório (padrões de código do plugin); o arquivo foi copiado para esta pasta para a referência continuar válida.

## Conteúdo desta pasta

- `CODING_STANDARDS.md`
- `LICENSE`
- `SKILL.md`
- `assets/compounding-directive.md`
- `assets/noslop-directive.md`
- `assets/pack-rule-template.md`
- `references/acpx-cache-warm.md`
- `references/communication.md`
- `references/config-refresh.md`
- `references/config-template-lines.txt`
- `references/config-template.yaml`
- `references/legacy-codex-tool-map.md`
- `references/non-interactive.md`
- `references/pack-scaffold.md`
- `references/project-docs.md`
- `references/repo-fixes.md`
- `references/retired-config-keys.yaml`
- `references/summary.md`
- `scripts/check-health`
- `scripts/config-refresh.py`
- `scripts/packs-resolve.py`

## Como usar

Copie a pasta para `~/.claude/skills/ce-setup/` e invoque com `/ce-setup` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
