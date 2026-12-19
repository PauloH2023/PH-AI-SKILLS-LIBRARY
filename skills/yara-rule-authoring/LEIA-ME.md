# yara-rule-authoring (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Guides authoring of high-quality YARA-X detection rules for malware identification. Use when writing, reviewing, or optimizing YARA rules. Covers naming conventions, string selection, performance optimization, migration from legacy YARA, and false positive reduction. Triggers on: YARA, YARA-X, malware detection, threat hunting, IOC, signature, crx module, dex module.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> Write detection rules that catch malware without drowning in false positives.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `examples/MAL_Mac_ProtonRAT_Jan25.yar`
- `examples/MAL_NPM_SupplyChain_Jan25.yar`
- `examples/MAL_Win_Remcos_Jan25.yar`
- `examples/SUSP_CRX_SuspiciousPermissions.yar`
- `examples/SUSP_JS_Obfuscation_Jan25.yar`
- `references/crx-module.md`
- `references/dex-module.md`
- `references/performance.md`
- `references/strings.md`
- `references/style-guide.md`
- `references/testing.md`
- `scripts/atom_analyzer.py`
- `scripts/pyproject.toml`
- `scripts/review.sh`
- `scripts/test_yara_rules.py`
- `scripts/uv.lock`
- `scripts/yara_lint.py`
- `scripts/yara_rules.py`
- `workflows/rule-development.md`

## Como usar

Copie a pasta para `~/.claude/skills/yara-rule-authoring/` e invoque com `/yara-rule-authoring` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
