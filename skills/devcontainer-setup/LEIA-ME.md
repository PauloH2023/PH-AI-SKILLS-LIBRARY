# devcontainer-setup (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Creates devcontainers with Claude Code, language-specific tooling (Python/Node/Rust/Go), and persistent volumes. Use when adding devcontainer support to a project, setting up isolated development environments, or configuring sandboxed Claude Code workspaces.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Creates a pre-configured devcontainer with Claude Code and language-specific tooling.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `references/dockerfile-best-practices.md`
- `references/features-vs-dockerfile.md`
- `resources/.zshrc`
- `resources/Dockerfile`
- `resources/devcontainer.json`
- `resources/install.sh`
- `resources/post_install.py`

## Como usar

Copie a pasta para `~/.claude/skills/devcontainer-setup/` e invoque com `/devcontainer-setup` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
