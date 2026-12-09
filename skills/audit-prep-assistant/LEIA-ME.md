# audit-prep-assistant (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Prepares codebases for security review using Trail of Bits' checklist. Helps set review goals, runs static analysis tools, increases test coverage, removes dead code, ensures accessibility, and generates documentation (flowcharts, user stories, inline comments). Use when preparing your own codebase to be audited by someone else, getting a repository review-ready before an external security review, deciding what to fix before auditors start, or asking what assessors need from a project. For understanding unfamiliar code you are about to audit, use audit-context-building instead.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`

## Como usar

Copie a pasta para `~/.claude/skills/audit-prep-assistant/` e invoque com `/audit-prep-assistant` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
