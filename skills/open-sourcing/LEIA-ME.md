# open-sourcing (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> This skill should be used when the user asks to "open source this project", "prepare this repository for public release", "make this repo public", "check open-source readiness", "choose a license for this project", or "set up release automation" ahead of a public launch. Provides a release-readiness workflow covering secrets hygiene, licensing, documentation, CI, and language-specific packaging.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Prepare a repository for public release so that an outsider with no prior context can build, use, and contribute to it — and so that nothing sensitive ships with it. Work through the steps in order; the secrets audit comes first because its outcome (keeping vs. recreating the repository) affects everything after it.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/c-cpp.md`
- `references/go.md`
- `references/javascript.md`
- `references/licensing.md`
- `references/python.md`
- `references/ruby.md`
- `references/rust.md`
- `references/trailofbits.md`
- `scripts/check_readiness.sh`
- `scripts/detect_org.sh`

## Como usar

Copie a pasta para `~/.claude/skills/open-sourcing/` e invoque com `/open-sourcing` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
