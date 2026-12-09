# ce-code-review (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Review a named diff or PR for bugs, regressions, tests, and standards. Use when asked to review code or when a shipping skill needs a review receipt. Use when asked to apply this review's findings locally. Use ce-resolve-pr-feedback for feedback already left on a PR.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Help the caller deliver a correct change within the agreed scope. Find defects and improvements whose consequences justify action; judge the code against its intended behavior and project requirements, not a preferred rewrite. Serious defects remain important even when the diff is small. An adequate change needs no findings.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/action-class-rubric.md`
- `references/cross-model-recovery.md`
- `references/cross-model-review.md`
- `references/depth-paths.md`
- `references/diff-scope.md`
- `references/dispatch-reviewers.md`
- `references/findings-schema.json`
- `references/finish-input.md`
- `references/finish-merge.md`
- `references/finish-report.md`
- `references/intent-and-plan.md`
- `references/modes-and-output.md`
- `references/persona-catalog.md`
- `references/review-output-template.md`
- `references/scope.md`
- `references/select-and-route.md`
- `references/subagent-model.md`
- `references/subagent-template.md`
- `references/validator-batch-template.md`
- `references/personas/adversarial-reviewer.md`
- `references/personas/agent-native-reviewer.md`
- `references/personas/api-contract-reviewer.md`
- `references/personas/correctness-reviewer.md`
- `references/personas/data-migration-reviewer.md`
- `references/personas/deployment-verification-agent.md`
- `references/personas/frontend-races-reviewer.md`
- `references/personas/learnings-researcher.md`
- `references/personas/maintainability-reviewer.md`
- `references/personas/performance-reviewer.md`
- `references/personas/previous-comments-reviewer.md`
- `references/personas/project-standards-reviewer.md`
- `references/personas/reliability-reviewer.md`
- `references/personas/security-reviewer.md`
- `references/personas/testing-reviewer.md`
- `scripts/cross-model-adversarial-review.sh`
- `scripts/findings-mechanics.py`
- `scripts/packs-resolve.py`
- `scripts/peer-job-runner.py`
- `scripts/review-scope.py`
- `scripts/run-log.py`

## Como usar

Copie a pasta para `~/.claude/skills/ce-code-review/` e invoque com `/ce-code-review` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
