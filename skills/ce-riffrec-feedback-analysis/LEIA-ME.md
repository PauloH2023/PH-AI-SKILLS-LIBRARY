# ce-riffrec-feedback-analysis (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Analyze recorded product feedback into evidence for bugs and requirements. Use when a Riffrec capture or other screen, voice, or notes artifact needs interpretation. Use for Riffrec setup, capture, or sharing help when no recording exists yet.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Turn raw product feedback into structured evidence for downstream agents. This skill is the consumption side of [Riffrec](https://github.com/kieranklaassen/riffrec), a capture tool that records synchronized screen + voice + event sessions and emits a `riffrec-*.zip` bundle.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/analyzer.md`
- `references/compound-engineering-feedback-format.md`
- `references/extensive-analysis.md`
- `references/install-riffrec.md`
- `references/quick-bug-report.md`
- `scripts/analyze_riffrec_zip.py`

## Como usar

Copie a pasta para `~/.claude/skills/ce-riffrec-feedback-analysis/` e invoque com `/ce-riffrec-feedback-analysis` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
