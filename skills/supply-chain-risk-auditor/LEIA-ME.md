# supply-chain-risk-auditor (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Audits a project's dependencies for supply-chain risk: version-matched advisories for direct dependencies and the full lockfile tree, abandoned or archived upstreams, npm publisher concentration, and install-time script execution. Use when asked to audit dependencies, assess supply-chain or third-party package risk, or review a dependency tree before an engagement.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Generates a supply-chain risk report for a project's direct dependencies (npm, PyPI, Go), plus an advisory sweep of everything its lockfile resolves. Two deterministic scripts do the measuring; your job is the judgment they refuse to automate.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `scripts/collect.py`
- `scripts/model.py`
- `scripts/pyproject.toml`
- `scripts/render.py`
- `scripts/sources.py`
- `scripts/test_collect.py`
- `scripts/test_model.py`
- `scripts/test_render.py`
- `scripts/test_sources.py`
- `scripts/uv.lock`

## Como usar

Copie a pasta para `~/.claude/skills/supply-chain-risk-auditor/` e invoque com `/supply-chain-risk-auditor` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
