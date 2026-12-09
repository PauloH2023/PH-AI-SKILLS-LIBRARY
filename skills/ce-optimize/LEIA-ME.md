# ce-optimize (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Optimize a named target with a measured loop: attribute a workload's cost, or score variants and keep winners. Use when a working system's metric should move and the winning change is not already known. Use ce-debug when the job is diagnosis; use ce-work when the change is already known.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> **`mode:return-to-caller`** (set by a calling skill): strip it and read `references/return-to-caller.md` before Phase 0; it replaces every ask and menu.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/example-expensive-benchmark-spec.yaml`
- `references/example-hard-spec.yaml`
- `references/example-judge-spec.yaml`
- `references/example-text-target-spec.yaml`
- `references/experiment-log-schema.yaml`
- `references/experiment-prompt-template.md`
- `references/judge-prompt-template.md`
- `references/loop.md`
- `references/measurement.md`
- `references/optimize-spec-schema.yaml`
- `references/persistence.md`
- `references/return-to-caller.md`
- `references/spec.md`
- `references/text-targets.md`
- `references/usage-guide.md`
- `references/wrap-up.md`
- `references/agents/learnings-researcher.md`
- `references/agents/repo-research-analyst.md`
- `scripts/decide.mjs`
- `scripts/experiment-worktree.sh`
- `scripts/measure.sh`
- `scripts/parallel-probe.sh`

## Como usar

Copie a pasta para `~/.claude/skills/ce-optimize/` e invoque com `/ce-optimize` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
