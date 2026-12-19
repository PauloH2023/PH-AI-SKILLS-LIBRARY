# c-review (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Performs comprehensive C/C++ security review for memory corruption, integer overflows, race conditions, and platform-specific vulnerabilities. Use when auditing native C/C++ applications, reviewing daemons or services for memory safety, or hunting integer overflow / use-after-free / race conditions in userspace code.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Resolve four parameters, make one `Workflow` call, return the report. The workflow owns concurrency, retries and result collection.

## Observações

O SKILL.md referencia `../../workflows/c-review.js` do plugin; o arquivo foi copiado para `plugin-files/workflows/c-review.js` nesta pasta (o caminho citado no SKILL.md é o original, relativo ao plugin).

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `plugin-files/workflows/c-review.js`

## Como usar

Copie a pasta para `~/.claude/skills/c-review/` e invoque com `/c-review` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
