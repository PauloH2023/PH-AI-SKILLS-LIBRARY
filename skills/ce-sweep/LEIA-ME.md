# ce-sweep (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Sweep configured feedback sources (Slack, GitHub Issues; email experimental) for new items: acknowledge at source, analyze recordings, verify fixes merged to main, and emit an `lfg`-ready plan. Use only when the user asks for a sweep or its setup, or an orchestrating skill runs a configured one; supports mode:non-interactive for scheduled runs.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> **Outcome:** every item posted to a configured source since the last run is acknowledged at that source. Its recordings are analyzed, and any fix it claims is verified merged to the default branch. The open items are folded into a rolling `lfg`-ready plan.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/interview.md`
- `references/model-tiers.md`
- `references/plan-template.md`
- `references/run.md`
- `references/state-schema.md`
- `references/subagent-template.md`
- `references/agents/media-analyzer.md`
- `references/sources/email.md`
- `references/sources/github-issues.md`
- `references/sources/slack.md`
- `scripts/analyze_riffrec_zip.py`
- `scripts/sweep-state.py`

## Como usar

Copie a pasta para `~/.claude/skills/ce-sweep/` e invoque com `/ce-sweep` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
