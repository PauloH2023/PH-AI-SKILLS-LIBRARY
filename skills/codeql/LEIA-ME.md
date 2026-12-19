# codeql (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Scans a codebase for security vulnerabilities using CodeQL's interprocedural data flow and taint tracking analysis. Triggers on "run codeql", "codeql scan", "build codeql database", "SAST scan", "taint analysis", "dataflow analysis", or "find vulnerabilities in this repo". Covers Python, JavaScript/TypeScript, Go, Java/Kotlin, C/C++, C#, Ruby, and Swift. Supports "run all" (security-and-quality + security-experimental) and "important only" (high-precision) scan modes, and creates data extension models for project-specific sources and sinks. For fast single-file pattern matching, or when no build is available for a compiled language, use the semgrep skill; to parse SARIF that already exists rather than produce it, use the sarif-parsing skill.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Supported languages: Python, JavaScript/TypeScript, Go, Java/Kotlin, C/C++, C#, Ruby, Swift.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `references/build-fixes.md`
- `references/diagnostic-query-templates.md`
- `references/extension-yaml-format.md`
- `references/important-only-suite.md`
- `references/language-details.md`
- `references/macos-arm64e-workaround.md`
- `references/performance-tuning.md`
- `references/quality-assessment.md`
- `references/ruleset-catalog.md`
- `references/run-all-suite.md`
- `references/sarif-processing.md`
- `references/threat-models.md`
- `scripts/build_log.sh`
- `scripts/check_db_quality.py`
- `scripts/find_databases.sh`
- `scripts/generate_suite.sh`
- `scripts/pyproject.toml`
- `scripts/test_build_log.py`
- `scripts/test_build_mode_claims.py`
- `scripts/test_check_db_quality.py`
- `scripts/test_find_databases.py`
- `scripts/test_generation_scripts.py`
- `scripts/test_script_flags.py`
- `scripts/test_section_pointers.py`
- `scripts/test_shell_blocks.py`
- `scripts/test_suite_templates.py`
- `scripts/test_verify_query_suite.py`
- `scripts/verify_query_suite.py`
- `workflows/build-database.md`
- `workflows/create-data-extensions.md`
- `workflows/run-analysis.md`

## Como usar

Copie a pasta para `~/.claude/skills/codeql/` e invoque com `/codeql` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
