# ce-work (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Execute a plan or concrete work prompt end-to-end. Use when implementing from a plan document, a spec path, or a clear build request; use ce-debug for open-ended bugs. Use when an outer orchestrator needs implementation and local verification only, without the shipping tail.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/cross-model-execution.md`
- `references/execution-engines.md`
- `references/execution-strategy.md`
- `references/implementation-loop.md`
- `references/implementation-result-schema.json`
- `references/input-triage.md`
- `references/multi-pr-delivery.md`
- `references/non-code-execution.md`
- `references/return-to-caller.md`
- `references/review-findings-followup.md`
- `references/shipping-workflow.md`
- `references/tracker-defer.md`
- `references/work-intake.md`
- `references/worker-model.md`
- `references/workspace-setup.md`
- `references/agents/figma-design-sync.md`
- `references/agents/implementation-worker.md`
- `scripts/cross-model-work.sh`
- `scripts/packs-resolve.py`
- `scripts/peer-job-runner.py`
- `scripts/unit-workspace.py`
- `scripts/unit_workspace_ignored.py`
- `scripts/unit_workspace_integration.py`
- `scripts/unit_workspace_jobs.py`
- `scripts/unit_workspace_lifecycle.py`
- `scripts/unit_workspace_state.py`
- `scripts/unit_workspace_transaction.py`

## Como usar

Copie a pasta para `~/.claude/skills/ce-work/` e invoque com `/ce-work` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
