# cvss-scoring (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Produces CVSS v4.0 vector strings from plain-text vulnerability descriptions by systematically evaluating base metrics. Use when scoring a vulnerability, generating a CVSS vector, or estimating severity.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Produce a CVSS v4.0 vector string from a plain-text vulnerability description, plus a [FIRST.org calculator](https://www.first.org/cvss/calculator/4.0) link with that vector already applied, which is where the numeric score comes from. Do NOT attempt to compute the numeric score.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `.calcifier/recipe.py`
- `references/examples.md`
- `references/metrics.md`

## Como usar

Copie a pasta para `~/.claude/skills/cvss-scoring/` e invoque com `/cvss-scoring` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
