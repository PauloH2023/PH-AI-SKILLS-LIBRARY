# graph-evolution (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Compares Trailmark code graphs at two source code snapshots (git commits, tags, or directories) to surface security-relevant structural changes. Detects new attack paths, complexity shifts, blast radius growth, taint propagation changes, and privilege boundary modifications that text diffs miss. Use when comparing code between commits or tags, analyzing structural evolution, detecting attack surface growth, reviewing what changed between audit snapshots, or finding security-relevant changes that text diffs miss.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Builds Trailmark code graphs at two source snapshots and computes a structural diff. Surfaces security-relevant changes that text-level diffs miss: new attack paths, complexity shifts, blast radius growth, taint propagation changes, and privilege boundary modifications.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `references/evolution-metrics.md`
- `references/report-format.md`
- `scripts/graph_diff.py`

## Como usar

Copie a pasta para `~/.claude/skills/graph-evolution/` e invoque com `/graph-evolution` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
