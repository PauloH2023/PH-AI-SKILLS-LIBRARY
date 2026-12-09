# ce-pov (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Judge a supplied subject against the project's evidence and constraints. Use when assessing an external-adoption question, a holistic take on a document, or a supplied approach set. Use for an oracle panel to consult other models and reconcile their opinions. Use ce-explain for understanding and ce-doc-review for findings review.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Produce a decisive, project-grounded point of view in the subject's own shape: a **graded verdict** on an external-adoption question, a **holistic take** on a document, or a **position** on a supplied approach set. The subject is whatever this skill was invoked with, in the prompt or the conversation. Stay read-only while forming and reconciling the POV. You are done when the POV is delivered with its attribution and required disclosure, or when an explicit blocker is returned. Use `ce-bakeoff` to develop competing solutions, `ce-ideate` to explore opportunities, or `ce-brainstorm` to…

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/boundaries.md`
- `references/cross-model-panel.md`
- `references/followup.md`
- `references/grounding.md`
- `references/intake.md`
- `references/invocation.md`
- `references/method.md`
- `references/pov-schema.json`
- `references/report.md`
- `references/agents/external-evidence-researcher.md`
- `references/agents/pov-peer.md`
- `references/agents/precedent-activity-scout.md`
- `references/agents/project-grounding-scout.md`
- `scripts/cross-model-pov.sh`
- `scripts/peer-job-runner.py`

## Como usar

Copie a pasta para `~/.claude/skills/ce-pov/` e invoque com `/ce-pov` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
