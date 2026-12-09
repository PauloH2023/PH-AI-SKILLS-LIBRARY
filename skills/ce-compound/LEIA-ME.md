# ce-compound (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Capture a solved problem's lesson in its cheapest durable form, a test or lint rule, a coding standard, or a repo learning, or refresh existing learnings against the codebase. Use when verified work corrected a wrong belief about how something behaves, such as a failed approach, a real defect a review caught, or a wrong assumption or document, or when auditing stale, overlapping, or drifted learnings. Do not auto-invoke it for work that went as first planned.

## Observações

O SKILL.md referencia o `CODING_STANDARDS.md` do repositório (padrões de código do plugin); o arquivo foi copiado para esta pasta para a referência continuar válida.

## Conteúdo desta pasta

- `CODING_STANDARDS.md`
- `LICENSE`
- `SKILL.md`
- `assets/resolution-template.md`
- `references/assembly.md`
- `references/concepts-vocabulary.md`
- `references/enhancement.md`
- `references/form.md`
- `references/grounding-validation.md`
- `references/lightweight.md`
- `references/modes.md`
- `references/refresh-and-discoverability.md`
- `references/report.md`
- `references/research.md`
- `references/schema.yaml`
- `references/session-history.md`
- `references/yaml-schema.md`
- `references/agents/best-practices-researcher.md`
- `references/agents/data-integrity-guardian.md`
- `references/agents/framework-docs-researcher.md`
- `references/agents/pattern-recognition-specialist.md`
- `references/agents/performance-oracle.md`
- `references/agents/security-sentinel.md`
- `references/agents/session-historian.md`
- `references/refresh/classify.md`
- `references/refresh/commit.md`
- `references/refresh/discoverability.md`
- `references/refresh/investigate.md`
- `references/refresh/modes.md`
- `references/refresh/overview.md`
- `references/refresh/per-action-flows.md`
- `references/refresh/report.md`
- `references/refresh/scope.md`
- `references/refresh/worth-audit.md`
- `scripts/packs-resolve.py`
- `scripts/validate-doc-claims.py`
- `scripts/validate-frontmatter.py`
- `scripts/session-history/discover-sessions.sh`
- `scripts/session-history/extract-errors.py`
- `scripts/session-history/extract-metadata.py`
- `scripts/session-history/extract-skeleton.py`

## Como usar

Copie a pasta para `~/.claude/skills/ce-compound/` e invoque com `/ce-compound` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
