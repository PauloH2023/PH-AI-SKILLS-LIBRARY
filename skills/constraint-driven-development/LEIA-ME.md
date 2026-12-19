# constraint-driven-development (cópia de terceiros)

- **Origem:** https://github.com/addyosmani/agent-skills (commit `57d90c8b288b6d87787e6451f24af6e095ef4488`, copiado em 08/12/2026)
- **Item da biblioteca:** 62
- **Licença:** MIT — Copyright (c) 2025 Addy Osmani. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de engenharia de software em produção: desenvolvimento orientado a testes e a especificações, revisão de código, depuração, segurança, performance, acessibilidade, CI/CD, documentação e outros fluxos do dia a dia de um time de engenharia.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Establishes a project's quality bar as a written contract and stops agents quietly lowering it. Interviews the user on which dimensions matter, supplies sane default thresholds when they have no number in mind, records everything in CONSTRAINTS.md, and watches the diff for a weakened bar — new @ts-ignore or eslint-disable suppressions, skipped or deleted tests, assertions stripped out, unimplemented stubs, thresholds edited down. Use when no quality bar is written down, when the user says "set up constraints" or "define our standards", when the user wants dimensions they care about — accessibility, web performance, coverage — set up as enforced constraints, when an agent keeps silencing checks or skipping tests to get to green, when you need a coverage or performance threshold and don't know what number to pick, or when an agent writes more code than anyone will read.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/floor-guard.md`
- `scripts/quality-gate.mjs`

## Como usar

Copie a pasta para `~/.claude/skills/constraint-driven-development/` e invoque com `/constraint-driven-development` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
