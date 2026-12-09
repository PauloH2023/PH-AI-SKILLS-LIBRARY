# variant-analysis (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Hunts for the other instances of a bug already found — the variants of one root cause across a codebase. Use immediately after a vulnerability, logic bug, or bad pattern turns up in a specific file and the question becomes where else it occurs, including the bare conversational form ("are there others like this?", "is this the same bug?"). Also for generalizing one known instance into a CodeQL or Semgrep query for its whole pattern family, and for triaging a set of look-alike candidates against a known root cause. Not for initial discovery with no bug in hand.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Find the other instances of a bug you have already found. One root cause usually has several manifestations, and they are rarely in the module where you found the first one.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `references/reporting.md`
- `references/root-cause.md`
- `references/searching.md`
- `references/triage.md`
- `resources/variant-report-template.md`
- `resources/codeql/cpp.ql`
- `resources/codeql/go.ql`
- `resources/codeql/java.ql`
- `resources/codeql/javascript.ql`
- `resources/codeql/python.ql`
- `resources/semgrep/cpp.yaml`
- `resources/semgrep/go.yaml`
- `resources/semgrep/java.yaml`
- `resources/semgrep/javascript.yaml`
- `resources/semgrep/python.yaml`

## Como usar

Copie a pasta para `~/.claude/skills/variant-analysis/` e invoque com `/variant-analysis` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
