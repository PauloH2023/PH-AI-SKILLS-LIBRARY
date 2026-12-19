# regression-hunt (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Use when investigating regressions in PRs or commits, coordinating a regression campaign, or resuming saved progress.

## Observações

O SKILL.md referencia `../../references/evidence.md` e `../../docs/regression-definition.md` do plugin; os arquivos foram copiados para `plugin-files/references/evidence.md` e `plugin-files/docs/regression-definition.md` nesta pasta.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `plugin-files/docs/regression-definition.md`
- `plugin-files/references/evidence.md`

## Como usar

Copie a pasta para `~/.claude/skills/regression-hunt/` e invoque com `/regression-hunt` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
