# ce-retro (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Look back over an agent session in this repo, the current one by default or any scope the user names across harnesses, and find what in the repo's environment keeps costing agents effort or leading them into mistakes, keeping only fixes the evidence shows are worth it. Lands the approved environment fixes and hands the rest to their owners. Use for a retro, postmortem, or papercut sweep of how agents worked in this repo. Use ce-compound to keep the lesson of one solved problem, and ce-debug for a bug in product code.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> **Goal:** agents working in this repo spend less effort and make fewer mistakes. A retro gets there by finding what in the repo's environment (its instructions, docs, checks, scripts, settings, and layout) keeps costing agents, and changing the few things whose fix is clearly worth it.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/approval-and-apply.md`
- `references/candidates-and-proof.md`
- `references/ledger.md`
- `references/placement-and-routing.md`
- `references/report.md`
- `references/sessions-and-window.md`
- `references/agents/session-miner.md`
- `scripts/antigravity.py`
- `scripts/retro-state.py`
- `scripts/session-history/discover-sessions.sh`
- `scripts/session-history/extract-errors.py`
- `scripts/session-history/extract-metadata.py`
- `scripts/session-history/extract-skeleton.py`

## Como usar

Copie a pasta para `~/.claude/skills/ce-retro/` e invoque com `/ce-retro` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
