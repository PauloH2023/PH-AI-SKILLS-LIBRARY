# afg (cópia de terceiros)

- **Origem:** https://github.com/EveryInc/compound-engineering-plugin (commit `ae7c28d916447db080e7ad173e8a5778ac4eb39a`, copiado em 08/12/2026)
- **Item da biblioteca:** 59
- **Licença:** MIT — Copyright (c) 2025 Every. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Plugin de compound engineering: fluxos de trabalho completos para planejar, prototipar, implementar, revisar, testar, documentar e publicar software, com comandos para cada etapa do ciclo de desenvolvimento.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Autonomous mode for a repository: one scheduled run picks the next enabled job, delegates it, and lands, babysits, closes, or parks the result within saved tolerances. Use only when the user or a schedule invokes it by name, or asks to set up or change a repository's autonomous mode, its contract for contributors, or the token budget. Use lfg for one named request.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> **Outcome:** a run takes this repository's highest-priority enabled work, one item after another, as far as its saved tolerances allow, and keeps going until a limit stops it or nothing is left. It leaves a digest a person can read in a minute.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/answers.md`
- `references/contribute.md`
- `references/landing.md`
- `references/map.md`
- `references/motions.md`
- `references/next.md`
- `references/record.md`
- `references/run.md`
- `references/setup.md`
- `references/trail.md`
- `references/upstream.md`
- `references/welcome.md`
- `scripts/allocate.py`
- `scripts/autonomous.py`
- `scripts/board.py`
- `scripts/contract.py`
- `scripts/page.py`
- `scripts/upstream.py`
- `scripts/usage.py`

## Como usar

Copie a pasta para `~/.claude/skills/afg/` e invoque com `/afg` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
