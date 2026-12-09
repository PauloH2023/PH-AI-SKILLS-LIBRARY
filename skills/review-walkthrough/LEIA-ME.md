# review-walkthrough (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Generates an interactive HTML walkthrough for reviewing code changes. Use only when explicitly called.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Generate a self-contained HTML walkthrough of the current branch, with the final diff split into logical steps, explanations, and critical review findings. Choose the grouping and reading order for comprehension; commit order need not dictate either. Invoke as `/review-walkthrough:review-walkthrough` in Claude Code or `$review-walkthrough` in Codex.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `template.html`
- `agents/openai.yaml`
- `scripts/pyproject.toml`
- `scripts/render_walkthrough.py`

## Como usar

Copie a pasta para `~/.claude/skills/review-walkthrough/` e invoque com `/review-walkthrough` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
