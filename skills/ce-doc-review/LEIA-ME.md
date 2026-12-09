# ce-doc-review (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Review requirements, plans, or specs with role-specific lenses. Use when the user wants to improve an existing planning document.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Help the author finish a sound document they can use to carry out the agreed work. Find problems that would change that work's outcome or materially hinder execution, and resolve them within the authority already given. Judge the document by whether it guides correct work, not by how much detail it contains. Serious consequences warrant attention even when the defect is small. An adequate document needs no changes.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/bulk-preview.md`
- `references/cross-model-review.md`
- `references/decision-primer.md`
- `references/depth.md`
- `references/dispatch.md`
- `references/document-intake.md`
- `references/findings-schema.json`
- `references/later-round-synthesis.md`
- `references/modes.md`
- `references/open-questions-defer.md`
- `references/persona-selection.md`
- `references/rendering-floor.md`
- `references/review-output-template.md`
- `references/subagent-model.md`
- `references/subagent-template.md`
- `references/synthesis-and-presentation.md`
- `references/walkthrough.md`
- `references/personas/adversarial-document-reviewer.md`
- `references/personas/coherence-reviewer.md`
- `references/personas/design-lens-reviewer.md`
- `references/personas/feasibility-reviewer.md`
- `references/personas/product-lens-reviewer.md`
- `references/personas/scope-guardian-reviewer.md`
- `references/personas/security-lens-reviewer.md`
- `references/personas/whole-doc-reviewer.md`
- `scripts/cross-model-doc-review.sh`
- `scripts/packs-resolve.py`
- `scripts/peer-job-runner.py`

## Como usar

Copie a pasta para `~/.claude/skills/ce-doc-review/` e invoque com `/ce-doc-review` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
