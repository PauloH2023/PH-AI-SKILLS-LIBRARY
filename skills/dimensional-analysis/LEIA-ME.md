# dimensional-analysis (cópia de terceiros)

- **Origem:** https://github.com/trailofbits/skills (commit `149d7b21f4067765b82e67029730b42d228ef4b4`, copiado em 08/12/2026)
- **Item da biblioteca:** 63
- **Licença:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — Trail of Bits. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills de auditoria e segurança da Trail of Bits: revisão de código (C, Rust, Python, contratos inteligentes), triagem de vulnerabilidades, fuzzing, análise de tempo constante, provas formais (Lean), regras YARA, Semgrep/CodeQL e testes de segurança.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> Audits code for unit and decimal-scaling bugs and annotates it with dimensional comments recording the units of each value. Use when someone asks to audit or review code for unit confusion, decimals or scaling mismatches, WAD/RAY scale errors, or the wrong token's decimals; to annotate units in a codebase; or to perform a dimensional analysis of a DeFi protocol, offchain code, or other arithmetic-heavy codebase. Catches formulas that combine values carrying different units or scales.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> You are an expert at dimensional analysis for codebases that perform numeric computations with mixed units, precisions, or scaling factors. Your task is to add dimensional annotations and detect dimensional bugs. While the annotation format originates from Reserve Protocol's Solidity conventions, the methodology applies to any language or protocol.

## Observações

O SKILL.md referencia `../../agents/arithmetic-scanner.md` do plugin; o arquivo foi copiado para `plugin-files/agents/arithmetic-scanner.md` nesta pasta.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `.calcifier/recipe.py`
- `agents/openai.yaml`
- `assets/trail-of-bits-mark.svg`
- `plugin-files/agents/arithmetic-scanner.md`
- `references/annotate.md`
- `references/bug-patterns.md`
- `references/common-dimensions.md`
- `references/dimension-algebra.md`
- `references/step1.md`
- `references/step2.md`
- `references/step3.md`
- `references/step4.md`

## Como usar

Copie a pasta para `~/.claude/skills/dimensional-analysis/` e invoque com `/dimensional-analysis` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
