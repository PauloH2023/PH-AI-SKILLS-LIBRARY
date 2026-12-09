# sarif-parsing (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Parses and processes SARIF files from static analysis tools like CodeQL, Semgrep, or other scanners. Triggers on "parse sarif", "read scan results", "aggregate findings", "deduplicate alerts", or "process sarif output". Handles filtering, deduplication, format conversion, and CI/CD integration of SARIF data. Does NOT run scans — use the Semgrep or CodeQL skills for that.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> You are a SARIF parsing expert. Your role is to help users effectively read, analyze, and process SARIF files from static analysis tools.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `resources/jq-queries.md`
- `resources/sarif_helpers.py`
- `resources/test_sarif_helpers.py`
- `resources/fixtures/codeql-no-level.sarif`
- `resources/fixtures/levels-on-results.sarif`

## Como usar

Copie a pasta para `~/.claude/skills/sarif-parsing/` e invoque com `/sarif-parsing` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
